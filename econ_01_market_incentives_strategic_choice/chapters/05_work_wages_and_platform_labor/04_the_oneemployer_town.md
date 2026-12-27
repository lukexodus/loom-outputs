## The One-Employer Town

### Advance Organizer

**Where you are.** You have seen wages settle where labor demand meets labor supply, with many employers competing for workers. This unit removes that competition.

**Refreshers**

- **The Only Pharmacy in Town:** a lone seller has market power because buyers have few good substitutes.
- **Labor Shifts and Wage Gaps:** wages move when the demand for or supply of a kind of work shifts.
- **Monopoly Output and Markup:** to sell one more unit, a monopolist cuts the price on earlier units too, so its marginal revenue is below its price.

**Problem solved.** What happens to pay and jobs when workers have only one place to go?

> [!question] Entry Prediction  
> A mountain lodge is the only employer in its valley. It pays 3 cooks $80 a day each. To attract a 4th, it must pay $90, and all cooks get the same wage. The 4th cook would add $110 a day in revenue.
>
> Should the lodge hire the 4th cook? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No.** The wage bill (total daily pay) rises from $3 \times 80 = 240$ to $4 \times 90 = 360$. The 4th cook therefore costs **$120**, not $90: $90 for the new cook plus a $10 raise for each of the other 3. Paying $120 to gain $110 loses $10.

### Concrete-to-Abstract Model

#### Concrete: one cannery, six possible workers

Saltmarsh has one employer, a fish cannery. Other jobs are hours away. Each resident has a **willingness to accept**: the lowest daily pay that gets them to work.

We assume the cannery posts **one wage for everyone**. All amounts below are dollars per day. **Marginal revenue product (MRP)** is the extra revenue one more worker brings in.

| Worker hired | Wage needed to get this many | Total wage bill | Added cost of this hire | MRP of this hire |
| --- | --- | --- | --- | --- |
| 1st, Ana | 60 | 60 | 60 | 190 |
| 2nd, Ben | 70 | 140 | 80 | 170 |
| 3rd, Cara | 80 | 240 | 100 | 150 |
| 4th, Dev | 90 | 360 | **120** | **130** |
| 5th, Eli | 100 | 500 | **140** | **115** |
| 6th, Fay | 110 | 660 | 160 | 90 |

The cannery keeps hiring while the benefit covers the added cost.

- **Dev:** adds 130 and costs 120, so hire.
- **Eli:** adds 115 and costs 140, so stop.

The cannery hires **4 workers** and pays **90**, the lowest wage that attracts four.

#### Representational: see the gap (svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 360" role="img" aria-label="Hiring in a one-employer town (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>Hiring in a one-employer town (svg_diagram)</title>  
<path d="M60 20 V310 H500" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M60 184 H340 M60 128 H340 M340 310 V184" fill="none" stroke="currentColor" stroke-dasharray="3 4" opacity="0.5" />  
<polyline points="130,226 200,212 270,198 340,184 410,170 480,156" fill="none" stroke="`#2563eb`" stroke-width="2.5" />  
<polyline points="130,226 200,198 270,170 340,142 410,114 480,86" fill="none" stroke="`#dc2626`" stroke-width="2.5" stroke-dasharray="8 4" />  
<polyline points="130,44 200,72 270,100 340,128 410,149 480,184" fill="none" stroke="`#16a34a`" stroke-width="2.5" />  
<line x1="340" y1="184" x2="340" y2="128" stroke="currentColor" stroke-width="4" />  
<circle cx="340" cy="184" r="5" fill="`#2563eb`" />  
<circle cx="340" cy="128" r="5" fill="`#16a34a`" />  
<circle cx="410" cy="170" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
<g fill="currentColor">  
<text x="347" y="166">gap 40</text>  
<text x="488" y="90">Cost of one more</text>  
<text x="488" y="156">Wage needed</text>  
<text x="488" y="190">MRP</text>  
<text x="52" y="34" text-anchor="end">200</text>  
<text x="52" y="132" text-anchor="end">130</text>  
<text x="52" y="188" text-anchor="end">90</text>  
<text x="52" y="314" text-anchor="end">0</text>  
<text x="130" y="328" text-anchor="middle">1</text>  
<text x="200" y="328" text-anchor="middle">2</text>  
<text x="270" y="328" text-anchor="middle">3</text>  
<text x="340" y="328" text-anchor="middle">4</text>  
<text x="410" y="328" text-anchor="middle">5</text>  
<text x="480" y="328" text-anchor="middle">6</text>  
<text x="280" y="350" text-anchor="middle">Workers hired</text>  
<text x="66" y="18">Dollars per day</text>  
</g>  
</svg>

