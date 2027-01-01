## A dollar later is worth less

### Advance Organizer

**Goal.** Decide whether a project that costs money now and returns it later is worth doing, when the timing of the returns matters.

**What you already have:**

- **Percentages that compound:** repeated percent changes multiply, so three years of 10% growth is $\times 1.1 \times 1.1 \times 1.1$, not $+30\%$.
- **Payback and what it hides:** payback tells you when the up-front cost is recovered, but it ignores later cash and does not charge for waiting.

**When to use this procedure.** Use it when cash goes out and comes in at different times, as with a new fab tool, a chiplet redesign or an automation cell.

> [!question] Entry Prediction  
> A new chip needs $100 million today. Its cash depends on how fast **yield** (the fraction of dies that work) climbs. Figures are in $ million.
>
| Year | 1 | 2 | 3 | 4 | Total |
| --- | --- | --- | --- | --- | --- |
| Fast yield ramp | 30 | 40 | 40 | 40 | 150 |
| Slow yield ramp | 10 | 30 | 50 | 60 | 150 |
>
> Both return 150 on a cost of 100. Are they equally good? Could either one be a losing choice?

> [!check]- Answer & Why  
> They are not equal. The slow ramp delivers more of its cash late, and late cash is worth less today. If your money could instead earn 16% a year elsewhere, the slow ramp loses against that alternative while the fast ramp still beats it. Subtracting 100 from 150 cannot show this, because the subtraction never looks at *when* the 150 arrives.

### Conceptual Why + Worked Example

#### Run compounding backwards

Suppose you can earn 10% a year elsewhere. Then 100 today becomes 110 in one year and 121 in two. Read that in reverse: a promise of 121 in two years is worth 100 today, because 100 today is all you would need to produce it.

```mermaid
flowchart LR
    T0["Today: 100"] -->|"grow: × 1.10"| T1["Year 1: 110"]
    T1 -->|"grow: × 1.10"| T2["Year 2: 121"]
    T2 -.->|"discount: ÷ 1.10"| T1
    T1 -.->|"discount: ÷ 1.10"| T0
```

Going forward, you multiply once per year. Going backward, you **divide** once per year:

$$
\text{future} = \text{today} \times (1+r)^n \quad\Longrightarrow\quad \text{today} = \frac{\text{future}}{(1+r)^n}
$$

Here $n$ is the number of years you wait. Three terms name the pieces:

- **Discounting** is converting a future amount into its value today. That value is called its *present value*.
- The **discount rate** $r$ is the yearly return you give up by putting money here instead of in the best other use with similar risk. It is written as a decimal, so 10% is 0.10.
- **Net present value (NPV)** is the present value of everything the project brings in, minus the present value of everything it costs.

Do not subtract 10% to go backward. Taking 10% off 110 gives 99, not 100. You must divide by 1.10.

#### The procedure

1. **List the cash by year.** Today is year 0. Count only cash that changes because of the project.
2. **Choose the discount rate.** Riskier projects call for a higher rate.
3. **Divide** each year's cash by $(1+r)^n$.
4. **Add** the present values and subtract the cost paid today.
5. **Read the sign.** Positive means the project beats the alternative that earns $r$. Negative means the alternative is better. Zero is a tie.

For a cost $C_0$ today and cash $F_1, F_2, \dots$ in later years:

$$
\text{NPV} = -C_0 + \frac{F_1}{1+r} + \frac{F_2}{(1+r)^2} + \frac{F_3}{(1+r)^3} + \dots
$$

#### Worked example: two yield ramps

**The physical story.** Cash follows the number of good dies you can sell. In the fast ramp, the main yield losses are found and fixed early. In the slow ramp, a design-related defect (one caused by the layout, so it repeats) needs a mask change, and good dies stay scarce for longer. We hold the four-year totals equal so that **only the timing differs**. A real slow ramp often loses total sales too.

**Step 1, cash by year:** use the table in the prediction, with $-100$ at year 0.

**Step 2, rate:** try 10%, then a riskier 16%.

**Step 3, divide.** At 16%, each year's divisor is the previous one times 1.16.

| Year | Divisor at 16% | Fast cash → value today | Slow cash → value today |
| --- | --- | --- | --- |
| 1 | 1.16 | 30 → 25.86 | 10 → 8.62 |
| 2 | 1.3456 | 40 → 29.73 | 30 → 22.29 |
| 3 | 1.5609 | 40 → 25.63 | 50 → 32.03 |
| 4 | 1.8106 | 40 → 22.09 | 60 → 33.14 |

