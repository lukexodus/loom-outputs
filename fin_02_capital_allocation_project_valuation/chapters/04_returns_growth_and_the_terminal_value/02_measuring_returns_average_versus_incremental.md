## Measuring Returns: Average Versus Incremental

### Advance Organizer

**Goal.** From a short data table, you will compute two returns: what a company earns on **all** the money in its operations, and what it earned on the money it **added**. Then you will say whether a strong old business is hiding a weak new one.

**What you already have**

- *The Chain That Grew Itself Poorer:* more profit is not enough, because the money used to get it must earn at least its **required return** (what that money could earn elsewhere at similar risk).
- *Working Capital:* cash gets parked in unpaid customer bills and unsold stock, partly offset by bills the company has not yet paid its suppliers.
- *Reading the Operating Lines:* revenue minus operating costs gives operating profit, and taking tax off that gives **NOPAT** (after-tax operating profit).

**When to use this.** Use it whenever a business case, acquisition pitch or valuation says, in effect, "we earn high returns, so the new money will too."

#### A broken business case

Northgate Cold Storage runs refrigerated warehouses. Its 2022 board paper proposed spending $200m on expansion and said:

> "We earn 24% on our capital. The expansion will therefore add $48m of profit a year."

The spreadsheet behind it showed the project's value to one decimal place. But the 24% was not a result the spreadsheet had worked out. Someone had typed it in as an **assumption**. Extra decimals cannot make a borrowed assumption accurate.

> [!question] Entry Prediction  
> Before the expansion, Northgate earned $96m on $400m. After adding $200m, it earns $108m on $600m, which is 18%. The required return is 10%.
>
> Did the new $200m earn more than 10%? Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **No.** Profit rose by only $12m on $200m of new money, which is **6%**.
>
> The tempting answer is "yes, because 18% is above 10%". The 18% mixes the old $400m with the new $200m, so the strong old money covers for the weak new money.

### Conceptual Why + Worked Example

#### Northgate's data

A **balance sheet** is a dated list of what a company owns and owes. All figures are in $ millions.

| Balance sheet item | Start of 2022 | Start of 2025 |
| --- | --- | --- |
| Receivables (customers owe Northgate) | 60 | 100 |
| Inventory (packaging, spare parts) | 40 | 65 |
| Property and equipment, after depreciation | 350 | 520 |
| Cash not needed to run the business | 30 | 80 |
| Payables (Northgate owes suppliers) | 35 | 60 |
| Wages and taxes owed but not yet paid | 15 | 25 |
| Bank loan | 120 | 300 |

| Profit for the year | 2022 | 2025 |
| --- | --- | --- |
| Operating profit | 128 | 144 |
| Tax at 25% | 32 | 36 |
| **NOPAT** | **96** | **108** |

#### Step 1: Find the money tied up in operations

**Invested capital = operating assets − operating liabilities**

- **Operating assets** are things the business needs to do its work: receivables, inventory, property and equipment.
- **Operating liabilities** are amounts owed as a by-product of doing that work: unpaid suppliers, wages and taxes. They usually charge no interest.

|  | Start of 2022 | Start of 2025 |
| --- | --- | --- |
| Operating assets | 60 + 40 + 350 = 450 | 100 + 65 + 520 = 685 |
| Operating liabilities | 35 + 15 = 50 | 60 + 25 = 85 |
| **Invested capital** | **400** | **600** |

**Why subtract operating liabilities?** Suppliers and staff are already funding that slice, so investors do not have to.

**Why leave out the bank loan?** It tells you *who supplied* the money, not *what the operations tied up*.

**Why leave out spare cash?** Its interest is not part of operating profit. If it is not in the top of the ratio, it should not be in the bottom.

#### Step 2: Average ROIC

**Average ROIC** is the return on all the capital in the business, old and new together.

$$
\text{Average ROIC}=\frac{\text{NOPAT for the year}}{\text{invested capital at the start of the year}}
$$

