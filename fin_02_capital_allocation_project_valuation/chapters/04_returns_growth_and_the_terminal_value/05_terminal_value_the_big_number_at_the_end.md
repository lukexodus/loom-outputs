## Terminal Value: The Big Number at the End

### Advance Organizer

**Where you are:** Chapter 4, on returns, growth and terminal value. A **DCF** (discounted cash flow) valuation says a business is worth the present value of the cash it will produce. A going business has no planned last year, but nobody can forecast year by year forever.

**What you bring:**

- **Growing perpetuity:** a cash flow growing at rate $g$ forever is worth *next period's cash* divided by $(r-g)$, where $r$ is the required return and $g<r$.
- **Nominal versus real:** cash flows that include inflation need a rate that includes inflation, and the same applies to $g$.

**The problem solved:** how to value all the years you did not forecast, and how to tell when that number is unbelievable.

**Three new terms:**

- **Explicit forecast period:** the years you forecast one at a time.
- **Terminal value (TV):** one figure for all cash after those years.
- **Terminal share:** the fraction of today's value that comes from the TV.

> [!question] Entry Prediction  
> A packaging company's model forecasts free cash flow (cash left after reinvestment) of 60, 70, 80, 90 and 120 ($ millions) for years 1 to 5. After that, cash grows 4% a year forever. The required return is 12%.
>
> How much of today's value comes from **after** year 5: about 25%, 50% or 75%? Write down your guess and your reason.

> [!check]- Answer & Why  
> **About 75%.** The five forecast years are worth 291.6 today, and everything after them is worth 885.2.
>
> Five years feels like "the forecast" because it fills the spreadsheet. But the business keeps producing cash in years 6, 7, 8 and onward, and the TV holds all of them.

---

### Concrete-to-Abstract Model

#### The case: the analyst's model

All figures are in $ millions. The 12% rate and all cash flows are nominal.

| Year | Free cash flow | Discount factor at 12% | Present value |
| --- | --- | --- | --- |
| 1 | 60 | 0.8929 | 53.6 |
| 2 | 70 | 0.7972 | 55.8 |
| 3 | 80 | 0.7118 | 56.9 |
| 4 | 90 | 0.6355 | 57.2 |
| 5 | 120 | 0.5674 | 68.1 |
| **Forecast total** |  |  | **291.6** |

**Step 1: value the years after 5.** The first cash beyond the forecast arrives in year 6.

$$
TV_5=\frac{FCF_6}{r-g}=\frac{120\times1.04}{0.12-0.04}=1{,}560
$$

**Step 2: bring it back to today.** The perpetuity formula gives a value one period *before* its first cash flow. The first cash is in year 6, so 1,560 is money **at the end of year 5**.

$$
PV(TV)=\frac{1{,}560}{1.12^5}=885.2
$$

**Step 3: add and take the share.**

$$
\text{Value}=291.6+885.2=1{,}176.8\qquad\text{Terminal share}=\frac{885.2}{1{,}176.8}=75\%
$$

Two dating errors are worth memorising:

| What was done | Value reported |
| --- | --- |
| TV added without discounting | 1,851.6 |
| TV discounted 6 years | 1,081.9 |
| TV discounted 5 years (correct) | 1,176.8 |

#### The structure

```mermaid
flowchart LR
    A["Explicit forecast<br/>cash flows, years 1 to 5"] -->|"discount year by year"| D["PV of forecast"]
    B["Believable year 6<br/>cash flow"] -->|"divide by r minus g"| C["Terminal value<br/>dated end of year 5"]
    C -->|"discount 5 years"| E["PV of terminal value"]
    D --> V["Value today"]
    E --> V
    E --> S["Terminal share<br/>PV of terminal value / value today"]
    V --> S
```

#### The invariant: moving the dividing line creates no value

The split between "forecast" and "terminal" is a bookkeeping line. If the assumptions stay the same, a 10-year forecast gives the same total as a 5-year one. Value only moves from the terminal part into the forecast part.

