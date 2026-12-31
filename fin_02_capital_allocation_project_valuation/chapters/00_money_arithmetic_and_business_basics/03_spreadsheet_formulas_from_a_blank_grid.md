## Spreadsheet Formulas From a Blank Grid

### Advance Organizer

**Goal.** Starting from an empty spreadsheet, you will build a schedule covering several years that updates correctly when you change one input cell.

**What you need already.**

- **Compounding and annualized growth:** each year's multiplier `(1 + rate)` acts on the previous year's result, and the annualized rate is `(end / start)^(1 / years) − 1`.
- **Reading a simple table:** find a value where a row and a column meet.

**When to use this.** Use it whenever the same calculation repeats across years, or whenever someone may ask, "What if that number were different?"

**Four terms before you start:**

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Cell** | One box in the grid, named by column letter then row number | `B2` is column B, row 2 |
| **Cell reference** | A cell's name used inside a calculation | `B2` means "whatever is in B2 now" |
| **Formula** | An entry starting with `=` that the spreadsheet calculates | `=B1*2` |
| **Input** | A number you type in because someone might want to change it | a growth rate of 10% |

> [!question] Entry Prediction  
> Cell `B2` holds a growth rate of `10%`. Cell `B6` holds `4.0` (million vehicle trips on a toll road this year). Two analysts write next year's figure in `B7`:
>
> - Analyst P: `=B6*(1+B2)`
> - Analyst Q: `=B6*1.10`
>
> 1. Both cells show `4.4`. Someone changes `B2` to `5%`. What does each cell show now?
> 2. Analyst P copies `B7` one row down into `B8`. Cell `B3` happens to hold `5.0`, the road's capacity. What will `B8` calculate?

> [!check]- Answer & Why
>
> 1. P shows **4.2**. Q still shows **4.4**. Q's formula never looks at `B2`, so changing `B2` cannot reach it. A typed number and a linked input give the same answer only until the input changes.
> 2. `B8` becomes `=B7*(1+B3)`, which is `4.4 × (1 + 5.0) = 26.4`. Copying moved *both* references down one row, including the one that should have stayed on the growth rate. No error message appears.

### Conceptual Why + Worked Example

#### The task

A toll road carries 4.0 million trips this year (Year 0). Trips wanted are expected to grow 10% a year. The road can carry at most 5.0 million a year. Build Years 1 to 4.

The method has five moves: **label, enter inputs, write one row, copy it down, then change an input to test it.**

#### Move 1 and 2: Label, then put every input in its own cell

|  | A | B |
| --- | --- | --- |
| **1** | Start trips, Year 0 (millions) | `4.0` |
| **2** | Yearly growth | `10%` |
| **3** | Road capacity (millions) | `5.0` |

Typing `10%` stores the value `0.10`.

**Why separate them?** Each changeable number then lives in exactly one place. You change it once, and every formula that refers to it follows. This is what **keeping inputs apart from calculations** means.

#### Move 3: Write the headers and one year of formulas

Put headers in row 5: `Year`, `Demand`, `Served`, `Turned away`, `Status`.

Row 6 is Year 0:

| Cell | Entry | Why |
| --- | --- | --- |
| `A6` | `0` | The starting point of the year count |
| `B6` | `=B1` | Link to the input instead of retyping 4.0 |
| `C6` | `=MIN(B6,$B$3)` | Trips served cannot exceed capacity |

Row 7 is Year 1:

| Cell | Entry | Why |
| --- | --- | --- |
| `A7` | `=A6+1` | One year after the row above |
| `B7` | `=B6*(1+$B$2)` | Last year's demand times the growth multiplier |
| `C7` | `=MIN(B7,$B$3)` | **MIN** returns the smaller value, so it acts as a ceiling |
| `D7` | `=MAX(B7-$B$3,0)` | **MAX** returns the larger value, so the result never drops below zero |
| `E7` | `=IF(B7>$B$3,"FULL","OK")` | **IF** reads as: test, result if true, result if false |

The `1` in `(1+$B$2)` and the `0` in `MAX` are fine to type. They are part of how the arithmetic is defined, and nobody would change them to ask a "what if" question.

#### What the `$` signs do

