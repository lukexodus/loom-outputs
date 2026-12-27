## Store Economics and Same-Store Sales

### Advance Organizer

**Position.** "Choosing the Unit" (ch06.it01) set the unit of analysis. For a retail or restaurant chain, a key unit is **one store**.

**Prerequisite refresher.**

- ch06.it01: judge one unit using the costs attributable to it, and keep shared overhead separate.
- ch05.it04: operating leverage means fixed costs make profit change by a larger percentage than sales.

**Problem solved.** A chain can report fast sales growth while its older stores weaken and its new stores fail to earn back their cost. This unit answers three questions:

1. How much growth came from new stores, and how much from existing ones?
2. How long does one store take to repay the cash spent opening it?
3. What happens to sales, profit and cash when openings stop?

All money figures are in thousands. Companies are fictional. Interest and tax are ignored, so operating profit equals net profit.

> [!question] Entry Prediction  
> A chain had 10 stores last year and 15 this year. Total sales rose 30%.
>
> 1. Did the original 10 stores sell more, sell less, or is it impossible to tell?
> 2. A store reports a profit every year. Must it repay its opening cost quickly?

> [!check]- Answer & Why
>
> 1. **Impossible to tell.** Total sales mix two causes: a change at old stores and the addition of new ones. Five new stores can cover a fall at the other ten.
> 2. **No.** Yearly profit says the store's revenue exceeds that year's expenses. Repayment depends on how large the yearly cash return is compared with the cash spent up front.

---

### Concrete-to-Abstract Model

#### 1. The headline and the split

**Harbor Noodle** reports sales up 30%.

|  | Year 1 | Year 2 |
| --- | --- | --- |
| Original 10 stores | 10,000 | 9,500 |
| 5 stores opened at the start of Year 2 | 0 | 3,500 |
| **Total sales** | **10,000** | **13,000** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 300" width="100%" role="img" aria-label="Sales bridge from 10,000 in Year 1, minus 500 at existing stores, plus 3,500 from new stores, to 13,000 in Year 2" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Harbor Noodle sales bridge</title>  
<text x="280" y="18" text-anchor="middle" fill="currentColor" font-weight="bold">(svg_diagram) Sales bridge, Year 1 to Year 2</text>  
<line x1="30" y1="260" x2="530" y2="260" stroke="currentColor" />  
<rect x="55" y="100" width="80" height="160" fill="currentColor" fill-opacity="0.35" />  
<rect x="185" y="100" width="80" height="8" fill="`#c0392b`" />  
<rect x="315" y="52" width="80" height="56" fill="`#2e7d32`" />  
<rect x="445" y="52" width="80" height="208" fill="currentColor" fill-opacity="0.55" />  
<line x1="135" y1="100" x2="185" y2="100" stroke="currentColor" stroke-dasharray="4 3" />  
<line x1="265" y1="108" x2="315" y2="108" stroke="currentColor" stroke-dasharray="4 3" />  
<line x1="395" y1="52" x2="445" y2="52" stroke="currentColor" stroke-dasharray="4 3" />  
<text x="95" y="92" text-anchor="middle" fill="currentColor">10,000</text>  
<text x="225" y="92" text-anchor="middle" fill="currentColor">−500</text>  
<text x="355" y="44" text-anchor="middle" fill="currentColor">+3,500</text>  
<text x="485" y="44" text-anchor="middle" fill="currentColor">13,000</text>  
<text x="95" y="280" text-anchor="middle" fill="currentColor">Year 1</text>  
<text x="225" y="280" text-anchor="middle" fill="currentColor">Existing stores</text>  
<text x="355" y="280" text-anchor="middle" fill="currentColor">New stores</text>  
<text x="485" y="280" text-anchor="middle" fill="currentColor">Year 2</text>  
</svg>

**Same-store sales** (also "comparable sales" or "comps") is the percentage change in sales at only those stores that count in both periods. That group is called the **comparable base**.

$$
\text{Same-store sales change}=\frac{\text{base sales now}-\text{same stores' sales before}}{\text{same stores' sales before}}
$$

Harbor: $(9{,}500-10{,}000)/10{,}000=-5\%$.

**Invariant:**

$$
\text{Total change}=\text{change at base stores}+\text{change from stores outside the base}
$$

