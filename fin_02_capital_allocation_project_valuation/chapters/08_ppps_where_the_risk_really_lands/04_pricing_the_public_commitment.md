## Pricing the Public Commitment

### Advance Organizer

**Goal.** Work out what a government's promises in an infrastructure deal cost in today's money, both on a scenario-weighted basis and in a bad case.

**When to use this.** Use it when a public body signs a **public-private partnership** (PPP: a private company builds and runs a public asset under a long contract) and promises money in either of these ways:

- An **availability payment** is a fee the government pays for keeping the asset open and up to standard.
- A **revenue guarantee** is a promise to top up the operator's revenue if it falls below an agreed **floor**.

**What you bring.**

- From *How Risk Comes Home*: guarantees can return to the public a risk that seemed to have moved to the private operator.
- From *Weighted Averages and Scenarios*: multiply each outcome by its weight, with weights summing to 100%, then add.
- From *Valuing a Stream of Cash*: multiply each year's cash by that year's discount factor $1/(1+r)^t$, then add.

#### The case

A city signs a five-year package. All amounts are in millions (M), paid at the end of each year, and the discount rate is 10%. Five years keeps the arithmetic short; real concessions often run for decades.

- **Access road:** the city pays 40 M per year, assuming the road meets its standard.
- **Toll bridge:** the city tops up toll revenue to a floor of 50 M per year.

| Traffic scenario (lasts all 5 years) | Weight | Toll revenue per year |
| --- | --- | --- |
| High | 30% | 60 |
| Base | 50% | 52 |
| Low | 20% | 30 |

The city's budget memo says: "Base-case revenue of 52 is above the floor of 50, so the guarantee costs nothing."

> [!question] Entry Prediction  
> Is the memo right? Before reading on, estimate what the guarantee costs in today's money.

> [!check]- Answer & Why  
> The memo is wrong. The scenario-weighted cost is about **15.2 M** today, and in the low-traffic case it is about **75.8 M**.
>
> The memo looked at one forecast. The guarantee only pays when things go worse than that forecast, so checking the base case alone hides the whole cost.

### Conceptual Why + Worked Example

#### Why a promise has a cost before any cash moves

Think of an insurer that has sold a fire policy. No house has burned, yet the insurer has taken on something costly: it must pay if one does. A city that signs a guarantee is in the insurer's position, often without collecting any premium.

The comparison has a limit. An insurer pools many largely separate houses, so claims tend to average out. A city may have one bridge, and low traffic can persist for years, perhaps while tax revenue is also weak.

An obligation to pay **only if** an uncertain event happens is called a **contingent liability**. The term is used here in its plain finance sense. The guarantee is one. The availability payment is a **committed payment**: it is scheduled, although it can be reduced if the operator misses the standard.

#### The procedure

```mermaid
flowchart TD
    A["Read each public promise in the contract"] --> B{"Does payment depend on an uncertain event?"}
    B -- "No: committed" --> C["List the payment for each year"]
    B -- "Yes: contingent" --> D["Compute the payment inside each scenario"]
    D --> E["Weight the payments by scenario"]
    D --> F["Keep the bad-case payments separately"]
    C --> G["Discount each year to today"]
    E --> G
    F --> G
    G --> H["Report weighted cost and bad case side by side"]
```

#### Step 1: Value the committed payments

The **present value of committed payments** is what the scheduled stream is worth today:

$$
PV = \sum_{t} \text{Payment}_t \times \frac{1}{(1+r)^t}
$$

| Year | 1 | 2 | 3 | 4 | 5 | Total |
| --- | --- | --- | --- | --- | --- | --- |
| Discount factor at 10% | 0.9091 | 0.8264 | 0.7513 | 0.6830 | 0.6209 | 3.7907 |

The payment is the same every year, so you can multiply once by the total of the factors:

$$
40 \times 3.7907 \approx 151.6 \text{ M}
$$

*Why:* the simple total of 200 M adds money from different dates as if it were equally valuable. Discounting puts it all on today's footing.

#### Step 2: Compute the guarantee inside each scenario

$$
\text{Top-up} = \max(0,\ \text{Floor} - \text{Revenue})
$$

