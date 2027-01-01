## Pay Once or Pay Every Time: Unit Cost

### Advance Organizer

**Goal.** Given the bills for making a part, you will work out what **each part** costs at any quantity, and predict where that cost stops falling.

**What you need.**

- You can rearrange a single equation.
- From *One Bracket, Three Routes*: a bracket can be carved from a block (machining), shaped in a mold (casting) or built up layer by layer (additive).

**When to use this.** Use it whenever someone states a "cost per part". Your first question should be: *at what quantity?*

> [!question] Entry Prediction  
> A foundry (a metal-casting shop) spends $3,000 once to make a mold and get ready. After that, each bracket costs it $5. For an order of 1,000 brackets, the cost works out to $8 each.
>
> 1. What does each bracket cost if the order is only **10**?
> 2. If the order doubles from 1,000 to **2,000**, does the cost of each one halve?
>
> Commit to two numbers before opening the answer.

> [!check]- Answer & Why
>
> 1. **$305 each**, not $8. The $3,000 is still spent, but only 10 brackets share it: $300 each, plus $5.
> 2. **No.** It falls from $8 to **$6.50**. Only the $3 share of the one-time $3,000 halves, to $1.50. The $5 does not change.
>
> The tempting idea is that "casting costs $8 a bracket", as if each process had one price. The same foundry, mold and bracket give $305 or $6.50 depending on how many you order.

### Conceptual Why + Worked Example

#### Two kinds of bill

Every cost of making a part behaves in one of two ways.

- A **fixed cost** ($F$) is paid to get started, whether you then make 1 part or 10,000. It includes **tooling** (hardware made specially for this part, such as a mold), **setup** (getting a machine ready before the first good part) and **programming** (writing the instructions a computer-controlled machine follows).
- A **variable cost per part** ($v$) is paid again for every part, such as the metal that goes into it.

The sorting test is: **"If I make one more part, do I pay this again?"** If yes, it is variable. If no, it is fixed.

```mermaid
flowchart TD
    A["One cost item"] --> B{"Paid again for<br/>one more part?"}
    B -->|No| C["Fixed cost F"]
    B -->|Yes| D["Variable cost v per part"]
    C --> E["Total cost C = F + v × n"]
    D --> E
    E --> G["Divide by quantity n"]
    G --> H["Unit cost U = F ÷ n + v"]
```

#### Worked example: the cast bracket

These are illustrative figures, not market prices. The foundry lists: mold $2,400, setup $600, metal $3 per bracket, and melting, pouring and handling $2 per bracket.

**Step 1: Sort.** *Why first? A misplaced item gets multiplied, or divided, when it should not be.*

$$
F = 2400 + 600 = \$3{,}000 \qquad v = 3 + 2 = \$5 \text{ per part}
$$

**Step 2: Build the total for $n$ parts.** *Why? $F$ appears once, while $v$ repeats $n$ times.*

$$
C = F + vn = 3000 + 5n
$$

On a graph of total cost against quantity, this is a straight line. It starts at $3,000 and its slope (rise over run) is $5 per part.

**Step 3: Divide by the quantity.** *Why? All $n$ parts must carry the whole total between them.*

$$
U = \frac{C}{n} = \frac{F}{n} + v = \frac{3000}{n} + 5
$$

$U$ is the **unit cost**: the total cost per part made.

**Step 4: Try several quantities.** *Why? One value cannot show you the trend.*

| Quantity $n$ | Fixed share $3000/n$ | Variable $v$ | Unit cost $U$ |
| --- | --- | --- | --- |
| 1 | $3,000 | $5 | $3,005 |
| 10 | $300 | $5 | $305 |
| 100 | $30 | $5 | $35 |
| 1,000 | $3 | $5 | $8 |
| 10,000 | $0.30 | $5 | $5.30 |

#### Where it levels off

