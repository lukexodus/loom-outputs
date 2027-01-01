## Between Rate Cases: Lag and the Sales Incentive

### Advance Organizer

You can already add up what a utility is allowed to collect, and you have seen parties argue over it. This unit starts **the day after the decision**, when prices are set and real life stops matching the plan.

- **Build the Revenue Requirement (ch07.it04):** allowed revenue covers operating costs, depreciation and a return on the rate base.
- **The Rate Case as a Contest (ch07.it05):** the utility files a request, others challenge it, and the commission issues an **order** (its written decision).

The problem to solve: **if costs or sales change after prices are fixed, who gains and who loses?**

### Entry Prediction

> [!question] Commit before reading on  
> Bayview Electric (a made-up utility) gets an order that sets its prices so that it should earn a $25 million profit. Next year a hot summer raises electricity sales by 2%. Its costs, apart from fuel, come in exactly as planned, and fuel is billed to customers at cost.
>
> What is Bayview's profit?  
> (A) $25 million (B) $25.5 million (C) $27 million

> [!check]- Answer & Why  
> **(C) $27 million.** The order fixed a *price per kilowatt-hour*, not a profit. The extra sales bring in $2 million more, and no extra non-fuel cost absorbs it, so all $2 million becomes profit. (A) treats profit as guaranteed. (B) assumes profit grows in the same proportion as sales. The sections below show why it grows four times as fast.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one page of the order

| Line in Bayview's order | Per year |
| --- | --- |
| Non-fuel operating costs | $40 million |
| Depreciation | $20 million |
| Interest on $250 million of debt at 6\% | $15 million |
| Profit: 10% return on $250 million of equity | $25 million |
| **Allowed non-fuel revenue** | **$100 million** |
| Expected (test-year) sales | 1,000 GWh, which is 1,000 million kWh |
| **Non-fuel price** = $100 million ÷ 1,000 million kWh | **$0.10 per kWh** |

Fuel is a **pass-through**: customers pay an extra $0.05 per kWh, exactly what the fuel costs. It raises revenue and cost equally, so we can leave it out of profit. We also ignore income tax and assume the whole bill is charged per kWh.

#### Representational: what moves and what stays

In the short run, poles, wires, staff and loan payments cost about the same whether customers use a little more or a little less.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 300" width="100%" role="img" aria-label="Three revenue bars with an identical 75 million dollar cost block and profit slices of 23, 25 and 27 million dollars">  
<title>Fixed cost block, moving profit slice (svg_diagram)</title>  
<text x="230" y="18" text-anchor="middle" font-size="14" fill="currentColor">Non-fuel revenue, \$ million (svg_diagram)</text>  
<rect x="50" y="100" width="90" height="150" fill="`#64748b`" />  
<rect x="185" y="100" width="90" height="150" fill="`#64748b`" />  
<rect x="320" y="100" width="90" height="150" fill="`#64748b`" />  
<rect x="50" y="54" width="90" height="46" fill="`#15803d`" />  
<rect x="185" y="50" width="90" height="50" fill="`#15803d`" />  
<rect x="320" y="46" width="90" height="54" fill="`#15803d`" />  
<line x1="35" y1="50" x2="425" y2="50" stroke="currentColor" stroke-dasharray="5 4" />  
<g font-size="13" fill="`#ffffff`" text-anchor="middle">  
<text x="95" y="82">profit 23</text>  
<text x="230" y="80">profit 25</text>  
<text x="365" y="78">profit 27</text>  
<text x="95" y="180">cost 75</text>  
<text x="230" y="180">cost 75</text>  
<text x="365" y="180">cost 75</text>  
</g>  
<g font-size="13" fill="currentColor" text-anchor="middle">  
<text x="95" y="270">Sales −2%</text>  
<text x="230" y="270">Test year</text>  
<text x="365" y="270">Sales +2%</text>  
<text x="230" y="292">Dashed line: revenue planned in the order (100)</text>  
</g>  
</svg>

The grey block stays put, so every change in revenue lands on the green slice. Profit is one quarter of revenue, so a 2% change in revenue is an **8%** change in profit. The return on equity moves from the allowed 10% to 9.2% or 10.8%.

#### Abstract: the invariant rule

Let $\Pi$ be profit, $p$ the non-fuel price, $Q$ the kWh sold and $C$ the non-fuel cost (including interest and depreciation). The symbol $\Delta$ means "change in". While the price is held:

$$
\Pi = pQ - C \qquad\Rightarrow\qquad \Delta\Pi = p\,\Delta Q - \Delta C
$$

Check the hot summer: $\Delta\Pi = \$0.10 \times 20 \text{ million kWh} - 0 = +\$2 \text{ million}$.

