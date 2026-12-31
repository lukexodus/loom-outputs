## Wreck 1: The Model Precise to the Cent

### Advance Organizer

In **Valuing a Stream of Cash**, you discounted each year's expected cash back to today and added the results. That method is called a **discounted cash flow (DCF)** valuation.

This chapter studies three ways that careful-looking numbers can lose money. The first wreck is a DCF that does its arithmetic perfectly and can still give the wrong answer. You will learn to ask what each result rests on, and how far it moves when a guess changes.

The next unit turns to Wreck 2: the good company bought badly.

> [!question] Entry Prediction  
> A spreadsheet says a business is worth **$43,831,433.27**. You can buy it for $42 million. The spreadsheet assumes its yearly cash will grow by 8%.
>
> Suppose growth turns out to be 5%. Does the value (a) move by a few cents, (b) fall by about $2 million, or (c) fall by about half? Would you still buy? Commit to an answer before reading on.

> [!check]- Answer & Why  
> **(b).** The value falls to about $41.51 million, which is below the $42 million price. A purchase that looked worth making now loses value. The cents in the original figure gave no warning of this.

### Intuition to Formalism (Concreteness Fading)

#### The concrete case

Harbor Cold Storage (an invented example) rents out refrigerated warehouse space. Its site lease ends after 5 years, and we assume nothing is left to sell at that point. An analyst enters:

- cash in year 1: $10 million
- growth in cash after year 1: 8% a year
- discount rate (the return you could earn elsewhere at similar risk): 10%
- asking price: $42 million

| Year | Cash ($m) | Discount factor | Present value ($m) |
| --- | --- | --- | --- |
| 1 | 10.000 | 0.9091 | 9.09 |
| 2 | 10.800 | 0.8264 | 8.93 |
| 3 | 11.664 | 0.7513 | 8.76 |
| 4 | 12.597 | 0.6830 | 8.60 |
| 5 | 13.605 | 0.6209 | 8.45 |
| **Value** |  |  | **43.83** |

Value minus price gives a net present value (NPV) of +$1.83 million. The model says "buy."

#### The representation: what was typed and what was worked out

In a spreadsheet, put the four entries in cells B1 to B4. Put years 1 to 5 in A7:A11.

| Cell | Formula (fill down to row 11) |
| --- | --- |
| B7 | `=$B$1` |
| B8 | `=B7*(1+$B$2)` |
| C7 | `=1/(1+$B$3)^A7` |
| D7 | `=B7*C7` |
| D12 | `=SUM(D7:D11)` (value) |
| D13 | `=D12-$B$4` (NPV) |

An **assumption** is something supplied to the model that the model cannot prove. A **computed output** is something the model works out from what it was given.

```mermaid
flowchart LR
    C["Assumption: year-1 cash 10m"] --> CF["Output: cash each year"]
    G["Assumption: growth 8%"] --> CF
    R["Assumption: discount rate 10%"] --> DF["Output: discount factors"]
    CF --> PV["Output: present values"]
    DF --> PV
    PV --> V["Output: value 43.83m"]
    V --> N["Output: NPV 1.83m"]
    P["Quoted fact: asking price 42m"] --> N
```

Typed cells are not all guesses. The asking price is a quoted offer that you can check. The first-year cash, growth rate and discount rate are judgments. Every arrow leaving them carries that judgment into the answer.

#### Worked example: nudge one input

The **one-input sensitivity swing** is how far an output moves when you change one input and hold all the others fixed. We will test growth at 5% in place of 8%.

**Step 1. Predict the direction.** Slower growth means less cash in years 2 to 5, so value must fall. *Why first:* a prediction lets you catch a spreadsheet error.

**Step 2. Change only B2.** *Why:* if two inputs move together, you cannot tell which one caused the change.

**Step 3. Recompute the rows.**

| Year | Cash at 5% growth | Present value |
| --- | --- | --- |
| 1 | 10.000 | 9.09 |
| 2 | 10.500 | 8.68 |
| 3 | 11.025 | 8.28 |
| 4 | 11.576 | 7.91 |
| 5 | 12.155 | 7.55 |
| **Value** |  | **41.51** |

*Why the gap widens down the table:* year 1 does not use the growth rate at all, while year 5 applies it four times.

**Step 4. Compare with the decision line.** Value fell by $2.32 million, about 5\%. NPV went from +$1.83 million to −$0.49 million. *Why this matters:* the sign changed, so the recommendation changed.

