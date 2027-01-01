## Inside the Filing: What Enters Rate Base

### Advance Organizer

In ch01.it04 you read what a utility **asks for** in a rate case. Now you open one box behind that request.

Recall from ch07.it01 that one set of wires is a natural monopoly, so a commission stands in for the missing competition. The commission must decide which of the utility's money should earn a **return**, meaning a yearly payment for keeping money tied up, much like interest.

The amount that earns this return is called the **rate base**. Think of it as the utility's own money still tied up in equipment that serves customers. To track it you need two things from earlier:

- **Bathtub model (ch00.it05):** a stock is the water in the tub, and it changes only through inflows and outflows.
- **Money across time (ch00.it08):** money tied up for a year has a price.

> [!question] Entry Prediction  
> Riverbend Light & Power (an invented utility) starts the year with a rate base of $500 million. During the year it spends $70 million on new equipment and $130 million on fuel, wages and tree trimming. Its old equipment is written down by $25 million. On what amount does it earn a return at year-end?
>
> A. $200 million B. $700 million C. $545 million D. $570 million

> [!check]- Answer & Why  
> **C, $545 million**: $500 + 70 - 25$. A counts only this year's spending. B adds all spending to the old total. D forgets that old equipment loses recorded value.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: walk the utility yard

Picture Riverbend's yard. A substation, poles and meters will still be working years from now. A thing like this is an **asset**. A fuel delivery gets burned, and a week of wages buys a week of work. Money for things used up like this is an **expense**.

An expense that the commission accepts is paid back through that year's bills, with no return added. An asset is paid back slowly, and the part not yet paid back earns a return.

<!-- tapestry-visual:start id=ch07.it02.v1 -->
![Utility yard split in two: a substation, poles and a meter tagged as rate base with value written down yearly, and a fuel delivery and crew payroll tagged as expense.](Attachments/ch07_it02_v1.jpg)
*Lasting equipment in service can enter rate base; things used up are expenses.*
<!-- tapestry-visual:end id=ch07.it02.v1 -->

The picture assumes each piece of equipment passes the two tests described below.

#### Representational: one asset, then the whole tub

Riverbend's new substation costs $40 million and should last 40 years. **Depreciation** is the yearly writing-down of an asset's recorded cost as it gets used. The simplest method, **straight-line**, takes equal slices:

$$
\text{yearly depreciation} = \frac{40 \text{ million}}{40 \text{ years}} = 1 \text{ million per year}
$$

| End of year | Written down so far | Still in rate base |
| --- | --- | --- |
| 0 (enters service) | $0 | $40 million |
| 1 | $1 million | $39 million |
| 10 | $10 million | $30 million |
| 40 | $40 million | $0 |

The amount still in rate base is called **net book value**. Each year's slice is charged to customers, which gives the utility its original money back bit by bit.

Compare this with the level annual payment from ch00.it08. Here the repaid slice stays equal, while the return is figured on a shrinking balance, so the return gets smaller each year.

Now pool all the assets into one tub:

```mermaid
flowchart LR
    A["Inflow: additions that qualify"] --> B[("Stock: rate base")]
    B --> C["Outflow: depreciation"]
    E["Expenses: fuel, wages, trimming"] --> F["That year's bills, no return"]
```

Expenses never enter the tub.

#### Abstract: the invariant rule

$$
RB_{end} = RB_{start} + A - D
$$

Here $RB$ is rate base, $A$ is **additions** (new assets that qualify) and $D$ is depreciation. This simplified rule covers the ordinary case. Real filings have further adjustments, noted below.

### First-Principles Mechanism & Misconceptions

#### The two tests

A commission is standing in for a market, so customers should pay a return only on things that serve them and were sensibly bought.

- **Used and useful:** is the asset actually in service and doing a job for customers?
- **Prudence:** was the decision and the price reasonable, given what the utility knew or could have known **at the time**?

```mermaid
flowchart TD
    S["An outlay"] --> Q1{"Buys a lasting asset?"}
    Q1 -->|No| X["Expense"]
    Q1 -->|Yes| Q2{"Used and useful?"}
    Q2 -->|No| O["Kept out of rate base for now or for good"]
    Q2 -->|Yes| Q3{"Prudent?"}
    Q3 -->|No| P["Imprudent part kept out"]
    Q3 -->|Yes| R["Enters rate base"]
```