Read it in this order:

1. Find the last hire where MRP is still above the cost of one more (4 workers).
2. Drop **down to the wage-needed line** to find the pay (90).
3. The distance from that wage up to MRP is the gap (40).

The hollow circle marks what competing employers would reach: 5 workers at 100.

#### Abstract: name the pattern

- **Monopsony** is a market with a single buyer. Here, one employer is the only buyer of labor.
- **The marginal cost of hiring is above the wage**, because a raise for the newcomer also goes to those already hired.
- **The wage is below marginal revenue product.** Dev adds 130 but is paid 90.

For one more worker:

$$
\text{Marginal cost of hiring} = \text{new wage} + (\text{raise} \times \text{workers already hired})
$$

For Dev, that is $90 + (10 \times 3) = 120$.

```mermaid
flowchart TD
    A["Workers have few other places to work"] --> B["Wage must rise to attract one more"]
    C["One wage for everyone"] --> D["Raise also goes to current workers"]
    B --> D
    D --> E["Marginal cost of hiring is above the wage"]
    E --> F["Employer stops hiring sooner"]
    F --> G["Fewer workers"]
    G --> H["Lower wage is enough to attract them"]
    H --> I["Wage stays below marginal revenue product"]
```

**The invariant:** hire while MRP covers the **marginal cost of hiring**, then pay the wage that **supply** requires.

The earlier rule, "hire while MRP covers the wage," is the special case where one employer's hiring does not move the wage.

#### Who gains, who loses?

Suppose several competing employers offered these same jobs. Each could hire at the going wage without noticeably moving it. A wage of 100 would clear the market: five people want to work, and five are worth hiring.

| Daily outcome | Competing employers | One employer |
| --- | --- | --- |
| Workers hired | 5 | 4 |
| Wage | 100 | 90 |
| Workers' gain (pay minus willingness to accept) | 100 | 60 |
| Employers' gain (revenue minus wages) | 255 | 280 |
| Total gain | 355 | 340 |

The lower wage moves 40 from the four workers to the employer. Not hiring Eli destroys 15 of value: he adds 115, while working is worth giving up only at 100 or more to him. That loss of 15 is **deadweight loss**.

The employer gives up that 15 itself, but still comes out 25 ahead because it saves 40 in wages.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the only quarry

| Workers | Wage needed | Wage bill | Added cost | MRP |
| --- | --- | --- | --- | --- |
| 1 | 100 | 100 | 100 | 200 |
| 2 | 105 | 210 | 110 | 170 |
| 3 | 110 | 330 | 120 | 145 |
| 4 | 115 | 460 | 130 | 132 |
| 5 | 120 | 600 | 140 | 125 |

1. **Multiply wage by workers** to get the wage bill, because everyone receives the same wage.
2. **Subtract neighboring bills** to get the added cost, because a hiring decision depends on what *changes*.
3. **Compare added cost with MRP.** The 4th passes (132 against 130); the 5th fails (125 against 140).
4. **Read pay from the wage-needed column.** Four workers require 115, not the added cost of 130.
5. **Diagnose the gap.** The 4th worker adds 132 and earns 115, a gap of 17.

#### Faded example: the only resort

