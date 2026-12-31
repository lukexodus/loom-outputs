## Rationing a Fixed Capital Budget

### Advance Organizer

**Goal.** Given a list of worthwhile projects and too little money for all of them, choose the set that adds the most total net present value (NPV).

**You already have:** NPV, internal rate of return (IRR), and incremental cash flow. From the last unit: IRR can favour the wrong one of two either/or projects, because a high rate can sit on a small or short-lived amount of money.

**New terms**

- **Capital constraint:** a fixed limit on how much you can spend on projects now.
- **Profitability index (PI):** present value of a project's future cash flows for each 1 of upfront spending.
- **Combinations of indivisible projects:** *indivisible* means all or nothing, since you cannot build 80% of a warehouse. You therefore compare whole sets of projects.

**When the procedure applies:** the projects you would otherwise approve (NPV above zero) cost more in total than you are allowed to spend.

### The broken memo

A company may spend at most **100 million** this year. Its required return is 10%. All money below is in millions.

| Project | Upfront outlay | Cash received | IRR | PV at 10% | NPV |
| --- | --- | --- | --- | --- | --- |
| A: packaging upgrade | 20 | 28.6 once, in year 1 | 43.0% | 26.0 | 6.0 |
| B: warehouse automation | 50 | 19 a year, 5 years | 26.1% | 72.0 | 22.0 |
| C: new regional line | 60 | 15 a year, 10 years | 21.4% | 92.2 | 32.2 |
| D: rooftop solar | 50 | 11.5 a year, 10 years | 19.0% | 70.7 | 20.7 |
| E: delivery vans | 30 | 9 a year, 5 years | 15.2% | 34.1 | 4.1 |

The memo says: *"Fund in IRR order until the money runs out."*

> [!question] Entry Prediction  
> Which projects does the memo's rule fund, and what total NPV do they add? Skip any project that no longer fits and move to the next one. Can you find a better set?

> [!check]- Answer & Why  
> It funds A (20 spent), then B (70 spent). C needs 60 and D needs 50, so neither fits in the remaining 30. E fits (100 spent). Total NPV is $6.0 + 22.0 + 4.1 = 32.1$.
>
> You can beat it: A with C costs only 80 and adds 38.2. The rule fails because IRR is a rate per year. It does not say how much money earns that rate, or for how long. A's 43% applies to only 20 for one year.

### Conceptual Why + Worked Example

#### Why the scoreboard is total NPV

NPV is value added beyond the required return. Separate projects that do not affect each other have NPVs that add. Money left unspent earns the required return elsewhere, so it adds zero NPV. Using up the budget is therefore not the aim.

#### Why a ratio helps, and why it can fail

The scarce thing is money today, so ask how much value each unit of it buys:

$$
\text{PI}=\frac{\text{PV of future cash flows}}{\text{upfront outlay}}=1+\frac{\text{NPV}}{\text{upfront outlay}}
$$

A PI above 1 means NPV above zero. Some texts define PI as NPV divided by outlay, which gives the same ranking.

If projects could be bought in slices, filling the budget from the highest PI downward would give the most NPV. Whole projects can leave a gap that the next-best ratio cannot fill.

#### The procedure

```mermaid
flowchart TD
    S1["1. Clean each project's incremental cash flows"] --> S2["2. Drop projects with NPV of zero or less, unless another project needs them"]
    S2 --> S3["3. State the limit: what is scarce, how much, when"]
    S3 --> S4["4. Compute PI for a first guess"]
    S4 --> S5["5. List every full set that fits the limit"]
    S5 --> S6["6. Choose the set with the largest total NPV"]
```

A **full set** is one where nothing else can be added without breaking the limit. When every remaining project has positive NPV and they are independent, only full sets can win: any other set can be improved by adding something.

#### Worked solution

**Step 1: clean the cash flows.** Assume the table is already incremental. It leaves out sunk money, charges for owned resources that could be used elsewhere, and counts effects on other sales. *Why:* ranking wrong NPVs produces a wrong choice.

**Step 2: drop value destroyers.** All five have positive NPV, so all stay.

**Step 3: state the limit.** Upfront spending of at most 100, this year.

