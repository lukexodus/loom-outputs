## Revenue Tripled, Losses Tripled: Choosing the Unit

### Advance Organizer

You can already split costs into variable and fixed. **Contribution margin** is what is left from a sale after its variable costs, and it goes toward covering fixed costs.

This unit asks a prior question: **contribution from *what*?** A company-wide income statement blends thousands of transactions together. **Unit economics** means pulling out one repeating piece of the business and checking whether that piece makes or loses money.

This comes before any judgment about growth. Revenue growth tells you the company is doing more of something, but not whether that something pays.

> [!question] Entry Prediction  
> PatchPoint (a fictional company) repairs phone screens at walk-in counters. Each repair sells for $80. There is no interest, tax, or depreciation, so operating loss equals net loss.
>
| Income statement ($ thousands) | Year 1 | Year 2 |
| --- | --- | --- |
| Repair orders (count) | 10,000 | 30,000 |
| Revenue | 800 | 2,400 |
| Cost of goods sold (parts) | (500) | (1,500) |
| **Gross profit** | **300** | **900** |
| Technician pay (a set amount per repair) | (280) | (840) |
| Diagnostic software (a fee per repair) | (40) | (120) |
| Customer support (rises with repairs) | (30) | (90) |
| Head office and central systems | (100) | (300) |
| **Operating loss** | **(150)** | **(450)** |
>
> The founder says: "Gross margin held at 37.5%. Double to 60,000 repairs, freeze head office, and the loss will shrink."
>
> **Commit now:** will the loss shrink, stay at $450,000, or grow?

> [!check]- Answer & Why  
> **It grows to $600,000**, if price and per-repair costs stay as they are. Each repair brings in $80 and triggers $85 of cost. Doubling the repairs doubles that $5 shortfall from $150,000 to $300,000, on top of $300,000 of head office cost.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: follow one repair

A customer walks in and pays $80. Because of that one repair:

- A replacement screen is used: $50.
- A technician earns the per-repair rate: $28.
- The diagnostic software charges its fee: $4.
- Support spends time on it, averaging $3 per repair.

That is $85 out for $80 in. The head office would have cost the same whether or not this customer had walked in.

#### Representational: choose the unit, then sort the costs

The **unit of analysis** is the repeating thing you measure money against. Pick the one that drives the business, meaning that more of it is how the business grows and earns.

| Unit | Fits when revenue mainly grows by... | Example |
| --- | --- | --- |
| Order | completing more separate sales | repair counter |
| Store | opening more locations | coffee chain |
| Customer (often per month) | serving more paying people | monthly app subscription |

PatchPoint earns by the repair, so its unit is **one repair order**.

Next, sort every cost into one of two groups:

- A **unit-attributable cost** exists because of that unit. Test: *if this unit had never happened, would the cost have been avoided?*
- **Shared overhead** supports many units at once, and no single unit causes it.

```mermaid
flowchart TD
    A[Each reported cost] --> B{Avoided if one repair<br/>never happened?}
    B -->|Yes| C[Unit-attributable per repair<br/>parts 50, technician 28<br/>software 4, support 3]
    B -->|No| D[Shared overhead<br/>head office 300,000]
    P[Price 80] --> E[Unit contribution<br/>80 - 85 = -5]
    C --> E
    E --> F[Times 30,000 repairs<br/>-150,000]
    F --> G[Operating result<br/>-450,000]
    D -->|subtract| G
```

**Unit contribution** is the contribution margin of one unit: its revenue minus its attributable costs.

The answer to the test depends on which unit you chose:

| Cost | Unit = one order | Unit = one store |
| --- | --- | --- |
| Screen used in a repair | attributable | attributable (through that store's orders) |
| One store's rent | shared overhead | attributable |
| Head office accountant | shared overhead | shared overhead |

So "variable vs. fixed" and "attributable vs. shared" are different questions. Store rent does not change with each order, yet it clearly belongs to its store.

#### Abstract: the invariant

Let $N$ be the number of units, $c$ the unit contribution, and $F$ the shared overhead.

$$
\text{Operating result} = N \times c - F
$$

Always rebuild the reported result from your unit figures. If they do not match, a cost is missing, counted twice, or wrongly estimated.

| Check | $N \times c - F$ | Matches statement? |
| --- | --- | --- |
| Year 1 | $10{,}000 \times (-5) - 100{,}000 = -150{,}000$ | Yes |
| Year 2 | $30{,}000 \times (-5) - 300{,}000 = -450{,}000$ | Yes |

#### Worked example: the method in four steps

| Step | Action | Why |
| --- | --- | --- |
| 1. Choose the unit | One repair order | Revenue and most costs arrive repair by repair |
| 2. Assign costs | $85 attributable; head office shared | Apply the "never happened" test to each line |
| 3. Compute $c$ | $80 - 85 = -5$ | The sign tells you which way volume pushes profit |
| 4. Scale it | $60{,}000 \times (-5) - 300{,}000 = -600{,}000$ | Change $N$ while stating that $c$ and $F$ are held still |

#### Faded example: your turn

> [!question] Complete steps 3 and 4  
> A walk-in laundry counter charges $30 per order. Each order uses $6 of supplies, pays a worker $18, and triggers an $8 ordering-software fee. Shared overhead is $40,000 a year. The unit is one order.
>
> Find $c$, then the operating result at 5,000 orders and at 10,000 orders.

> [!check]- Answer & Why  
> $c = 30 - 6 - 18 - 8 = -2$.
>
> At 5,000 orders: $5{,}000 \times (-2) - 40{,}000 = -50{,}000$.
>
> At 10,000 orders: $10{,}000 \times (-2) - 40{,}000 = -60{,}000$.
>
> All three per-order costs count, including the two that are not supplies. Since $c$ is negative, the added 5,000 orders add $10,000 of loss.

### First-Principles Mechanism & Misconceptions

#### Why volume cannot rescue a negative unit

Volume does one helpful thing: it spreads overhead across more units. Divide the invariant by $N$:

$$
\text{Average result per unit} = c - \frac{F}{N}
$$

As $N$ grows, $F/N$ gets smaller, so the average gets closer to $c$. It never gets above $c$. Here is PatchPoint with overhead frozen at $300,000:

| Repairs | Average result per repair | Total result |
| --- | --- | --- |
| 10,000 | ($35) | ($350,000) |
| 30,000 | ($15) | ($450,000) |
| 60,000 | ($10) | ($600,000) |
| 300,000 | ($6) | ($1,800,000) |

The average "improves" while the total gets worse. A company can truthfully report a shrinking loss per order as it loses more money.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" role="img" aria-label="Operating result against repair volume (svg_diagram)" width="100%">  
<title>Operating result against repair volume (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" fill="none">  
<line x1="80" y1="40" x2="80" y2="330" />  
<line x1="80" y1="330" x2="560" y2="330" />  
<line x1="80" y1="106" x2="560" y2="106" stroke-dasharray="2 4" />  
</g>  
<line x1="80" y1="190" x2="560" y2="64" stroke="`#2a9d8f`" stroke-width="3" />  
<line x1="80" y1="190" x2="560" y2="316" stroke="`#e76f51`" stroke-width="3" stroke-dasharray="9 5" />  
<circle cx="400" cy="106" r="5" fill="`#2a9d8f`" />  
<circle cx="240" cy="232" r="5" fill="`#e76f51`" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="80" y="26">Operating result (USD thousands)</text>  
<text x="72" y="68" text-anchor="end">150</text>  
<text x="72" y="110" text-anchor="end">0</text>  
<text x="72" y="194" text-anchor="end">-300</text>  
<text x="72" y="320" text-anchor="end">-750</text>  
<text x="80" y="348" text-anchor="middle">0</text>  
<text x="240" y="348" text-anchor="middle">30,000</text>  
<text x="400" y="348" text-anchor="middle">60,000</text>  
<text x="560" y="348" text-anchor="middle">90,000</text>  
<text x="320" y="374" text-anchor="middle">Repair orders per year</text>  
<text x="412" y="126">break-even at 60,000</text>  
<text x="470" y="60" text-anchor="end">if c were +5</text>  
<text x="470" y="318" text-anchor="end">actual c = -5</text>  
<text x="248" y="222">Year 2: -450</text>  
</g>  
</svg>

*Both lines assume overhead fixed at $300,000. The sign of $c$ sets whether the line climbs toward break-even or falls away from it.*

In the break-even formula, $N = F / c$ gives $300{,}000 / (-5) = -60{,}000$ orders. A negative count is impossible, so **no break-even volume exists**.

#### Misconception 1: "Scale eventually fixes any loss per unit"

- **Predict:** PatchPoint reaches a million repairs. Is it profitable?
- **Refute:** $1{,}000{,}000 \times (-5) - 300{,}000 = -5{,}300{,}000$.
- **Repair:** Scale spreads $F$. It helps only when $c$ is positive. Scale could *change* $c$, for instance if a supplier charged less per screen at high volume. The part cost would have to fall from $50 to below $45. Treat that as a claim needing evidence, such as a supplier contract.

#### Misconception 2: "A positive gross margin means every order makes money"

- **Predict:** Gross profit is $30 per repair. Does a repair make money?
- **Refute:** $30 - 28 - 4 - 3 = -5$.
- **Repair:** Gross margin subtracts only what the company labels cost of goods sold. That label describes a cost's *function*. Per-order costs can sit under operating expenses, so read every line.

One boundary: if technicians earned fixed salaries, one extra repair would not add $28. Their pay would then not be attributable to the order. It would be a shared cost that rises in steps as more technicians are hired. Check how a cost is actually incurred before assigning it.

#### Three statements: losses tripled, yet cash doubled

| Balance sheet ($ thousands) | End Year 1 | End Year 2 |
| --- | --- | --- |
| Cash | 200 | 400 |
| Accounts receivable | 10 | 30 |
| Inventory | 40 | 100 |
| **Total assets** | **250** | **530** |
| Accounts payable | 80 | 510 |
| Equity | 170 | 20 |
| **Liabilities + equity** | **250** | **530** |

| Year 2 cash flow ($ thousands) | Amount |
| --- | --- |
| Net loss | (450) |
| Increase in receivables | (20) |
| Increase in inventory | (60) |
| Increase in payables | 430 |
| **Operating cash flow** | **(100)** |
| Investing cash flow | 0 |
| Shares sold to owners | 300 |
| **Change in cash** | **200** |

Cash rose because PatchPoint owed suppliers much more and sold new shares. Neither shows that a repair pays. Equity rolls forward as $170 + 300 - 450 = 20$, leaving owners with a very thin claim.

**Red flags:** negative unit contribution, rapid volume growth, payables rising far faster than cost of goods sold, and equity nearly used up.

### Contrasting Cases

A language app sells a $12 monthly subscription. Its unit is one subscriber for one month. Each costs $2 of computing and $1 of support. Shared overhead is $90,000 a month.

|  | PatchPoint | Language app |
| --- | --- | --- |
| Unit | one repair | one subscriber-month |
| Unit contribution | ($5) | $9 |
| Currently losing money? | Yes | Yes, at 8,000 subscribers: ($18,000) a month |
| Effect of doubling units, same overhead | loss grows | at 16,000: $54,000 monthly profit |
| Break-even volume | none | 10,000 subscribers |

Both companies can report a loss today, but growth moves them in opposite directions.

**Non-example:** "Each repair loses $15, so unit contribution is $-15$." This divides *all* costs, including head office, by orders: $450{,}000 / 30{,}000 = 15$. That average changes whenever volume changes. Unit contribution is $-5$ and excludes shared overhead.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can spreading overhead never make a business with negative unit contribution profitable?

> [!check]- Answer & Why  
> The average result per unit is $c - F/N$. More volume shrinks $F/N$ toward zero, leaving $c$, which is still negative. Meanwhile each extra unit adds $|c|$ (the size of the loss, ignoring its minus sign) to the total. A profit would require a change in price or attributable cost.

> [!question] 2. Discrimination  
> Two sellers both charge $50 per order.
>
> - A: cost of goods sold $20; per-order operating expenses $34.
> - B: cost of goods sold $45; per-order operating expenses $1.
>
> Which improves with more orders, assuming overhead stays fixed?

> [!check]- Answer & Why  
> **B.** A has a 60% gross margin but $c = 50 - 20 - 34 = -4$. B has only a 10% gross margin but $c = 50 - 45 - 1 = 4$. The higher gross margin belongs to the business that loses money on every order.

> [!question] 3. Novel transfer  
> A custom picture-framing company charges $60 per order and completes 10,000 orders a year.
>
| Cost | Reported under | Amount |
| --- | --- | --- |
| Frame materials | cost of goods sold | $22 per order |
| Workshop lease (enough for 20,000 orders) | cost of goods sold | $200,000 a year |
| Framer pay, set rate per order | operating expenses | $15 per order |
| Design software fee | operating expenses | $3 per order |
| Head office | operating expenses | $100,000 a year |
>
> Choose the unit, find its contribution, rebuild the operating result, and predict the result at 20,000 orders.

> [!check]- Answer & Why  
> **Unit:** one framing order. **Attributable:** $22 + 15 + 3 = 40$, so $c = 20$.
>
> **Shared overhead:** the lease plus head office, $300,000. The lease sits in cost of goods sold, but one fewer order would not reduce it.
>
> **Now:** $10{,}000 \times 20 - 300{,}000 = -100{,}000$.
>
> **At 20,000 orders:** $20{,}000 \times 20 - 300{,}000 = 100{,}000$.
>
> Here growth does repair the loss, because $c$ is positive and the workshop can handle the volume. Beyond 20,000 orders, a second workshop could add a step cost.

> [!question] 4. Spiral link: cash and payables  
> PatchPoint's payables were 16% of cost of goods sold in Year 1. If they had stayed at 16% in Year 2, what would operating cash flow and ending cash have been? Assume nothing else changed.

> [!check]- Answer & Why  
> Ending payables would be $0.16 \times 1{,}500 = 240$, which is $270 thousand lower than 510. Operating cash flow becomes $-100 - 270 = -370$, and ending cash becomes $400 - 270 = 130$ (all in $ thousands).
>
> Using closing balances, days payable outstanding rose from about 58 to about 124. Slower supplier payments hid much of the cash cost of the losses, and those bills are still owed.

### Retention Anchors

**Primitives**

- **Unit of analysis:** the repeating order, store, or customer that drives the business.
- **Unit-attributable cost:** avoided if that unit had not happened.
- **Shared overhead:** supports many units and is caused by no single one.

**Causal edges**

- Choice of unit → which costs are attributable.
- Operating result $= N \times c - F$.
- $c > 0$ → more units move toward profit, while $c$ and $F$ hold.
- $c < 0$ → more units deepen the loss.
- Stretched payables or new share money → cash can rise while each unit loses.

**Refuted**

- "Scale fixes any loss." It spreads overhead but does not change the sign of $c$ by itself.
- "Positive gross margin means each order pays." Per-order costs can sit below gross profit.
- "Revenue growth proves the model." It can be growth in losing units.
- "Rising cash means profit." Check where the cash came from.