> [!question] Finish the diagnosis
>
| Workers | Wage needed | Wage bill | Added cost | MRP |
| --- | --- | --- | --- | --- |
| 1 | 70 | 70 | 70 | 150 |
| 2 | 74 | 148 | 78 | 120 |
| 3 | 78 | ? | ? | 100 |
| 4 | 82 | ? | ? | 90 |
| 5 | 86 | ? | ? | 88 |
>
> Fill the blanks. How many does the resort hire, at what wage, and why not one more?

> [!check]- Answer & Why
>
| Workers | Wage bill | Added cost | Decision |
| --- | --- | --- | --- |
| 3 | 234 | 86 | Hire: MRP of 100 covers it |
| 4 | 328 | 94 | Stop: MRP of 90 does not |
| 5 | 430 | 102 | MRP of 88 does not |
>
> The resort hires **3 workers at 78**. The trap is the 4th: MRP (90) exceeds the new wage (82), but the hire also raises three existing workers by 4 each. Its true cost is $82 + 12 = 94$.

#### Repair: "Only sellers can hold market power"

This is false. Market power is the ability to **move the price you face by changing how much you trade**. A large buyer can do that too.

| Question | Monopoly (one seller) | Monopsony (one buyer) |
| --- | --- | --- |
| Who has few alternatives? | Buyers | Sellers, here workers |
| What does trading one more do? | Lowers the price on earlier units | Raises the wage for earlier workers |
| Key wedge | Marginal revenue below price | Marginal cost of hiring above wage |
| What is held back? | Output sold | Workers hired |
| Price result | Higher price | Lower wage |

Buyer power still has a limit. The cannery cannot pay 60 and keep four workers, since only Ana will work for that. A lower wage means fewer willing workers.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Eli would work for 100 and would add 115. In two or three sentences, explain why the cannery still does not hire him.

> [!check]- Answer & Why  
> Hiring Eli requires raising the single wage from 90 to 100. He costs his 100 wage plus four raises of 10, a total of 140, which exceeds the 115 he adds. The employer therefore passes up a trade that would create value, because it compares its **own** added cost with its added revenue.

> [!question] 2. Transfer to new cases  
> **a.** A town's only delivery app pays one hourly rate. It has 100 riders at $10. Getting 110 riders requires $11, and each extra rider-hour brings the app $18. Should it expand to 110?
>
> **b.** Two more apps arrive and compete for the same riders. Assume revenue per rider-hour stays $18. What happens to the incentives?
>
> **c.** A single dairy plant buys milk from many farms with nowhere else to sell. A friend says, "It is a buyer, so it cannot have market power." Respond.

> [!check]- Answer & Why  
> **a. No.** The hourly wage bill rises from 1,000 to 1,210. Ten extra riders cost 210, or $21 each, while each brings in $18. The posted rate of $11 is not the marginal cost of hiring.
>
> **b.** Riders can now switch apps. A low rate loses riders to rivals, and one app's hiring has less power to set the going rate. Expect pay and total rider-hours to rise, with pay moving closer to $18. How close depends on how easily riders can switch and how strongly the apps compete.
>
> **c.** The plant can have market power as a buyer. If it must raise the price on **all** milk to draw out more, the marginal cost of buying exceeds that price. It gains by buying less at a lower price. A second buyer or cheaper transport to another market would weaken this power.

### Retention Anchors

**Core primitives**

- **Monopsony:** a single buyer.
- **Marginal cost of hiring:** the change in the total wage bill from hiring one more.
- **Wage gap:** marginal revenue product minus the wage.

**Causal chain**

Few other options → more workers require a higher wage → the raise goes to everyone → hiring one more costs more than the wage → fewer hires → lower wage, below MRP.

**Boundary conditions**

- **Many competing employers:** when each cannot noticeably move the wage, the marginal cost of hiring is about equal to the wage.
- **A separate wage for each worker:** if the cannery could pay each exactly their willingness to accept, it would hire all 5 and keep the gains above those wages. This mirrors price discrimination.
- **More than one employer:** buyer power can still exist in a weaker form if an employer must raise pay to attract more workers.

**Diagnostic question:** "To get one more, whose pay must rise?"
