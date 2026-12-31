## Nominal Versus Real: Match the Cash to the Rate

### Advance Organizer

**Where you are.** You are building a case for **capex** (spending on long-lived assets). You can already produce a yearly free cash flow and turn it into a present value.

**Three refreshers:**

- **Free cash flow:** after-tax operating profit, plus depreciation, minus capital spending and the change in working capital.
- **Compounding:** growth at rate $g$ for $t$ years multiplies an amount by $(1+g)^t$.
- **A peso later is worth less:** money tied up in a project could have earned a return elsewhere, so future cash is divided down to a present value.

**The problem this unit solves.** **Inflation** is a general rise in prices, so each peso buys less over time. A **discounted cash flow (DCF) model** has cash flows on top and a required return underneath. If one includes inflation and the other does not, every formula can calculate correctly while the answer is wrong.

### The case

A company can buy equipment for ₱100M today. It will produce free cash flow of ₱40M a year for three years, **estimated at today's prices**. Prices are expected to rise 6% a year. Investors quote a required return of 14%.

The analyst discounts ₱40M, ₱40M and ₱40M at 14%:

$$
\text{NPV} = -100 + \frac{40}{1.14} + \frac{40}{1.14^2} + \frac{40}{1.14^3} = -7.13
$$

The recommendation is to reject. (NPV, net present value, is value minus price.)

> [!question] Entry Prediction  
> The 14% quoted by investors already allows for rising prices. Is the true NPV higher than, lower than, or equal to −₱7.13M? Is the analyst's figure a safe, cautious number? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Higher: it is +₱3.93M, so the decision flips.** The 14% demands extra return to make up for 6% inflation, but the ₱40M figures were never raised for that inflation. The project is charged for rising prices and gets no credit for them. A number that rejects a good project is not safe.

### Concrete-to-Abstract Model

#### Concrete: two ways to count the same money

| Year | Cash at today's prices | Price multiplier | Pesos actually received |
| --- | --- | --- | --- |
| 1 | 40 | $1.06$ | 42.40 |
| 2 | 40 | $1.06^2$ | 44.94 |
| 3 | 40 | $1.06^3$ | 47.64 |

- A **nominal cash flow** is the number of pesos that actually changes hands on that date (last column).
- A **real cash flow** is that same money restated in today's purchasing power, meaning what it could buy at today's prices (second column).

Rates come in the same two kinds. A **nominal rate** measures growth in pesos. A **real rate** measures growth in what those pesos can buy. Bank loan quotes and most quoted required returns are nominal.

#### Linking the two rates

You invest ₱100 at 14% and get ₱114 back a year later. A basket of goods costing ₱100 today costs ₱106 by then. You started able to buy 1 basket and end able to buy $114/106 = 1.0755$ baskets. Your real return is **7.55%**.

In general, with nominal rate $n$, real rate $r$ and inflation $i$:

$$
(1+n) = (1+r)(1+i) \qquad\Longrightarrow\qquad r = \frac{1+n}{1+i} - 1
$$

Subtracting ($14\% - 6\% = 8\%$) is only a shortcut. It gives an NPV of +3.08 here instead of +3.93, because it ignores that inflation also erodes the return earned.

#### The structure

```mermaid
flowchart TD
    A["Cash at today's prices (real)"] -->|"multiply by (1+i) to the power t"| B["Pesos received (nominal)"]
    A -->|"discount at real rate r"| P["Same present value"]
    B -->|"discount at nominal rate n"| P
    A -.->|"MISMATCH: discount at n"| L["Value too low"]
    B -.->|"MISMATCH: discount at r"| H["Value too high"]
```

#### The invariant

Both solid paths give the same answer because inflation appears on top and underneath, then cancels:

$$
\frac{\text{Real CF}\times(1+i)^t}{(1+r)^t\,(1+i)^t} = \frac{\text{Real CF}}{(1+r)^t}
$$

**Consistency rule:** nominal cash goes with a nominal rate, and real cash goes with a real rate. Both routes give NPV = +3.93.

The "too low" and "too high" labels describe future **inflows** when inflation is positive.

### Worked → Faded Practice + Misconception Repair

#### Worked example: an overpriced acquisition

A buyer is offered a business for ₱270M. It has three years of rights left, after which it is worth nothing. It earns ₱100M a year at today's prices, and inflation is 6%. The buyer's memo forecasts pesos of 106.00, 112.36 and 119.10, then discounts them at 7.55%, labelled "required return".

**Step 1: Label the cash.** The figures grow with inflation, so they are nominal. *Why first:* the cash decides which kind of rate is allowed.

**Step 2: Label the rate.** Investors require 14% in pesos. The 7.55% is $1.14/1.06 - 1$, a real rate. *Why check:* the words "required return" do not say which kind it is.

**Step 3: Name the bias before calculating.** Nominal cash with a real rate gives a value that is too high. *Why:* inflation raised the cash but was never charged in the rate.

**Step 4: Recompute consistently.**

|  | Value | Price | NPV |
| --- | --- | --- | --- |
| Memo (nominal cash, 7.55%) | 291.45 | 270 | **+21.45** |
| Corrected (nominal cash, 14%) | 259.83 | 270 | **−10.17** |