**Step 4: compute PI.**

| Project | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- |
| PI | 1.30 | 1.44 | 1.54 | 1.41 | 1.14 |

PI order funds C (60). B and D no longer fit in the remaining 40. A fits (80). E does not fit in the last 20. Total NPV is **38.2**.

**Step 5: list the full sets.** *Why:* this catches the gaps that a ranking leaves.

| Full set | Spend | Total NPV |
| --- | --- | --- |
| A + B + E (IRR order) | 100 | 32.1 |
| A + C (PI order) | 80 | 38.2 |
| **B + D** | **100** | **42.7** |
| A + D + E | 100 | 30.8 |
| C + E | 90 | 36.3 |

**Step 6: choose B + D.** It includes neither the highest-IRR project nor the highest-PI project.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 230" width="100%" role="img" aria-label="Three budget bars comparing IRR order, PI order and the best combination">  
 <title>(svg_diagram) Three ways to fill a budget of 100</title>  
 <rect x="0" y="0" width="680" height="230" fill="`#ffffff`" />  
 <g font-family="sans-serif" font-size="13" fill="`#111111`">  
 <text x="10" y="50">IRR order</text><text x="10" y="67">NPV 32.1</text>  
 <text x="10" y="115">PI order</text><text x="10" y="132">NPV 38.2</text>  
 <text x="10" y="180" font-weight="bold">Best set</text><text x="10" y="197" font-weight="bold">NPV 42.7</text>  
 <g stroke="`#333333`">  
 <rect x="150" y="35" width="100" height="40" fill="`#cfe2ff`" />  
 <rect x="250" y="35" width="250" height="40" fill="`#d1e7dd`" />  
 <rect x="500" y="35" width="150" height="40" fill="`#e2d9f3`" />  
 <rect x="150" y="100" width="300" height="40" fill="`#fff3cd`" />  
 <rect x="450" y="100" width="100" height="40" fill="`#cfe2ff`" />  
 <rect x="550" y="100" width="100" height="40" fill="`#ffffff`" stroke-dasharray="5 4" />  
 <rect x="150" y="165" width="250" height="40" fill="`#d1e7dd`" />  
 <rect x="400" y="165" width="250" height="40" fill="`#f8d7da`" />  
 </g>  
 <g text-anchor="middle">  
 <text x="200" y="60">A: 20</text><text x="375" y="60">B: 50</text><text x="575" y="60">E: 30</text>  
 <text x="300" y="125">C: 60</text><text x="500" y="125">A: 20</text><text x="600" y="125">unused 20</text>  
 <text x="275" y="190">B: 50</text><text x="525" y="190">D: 50</text>  
 </g>  
 <line x1="650" y1="22" x2="650" y2="215" stroke="`#b02a37`" stroke-width="2" />  
 <text x="650" y="17" text-anchor="end" fill="`#b02a37`">budget limit: 100</text>  
 </g>  
</svg>

Bar lengths show outlay, not value. C has the best ratio, but taking it blocks both B and D.

### Faded Example

The limit is **90**. Projects are independent unless the notes say otherwise.

| Project | Outlay on the sheet | PV of future cash flows | Note |
| --- | --- | --- | --- |
| F | 50 | 72.0 | none |
| G | 45 | 63.0 | none |
| H | 45 | 61.5 | none |
| J | 44 | 49.0 | outlay includes a 4 study paid last year |
| K | 10 | 9.0 | none |

> [!question] Fill the missing steps
>
> 1. Correct J's outlay: ______. Why?
> 2. Drop: ______. Why?
> 3. PI: F = $72.0/50 = 1.44$; G = ______; H = ______; J = ______.
> 4. PI order funds ______, with total NPV ______.
> 5. Full sets: F + J, G + ______, ______ + J, ______ + J.
> 6. Choose ______.

> [!check]- Answer & Why
>
> 1. **40.** The 4 is sunk: it is gone whether or not J goes ahead.
> 2. **K.** Its NPV is $9.0-10=-1.0$. Spare budget is no reason to destroy value.
> 3. G = 1.40, H = 1.37, J = $49/40 = 1.23$.
> 4. F first, then G and H do not fit, then J does: **F + J**, NPV $22+9=31$.
> 5. F + J (31.0), **G + H** (34.5), **G** + J (27.0), **H** + J (25.5).
> 6. **G + H**, NPV 34.5. F has the highest PI but leaves 40, too little for G or H.

