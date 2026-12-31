## Unaided Diagnosis: An Unseen Capex Case

### Advance Organizer

**Where you are:** Chapter 3 of 9, unit 27 of 62. So far you have met decision rules and their traps mostly one at a time.

**The problem this unit solves:** a real business case does not arrive with its mistakes labelled. You have to find them, work out which ones matter and say what to do.

**Terms used below**

- **Capex case:** a memo arguing for spending on long-lived assets.
- **DCF (discounted cash flow):** convert each future year's cash into today's money, then add.
- **NPV (net present value):** that total, with today's spending subtracted. Positive means value is added.
- **Required return:** what the money could earn elsewhere at the same risk. It is used as the discount rate.

**Three new tools**

- **Corrected rebuild:** your own version of the calculation, built from the facts.
- **Error triage by value impact:** ranking mistakes by what each does to value and to the decision.
- **Written verdict:** approve, reject or revise, with reasons.

> [!note]- Refreshers (open only after your first attempt, because they contain clues)
>
> - **Sunk, opportunity, spillover:** count only cash that differs with and without the project.
> - **Working capital:** cash tied up in stock and unpaid customer bills, released when the project ends.
> - **Disposal tax:** selling an asset above its written-down value creates a taxable gain.
> - **Nominal versus real:** cash that includes inflation needs a discount rate that includes it too.
> - **Payback:** it ignores cash after the cutoff, and simple payback also ignores the time value of money.
> - **Capital rationing:** with a fixed budget, choose the combination that adds the most value.
> - **Outside view:** check forecasts against how similar past projects turned out.
> - **Real flexibility:** an option counts only if you can name the later decision and act on it.

### The case on your desk

All figures are invented and in thousands of dollars.

> **Tidewell Foods: new frozen-meal line**
>
> - Line costs $1,000, paid today. It lasts 4 years and is depreciated by $250 a year to zero.
> - Sales $900 a year, cash costs $400 a year, tax 25%.
> - Equipment sells for $200 at the end of year 4. The memo counts $200 received.
> - A $60 market study, paid last spring, is counted as a cost today.
> - "We are borrowing at 6%, so we discount at 6%."
> - **Result: NPV = $614.402 (that is, $614,402). Approve.**
>
> *Appendix notes*
>
> - "Some shoppers will switch from our chilled meals: about $300 of chilled sales a year, which cost $120 a year to produce."
> - "The line needs $150 of stock and customer credit, recovered at the end."
> - "Our required return for new product lines of this risk is 12%."

> [!question] Entry Prediction  
> Before reading on, mark every line you distrust. Then commit: after correction, is the NPV still clearly positive, near zero or deeply negative? Which **one** item would you investigate first?

> [!check]- Answer & Why  
> It is **near zero, slightly negative** (about −$41). Investigate the lost chilled sales first. They appear in a sentence in the appendix and in no line of the calculation. An omission can move value more than any visible arithmetic, so checking only the printed numbers is not enough.

### Concrete-to-Abstract Model

#### Rebuild first, then compare

Checking the memo line by line anchors you on what its author chose to include. Instead:

1. **Rebuild.** Set the memo's arithmetic aside. From the facts, ask what cash differs *with* the line versus *without* it, and when.
2. **Compare.** Every difference between your version and theirs is a candidate error.
3. **Triage.** Put one error back into your corrected version and see whether the decision changes. In code terms, revert one fix and see whether the test fails.
4. **Verdict.** Ask what must be true for the answer to flip, then write it down.

```mermaid
flowchart TD
    A["Facts and appendix notes"] --> B["Your own cash timeline"]
    B --> C["Compare with submitted memo"]
    C --> D["Corrected value"]
    C --> E["List of differences"]
    D --> F["Put one error back"]
    E --> F
    F --> G{"Decision changes?"}
    G -->|Yes| H["Report it up front"]
    G -->|No| I["Fix it and note briefly"]
    D --> J{"Could plausible news flip it?"}
    H --> K["Written verdict"]
    I --> K
    J --> K
```

**The invariant:** an error's importance is measured by what happens when it alone is left in an otherwise correct model.

#### What counts as changing the decision

Ask two questions of any version of the model:

- **Sign:** is NPV above or below zero?
- **Flip risk:** could a believable outcome, finding or contract change put it on the other side?