**Step 5: State the consequence.** The deal that appeared to create value destroys it. The buyer would be paying ₱10.17M more than the business is worth to it.

#### Faded practice: a school-building PPP

In this **public-private partnership (PPP)**, a private company builds and runs a school, and the government pays it for keeping the building available. The contract fixes that payment at ₱50M a year for three years, with no adjustment for inflation. Operating costs are ₱20M a year at today's prices and rise 5% a year. The nominal required return is 12%. Ignore tax and the construction cost.

The bidder's model shows ₱30M a year (50 − 20), discounted at 12%, for a value of ₱72.06M.

Year 1 is done for you: payment 50 (already nominal), cost $20 \times 1.05 = 21$, net cash **29**.

> [!question] Faded Step  
> Find the nominal net cash for years 2 and 3, then the correct present value of all three years. Is the bidder's figure too high or too low?

> [!check]- Answer & Why
>
> - Year 2: $50 - 20 \times 1.05^2 = 27.95$
> - Year 3: $50 - 20 \times 1.05^3 = 26.85$
>
> $$
> PV = \frac{29}{1.12} + \frac{27.95}{1.12^2} + \frac{26.85}{1.12^3} = 67.28
> $$
>
> The bidder is **too high by ₱4.77M**. The payment is frozen in pesos, so do not inflate it. The costs are stated at today's prices, so you must. Holding both flat hides a margin that shrinks every year. Always label **each line**, not the whole model.

#### Misconception repair

**"Discounting real cash flows at a nominal rate is just being conservative."** It is an error, for three reasons.

1. **It is not a chosen safety margin.** Its size depends on inflation and timing. At 6% inflation, it cuts a year 1 inflow by about 6% and a year 10 inflow by about 44%, so long-lived projects are punished hardest.
2. **It can flatter a project.** Suppose a cleanup costs ₱100M at today's prices and falls due in year 10. With 6% inflation and a 14% nominal rate, its correct present value is ₱48.31M. The mismatched model shows only ₱26.97M, hiding ₱21.34M of cost.
3. **It changes decisions.** In the opening case it rejected a project worth +₱3.93M.

This is the lesson of the model that was precise to the cent: −7.13 had two decimal places and the wrong sign.

#### The same trap with currencies

Each currency has its own inflation, so a rate belongs to a currency. Suppose cash flows are in pesos (5% inflation), but the model uses a 9% US-dollar rate (2% dollar inflation). Peso cash contains more inflation than the dollar rate charges for, so **the value is too high**.

A consistent peso rate removes dollar inflation and adds peso inflation:

$$
\frac{1.09}{1.02}\times 1.05 - 1 \approx 12.21\%
$$

This assumes the same real required return in both currencies and exchange rates that follow the inflation gap. It adds nothing for extra country or currency risk, which needs its own justification.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says, "The real method ignores inflation, so it must give a higher value than the nominal method." Explain why this is wrong.

> [!check]- Answer & Why  
> The real method removes inflation from **both** the cash and the rate. The nominal method includes it in both. The factor $(1+i)^t$ cancels, so the present values are identical. A higher value appears only if you mix nominal cash with a real rate.

> [!question] 2. Transfer to a new deal  
> A bid for a water concession says it is "prudent throughout":
>
> - Tariffs may rise with inflation by contract, but revenue is held at today's level.
> - A pipe replacement costing ₱200M at today's prices, due in year 5, is entered as ₱200M.
> - Everything is discounted at a 13% nominal rate, and inflation is 4%.
>
> Which way is each item biased? Find the correct present value of the replacement cost. Can you tell whether the total bid value is too high or too low?

> [!check]- Answer & Why
>
> - **Revenue:** real cash at a nominal rate, so its present value is **too low**.
> - **Replacement:** the cost is also **understated**, which pushes project value too high. Correct: $200 \times 1.04^5 = 243.33$, and $243.33 / 1.13^5 = 132.07$. The bid shows 108.55, hiding about ₱23.52M.
> - **Total:** you **cannot tell** from this information. The two errors push in opposite directions, and you need the revenue and other cost figures. Do not assume they cancel. Rebuild each line in nominal pesos.

### Retention Anchors

**Core primitives**

- Nominal cash is the pesos actually paid. Real cash is today's purchasing power.
- $(1+n) = (1+r)(1+i)$
- Nominal goes with nominal, real with real, and peso cash with a peso rate.

**Causal edges**

- Real cash at a nominal rate makes future inflows look too small.
- Nominal cash at a real rate makes future inflows look too large.
- The same errors applied to costs push project value the opposite way.

**Boundary conditions**

- **Fixed peso amounts are already nominal.** This includes unindexed contract payments and, typically, tax depreciation based on original cost. In a real model, divide them by $(1+i)^t$.
- **Lines can inflate at different speeds.** Grow wages, materials and tariffs at their own rates, and use general inflation to link the discount rates.
- **A flat line in a nominal model is an assumption.** It says that line loses purchasing power every year. That may be true, but the case has to defend it.

**Three-question audit for an unseen model:** What price level and currency is each cash line in? What are they for the rate? If they differ, which way is each value pushed?
