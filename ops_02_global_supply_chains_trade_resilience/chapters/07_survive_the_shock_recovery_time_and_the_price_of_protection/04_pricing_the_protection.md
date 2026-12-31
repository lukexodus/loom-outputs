## Pricing the Protection

In March 2021 a fire stopped part of a Renesas chip plant in Japan, and restoring its output took roughly three months. That same month the container ship *Ever Given* blocked the Suez Canal for six days. A stress test can tell you how badly such an event would hurt. This unit asks the next question: **is the protection worth what it costs every year?**

### Advance Organizer

**Goal.** Work out how often a disruption must happen for a protective measure to pay for itself, then check whether you could survive without it.

**What you bring:**

- **Stress test (ch07.it02):** remove one supplier or route, then compare time-to-recover (TTR, days until supply is back) with time-to-survive (TTS, days you can keep operating). The shortfall, TTR − TTS, is the exposure gap.
- **Resilience toolkit (ch07.it03):** buffer stock, backup capacity, flexible design and early warning can each shrink the damage.
- **Rearranging an equation:** do the same operation to both sides until the unknown stands alone.

**When to use this.** Someone proposes spending money every year to guard against something that may not happen for a long time.

> [!question] Entry Prediction  
> Your firm paid $100,000 this year to hold extra chips. Nothing went wrong.
>
> 1. Was the money wasted?
> 2. A $20,000 early-warning service is also on offer. Is it the better buy because it is cheapest?

> [!check]- Answer & Why
>
> 1. **Not necessarily.** The money bought cover for the whole year, whether or not the cover was used. One quiet year cannot show whether the decision was good. You have to judge it across many years.
> 2. **Not on price alone.** A cheap measure may prevent very little. It can leave you facing a loss too large to survive. You need its price **and** what it saves.

### Conceptual Why + Worked Example

#### Three quantities

| Term | Plain meaning | When it happens |
| --- | --- | --- |
| **Annual resilience premium**, $P$ | Extra cost of the protection in an ordinary year | Every year |
| **Avoided loss**, $A$ | Loss without protection minus loss with it | Only when a disruption hits |
| **Break-even disruption frequency**, $f^*$ | How often disruption must occur for average savings to equal the premium | A threshold you calculate |

#### Why the formula works

Let $f$ be the average number of disruptions per year, counted over many years (Chance as Counting, ch00.it06). Let $L_0$ be the loss per event without protection and $L_1$ the loss with it.

- Average yearly cost without protection: $f \times L_0$
- Average yearly cost with protection: $P + f \times L_1$

Set them equal and rearrange:

$$
f L_0 = P + f L_1 \quad\Rightarrow\quad f (L_0 - L_1) = P \quad\Rightarrow\quad f^* = \frac{P}{A}
$$

If the true frequency is **above** $f^*$, the protection saves money on average. If it is below, the protection costs money on average, although you may still want it for survival.

You do not need to predict the date of the next fire. You only need to judge whether fires like it are more or less common than the threshold.

#### Worked example: one chip, one factory

*All figures are invented for teaching.* A firm builds water-pump controllers. It chose to buy, not make, the small chip that runs them, and one chip factory (a "fab") supplies it.

| Fact | Value |
| --- | --- |
| Stress test: fab removed | TTR 100 days, TTS 30 days |
| Margin lost per day of stoppage | $40,000 |
| Chips used per day, and price | 500 chips at $20 |
| Carrying cost rate | 25% per year |
| **Survival threshold** (largest single loss the firm can take and keep operating) | $2,000,000 |

**Step 1: Price the unprotected loss.** The gap is $100 - 30 = 70$ days, so $L_0 = 70 \times \$40{,}000 = \$2{,}800{,}000$.  
*Why first:* this exceeds the survival threshold. An average cannot rescue a firm that does not survive the event.

**Step 2: Price each premium.** Count only what each option adds per year.

