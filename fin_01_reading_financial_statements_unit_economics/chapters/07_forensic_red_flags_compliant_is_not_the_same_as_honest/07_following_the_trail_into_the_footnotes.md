## Following the Trail Into the Footnotes

### Advance Organizer

**Where you are.** You can now spot movements that look wrong. This unit is about finding the company's own written explanation for them.

**What you already have.** Five quick refreshers:

- **Revenue pulled forward:** sales are recorded sooner than the economics justify.
- **Expenses dressed as assets:** costs are parked on the balance sheet, so today's profit looks higher.
- **Cookie jars and big baths:** reserves and write-offs shift profit between periods.
- **Flattering the cash line:** timing or financing moves lift operating cash flow.
- **Adjusted profits:** management leaves costs out of its preferred measure, including "one-time" costs that keep returning.

**The problem solved here.** A suspicious number raises a question but does not answer it. The answer is often in the **footnotes** (also called *notes*): the numbered explanations that follow the three statements and form part of them. A **disclosure** is any fact the company reports there or elsewhere to explain its numbers.

In *The Judgments Inside the Numbers*, you saw that figures such as depreciation depend on estimates. Now you will find where those judgments are written down.

> [!question] Entry Prediction  
> A store chain reports the following, in $ millions. It pays no interest or tax, and its working capital did not change.
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 500 | 520 |
| Cost of goods sold | (300) | (312) |
| Cash operating expenses | (150) | (156) |
| Depreciation | (30) | (20) |
| **Operating profit = net profit** | **20** | **32** |
| Operating cash flow | 50 | 52 |
>
> Revenue rose 4% and profit rose 60%. What do you think happened, and what sentence would you look for in the footnotes?

> [!check]- Answer & Why  
> Gross margin stayed at 40% and cash operating expenses stayed at 30% of revenue. The unusual movement is **depreciation**, which fell by 10.
>
> Look for a sentence saying equipment is now expected to last **longer**. The same cost spread over more years gives a smaller yearly expense. You would also look for large disposals or write-downs of equipment, which can lower later depreciation.
>
> Cash flow supports the suspicion about where to look: depreciation is non-cash, so changing it moves profit without bringing in a dollar.

### Concrete-to-Abstract Model

#### The concrete case

The equipment note says:

> "At the start of Year 2, we revised the estimated useful life of store equipment from 5 years to 8 years. This reduced depreciation expense by $10 million for the year."

Now rebuild Year 2 on the old assumption:

|  | Year 1 | Year 2 reported | Year 2, old useful life |
| --- | --- | --- | --- |
| Operating profit | 20 | 32 | $32 - 10 = 22$ |
| Growth from Year 1 |  | 60% | **10%** |

Of the 12 increase in profit, **10 came from a new assumption** and 2 from trading. Operating cash flow rose by that same 2.

#### Three kinds of disclosure

**1. Accounting policy disclosures** state the *rules* the company follows: when it records revenue, which costs it records as assets, how it values inventory. Look for a note titled something like "Significant Accounting Policies."

**2. Changes in estimates** are revisions to the *assumptions* fed into those rules: useful life, expected bad debts, expected returns. They usually appear in the note for the affected account. A revised estimate changes the current and future periods. Past years are **not** redone, so Year 1 above still uses 5 years while Year 2 uses 8.

A change of *policy* is different: earlier years are usually restated to match.

**3. Off-balance-sheet commitments** are promises that will require cash, or might, but do not yet appear as liabilities. Examples:

- A signed order that the company cannot cancel, for goods not yet delivered.
- A **lease** (a contract to pay for the use of property) that is signed but has not started. Most leases go on the balance sheet once they start.
- A **guarantee**: a promise to pay someone else's debt if they do not.

#### The structure

```mermaid
flowchart TD
    A["Suspicious movement in the statements"] --> B{"What could produce it?"}
    B -->|"A recording rule"| C["Accounting policy note"]
    B -->|"A revised assumption"| D["Note for the affected account"]
    B -->|"A promise not yet recorded"| E["Commitment, lease and guarantee notes"]
    C --> F["Find: what, when, how much, which direction"]
    D --> F
    E --> F
    F --> G{"What does the wording show?"}
    G -->|"The suspected cause is there"| H["Confirmed: measure its effect"]
    G -->|"The suspected cause is ruled out"| I["Cleared"]
    G -->|"Silent or vague"| J["Still open"]
```

**The invariant:** the statements show the *results*. The notes show the *rules*, the *assumptions* and many of the *promises* behind or outside those results.