In percentage points of last year's total: $+30=-5+35$.

Accounting standards do not define same-store sales. Each company chooses how long a store must be open to enter the base, so read the definition before trusting or comparing the figure.

#### 2. Inside one store

**Store-level contribution**, or **four-wall contribution**, is what one store earns from costs and sales "inside its four walls": store sales minus every cost that exists because that store operates. This unit measures it before depreciation and before head office (the shared management team and systems).

| One mature Harbor store | Behavior | Amount |
| --- | --- | --- |
| Sales |  | 1,000 |
| Food (35% of sales) | variable | (350) |
| Card and delivery fees (3%) | variable | (30) |
| **Contribution margin** |  | **620** |
| Store staff | fixed in this range | (250) |
| Rent | fixed | (150) |
| Utilities and other store costs | fixed in this range | (70) |
| **Four-wall contribution** |  | **150** |
| Depreciation of the store fit-out | non-cash | (80) |
| **Store operating profit** |  | **70** |

Contribution margin subtracts only variable costs. Four-wall contribution also subtracts the store's own fixed costs. Neither one includes head office.

#### 3. The cost of opening, across three statements

The **build-out** is the spending that turns an empty unit into a working store: kitchen, counters, fittings. Like the delivery van in ch02.it05, it is capitalized (recorded as an asset) and then depreciated. **Pre-opening costs**, such as staff training before the doors open, are expensed immediately.

Per Harbor store: build-out 800, pre-opening costs 60, and opening inventory net of supplier credit 40.

```mermaid
flowchart TD
    O["Open one store: 900 cash committed"]
    O --> B["Build-out 800"]
    O --> P["Pre-opening 60"]
    O --> W["Net inventory 40"]
    B --> BS["Balance sheet: store asset +800"]
    B --> ICF["Investing cash flow: -800"]
    BS -->|"80 per year"| DEP["Income statement: depreciation"]
    DEP --> ADD["Operating cash flow: add back 80"]
    P --> EXP["Income statement: expense now"]
    W --> OCF["Operating cash flow: -40"]
    O --> R["Store trades: four-wall contribution"]
    R --> PB["Payback: cumulative contribution reaches 900"]
```

**New-store payback** is the time until a store's cumulative cash contribution equals the cash spent to open it. When the yearly contribution is constant:

$$
\text{Payback in years}=\frac{\text{total opening cash}}{\text{annual four-wall contribution}}
$$

When contribution changes from year to year, add it up year by year. New stores usually need a **ramp-up**, a stretch of lower sales while local customers discover them.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: diagnosing Harbor Noodle

**Step 1. Split the growth.** Same-store sales are −5% and new stores add 35 points.  
*Why:* this separates buying growth (more stores) from earning it (better stores).

**Step 2. Rebuild four-wall contribution.** The contribution margin ratio is 62%, and store fixed costs are 470.

| Store type | Sales | 62% margin | Less fixed | Four-wall |
| --- | --- | --- | --- | --- |
| Mature, Year 1 | 1,000 | 620 | 470 | 150 |
| Mature, Year 2 | 950 | 589 | 470 | 119 |
| New, first year | 700 | 434 | 470 | (36) |

A 5% sales fall cut mature-store contribution by 20.7%.  
*Why:* store-level operating leverage is $620/150\approx4.13$, and $4.13\times5\%\approx20.7\%$.

Chain four-wall contribution went from $10\times150=1{,}500$ to $10\times119+5\times(-36)=1{,}010$. **Sales rose 30% while store contribution fell by about 33%.**

**Step 3. Link the statements.**

| Year 2 income statement |  |
| --- | --- |
| Four-wall contribution | 1,010 |
| Head office | (600) |
| Pre-opening costs, 5 × 60 | (300) |
| Depreciation, 15 × 80 | (1,200) |
| **Net loss** | **(1,090)** |

| Year 2 cash-flow statement |  |
| --- | --- |
| Net loss | (1,090) |
| Add back depreciation | 1,200 |
| Increase in net inventory, 5 × 40 | (200) |
| **Operating cash flow** | **(90)** |
| Build-outs, 5 × 800 (investing) | (4,000) |
| **Free cash flow** | **(4,090)** |
| Borrowing (financing) | 4,200 |
| **Change in cash** | **+110** |

