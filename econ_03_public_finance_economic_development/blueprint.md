# Course Blueprint: Econ 03 - Public Finance & Economic Development

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen tax proposal, sovereign budget, subsidy scheme, or national industrial policy, judge its true economic incidence, fiscal sustainability, and growth-trap failure modes unaided.
- **Assumed Prerequisites:** Reading everyday English, Basic arithmetic (add, subtract, multiply, divide), Rearranging one simple equation for one unknown, Everyday experience of prices, wages, and taxes
- **Detected Pre-Training Gaps:** Percentages, percentage points, and shares, Time-labelled symbols and substituting one expression into another, Growth rates, interest, compounding, and present value, GDP, inflation, real vs. nominal values, and exchange rates, Stocks vs. flows, and government revenue, spending, deficit, and debt, Willingness to pay, cost, demand and supply, market price, and price–quantity graphs, Opportunity cost, one-more-unit thinking, and counterfactual comparison

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Percentages, Points, and Shares"]
    ch00_it02["ch00.it02: Reading Formulas Without Fear"]
    ch00_it03["ch00.it03: Growth, Interest, and the Value of Later Money"]
    ch00_it01 --> ch00_it03
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: National Income, Prices, and Currencies"]
    ch00_it01 --> ch00_it04
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Stocks, Flows, and the Government's Books"]
    ch00_it02 --> ch00_it05
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Who Buys, Who Sells, and at What Price"]
    ch00_it07["ch00.it07: Compared to What?"]
    ch00_it06 --> ch00_it07
    ch01_it01["ch01.it01: Cases: The Law Picks One Payer, the Market Another"]
    ch00_it06 --> ch01_it01
    ch00_it07 --> ch01_it01
    ch01_it02["ch01.it02: The Tax Wedge"]
    ch01_it01 --> ch01_it02
    ch00_it06 --> ch01_it02
    ch01_it03["ch01.it03: Who Can Walk Away? Elasticity"]
    ch01_it02 --> ch01_it03
    ch00_it01 --> ch01_it03
    ch01_it04["ch01.it04: Deriving the Burden Split"]
    ch01_it03 --> ch01_it04
    ch00_it02 --> ch01_it04
    ch01_it05["ch01.it05: Short Run, Long Run, and Prices of Assets"]
    ch01_it04 --> ch01_it05
    ch00_it03 --> ch01_it05
    ch01_it06["ch01.it06: Firms Don't Bear Taxes, People Do"]
    ch01_it05 --> ch01_it06
    ch01_it07["ch01.it07: When the Simple Model Bends"]
    ch01_it04 --> ch01_it07
    ch01_it06 --> ch01_it07
    ch01_it08["ch01.it08: Your Incidence Call, Unaided"]
    ch01_it05 --> ch01_it08
    ch01_it07 --> ch01_it08
    ch00_it07 --> ch01_it08
    ch02_it01["ch02.it01: Bricked-Up Windows"]
    ch01_it02 --> ch02_it01
    ch02_it02["ch02.it02: Why Double the Rate Is More Than Double the Harm"]
    ch02_it01 --> ch02_it02
    ch01_it04 --> ch02_it02
    ch02_it03["ch02.it03: Marginal, Average, and Progressive"]
    ch00_it01 --> ch02_it03
    ch01_it01 --> ch02_it03
    ch02_it04["ch02.it04: Revenue: A Rate Times a Moving Base"]
    ch02_it02 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Taxes and Transfers Together"]
    ch02_it03 --> ch02_it05
    ch01_it08 --> ch02_it05
    ch02_it06["ch02.it06: Score a Tax Proposal, Unaided"]
    ch02_it02 --> ch02_it06
    ch02_it04 --> ch02_it06
    ch02_it05 --> ch02_it06
    ch03_it01["ch03.it01: The Flood Wall Nobody Wants to Fund"]
    ch00_it06 --> ch03_it01
    ch00_it07 --> ch03_it01
    ch03_it02["ch03.it02: Clubs and Commons"]
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Spillovers and Corrective Prices"]
    ch02_it01 --> ch03_it03
    ch03_it01 --> ch03_it03
    ch03_it04["ch03.it04: Subsidies: Who Captures the Money?"]
    ch01_it04 --> ch03_it04
    ch01_it05 --> ch03_it04
    ch03_it05["ch03.it05: Did the Subsidy Buy Anything New?"]
    ch03_it04 --> ch03_it05
    ch00_it07 --> ch03_it05
    ch03_it06["ch03.it06: Audit a Subsidy Scheme, Unaided"]
    ch03_it02 --> ch03_it06
    ch03_it03 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch02_it02 --> ch03_it06
    ch04_it01["ch04.it01: The Bridge to Nowhere and the Shared Bill"]
    ch00_it07 --> ch04_it01
    ch03_it06 --> ch04_it01
    ch04_it02["ch04.it02: Reading a Sovereign Budget"]
    ch00_it05 --> ch04_it02
    ch03_it04 --> ch04_it02
    ch04_it03["ch04.it03: From Proposal to Appropriation"]
    ch04_it01 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Deficit Bias, Fiscal Rules, and Hidden Spending"]
    ch04_it03 --> ch04_it04
    ch00_it07 --> ch04_it04
    ch04_it05["ch04.it05: Diagnose a Budget's Politics, Unaided"]
    ch04_it02 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch01_it08 --> ch04_it05
    ch05_it01["ch05.it01: Cities in Crisis: New York and Detroit"]
    ch00_it05 --> ch05_it01
    ch04_it02 --> ch05_it01
    ch05_it02["ch05.it02: Argentina, Greece, and the Japan Puzzle"]
    ch05_it01 --> ch05_it02
    ch00_it04 --> ch05_it02
    ch05_it03["ch05.it03: The Bathtub That Grows"]
    ch00_it03 --> ch05_it03
    ch00_it05 --> ch05_it03
    ch04_it02 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Deriving the Debt Dynamics Equation"]
    ch05_it03 --> ch05_it04
    ch00_it02 --> ch05_it04
    ch00_it04 --> ch05_it04
    ch05_it05["ch05.it05: Spirals and Surprises"]
    ch05_it02 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: Stress-Test a Sovereign Budget, Unaided"]
    ch05_it04 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch04_it05 --> ch05_it06
    ch06_it01["ch06.it01: Two Consolidations: Canada and Greece"]
    ch05_it04 --> ch06_it01
    ch00_it07 --> ch06_it01
    ch06_it02["ch06.it02: The Fiscal Multiplier"]
    ch06_it01 --> ch06_it02
    ch00_it02 --> ch06_it02
    ch06_it03["ch06.it03: When Cutting Raises the Ratio"]
    ch06_it02 --> ch06_it03
    ch05_it04 --> ch06_it03
    ch06_it04["ch06.it04: Designing an Adjustment"]
    ch06_it03 --> ch06_it04
    ch02_it06 --> ch06_it04
    ch03_it06 --> ch06_it04
    ch06_it05["ch06.it05: Who Pays When Government Does Not"]
    ch05_it02 --> ch06_it05
    ch01_it06 --> ch06_it05
    ch00_it04 --> ch06_it05
    ch06_it06["ch06.it06: Judge an Adjustment Plan, Unaided"]
    ch06_it03 --> ch06_it06
    ch06_it04 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch05_it06 --> ch06_it06
    ch07_it01["ch07.it01: Similar Start, Different Finish"]
    ch00_it04 --> ch07_it01
    ch00_it07 --> ch07_it01
    ch07_it02["ch07.it02: Tractors, Skills, and Diminishing Returns"]
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Moving Workers: Structural Transformation"]
    ch07_it02 --> ch07_it03
    ch00_it01 --> ch07_it03
    ch07_it04["ch07.it04: Rules, Skills, and State Capacity"]
    ch07_it02 --> ch07_it04
    ch04_it04 --> ch07_it04
    ch07_it05["ch07.it05: Growth Traps"]
    ch07_it03 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch05_it05 --> ch07_it05
    ch07_it06["ch07.it06: Find the Binding Constraint, Unaided"]
    ch07_it05 --> ch07_it06
    ch00_it07 --> ch07_it06
    ch08_it01["ch08.it01: Protected Industries, Opposite Fates"]
    ch07_it06 --> ch08_it01
    ch01_it07 --> ch08_it01
    ch08_it02["ch08.it02: The Case for Intervention, Put to the Test"]
    ch08_it01 --> ch08_it02
    ch03_it03 --> ch08_it02
    ch00_it03 --> ch08_it02
    ch08_it03["ch08.it03: Tariffs Are Taxes"]
    ch08_it02 --> ch08_it03
    ch01_it07 --> ch08_it03
    ch02_it02 --> ch08_it03
    ch08_it04["ch08.it04: Capture and the Exit Problem"]
    ch08_it02 --> ch08_it04
    ch04_it01 --> ch08_it04
    ch08_it05["ch08.it05: Audit an Industrial Policy, Unaided"]
    ch08_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch03_it06 --> ch08_it05
    ch07_it06 --> ch08_it05
    ch08_it06["ch08.it06: Capstone: The National Dossier"]
    ch02_it06 --> ch08_it06
    ch03_it06 --> ch08_it06
    ch06_it06 --> ch08_it06
    ch08_it05 --> ch08_it06
