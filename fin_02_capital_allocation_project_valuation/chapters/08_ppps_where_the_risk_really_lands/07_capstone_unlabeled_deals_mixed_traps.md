## Capstone: Unlabeled Deals, Mixed Traps

### Advance Organizer

**Where you are.** This is the last unit of Fin 02. Earlier diagnosis units told you what kind of case you had. Here nobody does.

**What you bring:**

- **Capex case** (capex means spending on long-lived assets): count only the cash that changes because of the decision.
- **Corporate valuation:** separate what a business is worth on its own from the price asked for it, and check what its growth assumes.
- **PPP deal** (public-private partnership, where a private company builds or runs a public asset under a long contract): trace who pays when the forecast is wrong.

**The problem this solves.** Real papers do not arrive stamped "this is a cannibalisation problem." You have to work out which tests the deal calls for, run them, and defend a decision in writing.

All cases here are invented. Amounts are in millions of an unnamed currency.

> [!question] Entry Prediction  
> A supermarket chain wants to open a new store 800 m from one it already owns. The paper shows a net present value (today's value of future cash, minus the cost) of **+60**. You may run only one check first. Which is it?
>
> - (a) Refine the required return to two decimals
> - (b) Find how much cash the existing store will lose
> - (c) Test the long-run growth rate
>
> Commit to an answer and a reason.

> [!check]- Answer & Why  
> **(b).** The stores are 800 m apart, so some "new" sales may simply move across the street. Suppose the old store loses 12 a year after tax, indefinitely, and the required return is 10%. The loss is worth $12 / 0.10 = 120$ today, and the NPV becomes $60 - 120 = -60$.
>
> One condition matters. If a rival would open on that spot anyway, the old store loses those sales with or without your project. Then the loss is not caused by your decision and should not be charged to it.
>
> You chose a test from a **clue in the case** (the 800 m), not from a chapter title.

### Concrete-to-Abstract Model

#### Three memos that pass the same checklist

A common checklist reads: *NPV positive? Return above the hurdle (the minimum acceptable rate)? Payback acceptable?* Suppose all three papers below pass it.

**Memo 1, the precise model.** A discounted cash flow model (DCF: future cash converted to today's value) reports NPV = **47.89** on a price of 930.

| Item | Growth 4% | Growth 3% |
| --- | --- | --- |
| Today's value of years 1–5 | 150.00 | 150.00 |
| Today's value of everything after year 5 (terminal value) | 827.89 | 709.62 |
| Total value | 977.89 | 859.62 |
| **NPV at price 930** | **+47.89** | **−70.38** |

(Required return 10%; year-6 cash flow held at 80.) About 85% of the value in the first column comes from the years after year 5. One point of growth moves the answer by about 118. The two decimals show how finely the spreadsheet calculates, **not how close it is to the truth**.

**Memo 2, the fine company.** A buyer targets a well-run firm, and earnings per share (profit divided by the number of shares) will rise from year one. Neither fact says the price is below what the buyer gets. This is the trap of *The Good Company Bought Badly*.

**Memo 3, the confident concession.** A road operator shows a high return on the owners' money. A government guarantee covers weak traffic. The return looks fine partly because **someone else holds the bad outcomes**. Recall *The Toll Road That Came Back*.

#### Triage: decide what kind of problem you have

**Deal-type triage** means sorting a case by what is being committed, whose cash comes back, and who absorbs a shortfall. Sort by the structure of the deal, not by its title or industry.

```mermaid
flowchart TD
    A["Unlabeled deal"] --> B["Who is deciding, and what do they give up or promise?"]
    B --> C{"Paying a price for an existing business?"}
    B --> D{"Spending that changes our own operations?"}
    B --> E{"Project company or long public contract?"}
    C -->|yes| C1["Value alone vs price, synergies, implied growth"]
    D -->|yes| D1["With-versus-without cash flows"]
    E -->|yes| E1["Debt coverage and who bears each risk"]
    C1 --> F["Break-even on the load-bearing assumption"]
    D1 --> F
    E1 --> F
    F --> G["Memo: approve, revise or reject"]
```

More than one branch can be "yes." Buying a company that holds a water concession needs both the first and third branches.

#### Choosing the diagnostics the case calls for

A **diagnostic** is a specific test that could expose a specific error. Pick it from the clue.

| Clue in the paper | Diagnostic to run | What it can expose |
| --- | --- | --- |
| A price for a going business | Standalone value + synergies − integration costs − price | Overpayment |
| Long-run growth is claimed | Growth = reinvestment rate × return on new capital | Free growth that nobody paid for |
| A multiple (price as a number of times profit) | Compare like with like; check peers and one-off profits | A borrowed price with hidden assumptions |
| Most value arrives late | Terminal share; vary the growth rate | False precision |
| New equipment, store or product | With-versus-without cash flows | Sunk cost, cannibalisation, missing working capital |
| Heavy borrowing inside a project company | Cash available for debt ÷ debt payments due (**DSCR**) | A thin cushion |
| A public guarantee or minimum payment | Probability-weighted cost and worst-case cost | Risk still sitting with the public |

**Synergies** are extra cash that exists only if two businesses combine. **Working capital** is cash tied up in stock and unpaid customer bills, net of what you have not yet paid suppliers.

**The invariant**, the thing that stays true across all three deal types:

$$
\text{Value to a named party} = PV(\text{cash it gains}) - PV(\text{cash it gives up or promises})
$$

$PV$ means present value: future cash discounted to today at a return that fits its risk. "Named party" matters. A deal can be good for the sponsor (the company that owns the project) and poor for the taxpayer.

#### The deliverable: an investment committee memo

An **investment committee** is the group that says yes or no to spending. Its **memo** should fit on a page and answer five questions:

1. **Verdict:** approve, reject or revise, and on whose behalf?
2. **What must be true?** Name the load-bearing assumption and its break-even value.
3. **Evidence:** which tests did you run, and why those?
4. **Downside:** who loses, and how much?
5. **Change of mind:** what new fact or contract term would reverse the verdict?

### Worked → Faded Practice + Misconception Repair

#### Worked example: Deal Kestrel

> A distributor is offered a cold-storage firm for **1,500**. The seller expects after-tax operating profit of **100** next year, growing **5%** forever, while reinvesting only **20%** of that profit. Required return is **10%**. The paper values the firm at 1,600 and adds that borrowing to buy it will raise earnings per share. Records show new capital has earned **12.5%**. Cost savings of **30** a year after tax start in year 3. Combining the firms costs **60** after tax in year 1.

**Step 1: Triage.** A price is being paid for an existing business, so take the first branch. *Why:* the question is what the buyer receives compared with what it pays.

**Step 2: Test the growth.** To grow 5% while reinvesting 20%, new capital must earn $5\% / 20\% = 25\%$. History says 12.5%. At 12.5%, the firm must reinvest $5\% / 12.5\% = 40\%$, leaving 60 of free cash (cash left after reinvestment).

$$
\text{Standalone value} = \frac{60}{0.10 - 0.05} = 1{,}200
$$

*Why:* growth has to be bought with reinvestment. The seller's model bought it at half the historical cost.

**Step 3: Add what only this buyer gets.** Savings of 30 a year, held flat, are worth 300 at the end of year 2, or $300 / 1.1^2 = 247.93$ today. Integration costs are worth $60 / 1.1 = 54.55$. *Why discount:* delayed money is worth less.

**Step 4: Compare with the price.**

$$
1{,}200 + 247.93 - 54.55 - 1{,}500 = -106.62
$$

The most the buyer should pay on these assumptions is about **1,393**.

**Step 5: Reverse-solve.** For 1,500 to break even, new capital must earn about **14.4%**, against a record of 12.5%.

**Step 6: Deal with the earnings claim.** If borrowing costs 4.5% after tax, interest on 1,500 is 67.5. Profit of 100 exceeds it, so earnings per share rise when no new shares are issued. This happens even though the buyer loses value. *Why:* accretion (a rise in earnings per share) compares profit with financing cost, not value with price.

**Tests deliberately skipped:** payback (ignores most of a long-lived business) and debt coverage (there is no ring-fenced project company here). Skipping them with a reason is part of the answer.

> **Memo: Kestrel**
>
> 1. **Reject at 1,500**, for the buyer's shareholders.
> 2. **Must be true:** new capital earns about 14.4%, and the savings arrive as planned.
> 3. **Evidence:** reinvestment check and buyer's-gain calculation; value is −107.
> 4. **Downside:** if the savings never appear and integration costs are still spent, the loss is about 355.
> 5. **Would reconsider:** price at or below about 1,390, leaving little margin, or evidence that returns on new capital have durably risen.

#### Faded practice: Deal Mangrove

> A manufacturer proposes a packaging line. The paper shows an outlay of **400**, including a **30** design study already paid for. Annual after-tax cash flow is **110** for 5 years, required return **10%**, NPV **+16.99**. A footnote says **15** a year of that 110 is profit moved over from an existing line. The new line also needs **50** of extra stock on day one, recovered at the end of year 5.

> [!question] Complete the diagnosis  
> Step 1 is done for you: the 30 study is **sunk** (spent whatever you decide), so remove it from the outlay. This *raises* NPV to 46.99.
>
> 2. Which triage branch is this, and why?
> 3. Correct for the existing line. Use an annuity factor of **3.7908** (today's value of 1 per year for 5 years at 10%).
> 4. Correct for the stock. One unit received in year 5 is worth **0.6209** today.
> 5. Give the verdict and the one fact that could reverse it.

> [!check]- Answer & Why  
> **2.** Capex: the firm is changing its own operations, so compare with and without the line.
>
> **3.** $15 \times 3.7908 = 56.86$ lost. *Why:* the firm earned this already, so it is not new cash.
>
> **4.** $-50 + 50 \times 0.6209 = -18.95$. *Why:* getting the same 50 back later does not repay the cost of waiting.
>
> **5.** $46.99 - 56.86 - 18.95 = -28.82$. **Reject as proposed.**
>
> **Could reverse it:** evidence that a rival would take that 15 a year even if the line were not built. The deduction then disappears and NPV is about **+28**.
>
> Notice that one correction helped the project and two hurt it. Diagnosis is not a hunt for reasons to say no.

#### Misconception repair

**"One fixed checklist fits every deal."** It does not, because each deal type can fail in a place the checklist never looks. Mangrove's NPV was positive *as calculated*; the checklist accepted the inputs. A debt coverage test would have told you nothing about its cannibalisation.

What *is* fixed is a short core: **who decides, what must be true, who loses, and what would change the verdict.** The detailed tests change with the case.

**"Precise means accurate."** Memo 1 had two decimals and a sign that flipped with one point of growth.

**"Debt is cheaper than equity, so more debt always helps."** Take a simple case with no taxes or distress costs. A business requires 10% with no debt. Lenders charge 6%.

| Financing | Lenders require | Owners require | Weighted average |
| --- | --- | --- | --- |
| All equity | n/a | 10% | 10% |
| Half debt | 6% | 14% | $0.5(6\%) + 0.5(14\%) = 10\%$ |

Owners now stand behind a fixed debt payment, so they require more. With taxes, interest can save money, but heavier borrowing also raises the expected cost of financial distress (trouble paying what is owed). The cheaper rate on the debt alone does not settle the question.

### Exit Check (Production & Transfer)

> [!question] Part A: Explain the cause  
> In three or four sentences, explain how a paper can pass "NPV positive, return above hurdle" and still deserve rejection. Then say what should determine which extra tests you run.

> [!check]- Answer & Why  
> NPV and return figures are **outputs**, so they inherit every error in the inputs and in the boundary of the analysis. A paper can count moved sales as new, assume growth without reinvestment, or leave a guarantee outside the calculation. The extra tests should follow from what is committed, where the returning cash comes from, and who absorbs a shortfall. A good answer makes this **causal link**; listing test names is not enough.

> [!question] Part B: Deal Lantern (write the memo)  
> A city signs a 25-year agreement. A separate company will build and run a road tunnel for **1,000**, funded by **850** of debt and **150** from its owners. Tolls pay the company. Construction is at a fixed price with a fixed completion date. The city's paper says: *"Demand risk is transferred. There is no public exposure."*
>
> A schedule says that if cash available for debt payments falls below **88** in a year, the city pays the difference. Annual debt payments are **80**. For 20 years of operation, assume one of these outcomes persists:
>
| Traffic outcome | Probability | Cash before city support |
| --- | --- | --- |
| Base | 50% | 104 |
| Low | 30% | 72 |
| Very low | 20% | 56 |
>
> To value the city's payments, use an annuity factor of **11.47** (20 years at 6%, taken as given). Treat year 1 of the 20 as starting today.
>
> Write the five-part memo **for the city**. Show the coverage in each outcome, and the expected and worst-case cost of the promise.

> [!check]- Answer & Why  
> **Triage:** project company and long public contract. The clue that matters is the support clause.
>
| Outcome | DSCR without support | City pays each year | DSCR with support |
| --- | --- | --- | --- |
| Base | 1.30 | 0 | 1.30 |
| Low | 0.90 | 16 | 1.10 |
| Very low | 0.70 | 32 | 1.10 |
>
> **Expected annual payment:** $0.3(16) + 0.2(32) = 11.2$. Present value: $11.2 \times 11.47 \approx 128$.
>
> **Worst listed case:** $32 \times 11.47 \approx 367$.
>
> **Model memo**
>
> 1. **Revise before signing.** The statement of no public exposure is false.
> 2. **Must be true:** cash stays at or above 88. That is about 15% below the base forecast of 104.
> 3. **Evidence:** without support, two outcomes (50% combined probability) cannot cover debt payments from the year's cash.
> 4. **Downside:** the city carries an expected cost of about 128, and about 367 in the very low case. This is a **contingent liability**: a payment owed only if something happens.
> 5. **Would approve if:** independent traffic evidence from comparable tunnels supports the forecast, the support is reduced or capped, its price is justified, and the whole deal still offers value for money against public delivery.
>
> **Why:** the fixed-price contract can move much of the construction cost risk to the builder, but it does nothing about traffic. The clause hands much of the traffic shortfall back to the city, whatever the headline says. Accounting rules may or may not record it as debt; the economic exposure exists either way. The owners can still lose part or all of their 150, so "the city bears everything" would also be wrong.

**Score your memo:** one point each for a named decision-maker, a break-even number, a reason for each test, a quantified downside, and a condition that would change your verdict.

### Retention Anchors

**Core primitives**

- **Triage:** what is committed, whose cash returns, and who absorbs a shortfall.
- **Diagnostic choice:** each test must be prompted by a clue and able to change the verdict.
- **Committee memo:** verdict, what must be true, evidence, downside, change of mind.

**Causal edges**

- Growth without enough reinvestment → inflated value.
- Price above standalone value plus net synergies → the buyer loses.
- Moved sales, sunk costs or missing working capital → wrong project cash flows.
- A guarantee → safer lenders and a possible public bill.
- More borrowing → a larger fixed claim → a riskier return for owners.

**Boundary conditions**

- A deal can need more than one triage branch.
- A verdict belongs to a named party; sponsor, lender and government can rightly disagree.
- Break-even values and probabilities are only as good as their evidence.
- A passed test rules out one kind of failure, not all of them.

**Carry this out of the course:** *What must be true for this to work, who pays if it is not, and what evidence would tell me?*