| Year 2 balance sheet changes |  |
| --- | --- |
| Cash | +110 |
| Store assets, 4,000 − 1,200 | +2,800 |
| Net inventory | +200 |
| **Total assets** | **+3,110** |
| Debt | +4,200 |
| Retained earnings | (1,090) |
| **Liabilities + equity** | **+3,110** |

*Why:* the cash balance rose only because of borrowing. It says nothing about the stores generating cash.

**Step 4. Compute payback for a new store.** Assume the plan works: contribution is −36 in year one, 88 in year two (sales of 900), then 150.

| End of year | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Cumulative cash | (900) | (936) | (848) | (698) | (548) | (398) | (248) | (98) | 52 |

Payback is $7+98/150\approx7.7$ years. The shortcut $900/150=6$ is too fast because it skips the ramp-up.

Now let mature sales keep falling 5% a year after year three. Yearly contribution runs 150, 119, 90, 62, 35, 10, then turns negative. The cumulative position never gets better than about −383. **The store has positive four-wall contribution for years and never repays.**

**Step 5. Stop the openings.** In Year 3, the original stores fall another 5% to 902.5 each, and the five newer stores ramp to 900 each. No build-outs occur. Assume no replacement spending on old equipment, which flatters cash.

|  | Year 2 | Year 3 |
| --- | --- | --- |
| Total sales | 13,000 | 13,525 |
| Total sales growth | +30% | +4.0% |
| Net profit (loss) | (1,090) | (464) |
| Free cash flow | (4,090) | +736 |

*Why:* growth slows because no new stores are added. Cash improves because build-outs stop. A loss remains because depreciation continues. Profit and cash are different measurements.

If all 15 stores then fall 5% in Year 4, total sales fall 5%.

**The definition trap.** Year 3 same-store sales depend on the entry rule:

| A store enters the base after | Base stores | Same-store sales |
| --- | --- | --- |
| 1 full year | all 15 | **+4.0%** |
| 2 full years | original 10 | **−5.0%** |

The first rule lets the ramp-up of young stores cover the decline of mature ones.

**Link to business fingerprints (ch05.it05).** A grocer-like chain may collect from customers before paying suppliers. Each opening then *supplies* working-capital cash instead of using 40. When openings stop, that extra source stops too, and it reverses if the store count shrinks.

#### Faded practice: Crumb & Co. bakery

| Sales | Year 1 | Year 2 |
| --- | --- | --- |
| Original 8 stores | 4,800 | 4,704 |
| 4 new stores | 0 | 1,536 |

One mature store: sales 600; ingredients 180; staff 180; rent 90; other store costs 30; depreciation 40; allocated head office 50.

Opening cash per store: build-out 400, pre-opening 60, net inventory 20. New-store contribution is 30 in year one, 90 in year two, then the mature amount.

> [!question] Complete the diagnosis
>
> 1. Total growth = 1,440 / 4,800 = 30%.
> 2. Same-store sales = ______
> 3. Points from new stores = ______
> 4. Mature four-wall contribution = ______
> 5. New-store payback = ______

> [!check]- Answer & Why  
> 2. $(4{,}704-4{,}800)/4{,}800=-2\%$. Only the original eight stores existed in both years.  
> 3. $1{,}536/4{,}800=32$ points. Check: $-2+32=30$.  
> 4. $600-180-180-90-30=120$. Depreciation is excluded because this measure tracks the store's cash-style return. Head office is shared, so it does not belong to one store.  
> 5. Opening cash is 480. Cumulative position: −450, −360, −240, −120, 0. Payback is **5 years**. The shortcut $480/120=4$ omits the ramp-up.

#### Misconception repair

| Misconception | Counterexample | Correct rule |
| --- | --- | --- |
| Rising total sales show existing stores are healthy. | Harbor: total +30%, same-store −5%. | Split growth before judging it. |
| A profitable store repays its build-out quickly. | Harbor's mature store earns 70 after depreciation, yet payback takes years and may never happen. | Compare cumulative cash contribution with all opening cash. |
| Net profit equals cash generated. | Year 3: loss of 464, free cash flow of +736. | Reconcile profit to cash and include investing. |
| Correct accounts make every headline metric reliable. | +4.0% and −5.0% come from the same store sales. | Check the metric's definition separately from the statements. |