#### From movement to wording

| Movement you see | Where to look | Wording that would matter | Wording that would help clear it |
| --- | --- | --- | --- |
| Receivables grow much faster than revenue | Revenue policy and receivables notes | "bill-and-hold," "extended payment terms," "unbilled" | Revenue recorded on delivery, payment terms unchanged |
| Profit up, depreciation down | Property and equipment note | "revised useful life" | Lives unchanged |
| Capitalized assets swell, expenses shrink | Capitalized-cost policy | "we now capitalize" | Same rule, with similar kinds of cost included |
| Bad-debt allowance falls while receivables rise | Allowance roll-forward | "reversal," "reduced our estimate" | The fall is from write-offs of accounts already provided for |
| Receivables drop, cash jumps | Receivable sale or transfer note | "sold," "with recourse" (seller still bears unpaid amounts) | No sales of receivables |
| Payables jump, cash jumps | Supplier finance note | "participating suppliers," "confirmed amounts" | No program, or program balance unchanged |

"Adjusted profit" is reconciled mostly in earnings announcements or management's commentary. Those reconciliations usually sit outside the audited notes.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the cash surge

Northgate Outfitters reports, in $ millions, with no interest, tax, borrowing or dividends:

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 1,200 | 1,200 |
| Cost of goods sold | (730) | (730) |
| Cash operating expenses | (410) | (410) |
| Depreciation | (20) | (20) |
| **Net profit** | **40** | **40** |

| Balance sheet, year end | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 30 | 150 |
| Inventory | 146 | 146 |
| Equipment, net | 200 | 200 |
| **Total assets** | **376** | **496** |
| Accounts payable | 120 | 200 |
| Equity | 256 | 296 |
| **Liabilities + equity** | **376** | **496** |

| Cash flow | Year 1 | Year 2 |
| --- | --- | --- |
| Net profit | 40 | 40 |
| Add depreciation | 20 | 20 |
| Increase in payables | 0 | 80 |
| **Operating cash flow** | **60** | **140** |
| Equipment purchases | (20) | (20) |
| **Free cash flow** | **40** | **120** |

**Step 1: Name the movement.** Operating cash flow rose by 80 while profit was flat.  
*Why:* a precise movement tells you which note to open.

**Step 2: Trace the link.** The whole 80 is the rise in payables. Days payable went from $120/730 \times 365 = 60$ to $200/730 \times 365 = 100$.  
*Why:* the same 80 appears on the balance sheet and the cash-flow statement. Northgate is holding cash longer, not earning more.

**Step 3: Open the note.** It reads:

> "Under our supplier finance program, a bank pays participating suppliers early and we pay the bank later. Confirmed amounts outstanding, included in accounts payable, were $80 million at the end of Year 2 and nil at the end of Year 1."

**Step 4: Read the operative words.**

- **"Bank pays… we pay the bank later":** a lender now stands between Northgate and its suppliers.
- **"Included in accounts payable":** the benefit shows up in operating cash flow, not financing.
- **"$80 million… nil":** the program accounts for the full increase.

**Step 5: Give a verdict and adjust.** Confirmed. Treating the 80 as borrowing gives operating cash flow of $140 - 80 = 60$, the same as Year 1.  
*Why it matters:* the lift does not repeat unless the program keeps growing. If the bank withdraws it and terms return to 60 days, about 80 of extra cash must go out.

This treatment can comply with the accounting rules and be openly disclosed. A headline claiming "cash generation more than doubled" would still mislead.

#### Your turn: the debt-free coffee chain

Cedar Coffee has $90 million in cash, **no debt**, and $20 million of yearly free cash flow. Management says new stores pay back in 5 years. Its lease note reads:

> "We have signed non-cancellable 10-year leases for 100 stores that have not yet commenced. Total future payments are $240 million."

*Non-cancellable* means Cedar cannot simply walk away. *Commenced* means the period of use has begun.

The planned economics of **one** new store, per year in $ thousands:

|  | Plan |
| --- | --- |
| Sales | 1,000 |
| Variable costs (60%) | (600) |
| Contribution margin | 400 |
| Rent (fixed) | (240) |
| Other fixed costs | (100) |
| **Store-level contribution** | **60** |

Each store costs $300 thousand to fit out, so planned payback is $300/60 = 5$ years.

Steps 1 and 2 are done for you. The **movement** is a large store expansion that today's balance sheet does not show as debt. The **link** is that signed rent becomes a fixed cost once the stores open.