Each tenfold rise in quantity cuts the fixed share to one tenth. The variable cost stays put, so it forms a **floor** that $U$ approaches but never reaches.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 360" width="100%" role="img" aria-label="Unit cost falls steeply from 35 at 100 parts to 8 at 1,000 parts, then flattens to 5.30 at 10,000 parts, just above a floor of 5." font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Unit cost levels off at the variable cost (svg_diagram)</title>  
<text x="300" y="20" text-anchor="middle" font-size="14">Unit cost levels off (svg_diagram)</text>  
<g stroke="currentColor" stroke-opacity="0.2"><line x1="80" y1="235" x2="560" y2="235" /><line x1="80" y1="170" x2="560" y2="170" /><line x1="80" y1="105" x2="560" y2="105" /><line x1="80" y1="40" x2="560" y2="40" /><line x1="320" y1="40" x2="320" y2="300" /><line x1="560" y1="40" x2="560" y2="300" /></g>  
<g stroke="currentColor"><line x1="80" y1="40" x2="80" y2="300" /><line x1="80" y1="300" x2="560" y2="300" /></g>  
<g text-anchor="end"><text x="72" y="304">0</text><text x="72" y="239">10</text><text x="72" y="174">20</text><text x="72" y="109">30</text><text x="72" y="44">40</text></g>  
<g text-anchor="middle"><text x="80" y="319">100</text><text x="320" y="319">1,000</text><text x="560" y="319">10,000</text><text x="320" y="345">Quantity (each gridline step is ×10)</text></g>  
<text x="25" y="170" text-anchor="middle" transform="rotate(-90 25 170)">Unit cost (USD)</text>  
<line x1="80" y1="267.5" x2="560" y2="267.5" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="330" y="287">Floor = variable cost (5)</text>  
<polyline fill="none" stroke="currentColor" stroke-width="3" points="80,72.5 152.2,170 194.5,202.5 247.8,228.5 320,248 392.2,257.8 434.5,261 487.8,263.6 560,265.6" />  
<line x1="152.2" y1="170" x2="152.2" y2="267.5" stroke="currentColor" stroke-width="1.5" />  
<text x="158" y="248">fixed share</text>  
<circle cx="80" cy="72.5" r="4" /><text x="90" y="70">35</text>  
<circle cx="320" cy="248" r="4" /><text x="320" y="237" text-anchor="middle">8</text>  
<circle cx="560" cy="265.6" r="4" /><text x="560" y="255" text-anchor="middle">5.30</text>  
</svg>

The gap between the curve and the dashed floor is the fixed share, $F/n$.

**Step 5: Work backwards from a target.** *How many brackets bring the unit cost within 10% of the floor, which is $5.50?*

$$
5.50 = \frac{3000}{n} + 5 \;\Rightarrow\; n = \frac{3000}{5.50 - 5} = 6{,}000
$$

In general, $n = F/(U_\text{target} - v)$. A target at or below $v$ cannot be reached at any quantity.

### Faded Example

Now the same bracket is **machined**. A *fixture* is a custom clamp that holds this particular part while it is cut.

> [!question] Fill the blanks
>
| Cost item | Fixed or variable? |
| --- | --- |
| Programming, $300 | Fixed |
| Metal block, $6 per bracket | Variable |
| Fixture, $500 | ______ |
| Setup, $100 | ______ |
| Running the machine with its operator, $12 per bracket | ______ |
>
> 1. $F =$ ______ and $v =$ ______
> 2. $C =$ ______ $+$ ______ $\times n$
> 3. $U$ at 50 brackets $=$ ______
> 4. $U$ at 500 brackets $=$ ______
> 5. The floor is ______
> 6. To reach $20 per bracket, $n =$ ______

> [!check]- Answer & Why  
> The fixture and setup are **fixed** because one more bracket does not make you buy them again. Machine and operator running cost is **variable** because every bracket uses more of it.
>
> 1. $F = 300 + 500 + 100 = \$900$ and $v = 6 + 12 = \$18$
> 2. $C = 900 + 18n$
> 3. $U = 900/50 + 18 = \$36$
> 4. $U = 900/500 + 18 = \$19.80$
> 5. The floor is **$18**, the variable cost. Larger orders only shrink the $900 share.
> 6. $n = 900/(20 - 18) = 450$
>
> Ten times the quantity (50 to 500) did not cut the unit cost to a tenth. Only the fixed share fell tenfold, from $18 to $1.80.

### Boundary Conditions & Failure Modes

#### "3D printing gets cheap in bulk, like molding"

This is wrong for the usual reason: it ignores how large $F$ is compared with $v$. Compare a 3D-printed plastic clip with an **injection-molded** one (melted plastic pushed into a reusable metal mold). Again, the figures are illustrative.

