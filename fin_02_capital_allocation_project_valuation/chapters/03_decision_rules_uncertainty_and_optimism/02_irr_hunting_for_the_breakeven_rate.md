## IRR: Hunting for the Break-Even Rate

### Advance Organizer

**Goal.** Given a project's cash flows, find the discount rate at which its net present value is zero, then judge what that rate does and does not tell you.

**You already have the pieces:**

- **Valuing a stream of cash:** divide each future amount by $(1+r)^{\text{year}}$, add the results, and subtract the price to get net present value (NPV).
- **Spreadsheet formulas:** a formula can read inputs from cells, and `$` keeps a reference fixed when you copy it.

**When this procedure applies.** You pay money out today and only receive money afterwards. You want to know how high your required return (what the money could earn elsewhere at similar risk) can be before the project stops being worth its price.

All cases here are invented for practice. Money is in millions.

> [!question] Entry Prediction  
> A business case says: "We invest 100. The IRR is 30%, so in five years our 100 becomes 371." (IRR is a percentage you will define below. The 371 is $100 \times 1.3^5$.)
>
> The project pays 41 at the end of each of the five years, and nothing else. How much cash does it hand over? What would have to be true to end up with 371?

> [!check]- Answer & Why  
> The project hands over $41 \times 5 = 205$.
>
> To reach 371, **every 41 received would have to be reinvested at 30% a year** until year 5. The project does not do that. It pays the cash out, and what happens next depends on where you put it.
>
> At 8% elsewhere, you would end with about 240. That is roughly 19% a year on the original 100, not 30%.

### Conceptual Why + Worked Example

#### The concrete case

A packaging firm can buy a machine for 100 today. Its required return is 12%.

| Year | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Cash flow | −100 | +30 | +50 | +60 |

The **internal rate of return (IRR)** is the discount rate that makes NPV exactly zero. "Internal" means it is calculated from the project's own cash flows. Your required return comes from outside the project.

#### Why there is a rate to find

At 0%, nothing is discounted, so NPV is $-100 + 30 + 50 + 60 = 40$.

As the rate rises, each future amount is divided by a bigger number, while the 100 paid today stays the same. So NPV **keeps falling**. A quantity that starts positive and falls below zero must cross zero somewhere. You are hunting for that crossing.

#### Step 1: Build a table of value against discount rate

This table lists several rates, with the NPV at each one. In a spreadsheet, put the cash flows in `B1:B4` (with `B1` = −100), type a rate in `A7`, and enter this in `B7`:

```text
=$B$1 + $B$2/(1+A7) + $B$3/(1+A7)^2 + $B$4/(1+A7)^3
```

The `$` signs hold the cash flows still when you copy the formula down. `A7` moves, so each row uses its own rate.

| Rate | PV of year 1 | PV of year 2 | PV of year 3 | NPV |
| --- | --- | --- | --- | --- |
| 0% | 30.00 | 50.00 | 60.00 | **+40.00** |
| 10% | 27.27 | 41.32 | 45.08 | **+13.67** |
| 20% | 25.00 | 34.72 | 34.72 | **−5.56** |

**Why spread the rates out first?** You want to locate the crossing roughly before spending effort on decimals. NPV is positive at 10% and negative at 20%, so the IRR lies between them. Those two rates **bracket** it.

#### Step 2: Search by trial and error

**Trial-and-error search** means trying a rate inside the bracket, checking the sign of NPV, and keeping the part that still has a positive value at one end and a negative value at the other.

| Try | NPV | What it tells you | New bracket |
| --- | --- | --- | --- |
| 15% | +3.35 | Still positive, so go higher | 15% to 20% |
| 17% | −0.37 | Now negative, so go lower | 15% to 17% |
| 16% | +1.46 | Positive, so go higher | 16% to 17% |
| 16.8% | −0.01 | Practically zero | Stop |

**IRR ≈ 16.8%.** Stop when more decimals could not change your decision.

```mermaid
flowchart TD
    A["Lay out cash flows by year"] --> B["Compute NPV at a few spread-out rates"]
    B --> C{"NPV positive at one rate and negative at a higher one?"}
    C -- No --> D["Widen the range of rates"]
    D --> B
    C -- Yes --> E["Try a rate between those two"]
    E --> F{"Precise enough for the decision?"}
    F -- No --> G["Keep the positive-to-negative bracket"]
    G --> E
    F -- Yes --> H["Compare IRR with the required return"]
```