- 2022: $96/400 = 24\%$
- 2025: $108/600 = 18\%$

We use start-of-year capital because that money was in place to earn the year's profit. Some analysts average the start and end figures instead. Pick one method and keep it.

#### Step 3: Incremental return on new capital

The **incremental return on new capital** is the extra profit divided by the extra capital. "Incremental" means *only the change*.

$$
\text{Incremental return}=\frac{\text{later NOPAT}-\text{earlier NOPAT}}{\text{later capital}-\text{earlier capital}}=\frac{108-96}{600-400}=\frac{12}{200}=6\%
$$

**Why subtract?** It removes what the business already had and isolates what changed. It is the same habit as your with-versus-without comparison, applied to past results. It is only a rough version, because "before" is not exactly the same as "without".

#### Step 4: Compare each return with the required 10%

| Measure | Return | Spread over 10% | Reading |
| --- | --- | --- | --- |
| Average ROIC, 2025 | 18% | +8 points | Looks healthy |
| Incremental return | 6% | −4 points | New money fell short |

The new $200m needed to earn $20m a year. It earned $12m, so it is **$8m a year short**.

#### See how the average hides it

In the picture, each block's **width** is capital and its **height** is return, so its **area** is profit. This assumes the old business still earns its original $96m.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 780 290" width="100%" role="img" aria-label="A wide tall block of legacy capital earning 24 percent beside a narrow short block of new capital earning 6 percent, below the 10 percent required return, while the average is 18 percent.">  
<title>Strong legacy capital hiding weak new capital (svg_diagram)</title>  
<text x="70" y="24" font-size="14" fill="currentColor">Height = return, width = capital (svg_diagram)</text>  
<rect x="70" y="48" width="400" height="192" fill="`#3b82f6`" fill-opacity="0.22" stroke="currentColor" />  
<rect x="470" y="192" width="200" height="48" fill="`#f59e0b`" fill-opacity="0.45" stroke="currentColor" />  
<line x1="70" y1="240" x2="670" y2="240" stroke="currentColor" />  
<line x1="70" y1="160" x2="670" y2="160" stroke="`#dc2626`" stroke-width="2" stroke-dasharray="7 5" />  
<line x1="70" y1="96" x2="670" y2="96" stroke="currentColor" stroke-width="2" stroke-dasharray="2 4" />  
<text x="678" y="164" font-size="13" fill="currentColor">required 10%</text>  
<text x="678" y="100" font-size="13" fill="currentColor">average 18%</text>  
<text x="270" y="132" font-size="14" text-anchor="middle" fill="currentColor">Legacy: 24%</text>  
<text x="570" y="183" font-size="14" text-anchor="middle" fill="currentColor">New: 6%</text>  
<text x="270" y="260" font-size="13" text-anchor="middle" fill="currentColor">400m old capital</text>  
<text x="570" y="260" font-size="13" text-anchor="middle" fill="currentColor">200m new capital</text>  
</svg>

The average is a **weighted average** of the two blocks, with capital as the weights:

$$
\frac{400}{600}\times 24\% + \frac{200}{600}\times 6\% = 16\% + 2\% = 18\%
$$

Two thirds of the weight sits on the excellent old business, so the average stays well above 10%.

#### The procedure at a glance

```mermaid
flowchart TD
    A["Balance sheets at two dates"] --> B["Operating assets minus operating liabilities"]
    P["Operating profit for two years"] --> N["Take off tax to get NOPAT"]
    B --> R["Average ROIC: NOPAT divided by capital"]
    N --> R
    B --> I["Incremental: change in NOPAT divided by change in capital"]
    N --> I
    R --> C{"Incremental below required return?"}
    I --> C
    C -->|Yes| F["Flag it and investigate the new money"]
    C -->|No| K["New money cleared the bar on this evidence"]
```

#### Why an old business can look better than it is

Depreciation lowers an asset's recorded value year after year. That shrinks the bottom of the ratio, even if the asset works as well as ever.

