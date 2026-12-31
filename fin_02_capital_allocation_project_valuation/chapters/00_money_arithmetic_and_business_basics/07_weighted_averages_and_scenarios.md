## Weighted Averages and Scenarios

### Advance Organizer

**Goal.** You will combine several possible results into one scenario-weighted result, and explain why it can sit far from the most likely result.

**When to use this.** Use it when an amount could turn out in more than one way, and you can list the ways and say how much each should count.

**What you need first** (all companies and figures below are invented for practice):

- **A percentage is a share of a base.** For example, 20% of −80 is $0.20 \times (-80) = -16$.
- **A percent change is a multiplier.** A 30% fall means multiply by $0.70$.
- **Operating profit** is revenue minus operating costs. A negative result is a loss.
- **Spreadsheet formulas** start with `=`, use cell references, and can use functions such as `SUM` and `IF`.

**The ladder for this unit:**

1. **Weighted average.** We need this first because the other two ideas are built from it.
2. **Weights that total 100%.** This makes sure no possibility is missing or counted twice.
3. **Scenario-weighted outcome.** This applies the first two ideas to an uncertain business result.

> [!question] Entry Prediction  
> A company plans to spend money on a cold-storage warehouse. The proposal says: "The most likely operating profit is $100 million a year, so plan on $100 million."
>
> Picture 10 similar years: 7 earn $100 million, 1 earns $130 million, and 2 **lose** $80 million. Is the average per year close to $100 million? Guess before you calculate.

> [!check]- Answer & Why  
> No. It is **$67 million**.
>
> $$
> \frac{(7 \times 100) + (1 \times 130) + (2 \times -80)}{10} = \frac{670}{10} = 67
> $$
>
> "Most years earn 100" is true. "The average year earns 100" is false, because the two bad years fall very far below 100.

### Conceptual Why + Worked Example

#### Rung 1: Weighted average

You buy 30 kg of rice at $2 per kg and 10 kg at $4 per kg. What did you pay per kg on average?

Adding the two prices and halving gives $3. That treats both prices as equally important, but you bought three times as much of the cheaper rice.

Go back to the totals:

$$
\frac{(30 \times 2) + (10 \times 4)}{30 + 10} = \frac{100}{40} = 2.50
$$

A **weighted average** is an average in which some values count more than others. The **weight** says how much each value counts. Here the prices are the values and the kilograms are the weights.

$$
\text{Weighted average} = \frac{\text{sum of (weight} \times \text{value)}}{\text{sum of weights}}
$$

> [!question] Checkpoint 1  
> You now buy 10 kg at $2 and 30 kg at $4. Predict whether the average is above or below $3, then calculate it.

> [!check]- Answer & Why  
> Above $3, because most of the rice is now the expensive kind.
>
> $$
> \frac{(10 \times 2) + (30 \times 4)}{40} = \frac{140}{40} = 3.50
> $$
>
> The prices did not change. Only the weights changed, and that moved the average.

#### Rung 2: Scenarios and weights that total 100%

A **scenario** is one complete story of how things could turn out. For the warehouse:

| Scenario | Story | Weight |
| --- | --- | --- |
| Normal | Customers rent as planned | 70% |
| Boom | Extra demand fills spare space | 10% |
| Bust | The largest customer leaves | 20% |

Each weight here is a **probability**: the chance we assume for that story. A 20% weight means "in 100 similar years, we assume about 20 go this way."

A usable list of scenarios passes two tests:

- **No overlap.** A single year cannot belong to two scenarios.
- **Nothing left out.** The weights total 100%.

A total of 100% is necessary, but it does not prove the list is good. You could leave out a story and spread its weight across the others. The weights are inputs that someone chose, and arithmetic cannot tell you whether they are sensible.

> [!question] Checkpoint 2  
> A plan lists "strong sales 50%", "weak sales 40%" and "new competitor arrives 30%". What is wrong?