- **Monitoring service:** $20,000.
- **40 extra days of chips:** the stock is worth $40 \times 500 \times \$20 = \$400{,}000$. The premium is its carrying cost, $25\% \times \$400{,}000 = \$100{,}000$. *Why not $400,000:* you still own the chips.
- **Reserved capacity at a second fab:** $150,000 reservation fee, plus $300,000 to test and approve the fab, spread over 5 years. That gives $\$150{,}000 + \$60{,}000 = \$210{,}000$.

**Step 3: Find the loss that remains, then the avoided loss.**

- **Monitoring:** earlier warning lets buyers find emergency stock that covers 5 days. $L_1 = 65 \times \$40{,}000 = \$2{,}600{,}000$, so $A = \$200{,}000$.
- **Buffer:** TTS rises to 70 days and the gap falls to 30. $L_1 = \$1{,}200{,}000$, so $A = \$1{,}600{,}000$.
- **Reserved capacity:** full supply arrives on day 45, leaving a 15-day gap. The backup chips also cost $100,000 extra during the event. $L_1 = \$600{,}000 + \$100{,}000 = \$700{,}000$, so $A = \$2{,}100{,}000$.

**Step 4: Divide.**

| Option | $P$ | $A$ | $f^* = P/A$ | About once in | Loss left | Survives? |
| --- | --- | --- | --- | --- | --- | --- |
| Monitoring | $20,000 | $200,000 | 0.10 | 10 years | $2.6M | **No** |
| Buffer | $100,000 | $1.6M | 0.0625 | 16 years | $1.2M | Yes |
| Reserved capacity | $210,000 | $2.1M | 0.10 | 10 years | $0.7M | Yes |

The cheapest option needs disruptions **more often** than the buffer does to pay off, and it still leaves a loss the firm cannot survive.

#### What "break-even" looks like

Picture exactly 16 years containing one disruption. You pay $16 \times \$100{,}000 = \$1.6$ million in premiums and avoid $1.6 million of loss. Fifteen of those years look "wasted", yet the books balance. "Once in 16 years" is an average rate, not a schedule. The event could arrive next month.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 380" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Expected annual cost against disruption frequency (svg_diagram)</title>  
<line x1="70" y1="320" x2="540" y2="320" stroke="currentColor" stroke-width="1" />  
<line x1="70" y1="30" x2="70" y2="320" stroke="currentColor" stroke-width="1" />  
<g fill="currentColor" text-anchor="end">  
<text x="62" y="324">0</text>  
<text x="62" y="227">200</text>  
<text x="62" y="131">400</text>  
<text x="62" y="34">600</text>  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="70" y="338">0</text>  
<text x="187" y="338">0.05</text>  
<text x="305" y="338">0.10</text>  
<text x="422" y="338">0.15</text>  
<text x="540" y="338">0.20</text>  
<text x="305" y="362">Disruptions per year (f)</text>  
</g>  
<text x="14" y="175" fill="currentColor" text-anchor="middle" transform="rotate(-90 14 175)">Average yearly cost (thousands of dollars)</text>  
<line x1="70" y1="320" x2="540" y2="49" stroke="`#d9534f`" stroke-width="2.5" />  
<line x1="70" y1="272" x2="540" y2="156" stroke="`#2f80ed`" stroke-width="2.5" />  
<line x1="70" y1="218" x2="540" y2="151" stroke="`#27a06a`" stroke-width="2.5" stroke-dasharray="8 4" />  
<circle cx="217" cy="235" r="5" fill="currentColor" />  
<circle cx="305" cy="185" r="5" fill="currentColor" />  
<line x1="217" y1="235" x2="217" y2="320" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="305" y1="185" x2="305" y2="320" stroke="currentColor" stroke-dasharray="3 3" />  
<text x="222" y="308" fill="currentColor">f* = 0.0625</text>  
<text x="310" y="292" fill="currentColor">f* = 0.10</text>  
<text x="545" y="52" fill="currentColor">No protection</text>  
<text x="545" y="145" fill="currentColor">Reserved</text>  
<text x="545" y="170" fill="currentColor">Buffer</text>  
</svg>

Each dot is where a protection line crosses the "no protection" line. To the right of the dot, that protection is cheaper on average.