| Route | $F$ | $v$ | $U$ at 100 | $U$ at 10,000 | Fall |
| --- | --- | --- | --- | --- | --- |
| 3D printed | $60 | $40 | $40.60 | $40.006 | about 1.5% |
| Injection molded | $20,000 | $0.50 | $200.50 | $2.50 | about 99% |

The printed clip has little fixed cost to spread, so it is already near its floor at 100 parts. Making far more of them barely helps. To lower that floor you must lower $v$ itself.

#### When $U = F/n + v$ needs repair

The simple formula assumes $F$ is paid once and $v$ stays constant. Check both.

| What happens | Effect on the cast bracket |
| --- | --- |
| **Tooling wears out.** The mold lasts 5,000 parts and you need 6,000. | A second mold is needed: $F = \$5{,}400$ and $U = \$5.90$, not $5.50. |
| **Work is split into batches.** 1,000 parts are made as 10 separate runs of 100. | Setup is paid 10 times: $F = 2400 + 10 \times 600 = \$8{,}400$ and $U = \$13.40$, not $8. |
| **The mold already exists.** You reorder 10 brackets. | Only setup is new: $U = 600/10 + 5 = \$65$, not $305. |
| **$v$ changes.** Metal is discounted in bulk, or some castings are rejected. | The floor moves down with a discount, or up when good parts must pay for rejects. |

The formula also says nothing about whether the part will **survive**. A low unit cost does not show that a bracket can withstand its design load or repeated loading. That is a separate check.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A pump cover is **sand cast**. A reusable *pattern* (a model of the part) is pressed into sand to form a mold, and each sand mold is destroyed to get the casting out.
>
> Costs: pattern $1,200; setup $300 (one run); metal $9 per cover; making each sand mold and pouring it $6.
>
> Find the unit cost at 25 and at 1,500 covers, the floor, and the quantity that gives $17.50 per cover. Assume the pattern does not wear out.

> [!check]- Answer & Why  
> $F = 1200 + 300 = \$1{,}500$ and $v = 9 + 6 = \$15$.
>
> - At 25: $U = 1500/25 + 15 = \$75$
> - At 1,500: $U = 1500/1500 + 15 = \$16$
> - Floor: **$15**
> - For $17.50: $n = 1500/(17.50 - 15) = 600$
>
> The trap is the word "mold". The **sand mold** is remade for every cover, so it is variable. The **pattern** is reused, so it is fixed. Sort by whether you pay again, not by the item's name.

> [!question] Transfer: uncover the hidden costs  
> A supplier quotes the same molded knob at **$12 each for 500** and **$9 each for 1,000**. A colleague says: "Doubling the order saved $3, so ordering 2,000 will bring it to $6."
>
> Assume the quotes follow a one-time charge plus a constant charge per knob. Find both charges, then judge the claim.

> [!check]- Answer & Why  
> Convert unit prices back to totals: $500 \times 12 = \$6{,}000$ and $1000 \times 9 = \$9{,}000$.
>
> The slope of the total is the per-part charge:
>
> $$
> v = \frac{9000 - 6000}{1000 - 500} = \$6
> $$
>
> Then $F = 6000 - 6 \times 500 = \$3{,}000$.
>
> At 2,000 knobs, $U = 3000/2000 + 6 = \$7.50$, so the claim is **wrong**. Each doubling halves only the fixed share: $6, then $3, then $1.50. The colleague's $6 is the floor, which no finite order reaches.
>
> These are the supplier's *prices*, which may include profit, so they need not equal its actual costs.

### Retention Anchors

**Decision triggers**

- You hear "it costs X per part": ask **at what quantity**.
- You see a list of bills: ask **"Do I pay this again for one more part?"**
- You are given totals or quotes at two quantities: find the slope for $v$, then subtract to find $F$.

**What stays true** (while $F$ is paid once and $v$ is constant)

- $C = F + vn$
- $U = F/n + v$
- At $n = 1$, $U = F + v$. At very large $n$, $U$ approaches $v$.
- When $F/n$ is much larger than $v$, more quantity helps a lot. When it is much smaller than $v$, more quantity barely helps.

**Error traps**

- Treating a process as having one price per part.
- Halving the whole unit cost when the quantity doubles.
- Forgetting that setup repeats with each batch and worn tooling must be replaced.
- Reading "cheapest" as "strong enough".