Take two warehouses that each cost $100m to build and each earn $8m of NOPAT:

| Warehouse | Recorded value now | Return on recorded value |
| --- | --- | --- |
| Old | 20 (after 80 of depreciation) | $8/20 = 40\%$ |
| New | 100 | $8/100 = 8\%$ |

The buildings earn the **same profit**. The old one's 40% does not show that you could spend $20m today and get another $8m a year.

It also ignores the **opportunity cost of an owned asset**. If the old warehouse could be sold for $90m after tax, keeping it ties up $90m of value, and $8/90$ is only about 8.9%.

### Faded Example

Bayview Clinics has a required return of **11%** and pays tax at 25%. Figures are in $ millions.

| Item | Year 1 | Year 4 |
| --- | --- | --- |
| Receivables (start of year) | 30 | 55 |
| Medical supplies in stock | 20 | 35 |
| Equipment, after depreciation | 180 | 290 |
| Spare cash | 25 | 10 |
| Payables | 20 | 40 |
| Wages owed | 10 | 20 |
| Bank loan | 90 | 150 |
| Operating profit (for the year) | 64 | 80 |

> [!question] Fill the blanks
>
| Step | Year 1 | Year 4 |
| --- | --- | --- |
| Operating assets | 30 + 20 + 180 = 230 | ____ |
| Operating liabilities | 20 + 10 = 30 | ____ |
| Invested capital | 200 | ____ |
| NOPAT | 64 × 0.75 = 48 | ____ |
| Average ROIC | 24% | ____ |
>
> Incremental return = ____ ÷ ____ = ____
>
> Verdict against 11%, including the yearly dollar gap: ____

> [!check]- Answer & Why
>
| Step | Year 4 |
| --- | --- |
| Operating assets | 55 + 35 + 290 = **380** |
| Operating liabilities | 40 + 20 = **60** |
| Invested capital | **320** |
| NOPAT | 80 × 0.75 = **60** |
| Average ROIC | 60 ÷ 320 = **18.75%** |
>
> **Incremental return** = (60 − 48) ÷ (320 − 200) = 12 ÷ 120 = **10%**.
>
> **Verdict:** the new money fell 1 point short. It needed 11% × 120 = 13.2 and earned 12, a gap of **$1.2m a year**.
>
> **Why it matters:** 10% sounds respectable, and 18.75% sounds excellent. Neither impression is the test. The test is the *incremental* return against the *required* return. A gap this small could easily reverse with better data, so treat it as a reason to investigate.

### Boundary Conditions & Failure Modes

The incremental calculation gives **all** of the profit change to the new capital. That is often wrong.

#### 1. The old business moved on its own

Northgate's $12m change could mean very different things:

| What happened to the old warehouses | Profit left for new money | Return on 200 |
| --- | --- | --- |
| Nothing changed | 12 | 6% |
| A price rise added 8 | 4 | 2% |
| A lost customer removed 10 | 22 | 11% |

Ask for the new sites' profit separately whenever you can.

#### 2. Other traps

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| New sites are still filling up | Capital is counted before profit fully arrives | Compare over several years and check the fill-up forecast |
| Capital barely changed, or fell | Dividing by a tiny or negative number gives wild results | Report the two changes and skip the ratio |
| Heavy depreciation on old assets | The *net* capital change can be far smaller than the new spending | Compare with the amount actually spent |
| A company was bought | Using the seller's recorded asset values leaves out the premium | Count the full price paid |
| Customers pay far in advance | Invested capital can be near zero or negative | Do not rely on ROIC |

For the depreciation trap: if Northgate spent $200m while its old assets were written down by $80m, capital rose by only $120m. The formula would report $12/120 = 10\%$ instead of 6%.