```

## Chapter 0: Numbers and Market Building Blocks *(Pre-Training)*

Build the arithmetic and market vocabulary that every later argument runs on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Percentages, Points, and Shares | `procedural` | Percentage change, Percentage points, Share of a total | Basic arithmetic (add, subtract, multiply, divide) | A 50% fall followed by a 50% rise gets you back to the start; Going from 10% to 12% is a 2% increase | - |
| `ch00.it02` | Reading Formulas Without Fear | `procedural` | Time-labelled symbols (this year vs. last year), Substitution, Plug-in number check | Basic arithmetic (add, subtract, multiply, divide), Rearranging one simple equation for one unknown | A symbol with a different year label is the same quantity; A formula is something to memorise rather than rebuild | - |
| `ch00.it03` | Growth, Interest, and the Value of Later Money | `mixed` | Growth and interest rates, Compounding, Present value | ch00.it01, ch00.it02 | 5% a year for 20 years adds up to exactly 100%; A payment in ten years is worth the same as one today | - |
| `ch00.it04` | National Income, Prices, and Currencies | `conceptual` | GDP as total output and income, Real vs. nominal values (inflation), Exchange rate | ch00.it01, ch00.it03 | GDP is money the government has; A bigger money figure always means more goods | - |
| `ch00.it05` | Stocks, Flows, and the Government's Books | `conceptual` | Stock vs. flow, Revenue and spending, Deficit vs. debt | ch00.it02, ch00.it04 | Halving the deficit halves the debt; Deficit and debt mean the same thing | - |
| `ch00.it06` | Who Buys, Who Sells, and at What Price | `mixed` | Willingness to pay vs. cost, Demand and supply curves, Market-clearing price | Basic arithmetic (add, subtract, multiply, divide), Everyday experience of prices, wages, and taxes | Sellers can charge whatever they like; Demand means what people want regardless of price | - |
| `ch00.it07` | Compared to What? | `conceptual` | Opportunity cost, One-more-unit (marginal) reasoning, Counterfactual baseline | ch00.it06 | Whatever followed a policy was caused by it; Money already spent should drive the next decision | - |

## Chapter 1: Who Really Pays? Tax Incidence

The law names who sends the money, but the ability to walk away decides who ends up poorer.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Cases: The Law Picks One Payer, the Market Another | `conceptual` | Statutory incidence, Economic incidence, Tax shifting | ch00.it06, ch00.it07 | Whoever is legally charged a tax bears it; A tax aimed at rich buyers can only hurt rich buyers | `scene`: A boatyard where a wealthy buyer strolls off toward a used boat while idle boatbuilders stand beside an unsold new yacht. |
| `ch01.it02` | The Tax Wedge | `mixed` | Tax wedge, Buyer price vs. seller price, Invariance to who remits | ch01.it01, ch00.it06 | A $1 tax raises the buyer's price by exactly $1; Moving the legal bill from sellers to buyers changes who bears it | - |
| `ch01.it03` | Who Can Walk Away? Elasticity | `conceptual` | Price elasticity, Elastic vs. inelastic response, Outside options | ch01.it02, ch00.it01 | Elasticity is just how steep the line looks; Buyers of necessities can easily dodge a tax by cutting back | `metaphor_illustration`: Buyer and seller juggling a hot tax parcel: one stands before many open doors, the other in a room with one narrow exit, and the parcel stays mostly with whoever cannot leave. |
| `ch01.it04` | Deriving the Burden Split | `procedural` | Pass-through rate, Burden-share formula, Limiting cases | ch01.it03, ch00.it02 | Burdens split 50/50 unless the law says otherwise; The more elastic side bears more | - |
| `ch01.it05` | Short Run, Long Run, and Prices of Assets | `conceptual` | Short-run vs. long-run incidence, Factor mobility, Capitalisation into asset prices | ch01.it04, ch00.it03 | Incidence is fixed the day a tax starts; Each later buyer of taxed land bears an old land tax afresh | - |
| `ch01.it06` | Firms Don't Bear Taxes, People Do | `conceptual` | Owners, workers, and customers behind a firm, Corporate income tax shifting, Payroll tax shifting | ch01.it05 | Taxing corporations spares households; The employer share of a payroll tax always comes out of profits | - |
| `ch01.it07` | When the Simple Model Bends | `mixed` | Pass-through under market power, Tax salience, Asymmetric price adjustment, When legal assignment matters | ch01.it04, ch01.it06 | A tax cut reaches consumers just as a tax rise does; Who remits can never matter | - |
| `ch01.it08` | Your Incidence Call, Unaided | `procedural` | Incidence audit routine, Evidence that would overturn the call | ch01.it05, ch01.it07, ch00.it07 | Naming the legal payer answers the question; One verdict holds at every time horizon | - |

## Chapter 2: What a Tax Costs Beyond the Money It Raises

Taxes change behaviour, destroy some trades, raise less than their rates suggest, and land unevenly across incomes.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Bricked-Up Windows | `conceptual` | Behavioural response to tax, Deadweight loss, Transfer vs. destroyed value | ch01.it02 | A tax costs only what it collects; A tax raising little revenue does little harm | `scene`: A Georgian-era house with several windows bricked up and a dim room inside: nothing is collected from those openings, yet the light and air are gone. |
| `ch02.it02` | Why Double the Rate Is More Than Double the Harm | `procedural` | Lost-trade triangle, Rate-squared growth of loss, Broad base, low rate | ch02.it01, ch01.it04 | Deadweight loss rises in step with the rate; The least distorting tax is automatically the fairest | - |
| `ch02.it03` | Marginal, Average, and Progressive | `procedural` | Marginal vs. average tax rate, Progressive, proportional, regressive, Effective marginal rate with benefit phase-outs | ch00.it01, ch01.it01 | Entering a higher bracket taxes all your income at the higher rate; A flat sales tax falls evenly across incomes | - |
| `ch02.it04` | Revenue: A Rate Times a Moving Base | `mixed` | Mechanical vs. behavioural revenue effect, Revenue-maximising rate, Avoidance vs. evasion | ch02.it02, ch02.it03 | Doubling a rate doubles revenue; Tax cuts generally pay for themselves | - |
| `ch02.it05` | Taxes and Transfers Together | `conceptual` | Burden by income group, Net fiscal incidence, Equity–efficiency trade-off | ch02.it03, ch01.it08 | One regressive tax makes the whole budget regressive; Seeing who pays tells you who gains overall | - |
| `ch02.it06` | Score a Tax Proposal, Unaided | `procedural` | Four-lens scorecard (incidence, efficiency, revenue, fairness), Trade-off verdict | ch02.it02, ch02.it04, ch02.it05 | A good tax proposal wins on every lens | - |

## Chapter 3: Public Goods, Spillovers, and Subsidies

Find what markets underprovide, then test whether public money fixes it and who pockets it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | The Flood Wall Nobody Wants to Fund | `conceptual` | Non-excludability, Non-rivalry, Free-rider problem | ch00.it06, ch00.it07 | A public good is whatever government provides; If people value something, a market will supply enough of it | - |
| `ch03.it02` | Clubs and Commons | `conceptual` | Club goods, Common-pool resources, Community governance of commons | ch03.it01 | Shared resources and public goods are the same thing; A commons is doomed unless privatised or state-run | `comparison`: Four tangible goods placed by whether people can be shut out and whether one use leaves less for others: a bakery loaf, a ticketed cinema with empty seats, an open fishing ground, and a lighthouse beam. |
| `ch03.it03` | Spillovers and Corrective Prices | `conceptual` | External cost, External benefit, Corrective tax or subsidy | ch02.it01, ch03.it01 | The right amount of pollution is always zero; Every tax creates deadweight loss | - |
| `ch03.it04` | Subsidies: Who Captures the Money? | `mixed` | Subsidy wedge, Subsidy incidence, Subsidy capitalisation | ch01.it04, ch01.it05 | The named recipient gets the subsidy's full value; A subsidy lowers the price by its full amount | `scene`: Renters holding identical new vouchers queue outside the same few doors while the landlord raises the posted rent and no new building appears. |
| `ch03.it05` | Did the Subsidy Buy Anything New? | `procedural` | Additionality, Targeting and leakage, Fiscal cost per additional unit | ch03.it04, ch00.it07 | High uptake proves a subsidy worked; Universal fuel subsidies mainly help the poor | - |
| `ch03.it06` | Audit a Subsidy Scheme, Unaided | `procedural` | Cost–benefit test including the cost of raising public funds, Government failure | ch03.it02, ch03.it03, ch03.it05, ch02.it02 | Finding a market failure proves intervention will help; A tax-funded dollar costs the economy exactly one dollar | - |

## Chapter 4: Appropriations Politics: How Budgets Get Made

Budgets are bargains, so trace who gains, who pays, what is locked in, and what is hidden.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | The Bridge to Nowhere and the Shared Bill | `conceptual` | Concentrated benefits, diffuse costs, Pork-barrel projects, Fiscal common-pool problem | ch00.it07, ch03.it06 | Projects pass only if national benefits exceed costs; Wasteful spending exists only because officials are corrupt | `metaphor_illustration`: A long table splitting one bill equally, each diner tempted to order lobster because their own share barely moves, as the total balloons. |
| `ch04.it02` | Reading a Sovereign Budget | `procedural` | Mandatory vs. discretionary spending, Tax expenditures, Interest and the primary balance | ch00.it05, ch03.it04 | Tax breaks are not a form of spending; Trimming small 'waste' lines can close any deficit | - |
| `ch04.it03` | From Proposal to Appropriation | `conceptual` | Authorisation vs. appropriation, Logrolling, Veto points and shutdowns, Status-quo defaults | ch04.it01, ch04.it02 | Authorising a programme funds it; Budgets are rebuilt from zero each year | - |
| `ch04.it04` | Deficit Bias, Fiscal Rules, and Hidden Spending | `conceptual` | Deficit bias, Fiscal rules and escape clauses, Off-budget and creative accounting, Independent fiscal watchdogs | ch04.it03, ch00.it07 | A balanced-budget rule guarantees balanced budgets; Balancing every single year is always prudent | - |
| `ch04.it05` | Diagnose a Budget's Politics, Unaided | `procedural` | Beneficiary–payer map, Commitment credibility | ch04.it02, ch04.it04, ch01.it08 | The headline deficit captures everything a budget commits | - |

## Chapter 5: Debt Crises and Debt Dynamics

Start with governments that could not refinance, then derive when debt outgrows the economy that carries it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Cities in Crisis: New York and Detroit | `conceptual` | Liquidity vs. solvency, Rollover need, Shrinking tax-base spiral | ch00.it05, ch04.it02 | A government can always tax enough to repay; Crises happen only when debt is enormous | `scene`: A city block half turned to vacant lots while the same road, water mains, and streetlamps run past the few remaining occupied homes. |
| `ch05.it02` | Argentina, Greece, and the Japan Puzzle | `conceptual` | Currency of the debt, Creditor base and maturity, Sovereign default | ch05.it01, ch00.it04 | One debt-to-GDP threshold predicts crisis; Countries cannot default | - |
| `ch05.it03` | The Bathtub That Grows | `mixed` | Debt-to-GDP ratio, Interest snowball vs. economic growth, Year-by-year debt simulation | ch00.it03, ch00.it05, ch04.it02, ch05.it02 | Any deficit makes the debt ratio rise; Debt must be repaid to zero to be safe | `metaphor_illustration`: A slowly enlarging bathtub with an interest tap that runs harder as the water rises, a government-controlled tap and drain for the primary balance, and a depth mark relative to tub size. |
| `ch05.it04` | Deriving the Debt Dynamics Equation | `procedural` | Debt law of motion, Interest–growth gap (r − g), Debt-stabilising primary balance | ch05.it03, ch00.it02, ch00.it04 | The interest rate alone decides sustainability; A real growth rate can be set against a nominal interest rate | - |
| `ch05.it05` | Spirals and Surprises | `conceptual` | Self-fulfilling interest spiral, Contingent liabilities, Debt jumps outside the deficit | ch05.it02, ch05.it04 | Debt changes only through annual deficits; Today's low borrowing cost is locked in forever | - |
| `ch05.it06` | Stress-Test a Sovereign Budget, Unaided | `procedural` | Scenario projection, Fragility-aware sustainability verdict | ch05.it04, ch05.it05, ch04.it05 | One baseline forecast settles sustainability | - |

## Chapter 6: Austerity, Default, and Who Bears Adjustment

For every way out of debt trouble, ask what happens to the ratio and who pays.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Two Consolidations: Canada and Greece | `conceptual` | Fiscal consolidation, External tailwinds and headwinds, Recession feedback | ch05.it04, ch00.it07 | Austerity always shrinks debt-to-GDP; Austerity can never bring the ratio down | - |
| `ch06.it02` | The Fiscal Multiplier | `procedural` | Re-spending chain, Fiscal multiplier, Conditions that change its size | ch06.it01, ch00.it02 | A dollar of public spending adds exactly a dollar of output; The multiplier is a fixed constant | - |
| `ch06.it03` | When Cutting Raises the Ratio | `procedural` | Debt effect vs. income effect, Self-defeating threshold, First-year vs. longer-run effect | ch06.it02, ch05.it04 | A smaller deficit always means a lower ratio at once; A first-year rise proves consolidation can never work | `metaphor_illustration`: The earlier bathtub now shrinking as water is drained: there is less water, yet the waterline sits higher on the smaller tub. |
| `ch06.it04` | Designing an Adjustment | `conceptual` | Timing and pace, Tax vs. spending mix, Protecting public investment, Market credibility | ch06.it03, ch02.it06, ch03.it06 | Only the size of the package matters; Cutting public investment is painless because few notice | - |
| `ch06.it05` | Who Pays When Government Does Not | `conceptual` | Restructuring and haircuts, Inflation erosion of debt, Domestic vs. foreign loss-bearers | ch05.it02, ch01.it06, ch00.it04 | Default is free for citizens because foreigners take the loss; Inflation makes debt vanish with nobody paying | - |
| `ch06.it06` | Judge an Adjustment Plan, Unaided | `procedural` | Plan stress test, Burden-and-risk verdict | ch06.it03, ch06.it04, ch06.it05, ch05.it06 | The plan's own growth forecast can be taken as given | - |

## Chapter 7: Divergent Development and Growth Traps

Compare economies that started alike and finished far apart, then explain take-off, stalling, and traps.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Similar Start, Different Finish | `conceptual` | Income per person, Economic divergence, Rival explanations | ch00.it04, ch00.it07 | One factor such as culture, resources, or a single policy explains divergence; Resource wealth guarantees prosperity | `comparison`: Two unnamed economies side by side: similar fields and small workshops at first, then one dense with export factories and the other with a largely unchanged production mix. |
| `ch07.it02` | Tractors, Skills, and Diminishing Returns | `conceptual` | Capital accumulation, Diminishing returns, Productivity | ch07.it01 | More investment buys proportionally more growth forever; Productivity just means working harder | - |
| `ch07.it03` | Moving Workers: Structural Transformation | `conceptual` | Sector productivity gaps, Structural transformation, Premature deindustrialisation | ch07.it02, ch00.it01 | Growth comes only from each sector improving; Every move out of farming raises productivity | - |
| `ch07.it04` | Rules, Skills, and State Capacity | `conceptual` | Institutions and secure property, Human capital, State capacity | ch07.it02, ch04.it04 | Copying a rich country's laws copies its institutions; Schooling alone produces growth | - |
| `ch07.it05` | Growth Traps | `conceptual` | Poverty trap, Middle-income trap (contested), Resource curse and Dutch disease, Debt overhang | ch07.it03, ch07.it04, ch05.it05 | Poor countries catch up automatically; A trap is permanent destiny | `metaphor_illustration`: A terrain with a deep hollow for poverty, a broad stalling ledge at middle height, a slick oil-stained slope for resource dependence, and a climber under a heavy debt pack, with paths that do lead out. |
| `ch07.it06` | Find the Binding Constraint, Unaided | `procedural` | Binding constraint, Growth diagnostics | ch07.it05, ch00.it07 | Reforming everything at once is always best | - |

## Chapter 8: Industrial Policy and the Full Audit

Judge when targeted support builds competitive industry or breeds dependence, then audit a whole national package.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Protected Industries, Opposite Fates | `conceptual` | Industrial policy instruments, Protection vs. competitiveness, Export discipline | ch07.it06, ch01.it07 | Protectionism reliably builds competitive industries; Industrial policy always fails | `comparison`: Two factories behind identical tariff walls: one with an end date on its gate and a dock serving foreign buyers who can refuse it, the other with no dock, no date, and ageing machines. |
| `ch08.it02` | The Case for Intervention, Put to the Test | `conceptual` | Learning-by-doing spillovers, Coordination failure, Infant-industry payoff test | ch08.it01, ch03.it03, ch00.it03 | Any industry that learns deserves protection; Eventual survival proves the support was worth it | - |
| `ch08.it03` | Tariffs Are Taxes | `mixed` | Tariff incidence, Downstream input costs, Retaliation | ch08.it02, ch01.it07, ch02.it02 | Foreign producers simply pay the tariff; Protecting an input industry raises manufacturing jobs overall | - |
| `ch08.it04` | Capture and the Exit Problem | `conceptual` | Rent-seeking, Policy capture, Soft budget constraint, Credible exit | ch08.it02, ch04.it01 | A real market failure guarantees a well-run policy; A written sunset clause ensures support ends | - |
| `ch08.it05` | Audit an Industrial Policy, Unaided | `procedural` | Failure–instrument–condition design test, Natural-experiment comparison, Output success vs. net national gain | ch08.it03, ch08.it04, ch03.it06, ch07.it06 | Growth in the targeted industry proves the policy paid off; One flagship failure or success settles the whole programme | - |
| `ch08.it06` | Capstone: The National Dossier | `procedural` | Integrated incidence–sustainability–trap judgment, Confidence and reversal conditions | ch02.it06, ch03.it06, ch06.it06, ch08.it05 | Each component can be judged in isolation; A sound verdict must be certain | - |