> [!check]- Answer & Why  
> The weights total 120%. The stories also overlap: a competitor can arrive in a year with strong sales or weak sales. Rewrite them as separate complete stories, then assign weights that total 100%.

#### Rung 3: The scenario-weighted outcome

A **scenario-weighted outcome** is the weighted average of the results across all scenarios. It is often called the **expected value**. "Expected" here means a probability-weighted average, not the result you should expect to see.

**Worked example: one year of the warehouse ($ millions)**

**Step 1. Work out the result inside each scenario.** *Why:* each story has its own revenue and costs. In the bust, revenue falls sharply, but costs such as staff and power do not fall as fast.

| Scenario | Revenue | Operating costs | Operating profit |
| --- | --- | --- | --- |
| Normal | 500 | 400 | +100 |
| Boom | 560 | 430 | +130 |
| Bust | 240 | 320 | −80 |

**Step 2. Check the weights.** $70\% + 10\% + 20\% = 100\%$. *Why:* if the total is wrong, the answer averages an incomplete or double-counted set of stories.

**Step 3. Multiply each result by its weight.** *Why:* each story should contribute in proportion to its chance. Keep the minus sign on the loss.

$$
0.70 \times 100 = 70 \qquad 0.10 \times 130 = 13 \qquad 0.20 \times (-80) = -16
$$

**Step 4. Add the contributions.**

$$
70 + 13 - 16 = 67
$$

```mermaid
flowchart LR
    W["Warehouse: one year"] -->|"70%"| N["Normal: +100"]
    W -->|"10%"| B["Boom: +130"]
    W -->|"20%"| X["Bust: -80"]
    N -->|"contributes +70"| R["Scenario-weighted profit: +67"]
    B -->|"contributes +13"| R
    X -->|"contributes -16"| R
```

**Step 5. Compare with the most likely case.** The **most likely case** is the single scenario with the largest weight: Normal, at $100 million. The scenario-weighted profit is $67 million, which is 33% lower.

#### Why the two numbers differ

Start at the most likely result, 100, and measure how far each other scenario pulls away from it:

| Scenario | Distance from 100 | Weight | Pull on the average |
| --- | --- | --- | --- |
| Boom | +30 | 10% | +3 |
| Bust | −180 | 20% | −36 |
| **Total** |  |  | **−33** |

So the average is $100 - 33 = 67$. **Both the chance and the distance matter.**

Picture each scenario as a block on a beam. Block height shows its weight, and block position shows its profit. The average is where the beam balances.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 280" role="img" style="max-width:100%;height:auto">  
<title>Scenario balance beam (svg_diagram)</title>  
<desc>Blocks at minus 80, 100 and 130 with weights 20, 70 and 10 percent balance at 67.</desc>  
<rect x="0" y="0" width="600" height="280" fill="`#ffffff`" />  
<text x="20" y="24" font-size="14" fill="`#111111`">Scenario balance beam (svg_diagram), $ millions</text>  
<line x1="50" y1="204" x2="550" y2="204" stroke="`#333333`" stroke-width="8" />  
<rect x="72" y="160" width="36" height="40" fill="`#c0504d`" />  
<rect x="432" y="60" width="36" height="140" fill="`#4f81bd`" />  
<rect x="492" y="180" width="36" height="20" fill="`#6aa84f`" />  
<text x="90" y="150" font-size="13" text-anchor="middle" fill="`#111111`">Bust 20%</text>  
<text x="450" y="50" font-size="13" text-anchor="middle" fill="`#111111`">Normal 70% (most likely)</text>  
<text x="525" y="170" font-size="13" text-anchor="middle" fill="`#111111`">Boom 10%</text>  
<text x="90" y="228" font-size="13" text-anchor="middle" fill="`#111111`">−80</text>  
<text x="450" y="228" font-size="13" text-anchor="middle" fill="`#111111`">100</text>  
<text x="510" y="228" font-size="13" text-anchor="middle" fill="`#111111`">130</text>  
<polygon points="384,208 368,240 400,240" fill="`#111111`" />  
<text x="384" y="260" font-size="14" text-anchor="middle" fill="`#111111`">Balance point: 67</text>  
</svg>