A **relative reference** such as `B6` means a position, "the cell one row up." When you copy the formula, it moves with you. An **absolute reference** such as `$B$2` is pinned and always means that exact cell.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 330" width="100%" role="img" aria-label="Copying a formula down with a relative input reference reads the wrong cell; a locked reference keeps reading the growth rate">  
<title>Relative versus locked input reference (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="330" rx="8" fill="`#ffffff`" />  
<g font-family="monospace" font-size="13" fill="`#111111`">  
<text x="175" y="28" text-anchor="middle" font-weight="bold">Relative: B2 slides to B3</text>  
<text x="535" y="28" text-anchor="middle" font-weight="bold">Locked: $B$2 stays put</text>  
<g fill="`#fff3cd`" stroke="`#8a6d3b`">  
<rect x="60" y="55" width="230" height="32" /><rect x="60" y="95" width="230" height="32" />  
<rect x="420" y="55" width="230" height="32" /><rect x="420" y="95" width="230" height="32" />  
</g>  
<g fill="`#eef3fb`" stroke="`#4a6fa5`">  
<rect x="60" y="175" width="230" height="32" /><rect x="60" y="215" width="230" height="32" /><rect x="60" y="255" width="230" height="32" />  
<rect x="420" y="175" width="230" height="32" /><rect x="420" y="215" width="230" height="32" /><rect x="420" y="255" width="230" height="32" />  
</g>  
<text x="70" y="76">B2 growth 10%</text><text x="70" y="116">B3 capacity 5.0</text>  
<text x="430" y="76">B2 growth 10%</text><text x="430" y="116">B3 capacity 5.0</text>  
<text x="70" y="196">B6 4.0</text><text x="70" y="236">B7 =B6*(1+B2) 4.4</text><text x="70" y="276">B8 =B7*(1+B3) 26.4</text>  
<text x="430" y="196">B6 4.0</text><text x="430" y="236">B7 =B6*(1+$B$2) 4.4</text><text x="430" y="276">B8 =B7*(1+$B$2) 4.84</text>  
<text x="360" y="315" text-anchor="middle">Arrows point to the cell each formula reads.</text>  
</g>  
<g fill="none" stroke-width="2">  
<path d="M60,231 C35,231 35,191 60,191" stroke="`#555555`" marker-end="url(#ag)" />  
<path d="M60,271 C35,271 35,233 60,233" stroke="`#555555`" marker-end="url(#ag)" />  
<path d="M290,231 C320,231 320,71 290,71" stroke="`#2e7d32`" marker-end="url(#an)" />  
<path d="M290,271 C355,271 355,111 290,111" stroke="`#c62828`" marker-end="url(#ar)" />  
<path d="M420,231 C395,231 395,191 420,191" stroke="`#555555`" marker-end="url(#ag)" />  
<path d="M420,271 C395,271 395,233 420,233" stroke="`#555555`" marker-end="url(#ag)" />  
<path d="M650,231 C680,231 680,76 650,76" stroke="`#2e7d32`" marker-end="url(#an)" />  
<path d="M650,271 C715,271 715,64 650,64" stroke="`#2e7d32`" marker-end="url(#an)" />  
</g>  
</svg>

The `$` locks whatever comes right after it:

| Written | Column when copied sideways | Row when copied down |
| --- | --- | --- |
| `B2` | moves | moves |
| `$B$2` | locked | locked |
| `B$2` | moves | locked |
| `$B2` | locked | moves |

In Excel on Windows, pressing F4 while typing a reference cycles through these.

#### Move 4: Copy the row down, then add totals

Select `A7:E7` (the colon means "from this cell through that cell"). Drag the small square at the bottom-right corner of the selection down to row 10.

| Year | Demand | Served | Turned away | Status |
| --- | --- | --- | --- | --- |
| 0 | 4.0 | 4.0 |  |  |
| 1 | 4.4 | 4.4 | 0 | OK |
| 2 | 4.84 | 4.84 | 0 | OK |
| 3 | 5.324 | 5.0 | 0.324 | FULL |
| 4 | 5.8564 | 5.0 | 0.8564 | FULL |
| **Total, Years 1–4** | **20.4204** | **19.24** | **1.1804** |  |

- `B11`: `=SUM(B7:B10)`. **SUM** adds every number in the range. Copy it across to `C11` and `D11`.
- `B12`: `=(C10/C6)^(1/A10)-1`, shown as a percentage. It gives **5.74%**.

**Why `B12` matters.** Demand compounds at 10%, but *served* trips grow at only 5.74% a year, because the ceiling cuts off Years 3 and 4. Quoting "10% growth" for traffic the road can actually carry would overstate it.

**Check the totals:** demand minus turned away is `20.4204 − 1.1804 = 19.24`, which matches served.

#### Move 5: Change an input and watch

```mermaid
flowchart LR
    subgraph INPUTS["Inputs (typed)"]
        S["B1 start trips"]
        G["B2 growth"]
        C["B3 capacity"]
    end
    subgraph CALC["Calculations (formulas)"]
        D["Demand"]
        V["Served"]
        T["Turned away"]
        F["Status"]
        SUMS["Totals"]
        R["Annualized served growth"]
    end
    S --> D
    G --> D
    D --> V
    C --> V
    D --> T
    C --> T
    D --> F
    C --> F
    D --> SUMS
    V --> SUMS
    T --> SUMS
    V --> R
```

Change only `B2` to `5%`:

| Result | At 10% | At 5% |
| --- | --- | --- |
| Year 4 demand | 5.8564 | 4.862025 |
| Year 4 status | FULL | OK |
| Total served | 19.24 | 18.102525 |
| Total turned away | 1.1804 | 0 |
| Annualized served growth | 5.74% | 5.00% |

One edit changed every dependent result. That is the test your grid must pass.

### Faded Example

A reserve fund starts with 100,000 pesos, earns 5% a year, and receives a 20,000 peso deposit at the end of each year. The target is 180,000 pesos.

|  | A | B |
| --- | --- | --- |
| **1** | Starting balance | `100000` |
| **2** | Yearly rate | `5%` |
| **3** | Yearly deposit | `20000` |
| **4** | Target | `180000` |

Row 6 holds the headers `Year`, `Balance`, `Shortfall`, `Status`. Row 7 is Year 0, with `A7` as `0` and `B7` as `=B1`. Rows 8 to 10 are Years 1 to 3, and `A8` is `=A7+1`.

> [!question] Fill the gaps
>
> 1. Add the `$` signs this formula needs in `B8`: `=B7*(1+B2)+B3`
> 2. Write `C8`: the amount still missing from the target, never below zero.
> 3. Write `D8`: show `MET` when the balance reaches the target, otherwise `SHORT`.
> 4. Write `B12`: the smallest shortfall across Years 1 to 3.
> 5. After copying row 8 down to row 10, you change `B3` to `22000`. What happens to Year 3?

> [!check]- Answer & Why
>
> 1. `=B7*(1+$B$2)+$B$3`. The previous balance must move down with each row. The rate and deposit must stay pinned.
> 2. `=MAX($B$4-B8,0)`. MAX stops a surplus from showing as a negative shortfall.
> 3. `=IF(B8>=$B$4,"MET","SHORT")`. Use `>=` because landing exactly on the target counts as meeting it.
> 4. `=MIN(C8:C10)`, which gives **1,187.50**.
>
| Year | Balance (deposit 20,000) | Shortfall | Balance (deposit 22,000) | Shortfall |
| --- | --- | --- | --- | --- |
| 1 | 125,000 | 55,000 | 127,000 | 53,000 |
| 2 | 151,250 | 28,750 | 155,350 | 24,650 |
| 3 | 178,812.50 | 1,187.50 | 185,117.50 | 0 |
>
> 5. Year 3 flips from `SHORT` to `MET`, and `B12` drops to 0.

### Boundary Conditions & Failure Modes

#### One hidden number can reverse a conclusion

Suppose every demand formula in the toll road grid is linked except Year 3, where someone typed `=B8*1.10`. At 10% growth, nothing looks wrong. Now change `B2` to `5%`:

| Year | Correct grid | Grid with one typed `1.10` |
| --- | --- | --- |
| 1 | 4.2 | 4.2 |
| 2 | 4.41 | 4.41 |
| 3 | 4.6305 | 4.851 |
| 4 | 4.862025 (**OK**) | 5.09355 (**FULL**) |

The broken grid says the road fills up, but it does not. **A partly linked model is especially risky**, because enough numbers move to make it look alive.

#### Other ways the grid fails

| Failure | What you see | Guard |
| --- | --- | --- |
| Missing `$` on an input, then copied down | `26.4`, then `26.4` again, then `#VALUE!` once the formula reaches a header | Click the last copied cell and check what it reads |
| `SUM(C7:C9)` instead of `SUM(C7:C10)` | `14.24` instead of `19.24`, with no warning | Check the first and last cell of each range |
| A number stored as text | `SUM` silently skips it | Re-enter it as a plain number |
| An empty input cell | Arithmetic treats it as zero | Label inputs and check that each is filled |
| `MAX` used where a ceiling was meant | Served trips *exceed* capacity | Ceiling uses `MIN`, floor uses `MAX` |
| A formula that depends on its own cell | A circular reference warning | Make each year read the *previous* year |

A range that stops short has happened in published work. In 2013, researchers rechecking an economics study by Carmen Reinhart and Kenneth Rogoff found a spreadsheet formula that left five countries out. It was not the largest problem they raised, but it was easy to miss by looking only at results.

**What this procedure does not do.** A correctly linked grid does the arithmetic you asked for. It cannot tell you whether 10% growth is a sensible number to put in `B2`.

**A quick audit.** In Excel and Google Sheets, Ctrl + `(often the key above Tab) toggles a view of formulas instead of results. Scan for typed numbers that someone might want to change. Some regional settings also separate function parts with`;`instead of`,`.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: A grid from blank  
> A ferry carries 50,000 passengers in Year 0. Traffic is expected to change by −20% a year. The operator has a **minimum-traffic guarantee**: it is credited with at least 30,000 passengers in any year, even if fewer travel.
>
> Using a blank grid, write the inputs and the formulas for Years 1 to 3 showing forecast passengers, credited passengers, the top-up (credited minus forecast), a flag, and totals. Then give the three totals at −20%, and again at −30%.

> [!check]- Answer & Why  
> **Inputs:** `B1` = `50000`, `B2` = `-20%`, `B3` = `30000`. Put headers in row 5.
>
| Cell | Entry |
| --- | --- |
| `A6`, `B6` | `0`, `=B1` |
| `A7` | `=A6+1` |
| `B7` | `=B6*(1+$B$2)` |
| `C7` | `=MAX(B7,$B$3)` |
| `D7` | `=C7-B7` |
| `E7` | `=IF(B7<$B$3,"TOP-UP","OK")` |
| `B10` (copy to `C10`, `D10`) | `=SUM(B7:B9)` |
>
> Copy `A7:E7` down to row 9.
>
| Total, Years 1–3 | At −20% | At −30% |
| --- | --- | --- |
| Forecast | 97,600 | 76,650 |
| Credited | 102,000 | 95,000 |
| Top-up | 4,400 | 18,350 |
>
> **Why:** a minimum is a floor, so it uses `MAX`. A negative rate still works in `(1 + rate)`, giving a multiplier of 0.8 or 0.7. A worse decline makes the top-up much larger, so whoever promised the floor still carries part of the traffic risk.

> [!question] Problem 2: Transfer to a two-way grid  
> Cell `B1` holds a starting amount of `1000`. Cells `B3`, `C3`, `D3` hold rates of `5%`, `10%`, `15%`. Cells `A4`, `A5`, `A6` hold `1`, `2`, `3` years.
>
> Write **one** formula in `B4` that can be copied across and down to fill all nine cells with the compounded amount. What will `D6` contain and show? Then write a formula that recovers the annual rate from `D6`.

> [!check]- Answer & Why  
> `B4`: `=$B$1*(1+B$3)^$A4`
>
> - `$B$1` is fully locked, because there is only one starting amount.
> - `B$3` locks the row, because rates always sit in row 3 but the column must change.
> - `$A4` locks the column, because years always sit in column A but the row must change.
>
> `D6` contains `=$B$1*(1+D$3)^$A6` and shows `1000 × 1.15³ = 1520.875`.
>
> To recover the rate: `=(D6/$B$1)^(1/A6)-1`, which returns **15%**. It reverses the compounding, so it is also a check on your grid.

### Retention Anchors

**Decision triggers**

- "Could someone change this number?" If so, give it its own input cell.
- "Should this reference move when copied?" If not, lock it with `$`.
- "Is this a ceiling or a floor?" Use `MIN` for a ceiling and `MAX` for a floor.
- "Does the result depend on a condition?" Use `IF`.

**Invariants**

- Each input is typed once.
- The formula pattern is the same in every year of a column.
- Changing an input updates every result that depends on it.

**Error traps**

- A matching answer today does not prove a formula is linked. Change the input to find out.
- A missing error message does not prove the references are right.
- After copying, inspect the **last** row, and check where every `SUM` range ends.