#### Red flags to investigate

Each is a reason to look closer, not proof of wrongdoing.

- Total sales growth far above same-store sales.
- Store count rising while total four-wall contribution is flat or falling.
- A changed same-store definition between reports.
- Payback quoted from mature stores only, or without pre-opening costs and inventory.
- Build-outs repeatedly exceeding operating cash flow, with borrowing filling the gap.

---

### Exit Check (Production & Transfer)

> [!question] A. Causal explanation  
> Explain how a chain can grow total sales for years while each mature store weakens, and what becomes visible when openings stop.

> [!check]- Answer & Why  
> New stores add sales that did not exist in the prior period. If those additions exceed the losses at older stores, the total rises. Same-store sales remove the additions and expose the change in the base.
>
> When openings stop, that source of added sales disappears. Only the ramp-up of recent stores and the change at existing stores remain. Spending on build-outs also falls, so free cash flow can improve even as sales growth collapses. That improvement does not show that the stores got healthier.

> [!question] B. Novel application: Lumen Optical  
> Management reports "revenue up 42.5%, same-store sales up 3%, new stores pay back in 3 years."
>
| Sales | Year 1 | Year 2 |
| --- | --- | --- |
| 18 original stores still open | 15,000 | 15,450 |
| 2 original stores closed during Year 2 | 1,000 | 150 |
| 12 new stores | 0 | 7,200 |
| **Total** | **16,000** | **22,800** |
>
> Year 2: net profit 400, operating cash flow 1,900, investing cash flow (6,000), borrowing 4,000.
>
> Each new store needs 600 of opening cash. Its contribution is 40 in year one, 120 in year two, then 200.
>
> 1. Test the same-store claim.
> 2. Test the payback claim.
> 3. Can the company fund its expansion from operations?
> 4. Predict Year 3 with no openings, if the 18 surviving stores are flat and each new store sells 720.

> [!check]- Answer & Why
>
> 1. The +3% is $(15{,}450-15{,}000)/15{,}000$, which covers survivors only. Including all 20 original stores gives $(15{,}600-16{,}000)/16{,}000=-2.5\%$. Removing closed stores from the base leaves out the weakest performers. The reported figure answers "how did survivors do?", not "how did last year's estate do?"
> 2. Cumulative position: (600), (560), (440), (240), (40), +160. Payback is $4+40/200=4.2$ years, not 3. The claim of 3 equals $600/200$, which assumes mature performance from the first day.
> 3. No. Free cash flow is $1{,}900-6{,}000=-4{,}100$. Borrowing of 4,000 covers most of it and cash falls by 100. The 400 profit does not measure cash available for expansion.
> 4. Sales are $15{,}450+12\times720=24{,}090$, growth of about **5.7%** compared with 42.5%. Investing outflow should drop sharply, leaving only spending on existing stores. If operating cash flow holds near 1,900, free cash flow turns positive. That assumption needs checking against store contribution and working capital.

---

### Retention Anchors

**Core primitives**

- **Same-store sales:** sales change across a defined base present in both periods.
- **Four-wall contribution:** store sales minus the store's own variable and fixed operating costs, before depreciation and head office in this unit.
- **New-store payback:** time for cumulative contribution to recover all opening cash.

**Causal edges**

- More openings → higher total sales, whether or not old stores improve.
- Falling store sales + fixed store costs → a larger percentage fall in contribution.
- Opening stores → cash out now → depreciation expense over later years.
- Openings stop → slower sales growth and less build-out spending.

**Boundary conditions**

- Definitions vary. Check entry age and the treatment of closed, renovated, relocated and online sales.
- A new store can take customers from a nearby old one. Its sales are then not entirely new to the chain.
- Simple payback ignores what happens after recovery and treats later money as equal to money today. Compare it with the lease term and the time until the fit-out needs replacing.
- Under IFRS 16, many store rents appear as depreciation and interest instead of a rent expense. Deduct the cash rent when rebuilding four-wall contribution.
- Four-wall contribution is not chain profit. The stores together must still cover head office, replacement spending, interest and tax.