*Why `MAX`:* when revenue beats the floor, the city pays zero. It does not receive the surplus back under this contract.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" width="100%" role="img" aria-label="Revenue by scenario against the 50 M floor (svg_diagram)">  
<title>The guarantee pays only the gap below the floor (svg_diagram)</title>  
<line x1="60" y1="280" x2="600" y2="280" stroke="currentColor" stroke-width="1.5" />  
<rect x="100" y="40" width="90" height="240" fill="`#4a90a4`" />  
<rect x="280" y="72" width="90" height="208" fill="`#4a90a4`" />  
<rect x="460" y="160" width="90" height="120" fill="`#4a90a4`" />  
<rect x="460" y="80" width="90" height="80" fill="`#d9822b`" fill-opacity="0.35" stroke="`#d9822b`" stroke-width="2" />  
<line x1="60" y1="80" x2="600" y2="80" stroke="currentColor" stroke-width="2" stroke-dasharray="7 5" />  
<g fill="currentColor" font-size="14" font-family="sans-serif" text-anchor="middle">  
<text x="145" y="30">Revenue 60</text>  
<text x="325" y="62">Revenue 52</text>  
<text x="505" y="225">Revenue 30</text>  
<text x="505" y="125">Top-up 20</text>  
<text x="600" y="72">Floor 50</text>  
<text x="145" y="302">High (30%)</text>  
<text x="325" y="302">Base (50%)</text>  
<text x="505" y="302">Low (20%)</text>  
<text x="145" y="324">City pays 0</text>  
<text x="325" y="324">City pays 0</text>  
<text x="505" y="324">City pays 20</text>  
</g>  
</svg>

#### Step 3: Weight the payments, then discount

The **scenario-weighted cost of a guarantee** weights the *payments*, not the revenue:

$$
0.30(0) + 0.50(0) + 0.20(20) = 4 \text{ M per year}
$$

$$
4 \times 3.7907 \approx 15.2 \text{ M}
$$

*Why the order matters:* weighted-average revenue is $0.30(60) + 0.50(52) + 0.20(30) = 50$, exactly the floor. Feeding that average into `MAX` gives zero. The good years pull the average up, but they do not refund the city for the bad ones.

In a spreadsheet, keep the floor in an input cell and compute one top-up per scenario, such as `=MAX(0, $B$1 - B4)`, where B1 holds the floor and B4 holds that scenario's revenue.

#### Step 4: Show the bad case separately

If traffic is low in all five years:

$$
20 \times 3.7907 \approx 75.8 \text{ M}
$$

*Why:* 15.2 M is a weighted cost, not a forecast of the bill. Under these three scenarios the city pays either nothing or 75.8 M in present value. The city needs to know whether it could carry the larger figure.