Failing a test does **not** turn an asset into an expense. The commission then decides whether any of the money is recovered some other way. Expenses can also be refused if they were imprudent.

**Why judge prudence without hindsight?** Suppose a blackout post-mortem shows that a transformer failed. The failure alone does not prove a bad purchase. If inspection reports had warned of the fault and the utility ignored them, prudence is in real doubt.

#### Boundary conditions

- **Rarely used can still be useful.** A spare held for the largest single loss does a job by being ready.
- **Unfinished plant** normally waits, though some commissions let part of it in during construction.
- **Other people's money** does not count. If a developer pays for a line extension, the utility has no money tied up in that part.
- **Land** is normally not depreciated.
- **Real filings** may add items such as fuel held in stock, may average the start and end balances, and may adjust asset values (for example, for inflation).
- **Early retirement** leaves value not yet written down. The commission decides what happens to it.

#### Misconception 1: "Rate base is annual spending"

> [!question] Predict  
> Riverbend buys no new equipment next year but still buys fuel and pays staff. What happens to its $545 million rate base if depreciation is $27 million?

> [!check]- Answer & Why  
> **Refute:** it does not drop to zero, and it does not equal the fuel and wage bill.
>
> **Repair:** $545 + 0 - 27 = 518$ million. Rate base is a **stock** built up over many years. Spending is a flow, and only qualifying asset spending flows into the stock.

#### Misconception 2: "Everything the utility pays for earns a return"

> [!question] Predict  
> Fuel is essential and was bought at a fair price. Does it therefore earn a return like the substation?

> [!check]- Answer & Why  
> **Refute:** being necessary is not enough. Fuel that is burned leaves no lasting asset behind.
>
> **Repair:** accepted fuel cost is paid back in bills as an expense. The substation ties up money for decades, so its unrecovered value earns a return.

#### Three traps from earlier chapters

- **"Getting into rate base shows the spending was efficient."** The tests ask whether an asset serves customers and was reasonably bought. They award nothing extra for doing the same job with less money.
- **"The lowest levelized cost settles it."** Levelized cost (LCOE) is an average cost per MWh for a generator. It does not decide what enters rate base, and it can leave out the new wires and backup a project needs.
- **"A battery stores electricity like a fuel tank."** A battery converts electricity into chemical energy and back, with losses and limited duration. The battery is equipment. The electricity bought to charge it is an expense.

### Contrasting Cases

#### Worked example: Riverbend's filing

| Line in the filing | Amount | Sort | Why |
| --- | --- | --- | --- |
| New substation, in service | $40 M | Addition | Lasting, serving, reasonably bought |
| Poles and lines, in service | $20 M | Addition | Same |
| Smart meters, in service | $10 M | Addition | Same |
| Fuel | $90 M | Expense | Burned |
| Payroll | $35 M | Expense | Work already used |
| Tree trimming | $5 M | Expense | Routine upkeep |

1. **Sort first**, because only assets can enter the tub.
2. **Test the assets.** The filing shows all three in service, and we assume prudence: $A = 40 + 20 + 10 = 70$.
3. **Subtract depreciation**, because part of the old money has now been returned: $D = 25$.
4. **Roll forward:** $500 + 70 - 25 = 545$ million.

With a made-up return rate of 10%, the yearly return on $545 million would be $54.5 million. The next unit covers how the real rate is set.

#### Three cases side by side

| Case | Verdict | Deciding feature |
| --- | --- | --- |
| Spare transformer bought at a fair price, sitting ready | Normally in | Useful as reserve |
| Line in service, but bought at an inflated price with no comparison of offers | Reasonable cost in, excess may be kept out | Useful but partly imprudent |
| $90 M fuel bill, fairly priced (**non-example**) | Not rate base | No lasting asset |