For cash growing steadily at $g$ from year 1, the share lying beyond year $N$ is:

$$
\left(\frac{1+g}{1+r}\right)^N
$$

| Forecast length $N$ (at $r=12\%$, $g=4\%$) | Share beyond year $N$ |
| --- | --- |
| 5 years | 69% |
| 10 years | 48% |
| 20 years | 23% |

So **end the explicit forecast when the business has settled**, meaning growth, margin and reinvestment are stable enough to repeat. A young or fast-changing business needs a longer forecast. Five years is a habit, not a law.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: is year 5 fit to repeat?

The analyst's 120 breaks down like this:

| Year 5 item | Amount |
| --- | --- |
| NOPAT (after-tax operating profit) | 130 |
| Add back depreciation | +30 |
| Capital expenditure | −35 |
| Increase in working capital | −5 |
| **Free cash flow** | **120** |

**Step 1: find the net reinvestment.** This is the money put back beyond replacing what wore out: $35-30+5=10$. The reinvestment rate is $10/130=7.7\%$.

*Why:* growth has to be paid for.

**Step 2: reverse-solve for the hidden assumption.** Growth = reinvestment rate × return on new capital, so:

$$
\text{Implied return on new capital}=\frac{4\%}{7.7\%}=52\%
$$

*Why:* the model never typed "52%", but it depends on it. The company's past projects earned about 16%, so 52% forever is not credible.

**Step 3: rebuild year 6.** To grow 4% while earning 16% on new money, the reinvestment rate must be $4/16=25\%$.

$$
FCF_6=130\times1.04\times(1-0.25)=101.4
$$

*Why:* this is the cash left after paying for the growth the model claims. (Growing year-5 profit by one step of 4% is the usual convention. It is slightly generous here, because year-5 investment was thin.)

**Step 4: revalue.**

$$
TV_5=\frac{101.4}{0.08}=1{,}267.5\qquad PV=\frac{1{,}267.5}{1.12^5}=719.2
$$

$$
\text{Value}=291.6+719.2=1{,}010.8\qquad\text{Terminal share}=71\%
$$

One unexamined final year had added **166** to the value.

#### Faded example: an acquisition

A buyer is asked to pay **900** for a target company. The required return is 11% and terminal growth is 3%. The present value of the five forecast years is **230**.

| Year 5 item | Amount |
| --- | --- |
| NOPAT | 80 |
| Add back depreciation | +30 |
| Capital expenditure | −15 |
| Change in working capital | 0 |
| **Free cash flow** | **95** |

The buyer's model repeats the 95 with growth. It gets a TV of 1,223.1, a value of 955.9, and so a net present value of **+55.9**. The target's new investments typically earn 12%.

> [!question] Faded Step  
> The first step is done for you: capital expenditure (15) is below depreciation (30), so net reinvestment is **negative**. The asset base is shrinking while the model claims growth forever.
>
> Now find (a) the reinvestment rate needed, (b) $FCF_6$, (c) the TV and its present value, (d) the terminal share and (e) your verdict at a price of 900.

> [!check]- Answer & Why  
> **(a)** $3\%/12\%=25\%$. Growth needs positive net investment.
>
> **(b)** $80\times1.03\times0.75=61.8$. Use next year's profit, less the investment that supports its growth.
>
> **(c)** $TV_5=61.8/0.08=772.5$. Present value $=772.5/1.11^5=458.4$.
>
> **(d)** Value $=230+458.4=688.4$, so the terminal share is $458.4/688.4=67\%$.
>
> **(e)** Net present value $=688.4-900=-211.6$. **Reject at this price.**
>
> The apparent gain came from treating a temporary squeeze on investment as permanent. Paying 900 would destroy value unless there is separate, credible evidence of something the model lacks, such as achievable synergies.

#### Misconception repair

