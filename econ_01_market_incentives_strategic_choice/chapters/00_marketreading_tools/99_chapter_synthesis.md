## Chapter 0 Synthesis: Market-Reading Tools

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Price list: how much, how many"] -->|"plot as (Q, P)"| B["Points and slope"]
    B -->|"straight pattern gives"| C["Rule: P = a + bQ"]
    C -->|"two rules agree"| D["Crossing price and quantity"]
    C -->|"legal limit rules out the crossing"| E["Smaller quantity is traded"]
    D --> F["Money total: price × quantity, an area"]
    E --> F
    B -->|"two points give"| G["Percent changes and response ratio"]
    G -->|"helps explain"| H["Why a money total rises or falls"]
    F --> H
    F -->|"if outcomes are uncertain"| I["Chance-weighted average of totals"]
```

The chapter's chain is to **read** points, **write** rules, **find** what is traded, **measure** the money, then **weigh** uncertain outcomes.

One bridge links responsiveness to areas. Suppose price and quantity move in opposite directions, and you use midpoint percent changes. If quantity changes by the larger percentage, the money total moves opposite to price. If price changes by the larger percentage, the total moves the same way as price.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if you mix them |
| --- | --- | --- | --- |
| **Slope** vs **response ratio** | You want ₱ per extra unit | You want to compare percent responses | Calling a line "unresponsive" because its slope number looks small |
| **Midpoint base** vs **starting base** | Comparing two known points | Applying a stated percent to one value | Getting $+20\%$ then $-20\%$ back to the start |
| **Crossing quantity** vs **quantity under a limit** | No limit, or the limit allows the crossing price | The limit rules out the crossing price | Using the larger quantity, which includes trades that cannot happen |
| **Price (a height)** vs **money total (an area)** | Asking what one unit costs | Asking how much money changes hands | Saying a higher price must mean more revenue |
| **Price-change strip** vs **lost or gained block** | Units traded both before and after | Units that stopped or started being traded | Applying the new price to units no longer bought |
| **Single outcome** vs **chance-weighted average** | Asking what happens in one stated case | Asking about the typical total over many repeats | Expecting the average to happen on any given day |

### Interleaved Practice Set

> [!question] 1. The halo-halo cap  
> Buyers want 120 cups a day at ₱40 and 80 cups at ₱60. Sellers offer 60 cups at ₱40 and 100 cups at ₱60. Both patterns are straight lines.
>
> A rule then sets a maximum price of ₱45. By how much does the daily money paid to sellers change?

> [!check]- Answer & Why  
> **Write the rules.** Buyers: $P = 100 - 0.5Q$. Sellers: $P = 10 + 0.5Q$.
>
> **Before the cap:** $100 - 0.5Q = 10 + 0.5Q$, so $Q = 90$ and $P = 55$. Money is $55 \times 90 = ₱4{,}950$.
>
> **With the cap:** ₱45 is below ₱55, so it applies. Buyers want 110 cups and sellers offer 70, so **70** are traded. Money is $45 \times 70 = ₱3{,}150$.
>
> **Change:** down **₱1,800**. The strip is $10 \times 70 = ₱700$ and the lost block is $55 \times 20 = ₱1{,}100$.

> [!question] 2. "The slope is tiny"  
> A cinema raises its ticket price from ₱180 to ₱220, and tickets sold fall from 500 to 300. A classmate says, "The slope is only −0.2, so buyers barely responded." Are they right?

> [!check]- Answer & Why  
> **No.** The slope $40 / (-200) = -0.2$ means ₱0.20 lower per extra ticket. It depends on the units used and does not compare percent responses.
>
> With midpoint bases, price changes by $40/200 = +20\%$ and quantity by $-200/400 = -50\%$. The ratio is $-50 / 20 = -2.5$, a strong response.
>
> Revenue falls from ₱90,000 to ₱66,000. The gained strip is $40 \times 300 = ₱12{,}000$, while the lost block is $180 \times 200 = ₱36{,}000$.
>
> The two observations alone do not prove that the price rise caused the whole drop.

> [!question] 3. Umbrellas  
> A stall sells umbrellas at ₱150. It sells 50 on a rainy day (chance 0.3) and 10 on a dry day (chance 0.7). At ₱180, it would sell 45 on a rainy day and 6 on a dry day.
>
> Which price gives the higher average daily revenue? Does that price win on every kind of day?

> [!check]- Answer & Why  
> **At ₱150:** $0.3(7{,}500) + 0.7(1{,}500) = ₱3{,}300$.
>
> **At ₱180:** $0.3(8{,}100) + 0.7(1{,}080) = ₱3{,}186$.
>
> **₱150 has the higher average**, but ₱180 earns more on rainy days (₱8,100 against ₱7,500).
>
> The midpoint ratios show why. On rainy days it is about $-0.58$, so raising the price raises revenue. On dry days it is $-2.75$, so raising the price lowers revenue. The average hides that difference.

> [!question] 4. Two changes to a price floor  
> For rice, buyers follow $P = 50 - 2Q$ and sellers follow $P = 10 + 2Q$. $P$ is in ₱ per kg and $Q$ is in **thousands** of kg.
>
> A minimum price is first set 10% below the crossing price. Later that minimum is raised by 20%. What is traded, and for how much money, at each stage?

> [!check]- Answer & Why  
> **Crossing:** $Q = 10$ and $P = 30$, so 10,000 kg trade for ₱300,000.
>
> **First minimum:** $30 \times 0.90 = ₱27$. The crossing price of ₱30 is already legal, so nothing changes.
>
> **Second minimum:** $27 \times 1.20 = ₱32.40$. This rules out ₱30. Buyers want 8,800 kg and sellers offer 11,200 kg, so **8,800 kg** trade for **₱285,120**.
>
> The new minimum is 8% above the crossing price, not 10%, because the 20% applies to ₱27.

### Novel Transfer Challenge

> [!question] The brownout power-bank booth  
> A booth rents out power banks. Each pattern below is a straight line.
>
| Situation | First observation | Second observation |
| --- | --- | --- |
| Renters, normal day | ₱50: want 10 | ₱30: want 30 |
| Renters, brownout day | ₱80: want 20 | ₱50: want 50 |
| Booth, any day | ₱30: offers 10 | ₱50: offers 30 |
>
> Brownouts happen with chance 0.25. An official proposes a maximum rental price of ₱45 and says, "The average price is already ₱45, so the cap changes nothing."
>
> 1. Test that claim using average daily revenue.
> 2. On a brownout day, find the response ratio of quantity traded to price, comparing no cap with the cap. Explain its sign.

> [!check]- Answer & Why  
> **Rules:** normal renters $P = 60 - Q$, brownout renters $P = 100 - Q$, booth $P = 20 + Q$.
>
| Day | No cap | With ₱45 cap |
| --- | --- | --- |
| Normal | $40 \times 20 = ₱800$ | $40 \times 20 = ₱800$ |
| Brownout | $60 \times 40 = ₱2{,}400$ | $45 \times 25 = ₱1{,}125$ |
| Average | **₱1,200** | **₱881.25** |
>
> **1. The claim is wrong.** The average price is $0.75(40) + 0.25(60) = ₱45$, but the cap applies to each day's price, not to the average. It does nothing on normal days and cuts deeply into brownout days. Average revenue falls by **₱318.75**.
>
> **2.** Using midpoint bases, quantity changes by $-15/32.5 \approx -46.2\%$ and price by $-15/52.5 \approx -28.6\%$. The ratio is about **+1.62**.
>
> It is positive because both fell. The amount traded is now set by the **booth's** rule, and the booth offers fewer at a lower price. Renters want 55 but can get only 25, leaving a gap of 30.
>
> **Limits of the answer:** this is revenue, not profit. It also assumes the cap is obeyed and that the chances and patterns stay the same.