#### Faded example: your turn

> [!question] Nudge the discount rate from 10% to 12%  
> Keep growth at 8%. First predict the direction. Then finish years 4 and 5, the value and the NPV.
>
| Year | Cash | New factor | Present value |
| --- | --- | --- | --- |
| 1 | 10.000 | 0.8929 | 8.93 |
| 2 | 10.800 | 0.7972 | 8.61 |
| 3 | 11.664 | 0.7118 | 8.30 |
| 4 | 12.597 | 0.6355 | ? |
| 5 | 13.605 | 0.5674 | ? |

> [!check]- Answer & Why  
> Year 4 is **8.01** and year 5 is **7.72**. Value is **41.57** and NPV is **−0.43**.
>
> Value falls because a higher return available elsewhere makes each future dollar worth less today. The cash forecast did not change at all, yet the recommendation flipped.

#### The abstract rule

With $C$ as first-year cash, $g$ as growth and $r$ as the discount rate:

$$
V=\frac{C}{1+r}+\frac{C(1+g)}{(1+r)^2}+\dots+\frac{C(1+g)^4}{(1+r)^5}
$$

The invariant is that **a computed output is only as trustworthy as the assumptions feeding it.** Exact arithmetic adds no evidence about whether those assumptions are true.

### First-Principles Mechanism & Misconceptions

#### Why each input behaves differently

| If this rises | Value | Why | Rough size |
| --- | --- | --- | --- |
| First-year cash, by some % | rises | every year's cash is a multiple of it | the same % |
| Growth, by 1 point | rises | later years compound it more times | about (middle year − 1)% |
| Discount rate, by 1 point | falls | later cash is divided more times | a bit under (middle year)% |
| Asking price | unchanged | price is not part of the cash stream | NPV falls dollar for dollar |

For a 5-year stream, the middle year is 3. So 1 point of growth moves value by about 2%, and 1 point of discount rate by somewhat under 3%.

The first and last rows are exact. The two "1 point" rules are rough estimates for small changes, rates near 10%, horizons up to about 10 years, and cash that is level or growing steadily. They can run high over longer horizons. Recalculate when a decision is close.

#### Misconception 1: "Two decimals means it is accurate"

> [!question] Predict  
> You rebuild Harbor's model five times and get $43,831,433.27 every time. What has this shown about the business's true value?

> [!check]- Answer & Why  
> Only that the calculation repeats. All five runs used the same assumptions, so all five share the same error.

**Refute.** If growth is really 5% and the other inputs are right, the model is off by about $2.3 million. That error is more than 200 million times the size of the one cent it reports.

**Repair.** **Precision** is how finely or consistently a number is stated. **Accuracy** is how close it is to the truth. **False precision** is stating a result more finely than its inputs can support.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![Two archery targets. The left has a tight cluster of arrows far from the centre. The right has widely spread arrows balanced around the centre.](Attachments/ch01_it03_v1.jpg)
*A tight cluster shows repeatability. Closeness to the bullseye shows accuracy.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

In the picture, the **tight cluster** is the model returning the same decimals again and again. Its distance from the **true value** is the error caused by a wrong assumption. The target that is **loose but centred** shows rougher results that are not pushed to one side.

The analogy breaks in an important way. An archer can see the bullseye, but you cannot see a business's true value when you decide. A loose set of estimates is also not automatically centred on it.

#### Misconception 2: "More forecast rows mean less error"

> [!question] Predict  
> The analyst replaces "cash = $10 million" with "200 customers × $50,000 of cash each." She has no new evidence. Is the forecast more reliable?

> [!check]- Answer & Why  
> No. The product is still $10 million. One guess has become two guesses. If the customer count is 10% too high and cash per customer is right, value is still 10% too high.

**Refute.** Adding years can make things worse. Suppose the lease, and so the cash, ran for 10 years:

| Horizon | Value at 5% growth | At 8% | At 11% | Swing | Swing ÷ value at 8% |
| --- | --- | --- | --- | --- | --- |
| 5 years | 41.51 | 43.83 | 46.29 | 4.78 | about 11% |
| 10 years | 74.40 | 83.82 | 94.72 | 20.32 | about 24% |

*(Values in $ millions. The 10-year lease is a different deal, so do not compare it with the $42 million price.)*

