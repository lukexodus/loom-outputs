## Valuing a Stream of Cash

### Advance Organizer

**Goal.** Starting from a blank sheet, you will turn several future payments into one amount in today's money and compare it with the asking price.

**Where this starts.** A seller shows you this calculation:

| Item | Amount |
| --- | --- |
| Price you pay today | $1,000 |
| Cash you receive at the end of each of the next 4 years | $300 |
| Seller's total: $4 \times 300$ | $1,200 |
| Seller's claimed gain | $200 |

The multiplication is correct and the conclusion is wrong. This unit shows where it breaks.

**Refreshers.**

- **A dollar later is worth less:** money you hold today can earn a return elsewhere, so you divide a later amount by the growth multiplier $(1 + \text{rate})$ once for each year of waiting.
- **Spreadsheet formulas:** a formula starts with `=` and refers to cells, and a `$` sign keeps a reference fixed when you copy the formula down.

**When this applies.** Use it when you know how much cash arrives, when it arrives, what return you could earn elsewhere (the **required return**) and what price is being asked.

> [!question] Entry Prediction  
> You could earn 10% a year elsewhere. Is the seller's stream worth more or less than $1,000 today? Which step in the seller's calculation fails?

> [!check]- Answer & Why  
> It is worth **less**, about $951. The failing step is $4 \times 300$. It adds dollars that arrive on four different dates as if they all arrived today. Each payment must first be moved back to today, and each one shrinks by a different amount because each waits a different length of time.

### Conceptual Why + Worked Example

#### Step 1: Put every amount on a timeline

A **cash-flow timeline** is a line marked in years, showing each amount at the date it moves. **Year 0** means today. Money you receive is positive, and money you pay out is negative. This unit assumes each yearly amount arrives at the **end** of its year, unless a case says otherwise.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 300" width="100%" role="img" aria-label="Cash-flow timeline (svg_diagram): 1,000 paid at year 0 and 300 received at the end of years 1 to 4, each discounted back to today" font-family="sans-serif" font-size="14" fill="currentColor">  
<title>Cash-flow timeline (svg_diagram)</title>  
<text x="360" y="20" text-anchor="middle" font-weight="bold">Cash-flow timeline (svg_diagram)</text>  
<line x1="60" y1="120" x2="680" y2="120" stroke="currentColor" stroke-width="2" />  
<line x1="80" y1="120" x2="80" y2="180" stroke="currentColor" stroke-width="3" />  
<polygon points="80,190 73,176 87,176" />  
<text x="80" y="210" text-anchor="middle">−1,000 (price)</text>  
<g stroke="currentColor" stroke-width="3">  
<line x1="220" y1="120" x2="220" y2="70" />  
<line x1="360" y1="120" x2="360" y2="70" />  
<line x1="500" y1="120" x2="500" y2="70" />  
<line x1="640" y1="120" x2="640" y2="70" />  
</g>  
<polygon points="220,60 213,74 227,74" />  
<polygon points="360,60 353,74 367,74" />  
<polygon points="500,60 493,74 507,74" />  
<polygon points="640,60 633,74 647,74" />  
<g text-anchor="middle">  
<text x="220" y="50">+300</text>  
<text x="360" y="50">+300</text>  
<text x="500" y="50">+300</text>  
<text x="640" y="50">+300</text>  
<text x="105" y="140">Year 0</text>  
<text x="220" y="140">Year 1</text>  
<text x="360" y="140">Year 2</text>  
<text x="500" y="140">Year 3</text>  
<text x="640" y="140">Year 4</text>  
<text x="220" y="170">× 0.909</text>  
<text x="360" y="170">× 0.826</text>  
<text x="500" y="170">× 0.751</text>  
<text x="640" y="170">× 0.683</text>  
<text x="220" y="192">= 272.73</text>  
<text x="360" y="192">= 247.93</text>  
<text x="500" y="192">= 225.39</text>  
<text x="640" y="192">= 204.90</text>  
</g>  
<line x1="660" y1="240" x2="175" y2="240" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<polygon points="163,240 177,233 177,247" />  
<text x="420" y="264" text-anchor="middle">Bring each payment back to today, then add: 950.96</text>  
</svg>

#### Step 2: Give each year its own discount factor

The **year-by-year discount factor** is today's value of $1 that arrives in a particular year. With required return $r$ and year number $t$:

$$
\text{discount factor}_t = \frac{1}{(1+r)^t}
$$

At 10%, the year-3 factor is $1 / 1.10^3 = 0.751315$. So $300 arriving in year 3 is worth $300 \times 0.751315 = 225.39$ today. You can check this forwards: $225.39 \times 1.10^3 = 300$.

#### Step 3: Add, then compare with the price

The **value** of the stream is the sum of the discounted amounts. Writing $C_1$ for the cash in year 1, $C_2$ for year 2, and so on up to the last year $n$:

$$
V = \frac{C_1}{(1+r)^1} + \frac{C_2}{(1+r)^2} + \dots + \frac{C_n}{(1+r)^n}
$$