**Step 4, add and subtract the cost.** Totals are calculated before rounding.

- Fast: $103.31 - 100 = +3.3$
- Slow: $96.09 - 100 = -3.9$

**Slow ramp at 16%: each year shrinks, and later years shrink more (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 280" role="img" aria-label="Slow ramp face value versus present value by year (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Slow ramp at 16 percent: cash received versus value today (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="280" fill="`#ffffff`" />  
<rect x="60" y="8" width="12" height="12" fill="`#b8c2cc`" /><text x="78" y="19" fill="`#222222`">Cash received</text>  
<rect x="210" y="8" width="12" height="12" fill="`#1f6fb2`" /><text x="228" y="19" fill="`#222222`">Value today</text>  
<line x1="40" y1="220" x2="480" y2="220" stroke="`#222222`" />  
<rect x="60" y="190" width="36" height="30" fill="`#b8c2cc`" /><rect x="98" y="194.1" width="36" height="25.9" fill="`#1f6fb2`" />  
<rect x="170" y="130" width="36" height="90" fill="`#b8c2cc`" /><rect x="208" y="153.1" width="36" height="66.9" fill="`#1f6fb2`" />  
<rect x="280" y="70" width="36" height="150" fill="`#b8c2cc`" /><rect x="318" y="123.9" width="36" height="96.1" fill="`#1f6fb2`" />  
<rect x="390" y="40" width="36" height="180" fill="`#b8c2cc`" /><rect x="428" y="120.6" width="36" height="99.4" fill="`#1f6fb2`" />  
<g fill="`#222222`" text-anchor="middle">  
<text x="78" y="184">10</text><text x="116" y="188">8.6</text>  
<text x="188" y="124">30</text><text x="226" y="147">22.3</text>  
<text x="298" y="64">50</text><text x="336" y="118">32.0</text>  
<text x="408" y="34">60</text><text x="446" y="115">33.1</text>  
<text x="97" y="238">Year 1</text><text x="207" y="238">Year 2</text><text x="317" y="238">Year 3</text><text x="427" y="238">Year 4</text>  
<text x="260" y="265">Received: 150. Value today: 96.1. Cost today: 100.</text>  
</g>  
</svg>

**Step 5, read the sign.** At 16%, the fast ramp clears the bar narrowly and the slow ramp fails it.

#### Why "150 minus 100" misleads

It is tempting to say the slow ramp earns 50, so it pays. Test that against the alternative over four years at 16%:

- **Put the 100 into the alternative:** $100 \times 1.8106 = 181.06$.
- **Do the slow project, reinvesting each year's cash at 16%:** $15.61 + 40.37 + 58.00 + 60.00 = 173.98$.

The project leaves you 7.09 behind in year 4. Discounted back, $7.09 / 1.8106 = 3.9$, which is exactly the NPV shortfall.

"Total savings minus price" is NPV with the discount rate set to **zero**. It assumes waiting costs nothing.

| Discount rate | Fast ramp NPV | Slow ramp NPV |
| --- | --- | --- |
| 0% | +50.0 | +50.0 |
| 10% | +17.7 | +12.4 |
| 16% | +3.3 | −3.9 |

The **flip point**, the rate where NPV crosses zero, lies between 14% and 15% for the slow ramp and between 17% and 18% for the fast one. Payback would not warn you: the slow ramp still "pays back" in about 3.2 years.

### Faded Example

A factory compares two automation pitches at a 20% discount rate. Figures are in $ thousand.

- **Full automation** costs 100 today. It starts slowly because unusual parts keep stopping the line, then returns 12, 36, 52, 62.
- **Hybrid cell** (machines do the routine work, people handle exceptions) costs 50 today and returns 30, 36, 18, 14.

> [!question] Fill the missing steps
>
| Year | Divisor | Full: value today | Hybrid: value today |
| --- | --- | --- | --- |
| 1 | 1.2 | 10.00 | 25.00 |
| 2 | 1.44 | 25.00 | ___ |
| 3 | ___ | ___ | ___ |
| 4 | ___ | ___ | ___ |
>
> 1. Complete the table.
> 2. Find both NPVs.
> 3. Compare your choice with what "total savings minus price" would choose.

> [!check]- Answer & Why
>
| Year | Divisor | Full | Hybrid |
| --- | --- | --- | --- |
| 1 | 1.2 | 10.00 | 25.00 |
| 2 | 1.44 | 25.00 | 25.00 |
| 3 | 1.728 | 30.09 | 10.42 |
| 4 | 2.0736 | 29.90 | 6.75 |
>
> - Full: $94.99 - 100 = -5.0$
> - Hybrid: $67.17 - 50 = +17.2$
>
> **Why the choice reverses.** Simple subtraction favors full automation ($162 - 100 = 62$ against $98 - 50 = 48$). But full automation asks for more money now and returns much of it late. At 20%, those late years count for less than half their face value by year 4.
>
> **Hybrid does not always win.** At 5%, full automation has the higher NPV (about 40.0 against 38.3). At 10%, hybrid leads (about 30.1 against 22.1). The ranking has its own flip point between 5% and 10%.

### Boundary Conditions & Failure Modes

| Where it breaks | What goes wrong | What to do |
| --- | --- | --- |
| Cash forecast is wrong | Exact arithmetic on a bad guess gives a precise, wrong NPV. | Ask where each year's cash comes from. |
| Yield follows a simple smooth curve on paper | Clustered or design-related defects can stall the real ramp. | Recalculate with the cash arriving later. |
| Forecast comes from a digital twin | A twin with a missing mechanism stays wrong however carefully you discount it. | Check that it was validated under these conditions. |
| Pitch rests on a smaller "nm" label | A node name is not a measure of speed, cost or cash. | Require measured performance, yield and cost. |
| Rate and time steps do not match | A yearly rate applied to monthly cash overcharges for waiting. | Use one time step throughout. |
| Project earns beyond the last year listed | NPV leaves that cash out. Later shutdown costs can also be missed. | State the time span and what lies outside it. |
| No single correct rate exists | A small rate change can flip the sign. | Report the flip-point rate alongside the NPV. |

A higher rate lowers NPV for the usual **pay now, receive later** pattern. When you *receive* now and *pay* later, the direction reverses, because a higher rate shrinks the future payment.

The method here also treats each year's cash as arriving at the end of that year. This is a simplifying convention, so say so when the margin is thin.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: chiplet redesign  
> Splitting a large die into chiplets costs $60 million today. It saves $22 million, $33 million and $44 million in years 1, 2 and 3. The discount rate is 20%.
>
> 1. What is the NPV?
> 2. Low assembly yield delays every saving by one year. What is the NPV now?

> [!check]- Answer & Why  
> All values below are in $ million.
>
> 1. $18.33 + 22.92 + 25.46 = 66.71$, so NPV $= +6.7$.
> 2. Each saving is divided by 1.2 one extra time, so the total present value is $66.71 / 1.2 = 55.59$. NPV $= -4.4$.
>
> **Why.** The savings still total 99 against a cost of 60. The delay alone turns the sign. Note that the cost paid today is not delayed, so it is not discounted.

> [!question] Transfer: two payment plans  
> A tool supplier offers two plans for the same machine:
>
> - **Plan A:** pay $100,000 today.
> - **Plan B:** pay $55,000 today and $55,000 in two years.
>
> Which is cheaper at a 10% discount rate? At 15%?

> [!check]- Answer & Why  
> Discount the later payment, then compare costs in today's money ($ thousand).
>
> - At 10%: B costs $55 + 55/1.21 = 100.45$. **A is slightly cheaper.**
> - At 15%: B costs $55 + 55/1.3225 = 96.59$. **B is cheaper.**
>
> **Why.** B always costs more on paper (110 against 100). Its advantage is that half the money stays with you for two more years. The higher your alternative return, the more that delay is worth. Here you are comparing costs, so the **lower** present value wins.

### Retention Anchors

**Decision triggers**

- "It saves X in total, and it only costs Y": ask *when* X arrives and what rate applies.
- "The ramp slipped": move the cash later and recalculate.
- "Full automation saves more": compare NPVs, including the slow start.

**Invariants**

- Forward in time, multiply by $(1+r)$. Backward, divide by it.
- With a positive rate, the same amount is worth less the later it arrives.
- Cash today is not discounted.
- A positive NPV means "better than the alternative at rate $r$", given that the forecast holds.

**Error traps**

- Subtracting the price from total future savings, which assumes a 0% rate.
- Using $1 - r$ or $r \times n$ instead of dividing by $(1+r)^n$.
- Treating a quick payback as proof of positive NPV.
- Trusting an NPV more than the forecast underneath it.