### First-Principles Mechanism & Misconceptions

#### Regulatory lag: prices wait, costs do not

**Regulatory lag** is the delay between a change in costs or sales and a price reset that accounts for it. During that delay the utility keeps the gain or absorbs the loss.

Suppose Bayview reorganizes its repair crews in year 1 and saves $4 million a year. New prices from the next rate case start in year 3.

| Year | Price reflects the saving? | Profit (sales as planned) | Who benefits from the saving |
| --- | --- | --- | --- |
| 1 | No | $29 million | Utility |
| 2 | No | $29 million | Utility |
| 3 | Yes | $25 million | Customers |

So lag gives a **temporary reason to cut costs**. It cuts the other way too: if operating costs rise $3 million, profit drops to $22 million until prices are reset, which pushes the utility to file a new case.

#### The throughput incentive: more kWh, more profit

*Throughput* means the volume flowing through a system, here the kWh delivered. The **throughput incentive** is the utility's reason to want more sales and to dislike lost sales while the price is held.

The cause is a gap between two numbers. One more kWh brings Bayview $0.10 of non-fuel revenue but adds almost no non-fuel cost. An efficiency program that helps customers use 20 million fewer kWh would therefore cost Bayview $2 million of profit a year until the next reset, before counting the cost of running the program.

**Boundary condition:** the incentive is as large as the price *minus the extra cost of serving one more kWh*. If that extra cost rose above the price, more sales would reduce profit.

#### Misconception: "Profit is fixed between rate cases"

> [!question] Predict  
> A colleague says: "The commission allowed $25 million, so a mild year cannot change Bayview's profit." Sales fall 5%. What happens?

> [!check]- Answer & Why  
> **Refute:** $\Delta\Pi = \$0.10 \times (-50 \text{ million kWh}) = -\$5$ million. Profit is $20 million, a 20% drop, and the return on equity is 8%.
>
> **Repair:** The commission set a price that would produce $25 million *if* sales and costs matched the test year. The allowed return is a target built into a price, not a promised payment.

#### Revenue decoupling: hold the dollars, let the price adjust

**Revenue decoupling** breaks the link between kWh sold and revenue kept. The commission fixes the allowed non-fuel revenue in dollars. Afterwards, a **true-up** (a later correction) collects any shortfall from customers or refunds any excess through a small price change.

**Worked example: Bayview's sales fall 2%.**

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Allowed revenue | $100 million | This is what is now held steady. |
| 2. Collected in year 1 | $0.10 × 980 million kWh = $98 million | Customers pay the posted price. |
| 3. Shortfall | $100 million − $98 million = $2 million | This goes on a running tally as money owed to the utility. |
| 4. Year-2 surcharge | $2 million ÷ 980 million expected kWh ≈ $0.00204 per kWh | The debt is spread over future sales. |
| 5. Year-1 profit | $98 million + $2 million owed − $75 million = $25 million | We count the owed money in the year that created the gap. |

If sales had *risen* 2%, the utility would have collected $102 million and refunded $2 million. If year-2 sales miss the expected figure, the leftover difference stays on the tally for the next true-up.

With decoupling, the revenue term no longer depends on $Q$:

$$
\Delta\Pi = -\,\Delta C
$$

Cost savings still raise profit and cost overruns still lower it. **Lag on costs remains; only the sales effect is removed.**

#### Two loops you can draw

This is the bathtub model from ch00.it05. The tally is a stock, filled by shortfalls and drained by surcharges. Both loops below are balancing loops with delays.

```mermaid
flowchart TD
    A["Rate case uses test-year costs and sales"] --> B["Price per kWh is held"]
    B --> C["Revenue = price x actual sales"]
    C --> D["Profit = revenue kept - actual cost"]
    E["Actual cost drifts"] --> D
    D -->|"Slow loop: next rate case (regulatory lag)"| A
    C -->|"Decoupling only"| F["Tally: allowed - collected"]
    F -->|"Faster loop: surcharge or refund"| B
```

#### What decoupling does not do

- **It does not reward efficiency programs.** It removes the lost-sales penalty, which is a narrower thing than paying the utility to save energy.
- **It does not remove capital bias (ch07.it06).** A larger rate base still earns a larger return.
- **It does not leave risk where it was.** Weather and economic swings in sales now move customers' prices instead of utility profit. Whether the allowed return should fall as a result is argued in rate cases.

**Does rate-of-return regulation reward capital efficiency?** The return formula does not: it pays more when more prudent capital is in the rate base. Lag supplies a temporary reward. A utility that spends less capital than the order assumed keeps the difference in costs for now, but at the next case its rate base is smaller and so is its allowed profit.

### Contrasting Cases