| Public commitment (today's money) | Scenario-weighted | Low-traffic case |
| --- | --- | --- |
| Availability payments | 151.6 | 151.6 |
| Revenue guarantee | 15.2 | 75.8 |
| **Total** | **166.8** | **227.4** |

The private operator runs the bridge, but the city still carries the traffic shortfall below the floor. The PPP moved only part of the risk. The guarantee may also help the operator borrow more cheaply, because lenders are relying partly on the city.

#### Check the load-bearing weight

The 20% weight on low traffic is a judgement. Move weight between Base and Low and watch the result:

| Weight on Low | 10% | 20% | 35% |
| --- | --- | --- | --- |
| Weighted guarantee cost | 7.6 | 15.2 | 26.5 |

You can also reverse-solve. If the city will accept at most 25 M of weighted guarantee cost, the break-even weight is $25 / (20 \times 3.7907) \approx 33\%$. The useful question becomes: "Could low traffic be more than a one-in-three chance?" Past forecasts for similar bridges, your reference class, help answer it.

### Faded Example

A city signs a four-year deal at a discount rate of 8%. It pays **22 M per year** in availability payments for a depot. It also guarantees a **30 M** yearly revenue floor on a bus line. The discount factors are 0.9259, 0.8573, 0.7938 and 0.7350, totalling **3.3120**.

| Scenario | Weight | Revenue | Top-up |
| --- | --- | --- | --- |
| High | 25% | 40 | 0 (done for you) |
| Base | 45% | 33 | ____ |
| Low | 30% | 18 | ____ |

> [!question] Fill the missing steps
>
> 1. Complete the two top-ups.
> 2. Find the weighted top-up per year.
> 3. Find the present value of the availability payments and of the weighted guarantee.
> 4. Find the total public commitment in the weighted and low cases.
> 5. Explain why using average revenue would mislead.

> [!check]- Answer & Why
>
> 1. Base: $\max(0, 30-33) = 0$. Low: $\max(0, 30-18) = 12$.
> 2. $0.30 \times 12 = 3.6$ M. The other scenarios add nothing.
> 3. Availability: $22 \times 3.3120 \approx 72.9$ M. Guarantee: $3.6 \times 3.3120 \approx 11.9$ M.
> 4. Weighted total: **84.8 M**. Low case: $(22+12) \times 3.3120 \approx$ **112.6 M**.
> 5. Average revenue is 30.25, just above the floor, so it suggests a zero cost. The average blends away the low scenario, which is the only one that triggers payment.

### Boundary Conditions & Failure Modes

| Where the simple version breaks | What goes wrong | What to do |
| --- | --- | --- |
| The guarantee has a cap | You overstate the city's top-up | Use `MIN(cap, MAX(0, floor − revenue))` |
| Payments rise with inflation | A flat stream understates them | Forecast nominal payments and use a nominal rate, or keep both real |
| Revenue changes from year to year | One yearly figure misses ramp-up shortfalls | Compute and weight each year separately, then discount |
| The contract includes termination compensation or debt guarantees | Your total omits other public promises | Add scenarios for each, without counting the same money twice |
| Renegotiation or rescue of an essential service is plausible | The city may pay more than the contract states | Show it as an added bad-case scenario with its assumption stated |

**The bad case is not always the maximum.** "Low" means revenue of 30. If toll revenue were zero, the top-up would be 50 M per year, or about 189.5 M in present value for the guarantee alone. State which you are reporting.

**One decimal place is not accuracy.** The figure 15.2 rests on guessed weights and revenue levels. Show the inputs and a range beside it.

**The discount rate matters too.** The 40 M availability stream is worth about 173.2 M at 5%, 151.6 M at 10% and 134.1 M at 15%. A higher rate makes the same promise look smaller, so always state the rate used.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A rail link is built during year 1, with no public payments. In years 2, 3 and 4 the city pays an availability fee of 30 M and guarantees ticket revenue of 45 M per year. The discount rate is 9%, with factors for years 1 to 4 of 0.9174, 0.8417, 0.7722 and 0.7084.
>
> Each scenario lasts all three operating years: Strong revenue 55 (20%), Middle 47 (50%), Weak 25 (30%).
>
> Find the weighted total commitment and the weak-case total. A colleague prices the guarantee from average revenue. How far off is that?

> [!check]- Answer & Why  
> **Timing:** use the factors for years 2 to 4: $0.8417 + 0.7722 + 0.7084 = 2.3223$. Using years 1 to 3 would price the payments as arriving a year early.
>
> **Availability:** $30 \times 2.3223 \approx 69.7$ M.
>
> **Guarantee:** top-ups are 0, 0 and 20. The weighted yearly payment is $0.30 \times 20 = 6$, worth $6 \times 2.3223 \approx 13.9$ M.
>
> **Weighted total:** about **83.6 M**. **Weak case:** $(30+20) \times 2.3223 \approx$ **116.1 M**.
>
> **Colleague:** average revenue is 42, giving a top-up of 3 per year, or about 7.0 M today. That is roughly half the correct 13.9 M. A nonzero answer can still be badly wrong, because strong revenue has been allowed to offset weak revenue.

> [!question] Transfer: a corporate promise  
> A company is asked to guarantee a supplier's bank loan in return for a fee of 4 M today. There is a 15% chance the company must pay 60 M at the end of year 3, and otherwise it pays nothing. The discount rate is 10%. Assume there is no other benefit to the company. A manager says, "An 85% chance of free money. Accept." What is your verdict?

> [!check]- Answer & Why  
> **Reject on these terms.** The weighted payment is $0.15 \times 60 = 9$ M in year 3, worth $9 \times 0.7513 \approx 6.8$ M today. The fee is 4 M, so the weighted value is about **−2.8 M**.
>
> **Bad case:** the payment is worth about 45.1 M today, or about 41.1 M after the fee.
>
> "Usually pays nothing" describes how often the cost occurs, not how large it is. The same method works without any PPP: identify the trigger, weight the payments, discount them and show the bad case. A real supplier relationship might bring other benefits, which you would test with a with-versus-without comparison.

### Retention Anchors

**Decision triggers**

- When you see "guarantee," "floor," "top-up" or "compensate if," look for a contingent liability.
- When a memo says "no cost in the base case," calculate the other scenarios.
- When you see a long stream of fees, value it in today's money rather than adding the raw amounts.

**Invariants**

- Apply the contract rule inside each scenario **first**, then weight.
- Discount each payment from the year it is paid.
- Report the weighted cost and the bad case together, with the rate and weights.

**Error traps**

- "It costs nothing until called." The obligation exists from signing, even if cash never moves.
- "The private partner took the risk." Check which losses the public has promised to cover.
- "The average revenue clears the floor." Some scenarios may still fall below it.
- "The answer is 15.2, so we know the cost." It is only as sound as its assumptions.