**Value minus price** is called **net present value (NPV)**:

$$
\text{NPV} = V - \text{price paid today}
$$

The whole method is called **discounted cash flow (DCF)**.

#### Worked example: build it from a blank sheet

**1. Type the inputs**, apart from the calculations. Each cell in this table holds a typed number or a label.

|  | A | B |
| --- | --- | --- |
| 1 | Required return | 10% |
| 2 | Asking price | 1000 |
| 4 | Year | Cash |
| 5 | 1 | 300 |
| 6 | 2 | 300 |
| 7 | 3 | 300 |
| 8 | 4 | 300 |

**2. Write the formula chain.** Put the headings `Discount factor` in C4 and `Present value` in D4.

| Cell | Formula | Why it is written this way |
| --- | --- | --- |
| C5, filled down to C8 | `=1/(1+$B$1)^A5` | `$B$1` stays fixed because one rate serves all years. `A5` moves because each row waits a different number of years. |
| D5, filled down to D8 | `=B5*C5` | Each row's cash meets its own factor. Both references move. |
| B10 (value today) | `=SUM(D5:D8)` | Amounts can be added now that all are in today's money. |
| B11 (value minus price) | `=B10-B2` | The price is already in today's money, so it is not discounted. |
| B12 (verdict) | `=IF(B11>0,"Above price",IF(B11<0,"Below price","Equal"))` | Turns the sign of B11 into words. |

**3. Read the result.**

| Year | Cash | Discount factor | Present value |
| --- | --- | --- | --- |
| 1 | 300 | 0.909091 | 272.73 |
| 2 | 300 | 0.826446 | 247.93 |
| 3 | 300 | 0.751315 | 225.39 |
| 4 | 300 | 0.683013 | 204.90 |
| **Total** | **1,200** |  | **950.96** |

$$
\text{NPV} = 950.96 - 1000 = -49.04
$$

The stream is worth $49.04 less than the asking price. (The rounded rows add to 950.95. The sheet keeps all the decimals and shows 950.96, so round only what you display.)

The formulas connect like this. Notice that the price enters only at the last step: changing it changes NPV but leaves the value alone.

```mermaid
flowchart LR
  R["Input B1: required return"] --> F["C5:C8 discount factors"]
  Y["Input A5:A8: year numbers"] --> F
  F --> D["D5:D8 present values"]
  C["Input B5:B8: cash"] --> D
  D --> V["B10: value today"]
  V --> N["B11: value minus price"]
  P["Input B2: asking price"] --> N
```

#### Why the seller's "$200 gain" is false

Suppose you put money in your 10% alternative and withdraw $300 at the end of each year. Compare starting with $950.96 and starting with $1,000.

| Year | Start with 950.96: grow 10%, take 300 | Start with 1,000: grow 10%, take 300 |
| --- | --- | --- |
| 1 | 746.06 | 800.00 |
| 2 | 520.66 | 580.00 |
| 3 | 272.73 | 338.00 |
| 4 | 0.00 | **71.80** |

About $950.96 is enough to produce the seller's four payments exactly. That is what "worth $950.96" means. If you keep your $1,000 in the alternative, you can take the same four payments and still have $71.80 left. Buying from the seller gives up that $71.80, which is $49.04 in today's money.

### Faded Example

A food stall is for sale at $1,800. It will pay $600, $900 and $1,000 at the ends of years 1, 2 and 3. Your required return is 12%. The inputs are in B1, B2 and A5:B7.

> [!question] Fill in blanks ① to ⑧
>
| Row | Cash | C: discount factor | D: present value |
| --- | --- | --- | --- |
| 5 (year 1) | 600 | `=1/(1+$B$1)^A5` → 0.892857 | `=B5*C5` → 535.71 |
| 6 (year 2) | 900 | formula ① → value ② | `=B6*C6` → value ③ |
| 7 (year 3) | 1,000 | formula ④ → 0.711780 | formula ⑤ → value ⑥ |
>
> - B10, value today: formula and result ⑦
> - B11, value minus price: formula and result ⑧
>
> Then explain what would go wrong if C5 had been typed as `=1/(1+B1)^A5` and filled down.

> [!check]- Answer & Why
>
> 1. ① `=1/(1+$B$1)^A6`: the rate stays fixed and the year moves down one row.
> 2. ② $1/1.12^2 = 0.797194$: two years of waiting means dividing by 1.12 twice.
> 3. ③ $900 \times 0.797194 = 717.47$
> 4. ④ `=1/(1+$B$1)^A7`
> 5. ⑤ `=B7*C7`
> 6. ⑥ $1000 \times 0.711780 = 711.78$
> 7. ⑦ `=SUM(D5:D7)` = **1,964.97**
> 8. ⑧ `=B10-B2` = $1964.97 - 1800 =$ **+164.97**. The stream is worth more than the price.
>
> **The missing `$` signs:** C6 would become `=1/(1+B2)^A6`. B2 is the asking price, so the sheet would treat 1800 as the rate and produce a factor close to zero. C7 would use the empty cell B3 as the rate, giving a factor of 1, so year 3 would not be discounted at all. Neither mistake shows an error message.