Each row starts from Bayview's test year, before any price reset. Profit is in millions.

| Event | Change in sales or cost | Without decoupling | With decoupling | What differs |
| --- | --- | --- | --- | --- |
| Mild summer | Sales −3% | $22 | $25 | Decoupling absorbs a loss. |
| Hot summer | Sales +3% | $28 | $25 | Decoupling also removes a windfall. |
| Better crew scheduling | Cost −$5 | $30 | $30 | Cost savings are untouched. |
| **Non-example:** fuel price doubles | Fuel revenue and fuel cost rise together | $25 | $25 | Pass-through handles it; neither lag nor decoupling changes profit. |

#### Faded example: your turn

Hillcrest Power's order allows $60 million of non-fuel revenue on 500 GWh. Its planned non-fuel cost is $48 million and its equity is $120 million. Next year sales fall 4\% and costs rise by $1 million.

> [!question] Step 1  
> Find the non-fuel price and the planned profit.

> [!check]- Answer & Why  
> Price = $60 million ÷ 500 million kWh = **$0.12 per kWh**. Planned profit = $60 million − $48 million = **$12 million**, a 10% return on equity. The price comes from test-year figures and then stays put.

> [!question] Step 2  
> Find profit and return on equity without decoupling.

> [!check]- Answer & Why  
> Sales are 480 million kWh, so revenue is $57.6 million. Cost is $49 million. Profit is **$8.6 million**, a return of about **7.2\%**. Lost sales took $2.4 million and higher cost took another $1 million.

> [!question] Step 3  
> Find profit with decoupling, and the surcharge if next year's expected sales are 480 million kWh.

> [!check]- Answer & Why  
> Profit = $60 million − $49 million = **$11 million** (about 9.2\%). The surcharge is $2.4 million ÷ 480 million kWh = **$0.005 per kWh**. Decoupling restores the lost revenue but not the $1 million cost increase.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a small percentage change in sales can cause a much larger percentage change in profit between rate cases.

> [!check]- Answer & Why  
> The price is held, and most non-fuel cost does not move with sales in the short run. The whole revenue change therefore lands on profit, which is only a thin slice of revenue. A small share of the large total is a large share of the small slice.

> [!question] 2. Discrimination  
> A utility has decoupling and fuel pass-through. Which of these change its profit before the next rate case: (a) a cool summer, (b) a higher tree-trimming bill, (c) customers installing efficient appliances, (d) a jump in fuel price?

> [!check]- Answer & Why  
> **Only (b).** It is a non-fuel cost change, and lag leaves it with the utility. (a) and (c) change sales, which the true-up neutralizes. (d) is passed through.

> [!question] 3. Novel transfer  
> A water utility's price of $2.00 per cubic meter (m³) was set on 10 million m³ of sales and $17 million of cost, for a $3 million profit. A drought rule cuts use to 9 million m³. Each m³ not delivered saves $0.30 of pumping cost, which is *not* passed through. Find profit with and without decoupling.

> [!check]- Answer & Why  
> Cost falls to $16.7 million.
>
> - **Without:** $18 million − $16.7 million = **$1.3 million**.
> - **With:** $20 million − $16.7 million = **$3.3 million**, with a surcharge of $2 million ÷ 9 million m³ ≈ $0.22 per m³ if use stays at 9 million.
>
> Profit under decoupling *rises* because revenue is held while cost falls. The rule $\Delta\Pi = -\Delta C$ applies to any cost change, including one caused by lower sales.

> [!question] 4. Spiral link  
> A commission adopts decoupling and announces: "The utility now has no reason to prefer building a new substation over paying customers to reduce their use." Assess this.

> [!check]- Answer & Why  
> It overstates what changed. Decoupling removes the loss from lower sales, so one obstacle to the customer-side option is gone. The substation can still enter the rate base and earn a return, while payments treated as operating expense earn none. The capital bias from ch07.it06 remains.

### Retention Anchors

**Primitives**

- **Regulatory lag:** prices respond to changed costs or sales only after a delay.
- **Throughput incentive:** with a held price above the extra cost per unit, more units mean more profit.
- **Revenue decoupling:** allowed dollars are held, and prices are trued up when sales miss.

**Causal edges**

- Held price + sales change → revenue change → profit change (without decoupling).
- Held price + cost change → opposite profit change (with or without decoupling).
- Sales shortfall + decoupling → tally → surcharge; excess → refund.
- Next rate case → prices reset → earlier savings pass to customers.

**Refuted**

- "Profit is fixed between rate cases." A price is fixed; profit moves with sales and costs.
- "Decoupling guarantees profit." Cost changes still move it.
- "Rate-of-return regulation rewards capital efficiency." The return grows with rate base; lag rewards savings only for a while.