**Repair.** Rows organise assumptions. They reduce error only when they bring in better evidence, such as signed customer agreements or a record of past cash. Extending a growth guess over more years compounds it further.

### Contrasting Cases

|  | A: Harbor model | B: Fixed payment due | C: Rough Harbor estimate |
| --- | --- | --- | --- |
| Situation | 5 years of forecast cash | $10,000,000 due in one year from a highly reliable payer; a comparable deposit pays 4% | Same business as A |
| Reported value | $43,831,433.27 | $9,615,384.62 | "About $42 to $46 million for growth of 5% to 11%" |
| What supports it | judgments about cash, growth and rate | a written amount, date and posted rate | the same judgments, with the growth doubt shown |
| Verdict | **False precision** | **Decimals are reasonable** (non-example) | **Coarser and more informative** |

The problem is not the decimal point itself. Keep the cents while calculating if you like. The error is reading them as confidence. Case B still assumes the payment arrives, but there is far less room for its inputs to differ.

Case C has limits too. It tests growth alone. The range would usually be wider if cash and the discount rate were also uncertain. A swing also depends on how far you choose to move the input, so choose settings that could plausibly happen.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism  
> Without looking back, explain why a growth-rate error affects year 5 cash more than year 2 cash.

> [!check]- Answer & Why  
> Year 2 applies the growth multiplier once. Year 5 applies it four times, so the error compounds. Discounting shrinks the later amount in today's money, but it does not remove the error.

> [!question] 2. Discrimination  
> Label each as a guess, a checkable fact or a computed output: (a) a typed growth rate of 6%, (b) a seller's written asking price, (c) the sum of present values, (d) the formula `=B7*1.06`.

> [!check]- Answer & Why  
> (a) **Guess.** Nothing in the model proves it.
>
> (b) **Checkable fact.** You can confirm what the seller is asking, though that does not show the business is worth it.
>
> (c) **Computed output.** It follows from the inputs.
>
> (d) **A computed output with a guess hidden inside.** The 6% is typed into the formula. Move it to a labelled input cell so it can be seen and tested.

> [!question] 3. Transfer to a new case  
> A gym expansion costs $1,050,000 and is forecast to bring in $200,000 a year for 8 years, discounted at 10%. The report says: "NPV = $16,985.24, therefore clearly profitable."
>
> Without rebuilding the model, estimate the direction and rough size of the change if (a) yearly cash is 5% lower in every year, and separately (b) the discount rate is 11%. Then judge the report's claim.

> [!check]- Answer & Why  
> The value equals NPV plus price, about $1,067,000.
>
> **(a)** Value falls by exactly 5%, about $53,000. NPV becomes about **−$36,000**.
>
> **(b)** The middle year is 4.5, so value falls by somewhat under 4.5%. An estimate of about 4% is $43,000, giving NPV near −$26,000. Exact recalculation gives a fall of about 3.5% and NPV of about **−$20,800**.
>
> **Judgment:** "clearly profitable" is unsupported. A modest change in either input turns NPV negative. This does not prove the expansion is a bad one. It shows that the forecast is too close to the line to settle the question by its decimals.

> [!question] 4. Spiral link: the grid and the value of time  
> In Harbor's sheet, what goes wrong if C7 uses `B3` in place of `$B$3` and is filled down? Separately, why does a correctly entered higher rate lower value?

> [!check]- Answer & Why  
> A relative reference shifts as it is filled. C8 would read B4, the asking price of 42, as the discount rate, producing a nonsense factor. `$B$3` keeps every row on the same assumption.
>
> A higher rate means you give up more by waiting for cash, so each later dollar is worth less today.

### Retention Anchors

**Primitives**

- **Assumption:** supplied to the model and not proved by it.
- **Computed output:** worked out from what was supplied.
- **False precision:** finer detail than the inputs support.
- **One-input sensitivity swing:** how far the output moves when one input changes and the rest stay fixed.

**Causal edges**

- First-year cash ↑ → value ↑ by the same percentage.
- Growth ↑ → later cash ↑ more strongly → value ↑.
- Discount rate ↑ → later cash counts for less → value ↓.
- Longer horizon → more compounding of the growth assumption → larger swing.

**Refuted**

- "Cents prove accuracy." Repeating a calculation repeats its errors.
- "More rows reduce error." Only better evidence does that.

**One habit to keep:** before trusting a value, pick an input, say which way the value will move and roughly how far, then check.