### Boundary Conditions & Failure Modes

The method stays the same in these cases, but the sheet needs care.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A payment arrives today | Discounting it as year 1 shrinks it wrongly | Give it year 0. Its factor is $1/(1+r)^0 = 1$. |
| A year has no cash | Deleting the row and renumbering moves later cash earlier | Keep the row, enter 0 and keep the true year numbers. |
| You must pay money out in a later year | Leaving it out overstates value | Enter it as a negative amount and discount it like any other. |
| Cash arrives monthly | A yearly rate applied per month discounts far too heavily | Use a monthly rate: $1.10^{1/12} - 1 \approx 0.797\%$, with months numbered 1, 2, 3 and so on. |
| The cash is uncertain | A single hopeful figure hides the bad cases | Use the scenario-weighted cash for each year, then discount. |

**A built-in function trap.** Excel's `NPV` function returns the value of the cash range, **without** subtracting the price. It treats the first cell in the range as arriving one year from now, so a year-0 price must stay outside it. It also skips empty cells, which pulls later payments earlier. Building the chain yourself keeps each of these choices visible.

**What the arithmetic cannot do.** A result shown to the cent is exact arithmetic on the numbers you typed. The formulas cannot tell whether the stall will really pay $900 in year 2, or whether 12% is a suitable return for something this risky.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> A print shop is offered to you for $5,800. It will pay $2,000, $2,000 and $2,500 at the ends of years 1, 2 and 3. Your required return is 9%.
>
> Starting from a blank sheet, write the layout and every formula. Give the value, the value minus price and your verdict. Then reply to a colleague who says, "We pay 5,800 and get 6,500, so we make 700."

> [!check]- Answer & Why  
> **Inputs:** B1 = 9%, B2 = 5800, A5:A7 = 1, 2, 3, B5:B7 = 2000, 2000, 2500.
>
> **Formulas:** C5 `=1/(1+$B$1)^A5` and D5 `=B5*C5`, both filled to row 7. B10 `=SUM(D5:D7)`. B11 `=B10-B2`.
>
| Year | Factor | Present value |
| --- | --- | --- |
| 1 | 0.917431 | 1,834.86 |
| 2 | 0.841680 | 1,683.36 |
| 3 | 0.772183 | 1,930.46 |
| **Total** |  | **5,448.68** |
>
> NPV $= 5448.68 - 5800 = -351.32$. Do not buy at this price.
>
> **Reply to the colleague:** the $6,500 is spread over three future dates, while the $5,800 leaves today. In today's money the payments are worth only $5,448.68, because $5,800 kept in the 9% alternative could produce more than these payments.

> [!question] 2. Transfer: a new shape of stream  
> A market licence costs $4,000 today. It earns nothing in year 1 while you set up, then $3,000 at the end of year 2 and $3,000 at the end of year 3. At the end of year 4 you must pay $800 to clear the site. Your required return is 10%.
>
> (a) Is it worth the price? (b) What is the highest price at which you would not lose value? (c) A classmate deletes the empty year-1 row and renumbers the rest 1, 2, 3. What happens?

> [!check]- Answer & Why
>
| Year | Cash | Factor | Present value |
| --- | --- | --- | --- |
| 1 | 0 | 0.909091 | 0.00 |
| 2 | 3,000 | 0.826446 | 2,479.34 |
| 3 | 3,000 | 0.751315 | 2,253.94 |
| 4 | −800 | 0.683013 | −546.41 |
| **Total** |  |  | **4,186.87** |
>
> **(a)** NPV $= 4186.87 - 4000 = +186.87$, so yes. The later clean-up payment lowers the value and carries its negative sign through the whole chain.
>
> **(b)** **$4,186.87.** Set NPV to zero in $\text{NPV} = V - \text{price}$ and you get price $= V$.
>
> **(c)** The value rises to about $4,605.56 and NPV to about $605.56. Every amount now appears one year earlier than it really moves, so the classmate has valued a different stream. A zero cash year still takes a year of waiting.

### Retention Anchors

**Decision triggers**

- "We pay X and get back more than X": ask **when** each amount arrives.
- A price plus several dated amounts: draw the timeline, then build the chain.

**Invariants**

- Only amounts stated at the same date can be added or compared.
- Each year's factor is $1/(1+r)^t$, where $t$ is the true number of years from today.
- The chain is: cash × factor → sum → subtract price.
- NPV above zero means the stream is worth more than the price at your required return. Below zero means it is worth less.

**Error traps**

- Adding future cash without discounting it.
- Leaving the `$` off the rate cell.
- Closing up or renumbering empty years.
- Discounting today's price, or forgetting to subtract it.
- Mixing a yearly rate with monthly cash.