**One limit always applies.** Both measures describe the **past** using accounting profit. Neither is the internal rate of return of a project. The next proposal still needs its own incremental cash flows, discounted at its own required return.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: Kestrel Packaging  
> Tax is 25% and the required return is 9%. Figures are in $ millions.
>
| Item | Year 1 | Year 4 |
| --- | --- | --- |
| Receivables (start of year) | 70 | 120 |
| Inventory | 50 | 90 |
| Plant, after depreciation | 180 | 310 |
| Spare cash | 40 | 15 |
| Payables | 45 | 60 |
| Wages owed | 15 | 20 |
| Bank loan | 100 | 180 |
| Operating profit (for the year) | 80 | 112 |
>
> A director says: "Our return has dropped sharply, so the expansion destroyed value." Compute both returns and judge the claim.

> [!check]- Answer & Why
>
| Step | Year 1 | Year 4 |
| --- | --- | --- |
| Invested capital | 300 − 60 = 240 | 520 − 80 = 440 |
| NOPAT | 60 | 84 |
| Average ROIC | 25% | about 19.1% |
>
> **Incremental return** = (84 − 60) ÷ (440 − 240) = 24 ÷ 200 = **12%**.
>
> **The claim is not supported.** New money earned 3 points *above* the 9% required, about $6m a year more than the $18m it needed.
>
> **Why the average fell:** money earning 12% was blended with money earning 25%. A falling average can come from a perfectly good investment. Refusing it just to protect the 25% would give up value.
>
> **Still check** whether the old business changed on its own. Spare cash and the bank loan do not belong in the calculation.

> [!question] Transfer: Two toll roads  
> A **concession** is a contract to run an asset, such as a road, and collect its fees for a fixed number of years.
>
> - A company's old concession, Road A, has a recorded value of $100m after depreciation and earns $30m NOPAT a year. It could be sold today for $400m after tax.
> - The company bought Road B's concession for $500m. The seller had recorded its assets at $300m. Road B earns $35m NOPAT a year.
> - The required return is 9%. Neither road has operating liabilities.
>
> An adviser says: "Road B earns 11.7% on its assets and the group earns 10.8%. Both beat 9%."
>
> Is the adviser right? What would you need to see before giving a final verdict?

> [!check]- Answer & Why  
> **Road B:** the adviser used $35/300 = 11.7\%$, which drops the $200m premium. The company actually paid $500m, so the return is $35/500 = 7\%$. That is **below 9%**, and $10m a year short of the $45m needed.
>
> **Group:** $65/600 = 10.8\%$ is correct arithmetic but the wrong test. Road A's $30/100 = 30\%$ is covering for Road B.
>
> **Road A:** measured against what it could be sold for, it earns $30/400 = 7.5\%$. The 30% reflects a written-down record more than it reflects what the road's current value earns.
>
> **Before a final verdict:** one year's ratio cannot settle it. Road B's traffic may still be building, and the concession has an end date. You need cash flows for every remaining year, the traffic forecast behind them, and any promised synergies (extra gains from owning both roads), all discounted at the required return.
>
> **Proper conclusion:** the adviser's evidence does not justify the $500m price. The 7% is a warning to investigate, not a full valuation.

### Retention Anchors

**Decision triggers**

- "We earn X%, so the new project will too." → Compute the incremental return.
- A very high return on old assets → Check how much depreciation has shrunk the recorded value, and what the asset could be sold for.
- An acquisition return quoted "on assets" → Check that the full price paid is counted.

**Invariants**

- Invested capital = operating assets − operating liabilities.
- Average ROIC = NOPAT ÷ invested capital.
- Incremental return = change in NOPAT ÷ change in invested capital.
- Compare the incremental return with the **required return**, not with the old average.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "The company ROIC is high, so the next investment is safe." | An average says little about the newest money. |
| "A 40% return on an old asset proves superior economics." | A small recorded value can produce a large percentage. |
| "ROIC fell, so value was destroyed." | Check whether the new money still cleared its required return. |
| Including debt or spare cash in invested capital | Keep operating items only. |
| Treating 6.00% as a precise fact | It depends on which profit you credit to the new money. |
