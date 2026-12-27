# Course Blueprint: Fin 01 - Reading Financial Statements & Unit Economics

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen company's income statement, balance sheet, cash-flow statement, and unit metrics, diagnose its real economic health, operating leverage, working-capital traps, and accounting red flags unaided.
- **Assumed Prerequisites:** basic arithmetic with whole numbers and decimals, reading a labeled table of rows and columns, rearranging a single equation with one unknown
- **Detected Pre-Training Gaps:** trade, pay-later promises, interest, and the difference between lenders and owners, owned vs. owed vs. left over (assets, liabilities, owner's claim), balances at an instant vs. activity over a period, running tallies (opening + increases - decreases = closing) and parenthesized negatives, percentages, per-unit ratios, and percentage change

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Economics | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Trades, Promises, and Who Funds a Business"]
    ch00_it02["ch00.it02: Owned, Owed, and Left Over"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Snapshots and Spans"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Running Tallies and Negative Numbers"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Percentages, Ratios, and Growth"]
    ch01_it01["ch01.it01: The Anomaly: A Profitable Wholesaler Runs Out of Cash"]
    ch00_it01 --> ch01_it01
    ch00_it03 --> ch01_it01
    ch00_it04 --> ch01_it01
    ch01_it02["ch01.it02: Income Statement: The Period's Scorecard"]
    ch01_it01 --> ch01_it02
    ch00_it05 --> ch01_it02
    ch01_it03["ch01.it03: Balance Sheet: Who Has a Claim on What"]
    ch00_it02 --> ch01_it03
    ch00_it03 --> ch01_it03
    ch01_it01 --> ch01_it03
    ch01_it04["ch01.it04: Cash-Flow Statement: Where Money Actually Moved"]
    ch01_it01 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch00_it04 --> ch01_it04
    ch02_it01["ch02.it01: Booked, Not Banked: Revenue Before Cash"]
    ch01_it02 --> ch02_it01
    ch01_it03 --> ch02_it01
    ch02_it02["ch02.it02: Paid Up Front: Cash Before Revenue"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Inventory: A Cost Waiting for Its Sale"]
    ch01_it02 --> ch02_it03
    ch01_it03 --> ch02_it03
    ch00_it04 --> ch02_it03
    ch02_it04["ch02.it04: Bills Not Yet Paid and Money Paid Early"]
    ch02_it01 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Capitalize or Expense? The Life of a Delivery Van"]
    ch02_it04 --> ch02_it05
    ch01_it04 --> ch02_it05
    ch02_it06["ch02.it06: The Judgments Inside the Numbers"]
    ch02_it01 --> ch02_it06
    ch02_it05 --> ch02_it06
    ch03_it01["ch03.it01: One Event, Every Footprint"]
    ch01_it04 --> ch03_it01
    ch02_it02 --> ch03_it01
    ch02_it04 --> ch03_it01
    ch02_it05 --> ch03_it01
    ch03_it02["ch03.it02: The Two Bridges Between Balance Sheets"]
    ch03_it01 --> ch03_it02
    ch00_it04 --> ch03_it02
    ch03_it03["ch03.it03: Profit to Cash I: Strip Out What Was Not Operating Cash"]
    ch03_it02 --> ch03_it03
    ch02_it05 --> ch03_it03
    ch02_it06 --> ch03_it03
    ch03_it04["ch03.it04: Profit to Cash II: Working-Capital Swings"]
    ch03_it03 --> ch03_it04
    ch02_it01 --> ch03_it04
    ch02_it02 --> ch03_it04
    ch02_it03 --> ch03_it04
    ch02_it04 --> ch03_it04
    ch03_it05["ch03.it05: Investing, Financing, and Free Cash Flow"]
    ch03_it04 --> ch03_it05
    ch01_it04 --> ch03_it05
    ch02_it05 --> ch03_it05
    ch03_it06["ch03.it06: Build All Three, Then Solve the Payroll Puzzle"]
    ch03_it05 --> ch03_it06
    ch01_it01 --> ch03_it06
    ch01_it02 --> ch03_it06
    ch04_it01["ch04.it01: Sales Up, Collections Stalled: Receivable Days"]
    ch03_it04 --> ch04_it01
    ch00_it05 --> ch04_it01
    ch02_it06 --> ch04_it01
    ch04_it02["ch04.it02: Full Warehouse, Empty Account: Inventory Days"]
    ch04_it01 --> ch04_it02
    ch02_it03 --> ch04_it02
    ch04_it03["ch04.it03: Borrowing From Suppliers: Payable Days"]
    ch04_it02 --> ch04_it03
    ch02_it04 --> ch04_it03
    ch04_it04["ch04.it04: The Cash Conversion Cycle"]
    ch04_it01 --> ch04_it04
    ch04_it02 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: The Growth Trap"]
    ch04_it04 --> ch04_it05
    ch03_it06 --> ch04_it05
    ch04_it06["ch04.it06: Anomaly Drill: Which Trap Is This?"]
    ch04_it05 --> ch04_it06
    ch05_it01["ch05.it01: Sales Down 10%, Profit Down 60%: Fixed vs. Variable"]
    ch01_it02 --> ch05_it01
    ch00_it05 --> ch05_it01
    ch05_it02["ch05.it02: Contribution Margin and Break-Even"]
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Reverse-Engineering Cost Behavior From Published Statements"]
    ch05_it02 --> ch05_it03
    ch02_it05 --> ch05_it03
    ch05_it04["ch05.it04: Operating Leverage"]
    ch05_it02 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Business-Model Fingerprints: Grocer, Software, Airline"]
    ch05_it04 --> ch05_it05
    ch01_it02 --> ch05_it05
    ch05_it06["ch05.it06: Debt: The Second Lever"]
    ch05_it04 --> ch05_it06
    ch01_it03 --> ch05_it06
    ch03_it05 --> ch05_it06
    ch05_it07["ch05.it07: Liquidity, Cash Burn, and Runway"]
    ch05_it06 --> ch05_it07
    ch03_it05 --> ch05_it07
    ch06_it01["ch06.it01: Revenue Tripled, Losses Tripled: Choosing the Unit"]
    ch05_it02 --> ch06_it01
    ch06_it02["ch06.it02: Retail Breakdown: One Online Order"]
    ch06_it01 --> ch06_it02
    ch02_it01 --> ch06_it02
    ch06_it03["ch06.it03: Store Economics and Same-Store Sales"]
    ch06_it01 --> ch06_it03
    ch05_it04 --> ch06_it03
    ch06_it04["ch06.it04: Subscriptions and the Leaky Bucket"]
    ch06_it01 --> ch06_it04
    ch02_it02 --> ch06_it04
    ch00_it05 --> ch06_it04
    ch06_it05["ch06.it05: Acquisition Cost and Payback"]
    ch06_it04 --> ch06_it05
    ch05_it02 --> ch06_it05
    ch03_it05 --> ch06_it05
    ch06_it06["ch06.it06: Lifetime Value and Its Fragile Assumptions"]
    ch06_it04 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch06_it07["ch06.it07: Cohorts: The Growth Mirage"]
    ch06_it06 --> ch06_it07
    ch06_it03 --> ch06_it07
    ch04_it05 --> ch06_it07
    ch07_it01["ch07.it01: Rising Profit, Flat Cash: Where Judgment Lives"]
    ch02_it06 --> ch07_it01
    ch03_it06 --> ch07_it01
    ch07_it02["ch07.it02: Revenue Pulled Forward"]
    ch07_it01 --> ch07_it02
    ch04_it01 --> ch07_it02
    ch02_it02 --> ch07_it02
    ch07_it03["ch07.it03: Expenses Dressed as Assets"]
    ch07_it01 --> ch07_it03
    ch02_it05 --> ch07_it03
    ch03_it05 --> ch07_it03
    ch07_it04["ch07.it04: Cookie Jars and Big Baths"]
    ch07_it01 --> ch07_it04
    ch02_it06 --> ch07_it04
    ch07_it05["ch07.it05: Flattering the Cash Line"]
    ch07_it01 --> ch07_it05
    ch04_it03 --> ch07_it05
    ch03_it05 --> ch07_it05
    ch07_it06["ch07.it06: Adjusted Profits and Recurring One-Offs"]
    ch07_it01 --> ch07_it06
    ch03_it03 --> ch07_it06
    ch02_it05 --> ch07_it06
    ch07_it07["ch07.it07: Following the Trail Into the Footnotes"]
    ch07_it02 --> ch07_it07
    ch07_it03 --> ch07_it07
    ch07_it04 --> ch07_it07
    ch07_it05 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch08_it01["ch08.it01: A Diagnostic Order of Questions"]
    ch04_it06 --> ch08_it01
    ch05_it07 --> ch08_it01
    ch06_it07 --> ch08_it01
    ch07_it07 --> ch08_it01
    ch08_it02["ch08.it02: Benign or Dangerous? Testing Rival Explanations"]
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Blind Case: The Expanding Retailer"]
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Blind Case: The Hypergrowth Subscription Company"]
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Transfer Case: An Unfamiliar Business Model"]
    ch08_it04 --> ch08_it05
```

## Chapter 0: Ground Floor: Trade, Claims, Time, and Percentages *(Pre-Training)*

Five first-principles tools (credit, claims, snapshots vs. spans, running tallies, and ratios) from which every later statement is built.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Trades, Promises, and Who Funds a Business | `conceptual` | exchange of value, credit (a promise to pay later), lenders (earn interest) vs. owners (keep what is left) | - | A sale is not real until money changes hands; All money coming in was earned by the business | - |
| `ch00.it02` | Owned, Owed, and Left Over | `conceptual` | asset, liability, equity (the owner's leftover claim) | ch00.it01 | Equity is a pot of cash set aside for the owner; Repaying a loan makes the owner poorer | - |
| `ch00.it03` | Snapshots and Spans | `conceptual` | balance at an instant (stock), activity over a period (flow), reporting period | ch00.it02 | A large year-end cash balance means that much cash was generated during the year | - |
| `ch00.it04` | Running Tallies and Negative Numbers | `procedural` | roll-forward (opening + increases - decreases = closing), parentheses as negative amounts | ch00.it03, basic arithmetic with whole numbers and decimals | A balance that barely changed had little activity | - |
| `ch00.it05` | Percentages, Ratios, and Growth | `procedural` | percent of a base, per-unit ratio, percentage change | basic arithmetic with whole numbers and decimals, rearranging a single equation with one unknown | A 50% fall followed by a 50% rise returns you to where you began; Percent and percentage points are the same thing | - |

## Chapter 1: Record Profit, Missed Payroll: Why There Are Three Statements

One contradiction shows that performance, position, and money movement are three different questions needing three different statements.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | The Anomaly: A Profitable Wholesaler Runs Out of Cash | `conceptual` | profit (value earned minus value used up), cash movement, timing gap | ch00.it01, ch00.it03, ch00.it04 | Net profit equals the cash the business generated; A profitable company cannot run out of money | `comparison`: Two wholesalers with identical sales and profit: one with a full cash box, the other with a drawer of unpaid customer slips and aisles of unsold stock |
| `ch01.it02` | Income Statement: The Period's Scorecard | `mixed` | revenue, cost of goods sold vs. operating expenses, gross, operating, and net profit | ch01.it01, ch00.it05 | Revenue and profit are the same thing; Gross, operating, and net profit are interchangeable signs of health | - |
| `ch01.it03` | Balance Sheet: Who Has a Claim on What | `conceptual` | accounting identity (assets = liabilities + equity), current vs. long-term items | ch00.it02, ch00.it03, ch01.it01, reading a labeled table of rows and columns | A balance sheet that balances shows the company is healthy; Equity is what the business could be sold for | `annotated_object`: A bakery cutaway where ovens, flour, cash drawer, and customer IOUs are tagged as assets, with claim tags (supplier bill, bank loan, owner's stake) showing who funded them |
| `ch01.it04` | Cash-Flow Statement: Where Money Actually Moved | `conceptual` | operating cash flow, investing cash flow, financing cash flow | ch01.it01, ch01.it03, ch00.it04 | A rising bank balance proves the business is doing well | - |

## Chapter 2: Earned Is Not Paid: Accrual Accounting

Accrual accounting records events when they are earned or used up, and parks every gap between that moment and the cash on the balance sheet.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Booked, Not Banked: Revenue Before Cash | `conceptual` | revenue recognition (earned on delivery), accounts receivable | ch01.it02, ch01.it03 | Revenue is recorded when the customer pays; Collecting a receivable creates new revenue | - |
| `ch02.it02` | Paid Up Front: Cash Before Revenue | `conceptual` | deferred (unearned) revenue, revenue earned over time | ch02.it01 | Cash received up front is profit the moment it arrives; A liability always means borrowed money | `scene`: A gym in January: a counter full of annual-membership payments beside a wall calendar of twelve months of classes still owed |
| `ch02.it03` | Inventory: A Cost Waiting for Its Sale | `mixed` | matching costs to sales, inventory as a stored cost, cost of goods sold from the inventory roll-forward | ch01.it02, ch01.it03, ch00.it04 | Buying stock is an expense on the day it is paid for | - |
| `ch02.it04` | Bills Not Yet Paid and Money Paid Early | `conceptual` | accounts payable, accrued expenses, prepaid expenses | ch02.it01, ch02.it03 | An expense does not exist until cash leaves; Everything paid this period is an expense of this period | - |
| `ch02.it05` | Capitalize or Expense? The Life of a Delivery Van | `mixed` | capital expenditure, depreciation and amortization, non-cash expense | ch02.it04, ch01.it04 | Depreciation is money set aside to replace the asset; A van's full price is an expense in the year it is bought | `annotated_object`: One delivery van with its full price paid on day one and five cost slices tagged to the years it wears through |
| `ch02.it06` | The Judgments Inside the Numbers | `conceptual` | accounting standards (GAAP and IFRS), accounting estimate, bad-debt allowance and write-off | ch02.it01, ch02.it05 | Reported figures are pure measurements with no judgment in them; Writing off an already-provided-for debt reduces profit a second time | - |

## Chapter 3: Three Statements, One Machine

Because every event leaves matching footprints, you can rebuild cash from profit and catch statements that do not reconcile.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | One Event, Every Footprint | `procedural` | two-sided effect of every event, balance check as an error detector | ch01.it04, ch02.it02, ch02.it04, ch02.it05 | Each transaction appears on only one statement; Borrowing money increases profit | - |
| `ch03.it02` | The Two Bridges Between Balance Sheets | `conceptual` | retained earnings roll-forward, dividends, cash roll-forward | ch03.it01, ch00.it04 | Retained earnings is a stash of cash; Dividends are an expense on the income statement | `metaphor_illustration`: Two still photographs (opening and closing balance sheets) joined by two film strips: one showing profit building retained earnings, one showing cash moving |
| `ch03.it03` | Profit to Cash I: Strip Out What Was Not Operating Cash | `procedural` | indirect method, non-cash add-backs (depreciation, stock-based pay), moving asset-sale gains to investing | ch03.it02, ch02.it05, ch02.it06 | Depreciation is a source of cash; Stock-based pay costs owners nothing because no cash leaves | - |
| `ch03.it04` | Profit to Cash II: Working-Capital Swings | `procedural` | working capital, cash-flow sign rule from the balance identity | ch03.it03, ch02.it01, ch02.it02, ch02.it03, ch02.it04, rearranging a single equation with one unknown | An increase in any asset helps cash; Rising payables reduce cash because they are costs | - |
| `ch03.it05` | Investing, Financing, and Free Cash Flow | `mixed` | free cash flow, debt and share funding flows, self-funding test | ch03.it04, ch01.it04, ch02.it05 | Cash raised by borrowing reflects operating strength; Negative free cash flow always means a failing business | - |
| `ch03.it06` | Build All Three, Then Solve the Payroll Puzzle | `procedural` | three-statement construction, profit-to-cash reconciliation | ch03.it05, ch01.it01, ch01.it02 | Net profit equals cash generation; If the balance sheet balances, every line must be right | - |

## Chapter 4: Working-Capital Traps: Where Cash Gets Stuck

Between paying suppliers and collecting from customers lies a pool of tied-up cash that growth can enlarge until a profitable firm starves.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Sales Up, Collections Stalled: Receivable Days | `mixed` | average daily sales, days sales outstanding, receivable aging | ch03.it04, ch00.it05, ch02.it06 | A bigger receivables balance simply means more sales; Every receivable is as good as cash | - |
| `ch04.it02` | Full Warehouse, Empty Account: Inventory Days | `mixed` | days inventory outstanding, obsolescence and write-downs | ch04.it01, ch02.it03 | More inventory is a sign of strength because it is an asset | - |
| `ch04.it03` | Borrowing From Suppliers: Payable Days | `mixed` | days payable outstanding, payment stretching | ch04.it02, ch02.it04 | Paying suppliers later is free cash with no risk; One stretch in payment terms boosts cash again every year | - |
| `ch04.it04` | The Cash Conversion Cycle | `procedural` | cash conversion cycle, negative working capital | ch04.it01, ch04.it02, ch04.it03 | Negative working capital always signals distress; Negative working capital is a permanent cushion | - |
| `ch04.it05` | The Growth Trap | `conceptual` | incremental working capital, funding gap | ch04.it04, ch03.it06 | High revenue growth proves the business is working; Growing faster will fix a cash shortage | `metaphor_illustration`: Cash as water in a pipe running from supplier payment to customer collection: more daily flow or a longer pipe leaves more water stuck inside |
| `ch04.it06` | Anomaly Drill: Which Trap Is This? | `procedural` | balances outgrowing sales, seasonal period-end distortion | ch04.it05 | A single year-end balance represents the whole year | - |

## Chapter 5: Cost Structure, Operating Leverage, and Survival

How costs behave decides whether a sales dip is a bruise or a crisis, while debt and thin cash decide whether the firm survives it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Sales Down 10%, Profit Down 60%: Fixed vs. Variable | `conceptual` | variable cost, fixed cost, step cost within a volume range | ch01.it02, ch00.it05 | Fixed cost per unit stays constant; Fixed costs can never change | - |
| `ch05.it02` | Contribution Margin and Break-Even | `procedural` | contribution margin, contribution margin ratio, break-even volume | ch05.it01, rearranging a single equation with one unknown | Gross margin and contribution margin are the same; A 10% price cut needs only 10% more volume to make up | - |
| `ch05.it03` | Reverse-Engineering Cost Behavior From Published Statements | `procedural` | two-period change estimate, cost labels by function vs. by behavior | ch05.it02, ch02.it05 | Published statements show which costs are fixed; Cost of goods sold is entirely variable | - |
| `ch05.it04` | Operating Leverage | `conceptual` | operating leverage, degree of operating leverage, margin of safety | ch05.it02, ch05.it03 | Profit grows in proportion to revenue; High operating leverage is always an advantage | `metaphor_illustration`: A lever whose pivot shifts as fixed costs rise, so the same small push on the sales end swings the profit end much farther, both up and down |
| `ch05.it05` | Business-Model Fingerprints: Grocer, Software, Airline | `mixed` | common-size income statement, incremental margin | ch05.it04, ch01.it02 | A thin-margin business is a bad business; A high gross margin guarantees operating profit | - |
| `ch05.it06` | Debt: The Second Lever | `mixed` | interest as a fixed charge, interest coverage, debt maturity | ch05.it04, ch01.it03, ch03.it05 | A profitable firm can always service its debt; Covering the interest means the debt is safe | - |
| `ch05.it07` | Liquidity, Cash Burn, and Runway | `procedural` | liquid assets vs. near-term obligations, cash burn, runway | ch05.it06, ch03.it05 | A large cash balance means there is no liquidity risk; The accounting loss equals the cash burn | - |

## Chapter 6: Unit Economics: Retail and Subscription Breakdowns

Shrinking a company to one order, store, or subscriber reveals whether growth multiplies value or multiplies losses.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Revenue Tripled, Losses Tripled: Choosing the Unit | `conceptual` | unit of analysis (order, store, customer), unit-attributable cost vs. shared overhead | ch05.it02 | Scale eventually fixes any loss per unit; A positive gross margin means every order makes money | - |
| `ch06.it02` | Retail Breakdown: One Online Order | `procedural` | discounts and returns, fulfillment, delivery, and payment costs, fully loaded order contribution | ch06.it01, ch02.it01 | Free shipping and returns are general marketing rather than order costs; The list price of the order is its revenue | `annotated_object`: One parcel and its receipt, with each deduction pinned to what causes it: discount, item, picking, box, courier, card fee, return label |
| `ch06.it03` | Store Economics and Same-Store Sales | `mixed` | store-level (four-wall) contribution, same-store sales, new-store payback | ch06.it01, ch05.it04 | Rising total sales show existing stores are healthy; A profitable store necessarily repays its build-out quickly | - |
| `ch06.it04` | Subscriptions and the Leaky Bucket | `conceptual` | recurring revenue (MRR and ARR), churn rate, average customer lifetime | ch06.it01, ch02.it02, ch00.it05 | Annual recurring revenue is the same as revenue earned or cash collected; 5% monthly churn is negligible | `metaphor_illustration`: A bucket filled by a sign-up tap and drained by leaks that lose a share of whatever is inside, settling where inflow equals leakage |
| `ch06.it05` | Acquisition Cost and Payback | `procedural` | customer acquisition cost, blended vs. paid acquisition, acquisition payback period | ch06.it04, ch05.it02, ch03.it05 | Payback can be computed from revenue instead of contribution; A low blended acquisition cost shows that buying more growth will be just as cheap | - |
| `ch06.it06` | Lifetime Value and Its Fragile Assumptions | `procedural` | undiscounted lifetime value, lifetime value to acquisition cost ratio, assumption sensitivity | ch06.it04, ch06.it05 | A high ratio of lifetime value to acquisition cost proves the business is healthy; Lifetime value is based on revenue per customer | - |
| `ch06.it07` | Cohorts: The Growth Mirage | `mixed` | customer cohort, net revenue retention, new sales masking decay | ch06.it06, ch06.it03, ch04.it05 | High revenue growth validates unit economics; A company-wide average describes every cohort | - |

## Chapter 7: Forensic Red Flags: Compliant Is Not the Same as Honest

Accounting rules leave room for timing and judgment, and manipulation leaves traces where the statements stop agreeing with each other or with the business.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Rising Profit, Flat Cash: Where Judgment Lives | `conceptual` | latitude within accounting rules, earnings management vs. fraud, earnings quality | ch02.it06, ch03.it06 | GAAP compliance precludes earnings manipulation; Manipulation always means inventing fake transactions | - |
| `ch07.it02` | Revenue Pulled Forward | `mixed` | channel stuffing, bill-and-hold sales, unbilled revenue estimates | ch07.it01, ch04.it01, ch02.it02 | A shipment is always a real, final sale; Receivables outgrowing sales is just a normal side effect of growth | `comparison`: Goods flowing through to shoppers versus the same shipments piling up unsold in a distributor's warehouse while the seller reports both as sales |
| `ch07.it03` | Expenses Dressed as Assets | `mixed` | aggressive capitalization, useful-life stretching | ch07.it01, ch02.it05, ch03.it05 | Operating cash flow cannot be manipulated; Anything on the balance sheet as an asset has future value | - |
| `ch07.it04` | Cookie Jars and Big Baths | `conceptual` | reserve release, big-bath write-off, profit smoothing | ch07.it01, ch02.it06 | Smooth, steadily rising profit signals a low-risk business; A one-time write-off has no effect on later years | - |
| `ch07.it05` | Flattering the Cash Line | `mixed` | selling receivables (factoring), supplier finance programs, period-end cash window dressing | ch07.it01, ch04.it03, ch03.it05 | Rising operating cash flow proves earnings are real; Supplier finance is ordinary trade credit with no debt-like risk | - |
| `ch07.it06` | Adjusted Profits and Recurring One-Offs | `mixed` | non-GAAP measures, EBITDA, recurring 'one-time' charges | ch07.it01, ch03.it03, ch02.it05 | Adjusted EBITDA is a good stand-in for cash flow; A cost excluded from adjusted profit is not a real cost | - |
| `ch07.it07` | Following the Trail Into the Footnotes | `mixed` | accounting policy disclosures, changes in estimates, off-balance-sheet commitments | ch07.it02, ch07.it03, ch07.it04, ch07.it05, ch07.it06 | Everything important is visible on the face of the statements; Footnotes are only boilerplate | - |

## Chapter 8: Blind Diagnosis: A Company You Have Never Seen

A disciplined set of questions about survival, cash, profit engine, unit economics, and integrity turns scattered signals into a defensible verdict.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | A Diagnostic Order of Questions | `procedural` | diagnostic question order, comparison with own history and peers | ch04.it06, ch05.it07, ch06.it07, ch07.it07 | Computing every ratio amounts to a diagnosis; Each ratio has a universal good or bad value | - |
| `ch08.it02` | Benign or Dangerous? Testing Rival Explanations | `conceptual` | rival explanations, discriminating evidence, materiality | ch08.it01 | One red flag proves fraud; A plausible management explanation settles the question | `concept_diagram`: Three overlapping lenses (income statement, balance sheet, cash flows) with warning signs located where the views disagree |
| `ch08.it03` | Blind Case: The Expanding Retailer | `procedural` | severity-ranked findings, diagnostic memo | ch08.it02 | A growing store count means the chain is healthy | - |
| `ch08.it04` | Blind Case: The Hypergrowth Subscription Company | `procedural` | subscription-model diagnosis, stated confidence and missing evidence | ch08.it03 | A net loss proves the unit economics are bad; Strong revenue growth outweighs weak retention | - |
| `ch08.it05` | Transfer Case: An Unfamiliar Business Model | `procedural` | adapting the unit to a new model, answering the strongest counter-reading | ch08.it04 | One checklist applies identically to every industry | - |