**❌ "The forecast years carry most of the value."**  
In the analyst's model they carry only 25%. Forecast effort and value are spread very differently. A high terminal share is **not by itself an error**, because long-lived businesses earn most of their cash later. It tells you where to look hardest.

**❌ "Whatever year 5 shows can be repeated forever."**  
The perpetuity copies every feature of the starting year, including its flaws. Check each of these first:

| Final-year warning sign | Why it cannot repeat |
| --- | --- |
| Capex at or below depreciation, with growth claimed | Growth is left unfunded |
| Working capital released or flat while sales grow | More sales usually tie up more cash |
| Margin at the top of a boom | Good years get counted as normal years |
| Asset sale or other one-off gain | It happens once |
| Temporary tax break | It expires |
| Growth above the whole economy's long-run growth | The firm would eventually outgrow the economy |

**Match inflation too.** Here 4% is nominal growth. With 3% inflation it is only about 1% real, since $1.04/1.03-1\approx1\%$. Entering 4% as *real* growth and then adding inflation would claim far more.

**Precision is not accuracy.** Recall the model that was precise to the cent. The analyst's 1,176.8 has a decimal place, yet changing only $g$ to 3% gives 1,070.9, and changing it to 5% gives 1,313.0.

---

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> A colleague says: "The TV is 75% of value, so I'll extend the forecast from 5 to 10 years. That makes the valuation safer."
>
> In two or three sentences, explain what changes and what does not.

> [!check]- Answer & Why  
> Extending the forecast moves cash flows from the terminal part into the explicit part, so the terminal share falls. With the same assumptions, total value does not change, and years 6 to 10 are no more certain for being typed out.
>
> A longer forecast helps only if it captures a real change, such as growth slowing or investment returning to normal, so that the final year is believable.

> [!question] B. Transfer: a toll road concession  
> A public-private partnership (PPP) gives a private operator the right to collect tolls for **15 more years**. The road then returns to the government with no payment.
>
> A bidder forecasts years 1 to 5, worth 300 today. Year 6 cash is 104, already net of reinvestment, and grows at 4%. The required return is 12%. The model uses an ordinary growing perpetuity for the TV. The bid price is 900.
>
> Diagnose the error, correct the value and give a verdict.

> [!check]- Answer & Why  
> **The error:** the perpetuity counts cash forever, but the operator's rights end after year 15.
>
> **Model as built:** $TV_5=104/0.08=1{,}300$, with a present value of 737.7. Value is 1,037.7, so the bid appears to gain 137.7.
>
> **Correction:** standing at year 5, there are 10 years of rights left. The share of a perpetuity lying beyond 10 years is $(1.04/1.12)^{10}=47.7\%$, so keep the other 52.3%.
>
> $$
> TV_5=1{,}300\times(1-0.477)\approx680\qquad PV\approx386
> $$
>
> Value is about **686**, and net present value is about **−214**. **Reject the bid at 900.**
>
> **Why:** a terminal value must follow the legal and physical life of the cash flow. The formula was calculated correctly but applied to the wrong asset. A contracted handover payment would be added separately, but here there is none.

---

### Retention Anchors

**Core primitives**

- **Value today** = PV of explicit forecast + PV of terminal value.
- **Terminal value at year $N$** = $FCF_{N+1}/(r-g)$, then discounted $N$ years.
- **Terminal share** = PV of terminal value ÷ value today.

**Causal edges**

- Longer forecast → lower terminal share. With unchanged assumptions, total value stays the same.
- Growth claimed → reinvestment required → lower free cash flow than a no-investment year shows.
- Flawed final year → the flaw repeats forever → the value is distorted.

**Boundary conditions**

- The formula requires $g<r$.
- $g$, $r$ and the cash flows must all be nominal or all real.
- A perpetuity fits only a business that can continue indefinitely and has settled into a steady state.
- A concession, mine or other finite-life asset needs a TV that stops when the cash stops.

**Three questions for any DCF:** What is the terminal share? What return on new capital does the final year imply? Can this business, and this legal right, really last that long?