#### Step 3: Read it as a hurdle

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" aria-label="Net present value falling as the discount rate rises (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>NPV against discount rate (svg_diagram)</title>  
<line x1="70" y1="30" x2="70" y2="310" stroke="currentColor" stroke-width="1" />  
<line x1="70" y1="210" x2="620" y2="210" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" />  
<polyline points="70,50 160,107 250,155.3 340,196.6 372.4,210 430,232.2 520,263.1 610,290.1" fill="none" stroke="`#2f7fd1`" stroke-width="3" />  
<circle cx="286" cy="172.6" r="5" fill="`#2e9e5b`" />  
<circle cx="372.4" cy="210" r="6" fill="`#d9534f`" />  
<text x="294" y="162" fill="currentColor">required 12%: NPV +9.35</text>  
<text x="382" y="201" fill="currentColor">IRR ≈ 16.8%: NPV = 0</text>  
<text x="80" y="235" fill="currentColor">below this line: NPV &lt; 0</text>  
<text x="80" y="200" fill="currentColor">above this line: NPV &gt; 0</text>  
<text x="62" y="54" text-anchor="end" fill="currentColor">+40</text>  
<text x="62" y="214" text-anchor="end" fill="currentColor">0</text>  
<text x="62" y="294" text-anchor="end" fill="currentColor">−20</text>  
<text x="70" y="328" text-anchor="middle" fill="currentColor">0%</text>  
<text x="250" y="328" text-anchor="middle" fill="currentColor">10%</text>  
<text x="430" y="328" text-anchor="middle" fill="currentColor">20%</text>  
<text x="610" y="328" text-anchor="middle" fill="currentColor">30%</text>  
<text x="345" y="350" text-anchor="middle" fill="currentColor">discount rate</text>  
<text x="80" y="30" fill="currentColor">NPV</text>  
</svg>

A **hurdle** is the bar a project must clear, here the 12% required return.

- IRR 16.8% is **above** 12%, so NPV at 12% is positive (+9.35). The project clears the bar.
- If the required return were 20%, NPV would be negative. The same machine, with the same IRR, would fail.

**Connect to "What must be true?"** You are reverse-solving for an assumption. For this machine to be worth 100, your required return must be no higher than about 16.8%, **and** the forecast cash of 30, 50 and 60 must arrive.

#### What 16.8% does not mean

Think of the 100 as a loan you made to the project at 16.8%. Each year, interest is added to what is still owed, then the project's cash pays some of it off.

| Year | Owed at start | After 16.8% interest | Project pays | Still owed |
| --- | --- | --- | --- | --- |
| 1 | 100.00 | 116.80 | 30 | 86.80 |
| 2 | 86.80 | 101.38 | 50 | 51.38 |
| 3 | 51.38 | 60.01 | 60 | 0.01 (rounding) |

**The IRR is earned only on the balance still tied up in the project.** That balance shrinks from 100 to about 51 by the start of year 3.

What your original 100 grows to depends on what you do with the cash paid out:

| Years 1 and 2 cash is reinvested at | Total at year 3 | Annual growth on the 100 |
| --- | --- | --- |
| 16.8% | 159.3 | 16.8% |
| 5% | 145.6 | about 13.3% |
| 0% (kept idle) | 140.0 | about 11.9% |

The project's IRR is 16.8% in all three rows. **It is not a promise that your whole budget compounds at that rate.**

### Faded Example

A food processor can buy a freezer line for 200. Its required return is 14%.

| Year | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Cash flow | −200 | +80 | +100 | +100 |

You are given the two ends of a first sweep:

| Rate | NPV |
| --- | --- |
| 10% | +30.50 |
| 20% | −6.02 |

> [!question] Fill the missing steps
>
> 1. Compute NPV at 15%.
> 2. Is the IRR above or below 15%? Why?
> 3. Compute NPV at 18% and at 19%.
> 4. State the IRR to the nearest whole percent and give the decision.

> [!check]- Answer & Why
>
> 1. $69.57 + 75.61 + 65.75 - 200 = +10.93$.
> 2. **Above.** NPV is still positive at 15%, and raising the rate lowers NPV. The bracket is now 15% to 20%.
> 3. At 18%: $67.80 + 71.82 + 60.86 - 200 = +0.48$. At 19%: $67.23 + 70.62 + 59.34 - 200 = -2.81$.
> 4. **IRR ≈ 18%** (slightly above it). This is higher than the 14% required return, so the line clears the hurdle on these forecasts. The verdict rests on the required return and on the cash actually arriving.

### Boundary Conditions & Failure Modes

#### The cash-flow pattern is different

The steady fall in NPV is guaranteed here because money goes out only at the start. If a later year also needs cash out, such as a major overhaul or a clean-up cost, do not rely on this procedure. Judge the project by its NPV at the required return.

#### Your table never crosses zero

If NPV is still positive at your highest rate, try higher rates. If NPV is negative even at 0%, the project returns less cash than it costs, and any break-even rate is below zero.

#### Nominal and real are mixed

Forecasts that include inflation give a **nominal** IRR, so compare it with a nominal required return. Suppose the required real return is 8% and inflation is 6%. The nominal hurdle is $1.08 \times 1.06 - 1 = 14.48\%$. A nominal IRR of 12% may look better than 8%, yet it fails.

#### Precision is mistaken for accuracy

You can compute 16.79%, but the decimals say nothing about whether the forecast is right. Cut the machine's year 3 cash from 60 to 45 and the IRR falls to about 11.3%, below the 12% hurdle. Year 3 is carrying much of the decision.

#### A rate is mistaken for an amount

"16.8%" does not say how much value is created. NPV at the required return does: here, 9.35 million. Report both.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A distributor can spend 600 on a warehouse system that returns 250, 300 and 250 at the ends of years 1 to 3. The required return is 18%.
>
> A manager says: "We get back 800 on 600, and the IRR is positive. Approve it."
>
> Build the rate table, find the IRR and respond to the manager.

> [!check]- Answer & Why
>
| Rate | NPV |
| --- | --- |
| 10% | +63.04 |
| 20% | −38.66 |
| 15% | +8.61 |
| 16% | −1.37 |
>
> **IRR ≈ 15.9%**, which is below the 18% hurdle. NPV at 18% is about −20.5, so **reject on these forecasts**.
>
> Getting back 800 ignores what the 600 could earn elsewhere while you wait. A positive IRR is not enough. It has to exceed the required return.

> [!question] Transfer: a road concession  
> A bidder will pay 300 today for a five-year toll road concession (the right to operate the road and collect tolls). The forecast net cash is 100 a year, and the required return is 12%. The bid states an IRR of about 19.9%.
>
> 1. What must be true for this bid to be worth 300?
> 2. Traffic disappoints, and net cash is 70 a year. Find the IRR.
> 3. A city official says: "The bidder takes the traffic risk, so the city has none." Is that safe to conclude?

> [!check]- Answer & Why
>
> 1. The required return must be no higher than about 19.9%, **and** net cash near 100 a year must actually arrive. The traffic forecast is a load-bearing assumption. NPV at 12% on the forecast is about +60.5.
> 2. NPV is about +3.06 at 5% and −5.13 at 6%, so **IRR ≈ 5.4%**. That is far below 12%, and NPV at 12% is about −47.7. Total cash of 350 still exceeds 300, but not by enough.
> 3. **No.** The contract may place losses on the bidder first. If the operator fails, the city can still face pressure to rescue the project or take the road back. A high IRR in the bid does nothing to remove that exposure, because it is calculated from the hoped-for traffic.

### Retention Anchors

**Decision triggers**

- Someone quotes an IRR: ask "compared with what required return?"
- Someone quotes a high IRR: ask "which cash flows must arrive, and which one carries the most weight?"
- Someone compounds a whole budget at the IRR: ask "where is the returned cash reinvested, and at what rate?"

**Invariants (for money out first, money in later)**

- NPV falls as the discount rate rises.
- At the IRR, NPV is zero.
- Required return below IRR means positive NPV. Above IRR means negative NPV.

**Procedure:** table of rates → bracket the crossing → try in between → stop when the decision is clear → compare with the hurdle.

**Error traps**

- Treating IRR as a guaranteed yield on the whole budget.
- Treating IRR as your required return.
- Comparing a nominal IRR with a real hurdle.
- Reading decimal places as proof of accuracy.