**Step 5: Compare with plausible frequency.** Suppose the evidence suggests such a stoppage happens between once in 25 years (0.04) and once in 10 years (0.10).

| Average yearly cost, $P + fL_1$ | $f = 0.04$ | $f = 0.10$ |
| --- | --- | --- |
| No protection | $112,000 | $280,000 |
| Monitoring | $124,000 | $280,000 |
| Buffer | $148,000 | $220,000 |
| Reserved capacity | $238,000 | $280,000 |

**Step 6: Decide.** The buffer's $f^*$ sits inside the plausible range, so averages alone cannot settle it. Survival can: doing nothing risks a $2.8 million loss against a $2 million limit. **Buy the buffer.** It is the cheaper of the two options that pass.

If the threshold were $1 million instead, only reserved capacity would pass.

```mermaid
flowchart TD
    A["Stress test: find exposure gap and unprotected loss"] --> B["For each option: premium P, remaining loss L1"]
    B --> C["Avoided loss A = L0 - L1"]
    C --> D["Break-even frequency = P / A"]
    D --> E{"Is remaining loss within survival threshold?"}
    E -- "No" --> F["Reject, or combine with another measure"]
    E -- "Yes" --> G["Compare average yearly cost across plausible frequencies"]
    G --> H["Choose and state the assumption that matters most"]
```

### Faded Example

A firm buys 250,000 parts a year from one supplier, at the lowest unit price available. A second supplier charges $0.60 more per part and would get 30% of the volume.

- Testing and approving the second supplier costs $45,000 once, spread over 3 years.
- Today: TTS is 20 days and TTR is 80 days. Each stopped day loses $15,000.
- With the second supplier: it has agreed to supply the full volume from day 30.
- Survival threshold: $500,000. Estimated frequency: once in 20 years.

> [!question] Fill the blanks
>
> 1. $P = (\$0.60 \times \_\_\_) + \_\_\_ = \_\_\_$
> 2. $L_0 = \_\_\_$ and $L_1 = \_\_\_$, so $A = \_\_\_$
> 3. $f^* = \_\_\_$
> 4. Does it pay on average? Should the firm buy it? Is the single cheapest supplier the lowest total cost?

> [!check]- Answer & Why
>
> 1. $P = (\$0.60 \times 75{,}000) + \$15{,}000 = \$60{,}000$. Only the 30% share carries the higher price.
> 2. $L_0 = 60 \times \$15{,}000 = \$900{,}000$. $L_1 = 10 \times \$15{,}000 = \$150{,}000$. $A = \$750{,}000$.
> 3. $f^* = 60{,}000 / 750{,}000 = 0.08$, or once in 12.5 years.
> 4. **On average, no:** 0.05 is below 0.08. Yearly cost is $45,000 unprotected and $\$60{,}000 + 0.05 \times \$150{,}000 = \$67{,}500$ protected. **Buy it anyway** if the firm must survive the event, since $900,000 breaks the $500,000 limit and $150,000 does not. The extra $22,500 a year is the known price of removing that danger.
>
> The lowest unit price gives the lowest *purchase* bill. Once disruption frequency exceeds 0.08, it no longer gives the lowest total cost, even on average.

### Boundary Conditions & Failure Modes

| When the simple division misleads | Why | What to do |
| --- | --- | --- |
| The backup shares a tier-2 supplier or an earthquake zone with the main source | Both can fail together, so nothing is avoided in those events | Compare $f^*$ only with the frequency of events the measure actually works against |
| Others are claiming the same backup capacity | Supply may arrive late or short | Raise $L_1$, then recalculate |
| Customers leave for good after a stoppage | Days × daily margin understates the loss | Add the lasting loss to $L_0$ and $L_1$ |
| $A$ is zero or negative | The measure never saves anything | There is no break-even; do not buy it for this risk |
| Frequency is poorly known | A single estimate gives false confidence | Test a low and a high value, and say if the answer changes |
| TTS is at least as long as TTR | That scenario causes no stoppage | It cannot justify the premium by itself |