No single year in our three stories earns 67. It summarises all of them under the chosen weights, so report it **alongside** the scenarios: $67 million on average, with a 20\% chance of losing $80 million.

#### The same example in a spreadsheet

|  | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- |
| 1 | Scenario | Weight (%) | Revenue | Costs | Profit |
| 2 | Normal | 70 | 500 | 400 | `=C2-D2` |
| 3 | Boom | 10 | 560 | 430 | `=C3-D3` |
| 4 | Bust | 20 | 240 | 320 | `=C4-D4` |
| 5 | Weight total | `=SUM(B2:B4)` |  |  |  |
| 6 | Weighted profit | `=IF(B5=100,(B2*E2+B3*E3+B4*E4)/100,"FIX WEIGHTS")` |  |  |  |

Cells B2 to D4 hold typed inputs. Column E and rows 5 and 6 calculate from them. The `IF` stops the sheet from showing a result when the weights are incomplete.

### Faded Example

An events company has base revenue of $200 million. Each scenario changes that base ($ millions):

| Scenario | Weight | Revenue change | Operating costs |
| --- | --- | --- | --- |
| Steady | 60% | +5% | 170 |
| Surge | 15% | +20% | 190 |
| Slump | 25% | −30% | 150 |

> [!question] Fill the missing steps  
> **Step 1 (done for you).** Steady revenue is $200 \times 1.05 = 210$, so profit is $210 - 170 = 40$.
>
> **Step 2.** Surge profit = ______
>
> **Step 3.** Slump profit = ______
>
> **Step 4.** Weight total = ______
>
> **Step 5.** Scenario-weighted profit = ______
>
> **Step 6.** How does it compare with the most likely case, and why?

> [!check]- Answer & Why  
> **Step 2.** $200 \times 1.20 - 190 = 50$.
>
> **Step 3.** $200 \times 0.70 - 150 = -10$. A 30% fall uses the multiplier 0.70, not 0.30.
>
> **Step 4.** $60\% + 15\% + 25\% = 100\%$.
>
> **Step 5.** $0.60(40) + 0.15(50) + 0.25(-10) = 24 + 7.5 - 2.5 = 29$.
>
> **Step 6.** The most likely profit is 40, but the weighted profit is 29. Measured from 40, the slump pulls down by $0.25 \times 50 = 12.5$, while the surge pulls up by only $0.15 \times 10 = 1.5$. The net pull is −11.

### Boundary Conditions & Failure Modes

#### 1. A scenario is missing

Suppose the warehouse proposal lists only Normal (70%) and Boom (10%). Adding the contributions gives 83, with 20% of the possibilities unaccounted for. Dividing by 80% gives 103.75, which silently assumes a bust cannot happen. **Find the missing story. Do not just rescale the weights.**

#### 2. Alternative worlds are confused with successive years

Take two multipliers, 1.50 and 0.50.

| Situation | Operation | Result on a base of 100 |
| --- | --- | --- |
| **Either** one happens, 50% each | Weight and add | $0.5(150) + 0.5(50) = 100$ |
| **Both** happen, one year after the other | Multiply | $100 \times 1.50 \times 0.50 = 75$ |

Scenarios are "either/or". Compounding is "and then".

#### 3. A payment rule is applied after averaging

A one-year project ends with cash of 150 (80% chance) or 30 (20% chance). A lender is owed 80 and is paid first. The owners get what remains.

The average cash is $0.8(150) + 0.2(30) = 126$.

> [!question] Checkpoint 3  
> Someone says: "Average cash is 126, so the lender averages 80 and the owners average 46." Test this scenario by scenario.