An error is **decision-changing** if putting it back changes either answer.

| Verdict | When to use it |
| --- | --- |
| **Approve** | NPV is positive and believable changes leave it positive |
| **Reject** | NPV is negative, even granting the most favourable believable claims |
| **Revise** | The answer depends on a fact you can find out or a term you can change |

### Worked → Faded Practice + Misconception Repair

#### Worked example: Tidewell, rebuilt

**Operating cash.** The with-or-without test from ch02.it01 brings in the chilled meals. Their lost profit is 300 − 120 = 180 a year.

| Line, years 1 to 4 | Amount | Why |
| --- | --- | --- |
| New sales − new cash costs | 500 | 900 − 400 |
| Lost chilled profit | −180 | Disappears only if the line is built |
| Depreciation | −250 | Lowers taxable profit |
| Operating profit | 70 |  |
| Tax at 25% | −17.5 |  |
| Add back depreciation | +250 | No cash left the firm |
| **Operating cash** | **302.5** |  |

**Timeline.** The study is excluded because the money is gone either way. The sale brings 200 × (1 − 0.25) = 150, since the book value is zero.

| Year | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Operating cash |  | 302.5 | 302.5 | 302.5 | 302.5 |
| Equipment | −1,000 |  |  |  | 150 |
| Working capital | −150 |  |  |  | 150 |
| **Total** | **−1,150** | **302.5** | **302.5** | **302.5** | **602.5** |
| Discount factor, 12% | 1.000 | 0.893 | 0.797 | 0.712 | 0.636 |
| Present value | −1,150.0 | 270.1 | 241.2 | 215.3 | 382.9 |

$$
\text{NPV} = -40.5
$$

#### The formulas

Inputs sit in `B2:B11`, in this order: line cost, sales, cash costs, lost sales, costs saved on lost sales, tax rate, working capital, sale price, required return, life. Year numbers 0 to 4 sit in `C13:G13`.

```text
Operating cash  D14: =(($B$3-$B$4)-($B$5-$B$6)-$B$2/$B$11)*(1-$B$7)+$B$2/$B$11   (copy to G14)
Equipment       C15: =-$B$2          G15: =$B$9*(1-$B$7)
Working capital C16: =-$B$8          G16: =$B$8
Total           C17: =SUM(C14:C16)                                 (copy to G17)
Present value   C18: =C17/(1+$B$10)^C13                            (copy to G18)
NPV             B19: =SUM(C18:G18)
```

No number is typed inside a formula, so each error can be switched back on by changing an input or one term.

#### Triage

| Error in the memo | NPV if put back into your model | Effect | Changes decision? |
| --- | --- | --- | --- |
| Lost chilled sales left out | +369 | +410 | **Yes** |
| Discounted at the 6% loan rate | +136 | +176 | **Yes** |
| Paid study counted as a cost | −101 | −60 | No |
| Working capital left out | +14 | +55 | **Yes** |
| Equipment sale not taxed | −9 | +32 | No |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 250" width="100%" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>(svg_diagram) Where NPV lands when each error is put back into the corrected model</title>  
<text x="10" y="20" font-weight="bold">(svg_diagram) NPV when one error is put back, in thousands</text>  
<line x1="340" y1="35" x2="340" y2="225" stroke="currentColor" stroke-width="2" />  
<text x="340" y="242" text-anchor="middle">zero</text>  
<line x1="307.6" y1="35" x2="307.6" y2="225" stroke="currentColor" stroke-dasharray="4 4" opacity="0.6" />  
<text x="300" y="242" text-anchor="end">corrected −41</text>  
<text x="10" y="64">Lost sales left out</text>  
<line x1="307.6" y1="60" x2="635.6" y2="60" stroke="`#d9622b`" stroke-width="4" />  
<circle cx="635.6" cy="60" r="6" fill="`#d9622b`" />  
<text x="645" y="64">+369</text>  
<text x="10" y="99">6% loan rate</text>  
<line x1="307.6" y1="95" x2="448.6" y2="95" stroke="`#d9622b`" stroke-width="4" />  
<circle cx="448.6" cy="95" r="6" fill="`#d9622b`" />  
<text x="460" y="99">+136</text>  
<text x="10" y="134">Paid study counted</text>  
<line x1="307.6" y1="130" x2="259.6" y2="130" stroke="`#6b8fb5`" stroke-width="4" />  
<circle cx="259.6" cy="130" r="6" fill="`#6b8fb5`" />  
<text x="248" y="134" text-anchor="end">−101</text>  
<text x="10" y="169">No working capital</text>  
<line x1="307.6" y1="165" x2="351.4" y2="165" stroke="`#d9622b`" stroke-width="4" />  
<circle cx="351.4" cy="165" r="6" fill="`#d9622b`" />  
<text x="362" y="169">+14</text>  
<text x="10" y="204">Untaxed sale</text>  
<line x1="307.6" y1="200" x2="333" y2="200" stroke="`#6b8fb5`" stroke-width="4" />  
<circle cx="333" cy="200" r="6" fill="`#6b8fb5`" />  
<text x="348" y="204">−9</text>  
</svg>