**An Incoterms dispute to watch for.** Your chips are sold FOB, and the ship is damaged after loading. The seller correctly says that risk passed to you once the goods were on board. Cargo insurance may pay for damaged goods, but it generally excludes losses caused by delay. Count an insurance payment as avoided loss only for the losses the policy actually covers.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the closed canal  
> Your parts sail through a canal. A closure sends ships the long way, leaving a 14-day hole in arrivals. Your stock covers 6 days. Each uncovered day loses $50,000. Your survival threshold is $250,000, and you estimate one closure per 10 years. Freight charges for the longer route are the same under every option.
>
> - **Option X:** hold 8 extra days of stock. Each day of stock is worth $30,000, and the carrying cost rate is 25%.
> - **Option Y:** pay $15,000 a year to reserve air freight. During a closure, spend a further $100,000 flying parts, which cuts uncovered days to 2.
>
> Find $f^*$ for each option and choose.

> [!check]- Answer & Why  
> Unprotected: $L_0 = 8 \times \$50{,}000 = \$400{,}000$, which fails the threshold.
>
|  | X: stock | Y: air reserve |
| --- | --- | --- |
| $P$ | $60,000 | $15,000 |
| $L_1$ | $0 | $\$100{,}000 + \$100{,}000 = \$200{,}000$ |
| $A$ | $400,000 | $200,000 |
| $f^*$ | 0.15 | 0.075 |
| Average yearly cost at 0.10 | $60,000 | $35,000 |
>
> **Choose Y.** It passes the threshold, and 0.10 exceeds its break-even of 0.075. X removes more loss but charges too much for it at this frequency. The route charges are left out because they do not differ between options. The air freight spent during a closure belongs in $L_1$ because only Y incurs it.

> [!question] Transfer: two suppliers, one wafer source  
> You buy a sensor under FOB terms. A stoppage would lose $600,000, and your survival threshold is $500,000. Stoppages specific to your supplier happen about once in 50 years. Stoppages at the wafer maker (your supplier's own supplier) happen about once in 20 years.
>
> - **Second supplier:** $30,000 a year. It uses the same wafer maker. It fully prevents supplier-specific losses.
> - **Sensor buffer:** $40,000 a year. It cuts the loss from either kind of stoppage to $150,000.
>
> 1. A colleague says: "Total frequency is 0.07 and the second supplier breaks even at 0.05, so it pays." Is that right?
> 2. What would you choose?
> 3. Would cargo insurance solve the problem?

> [!check]- Answer & Why
>
> 1. **No.** $f^* = 30{,}000 / 600{,}000 = 0.05$ is correct, but the second supplier works only against the 0.02 events. Its average yearly cost is $\$30{,}000 + 0.05 \times \$600{,}000 = \$60{,}000$, compared with $42,000 for doing nothing. It also leaves the $600,000 wafer stoppage in place.
> 2. **The buffer.** $A = \$450{,}000$ and $f^* = 40{,}000 / 450{,}000 \approx 0.089$. Total frequency of 0.07 is below this, so average yearly cost is $50,500, or $8,500 more than doing nothing. It is still the only option here that keeps the loss within the threshold.
> 3. **No.** FOB tells you who bears loss or damage to goods once they are on board. In a wafer stoppage, the sensors may never be made or shipped, and cargo insurance generally does not pay for your stopped production.

### Retention Anchors

**Decision triggers**

- "We've never needed it" → calculate $f^*$, and ask whether the quiet record is long enough to tell you anything.
- "Take the cheapest protection" → ask what loss remains.
- "We have two suppliers" → trace both upstream for anything they share.

**Invariants**

- $f^* = P / A$, where $A = L_0 - L_1$.
- $P$ is the yearly cost, not the value of stock you still own.
- The frequency you compare with $f^*$ must count only events the measure works against.
- Survival is a separate test from average cost.

**Error traps**

- Treating a quiet year as proof the premium was wasted.
- Forgetting costs incurred only when the backup is used.
- Reading "once in 16 years" as "not for another 15".
- Assuming a new supplier, even a nearby one, lowers risk before checking what it changes in frequency and loss.