### Boundary Conditions & Failure Modes

| What breaks | Why | What to do |
| --- | --- | --- |
| Projects affect each other, such as two shops sharing customers | Their NPVs no longer simply add | Value the combination as one package |
| Either/or projects, or one that requires another | Some sets are impossible | Remove them, or bundle the linked pair |
| Limits apply in several years | One PI looks at only one limit | Check every set against every year's limit |
| Many projects | 20 projects give over a million possible sets | Use a spreadsheet solver (optimising software) |
| The limit is self-imposed | It may be blocking valuable work | Report what it costs |

**Cost of the limit.** Funding all five original projects would add 85.0. The best set under the limit adds 42.7, so the limit gives up 42.3. Decision makers should see that figure, especially if more funding could be raised.

**Decimals are not accuracy.** If D's yearly receipt were 10.5 instead of 11.5, B + D would add about 36.5 and lose to A + C at 38.2. A one-unit change in one forecast reverses the answer.

**Spiral back to sunk, opportunity and spillover cash.** An owned building that could be sold lowers a project's NPV by the forgone value. It does not use up a cash spending limit unless the rules of that limit count it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: the capex committee  
> The cash limit is 120. Q and R are two designs for the same site, so at most one can be built.
>
| Project | Cash outlay | NPV on the sheet | IRR on the sheet |
| --- | --- | --- | --- |
| M | 70 | 36 | 24% |
| N | 60 | 23 | 19% |
| P | 60 | 22 | 18% |
| Q | 50 | 14 | 22% |
| R | 20 | 8 | 35% |
>
> M's sheet ignores that it uses a company-owned lot that could be sold today for 10. Which set do you fund?

> [!check]- Answer & Why  
> **Fund N + P: spend 120, NPV 45.**
>
> M's corrected NPV is $36-10=26$. Its cash outlay stays 70, because the forgone sale is not spending.
>
> The full sets are N + P (45), M + Q (40), N + Q (37), P + Q (36), M + R (34), N + R (31) and P + R (30).
>
> Without the correction, M + Q would show 50 and wrongly win. IRR order picks R + M, worth only 34.

> [!question] Problem 2: a new kind of limit  
> A software team has 10 engineer-months this quarter. Each NPV already includes all cash costs. X cannot be built without W.
>
| Work item | Engineer-months | NPV |
| --- | --- | --- |
| S | 6 | 90 |
| T | 5 | 70 |
| U | 5 | 65 |
| W (platform migration) | 2 | −10 |
| X | 2 | 50 |
>
> What should the team build, and where would ranking by ratio lead?

> [!check]- Answer & Why  
> **Build T + U: 10 months, NPV 135.**
>
> Bundle W with X: 4 months, NPV 40. Dropping W for its negative NPV would wrongly make X impossible.
>
> The scarce thing is now engineer time, so rank by NPV per engineer-month: S = 15, T = 14, U = 13, W + X = 10. Ratio order picks S, finds that T and U no longer fit, and adds W + X for 130.
>
> The full sets are S + WX (130), T + U (135), T + WX (110) and U + WX (105). The logic is the same as for money: whole items can leave gaps.

### Retention Anchors

**Decision triggers**

- "Approved projects cost more than the budget": compare sets.
- "Ranked by IRR": reject the ranking as a selection rule.
- "Ranked by PI": treat it as a first guess and check for gaps.
- "Depends on", "instead of" or "shares customers with": fix the sets before adding NPVs.

**Invariants**

- Maximise total NPV within the limit.
- Leftover money adds zero NPV; a value-destroying project adds less than zero.
- The ratio's denominator is whatever is scarce.

**Error traps**

- Funding down the IRR list until the money runs out.
- Choosing the set that spends the most instead of the set worth the most.
- Counting sunk cost in an outlay, or omitting an opportunity cost from NPV.
- Trusting a narrow win without checking the forecasts behind it.