Size alone does not decide importance. The study error (60) is larger than the working-capital error (55), but it pushes value *down*, so it cannot create a false approval. Working capital is modest yet carries the result across zero.

**Why not fix errors one at a time on the memo?** Fixed separately from the memo's version, the five changes total −697. Fixing all together moves only −655. Errors interact: a higher discount rate, for instance, shrinks the effect of every later-year correction.

#### What must be true?

This is the ch01.it06 question. NPV reaches zero when lost chilled sales are about $270 rather than $300, holding their cost ratio fixed. A range of $240 to $360 moves NPV from about +41 to −123.

#### The written verdict

> **Revise. Do not approve on this memo.** NPV is about −$40k at 12\%, not +$614k. Omitting lost chilled sales, using the loan rate and omitting working capital would each falsely turn it positive. The answer now rests on lost sales: below about $270k a year the line adds value. Test shopper switching in a few stores before committing $1,000k.

#### Misconception repair

**"I listed every flaw, so I diagnosed it."**

- *Review A:* "Five problems: discount rate, study, lost sales, working capital, disposal tax."
- *Review B:* "Three problems turn a loss into an apparent gain. The decision now depends on lost sales. Test them first."

A list leaves the reader to do the deciding. A diagnosis says what changes the decision, by how much and what to do.

**"The NPV is precise, so it is accurate."** The memo reported $614,402 and was wrong by about $655,000. Precision is the number of digits shown. Accuracy is closeness to the truth. Even the corrected figure should be given as "about −$40k, and sensitive to lost sales".

**"Borrowed money costs 6%, and debt is always cheaper."** A lender holds a fixed promise and is paid first, so it accepts a lower rate. Owners get what is left and absorb the shortfalls. Borrowing does not make frozen meals a safer business. The project's required return follows the risk of its cash flows, not the price of one source of money.

#### Faded practice: a value-destroying acquisition

Marlow Logistics may buy Fenwick Couriers for $1,000k, and the seller says the price is final. Fenwick's contracts yield $200k a year after tax for 5 years, then nothing.

The deck adds promised synergies (savings from combining) of $100k a year from year 1, discounts at the 7\% loan rate and reports **NPV +$230k**.

The appendix says:

- Joining the IT systems costs $80k today.
- Marlow's past deals delivered about 60% of promised savings, none before year 2.
- The required return for this risk is 11%.

Sum of discount factors, years 1 to 5: **3.696** at 11%, **4.100** at 7%. Year-1 factor: **0.901** at 11%, **0.935** at 7%.

**Step 1, done for you.** Standalone value is 200 × 3.696 = 739. The price is 1,000, so the acquisition premium is 261. Savings must be worth more than 261 *plus* any cost of getting them.

> [!question] Your turn  
> Compute the corrected NPV. Put each of the three errors back one at a time (rate, synergy forecast, IT cost). Which changes the decision? Do any two change it together? Write the verdict.

> [!check]- Answer & Why  
> **Corrected:** savings of 60 in years 2 to 5 are worth 60 × (3.696 − 0.901) = 168. NPV = 739 + 168 − 80 − 1,000 = **−173**.
>
| Put back | NPV | Flips alone? |
| --- | --- | --- |
| Full savings from year 1 | +29 | Yes |
| 7% rate | −70 | No |
| IT cost omitted | −93 | No |
| **7% rate and IT cost together** | **+10** | **Yes, jointly** |
>
> Report the last two as a pair. Testing errors singly would have dismissed both.
>
> **Verdict: Reject at $1,000k.** Even the full $100k savings starting in year 2 leaves NPV at about −61. The most you should pay on the evidence-based forecast is about $827k (1,000 − 173), and the seller will not move. *Why this matters:* Fenwick may be a fine business, but paying 1,000 for something worth about 827 to you destroys value.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In two or three sentences: why can a smaller error change a decision when a larger one does not?