> [!question] Faded Step: finish Steps 3 to 5
>
> 1. How much yearly rent has Cedar committed to?
> 2. If sales come in 10% below plan, what are one store's contribution and payback?
> 3. Which words in the note matter, and what different wording would ease the concern?

> [!check]- Answer & Why
>
> 1. $240/10 = 24$, so about **$24 million a year**, assuming level payments. This exceeds current free cash flow of $20 million. The new stores should add cash of their own, so this does not show that Cedar cannot pay. It shows how much depends on those stores performing.
> 2. Sales are 900, variable costs 540 and contribution margin 360. Subtract 340 of fixed costs to get **20**. A 10% sales miss cuts store-level contribution by 67%. Payback becomes $300/20 = 15$ years, **longer than the 10-year lease**. That is operating leverage: rent does not fall when sales do.
> 3. The key words are **"non-cancellable," "10-year," "not yet commenced"** and **"$240 million."** The concern would ease if Cedar could cancel without penalty, or if rent rose and fell with store sales.
>
> "No debt" is accurate, but it does not mean "no large fixed obligations."

#### Misconception repair

| Tempting belief | Why it fails |
| --- | --- |
| "Everything important is on the face of the statements." | Cedar's $240 million promise was not a liability on its balance sheet. The store chain's income statement showed lower depreciation but not why. |
| "Footnotes are only boilerplate." | Some wording is standard. Company-specific amounts, dates and terms such as "revised," "non-cancellable" or "with recourse" can change your reading. |
| "It follows the rules, so it cannot flatter." | A permitted and disclosed estimate change produced most of a 60% profit rise. |
| "Profit is up, so cash must be up." | The store chain's profit rose by 12 and its operating cash flow by only 2. |

A silent note does not automatically clear a company. Routine estimate revisions are not always spelled out.

### Exit Check (Production & Transfer)

> [!question] A fast-growing software company  
> Lumen Desk sells subscription software. Figures are in $ millions, with no interest, tax or working-capital changes.
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 100 | 150 |
| Cost of revenue | (25) | (45) |
| Sales and marketing | (55) | (80) |
| Development expense, including amortization | (30) | (20) |
| **Operating profit** | **(10)** | **5** |
| Operating cash flow | (10) | 10 |
| Capitalized software development (investing) | 0 | (25) |
| **Free cash flow** | **(10)** | **(15)** |
>
> The note reads: "Beginning in Year 2, we capitalize qualifying software development costs. We capitalized $25 million and recorded $5 million of amortization."
>
> 1. Explain why operating cash flow improved while free cash flow got worse.
> 2. Calculate Year 2 operating profit if all development spending had been expensed.
> 3. Does 50% revenue growth show that the economics improved?
> 4. What further wording in the note would you want, and why?

> [!check]- Answer & Why
>
> 1. The $25 million was still paid in cash, but it now appears under **investing** activities. Operating cash flow no longer carries it. The $5 million amortization is non-cash, so it is added back: $5 + 5 = 10$. Free cash flow subtracts the investment: $10 - 25 = -15$.
> 2. Total development spending was $20 - 5 + 25 = 40$. Operating profit would be $150 - 45 - 80 - 40 =$ **(15)**. Equivalently, $5 - 25 + 5 = -15$.
> 3. **No.** On the expensed basis, the loss widened from 10 to 15. Gross margin also fell from 75% to 70%. Growth brought more revenue, but these figures do not show a healthier business.
> 4. Look for **which costs qualify, when capitalization starts, why none were capitalized before, and how long amortization runs**. A real change in the kind of development work could justify new treatment. A looser threshold or a long amortization period would make the profit improvement more suspect. The note confirms the accounting effect, but it does not by itself establish an intent to mislead.

### Retention Anchors

**Core primitives**

- **Policy disclosure:** the rule used to record something.
- **Change in estimate:** a revised assumption, applied now and going forward.
- **Off-balance-sheet commitment:** a promise of possible or future payment that is not yet recorded as a liability.

**Causal edges**

- Longer useful life → lower depreciation → higher profit, with no direct cash gain.
- New supplier finance → higher payables → higher operating cash flow, which may reverse.
- More capitalization → higher current profit and operating cash flow, with the spending shown under investing.
- Signed fixed payments → higher fixed costs later → profit more sensitive to sales.

**Boundary conditions**

- A disclosed, permitted choice can still flatter results.
- Confirming an accounting effect does not prove fraud.
- A vague or silent note leaves the question open.
- A commitment spread over years is not all due today.

**The reading habit:** name the movement, choose the note, then find **what changed, when, by how much and in which direction**.