A real case shows that the two tests are separate. Pennsylvania utilities cancelled nuclear plants they had started, and an administrative law judge found the decisions reasonable and prudent. A state law nevertheless required a facility to be used and useful before its cost could be charged. In *Duquesne Light Co. v. Barasch* (1989), the US Supreme Court held that this did not unconstitutionally take the utilities' property. Other places can draw this line differently. [Learn About the Law +2](https://caselaw.findlaw.com/court/us-supreme-court/488/299.html)

#### Faded example: your turn

> [!question] Northfield Power  
> Opening rate base is $800 M and depreciation is $40 M. All purchases were reasonably made.
>
| Line | Amount | Sort |
| --- | --- | --- |
| New feeder line, in service | $30 M | Addition |
| Fuel | $60 M | Expense |
| Substation, half built | $50 M | ? |
| Storm repair crew overtime | $8 M | ? |
| Grid battery, in service | $45 M | ? |
>
> Sort the last three lines, then find the closing rate base under the ordinary rule.

> [!check]- Answer & Why
>
> - **Half-built substation:** kept out for now. It is not yet used and useful.
> - **Overtime:** expense. It pays for work already used.
> - **Battery:** addition. It is lasting equipment in service.
>
> $800 + 30 + 45 - 40 = 835$ million. Total spending was $193 M, but only $75 M entered rate base.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why does depreciation reduce rate base, even when the equipment still works perfectly?

> [!check]- Answer & Why  
> Depreciation is charged to customers and returns part of the utility's original money. That part is no longer tied up, so it should stop earning a return. Depreciation is an accounting schedule, not a measure of physical condition.

> [!question] 2. Discrimination  
> Sort each: (a) a new transformer now in service, (b) diesel burned in a backup generator, (c) a finished plant that was never connected, (d) rebuilding a line that a sensible maintenance plan would have saved.

> [!check]- Answer & Why  
> (a) **Rate base**, if reasonably bought. (b) **Expense**, since it is used up. (c) **Kept out**, since it serves no one. (d) **Prudence is in question**. The new line may be useful, but the commission may keep out the cost that poor maintenance caused.

> [!question] 3. Solve for the unknown  
> A rate base goes from $600 M to $640 M while depreciation is $35 M. What were the additions?

> [!check]- Answer & Why  
> $A = 640 - 600 + 35 = 75$ million. Additions must first replace the $35 M that drained out, then supply the $40 M rise.

> [!question] 4. Novel transfer  
> A utility's opening rate base is $300 M. It puts a $120 M solar farm and its $30 M connecting line into service. It pays $50 M ahead for a battery not yet delivered, spends $6 M on panel cleaning and upkeep, and records $18 M of depreciation. A spokesperson says: "Only the solar farm counts, because it has the lowest levelized cost. The battery is stored electricity, so it is fuel." Evaluate the claim and find the closing rate base under the ordinary rule. Assume all decisions were prudent.

> [!check]- Answer & Why  
> $300 + 120 + 30 - 18 = 432$ million.
>
> - The **line also counts**. It is a lasting asset in service, and levelized cost plays no part in the sorting.
> - The **battery is equipment, not fuel**. It stays out for now because it is not in service.
> - The **cleaning and upkeep** are expenses.

> [!question] 5. Spiral link: the bathtub  
> A utility adds $25 M of qualifying assets every year and records $25 M of depreciation every year. It spends heavily on fuel too. What happens to rate base?

> [!check]- Answer & Why  
> It stays **flat**, because inflow equals outflow. Fuel spending does not matter here, since it never enters the tub. If additions exceeded depreciation, rate base would rise.

### Retention Anchors

**Key Points**

- **Rate base:** the utility's unrecovered money in qualifying assets, on which it earns a return.
- **Depreciation:** the scheduled writing-down of asset cost, which returns the original money in slices.
- **Used and useful:** is it serving customers?
- **Prudence:** was it reasonable on what was knowable then?

**Causal edges**

- Qualifying addition → rate base rises
- Depreciation → rate base falls
- Larger rate base, at the same return rate → more return dollars

**Refuted misconceptions**

- Rate base is **not** annual spending.
- **Not** every payment earns a return.
- Entry into rate base is **not** proof of efficiency.

**Next Steps:** ch07.it03 takes up the allowed return, which is how the commission sets the rate applied to the rate base you can now build.