> [!check]- Answer & Why  
> A decision changes when value crosses a boundary, usually zero. That depends on the error's **direction** and on the **distance** from the corrected value to the boundary, not on size alone. A large error pushing away from the boundary cannot flip the answer, while a small one pushing toward it can.

> [!question] Transfer: a public-private partnership (PPP)  
> A PPP is a deal in which a private company builds and runs something for a government. No hints are given about what is wrong. Figures are in millions.
>
> **Ministry memo: temporary toll bridge, 4 years.** "A private consortium pays to build and run it, using a non-recourse loan (the lender can claim only the bridge company's cash and assets, not its owners' other money). Public cost is zero and all risk is private. Residents gain $40 a year in time saved. NPV = 40 × 3.546 = **+$142**. Sign."
>
> **Annexes**
>
> - Clause 14: if toll revenue falls below $80 in a year, the ministry pays the difference.
> - The ministry gives the company a riverside plot that could be sold today for $40. It does not come back.
> - Public required return: 5% (four discount factors sum to 3.546).
>
| Traffic, based on similar past bridges | Weight | Tolls per year | Residents' gain per year |
| --- | --- | --- | --- |
| As forecast | 30% | 100 | 40 |
| Low | 50% | 70 | 28 |
| Very low | 20% | 50 | 20 |
>
> Rebuild the public's NPV, show each traffic outcome, triage the errors and write your verdict.

> [!check]- Answer & Why  
> **Rebuild (expected values)**
>
> - Residents' gain: 0.3 × 40 + 0.5 × 28 + 0.2 × 20 = 30 a year, worth 106.
> - Ministry top-up: 0.3 × 0 + 0.5 × 10 + 0.2 × 30 = 11 a year, worth 39.
> - Plot: 40 of value given up.
>
> NPV = 106 − 39 − 40 = **+27**. By outcome: **+102, +24 and −75**.
>
> **Triage**
>
| Put back | Expected NPV | What happens |
| --- | --- | --- |
| Guarantee ignored | +66 | Worst outcome becomes +31, so the downside vanishes. **Changes the decision** |
| Plot treated as free | +67 | Loss in the worst outcome remains |
| Forecast gain assumed certain | +63 | A small loss in the worst outcome remains |
>
> No single error changes the sign. The guarantee still matters most, because hiding it makes a risky deal look safe.
>
> **Verdict: Revise.** Expected value is positive, about +$27m rather than +$142m, but there is a 20% chance of losing about $75m. Do not sign on the claim that risk is private. Renegotiate the floor. At $60, for example, expected NPV is about +$59m and the worst outcome about −$5m, *if* the consortium still agrees. [Inference] It and its lender would likely want something in return.
>
> **Why the memo's claim fails:** non-recourse limits what the lender can take from the company's owners. It does nothing to limit what the ministry promised in clause 14. Private money up front does not mean all risk has left the public. Whether a guarantee shows on a government's official balance sheet (its statement of what it owns and owes) depends on accounting rules, but the obligation to pay exists either way.

### Retention Anchors

**Core primitives**

- **Rebuild:** work from the facts with and without the project, then compare with the memo.
- **Triage:** leave one error in the corrected model and see whether the decision changes.
- **Verdict:** decision word, corrected value, what drives it, what must be true and the next action.

**Causal edges**

- Omitted cash → wrong timeline → wrong NPV.
- Loan rate used as project rate → project risk ignored → value usually overstated.
- Public guarantee → losses return to the government in bad outcomes.

**Boundary conditions**

- Harmless errors can be decision-changing together, so test same-direction pairs.
- A positive expected NPV can hide a serious downside, so show the outcomes separately.
- Importance depends on the case. The same omission may be trivial when NPV is far from zero.
- Every case here ended after a few years. A business that keeps going raises a new valuation problem, which comes next.