> [!check]- Answer & Why
>
| Scenario | Weight | Lender: `MIN(cash, 80)` | Owners: `MAX(cash-80, 0)` |
| --- | --- | --- | --- |
| Good | 80% | 80 | 70 |
| Bad | 20% | 30 | 0 |
| **Weighted** | **100%** | **70** | **56** |
>
> The claim is wrong. Averaging first hides the bad case, in which the lender is not fully repaid. The two averages still total 126.
>
> **Rule:** apply caps, floors, and `IF`, `MIN` or `MAX` rules inside each scenario first. Then weight the results.

#### 4. Percentages have different bases

One division earns a 10% margin on $900 of revenue. Another earns 30\% on $100. The simple average margin is 20%, but the combined margin is:

$$
\frac{90 + 30}{900 + 100} = 12\%
$$

A margin is a share of revenue, so **revenue supplies the weights**.

#### 5. The average hides the risk

A guaranteed profit of 67 and the warehouse have the same average. Only the warehouse can lose 80. Always show the bad results and their weights next to the average.

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back. You are ready to move on when you can calculate each result **and** explain the gap in your own words.

> [!question] Problem 1: Outdoor concert  
> Amounts are in $ thousands. There are only three possible scenarios.
>
| Weather | Weight | Revenue | Costs |
| --- | --- | --- | --- |
| Sunny | 65% | 900 | 600 |
| Cloudy | 20% | 750 | 580 |
| Storm | ? | 100 | 500 |
>
> Find the storm weight and the scenario-weighted profit. Explain how it compares with the most likely profit.

> [!check]- Answer & Why  
> The storm weight is $100\% - 65\% - 20\% = 15\%$. The profits are 300, 170 and −400.
>
> $$
> 0.65(300) + 0.20(170) + 0.15(-400) = 195 + 34 - 60 = 169
> $$
>
> The most likely profit is $300,000, but the weighted profit is $169,000. The storm has a small weight but sits $700,000 below the sunny result. Its large distance gives it a strong pull.

> [!question] Problem 2: A loan  
> A lender hands over $100 and is promised $110 in one year. There is a 90% chance of receiving $110 and a 10\% chance of receiving only $40. A colleague says, "We will most likely earn 10%, so our average gain is 10%." Evaluate the claim.

> [!check]- Answer & Why
>
> $$
> 0.90(110) + 0.10(40) = 99 + 4 = 103
> $$
>
> The average repayment is $103, a multiplier of 1.03, so the average gain is **3%**. The most likely gain is 10%, but this loan cannot pay more than promised to offset the bad case. A promised amount is not the same as an average amount.

> [!question] Problem 3: A product launch  
> A launch has an 80% chance of losing $10 million and a 20\% chance of gaining $150 million. A manager says, "It will most likely lose money, so its average result is a loss." Is that right?

> [!check]- Answer & Why  
> No.
>
> $$
> 0.80(-10) + 0.20(150) = -8 + 30 = 22
> $$
>
> The average is a **gain of $22 million**, although a loss happens 80% of the time. The average can be above the most likely result as well as below it. A positive average does not settle whether to launch: the company must also be able to withstand the likely loss.

### Retention Anchors

**Decision triggers**

- "Most likely", "base case" or a single forecast number: ask what the other scenarios are, and whether the number is one scenario or a weighted result.
- A fixed promise, cap or floor: calculate it inside each scenario.
- An average of percentages: ask what base each percentage applies to.

**Invariants**

- Scenarios do not overlap, and their weights total 100%.
- With weights of zero or more, the weighted average lies between the smallest and largest values. A result outside `MIN` to `MAX` signals an error.

**Error traps**

| Trap | Correction |
| --- | --- |
| Most likely equals average | Count every scenario's weight and distance |
| Adding results without weights | Multiply each result by its weight |
| Dropping a minus sign | A loss must reduce the total |
| Averaging, then applying a payment rule | Apply the rule, then average |

**One-sentence model:** the most likely case is the biggest block, while the average is the balance point of all the blocks.

**Next:** this unit compared results within the same single year. The next unit, *A Dollar Later Is Worth Less*, asks what changes when money arrives at different times.
