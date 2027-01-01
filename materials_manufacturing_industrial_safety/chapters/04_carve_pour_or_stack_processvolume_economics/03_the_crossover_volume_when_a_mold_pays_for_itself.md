## The Crossover Volume: When a Mold Pays for Itself

### Advance Organizer

**Goal.** Given two ways of making the same part, find the order size at which the cheaper choice switches, and say which way wins on each side.

A **route** is one way of making a part. Two examples are **machining** (cutting material away from a solid block) and **casting** (pouring liquid material into a shaped cavity and letting it solidify). The cavity is called a **mold**. Molds and other equipment built for one particular part are called **tooling**.

**What you already have**

- **Unit cost:** you pay a **fixed cost** once (tooling, setup, programming) and a **variable cost** for every part. Unit cost = fixed ÷ quantity + variable.
- **Reading a line:** its height at zero is the starting value, and its slope (rise over run) is how much it climbs per step to the right.

**When this procedure applies.** Use it when both routes make an acceptable part, and each has a known fixed cost and a steady cost per part. All prices in this unit are made-up teaching figures.

> [!question] Entry Prediction  
> A pump bracket can be made two ways.
>
| Route | Fixed cost | Cost per bracket |
| --- | --- | --- |
| Machining | $400 | $38 |
| Casting | $6,400 | $8 |
>
> Casting is $30 cheaper on every bracket. You need **50** brackets. Which route costs less in total, and by how much? Commit to a number before opening the answer.

> [!check]- Answer & Why  
> **Machining, by $4,500.**
>
> - Machining: $400 + 50 \times 38 = 2{,}300$ dollars.
> - Casting: $6{,}400 + 50 \times 8 = 6{,}800$ dollars.
>
> Casting does save $30 per bracket, which is $1,500 over 50 brackets. But you paid an extra $6,000 up front to get that saving. You have earned back only a quarter of it.
>
> **The trap:** "lower cost per part" does not mean "lower cost". It depends on how many parts there are.

### Conceptual Why + Worked Example

#### Why it works: a debt and its repayment

Choosing casting is like taking on a debt. You start $6,000 behind, because $6,400 − $400 = $6,000. This extra fixed cost is the **tooling premium**.

Every bracket you then make pays back $30, because $38 − $8 = $30. This is the **saving per part**.

| Brackets made | Paid back so far | Premium still unrecovered | Cheaper route |
| --- | --- | --- | --- |
| 0 | $0 | $6,000 | Machining |
| 50 | $1,500 | $4,500 | Machining |
| 100 | $3,000 | $3,000 | Machining |
| 200 | $6,000 | $0 | Tie |
| 500 | $15,000 | none ($9,000 ahead) | Casting |

The order size where the debt is exactly repaid is the **crossover quantity**, written $Q^{*}$.

#### The same thing as a picture

Plot total cost against quantity. Each route is a straight line. Its fixed cost sets where it starts, and its cost per part sets its slope.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Total cost of machining and casting against quantity (svg_diagram)</title>  
<desc>The machining line starts low and rises steeply. The casting line starts higher and rises gently. They cross at 200 parts and 8 thousand dollars.</desc>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M70 30 V340 H610" />  
<path d="M65 190 H70 M65 40 H70 M202.5 340 V345 M335 340 V345 M467.5 340 V345 M600 340 V345" />  
</g>  
<g fill="currentColor" font-size="13">  
<text x="60" y="344" text-anchor="end">0</text>  
<text x="60" y="194" text-anchor="end">8</text>  
<text x="60" y="44" text-anchor="end">16</text>  
<text x="70" y="360" text-anchor="middle">0</text>  
<text x="202.5" y="360" text-anchor="middle">100</text>  
<text x="335" y="360" text-anchor="middle">200</text>  
<text x="467.5" y="360" text-anchor="middle">300</text>  
<text x="600" y="360" text-anchor="middle">400</text>  
<text x="335" y="385" text-anchor="middle">Quantity (parts)</text>  
<text x="20" y="190" text-anchor="middle" transform="rotate(-90 20 190)">Total cost (thousand dollars)</text>  
</g>  
<line x1="70" y1="332.5" x2="600" y2="47.5" stroke="`#d9730d`" stroke-width="3" />  
<line x1="70" y1="220" x2="600" y2="160" stroke="`#2f80ed`" stroke-width="3" stroke-dasharray="10 5" />  
<line x1="335" y1="190" x2="335" y2="340" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" />  
<circle cx="335" cy="190" r="6" fill="currentColor" />  
<g fill="currentColor" font-size="14">  
<text x="505" y="60" text-anchor="end">Machining (solid, steep)</text>  
<text x="600" y="145" text-anchor="end">Casting (dashed, shallow)</text>  
<text x="322" y="176" text-anchor="end">Crossover: 200 parts</text>  
<text x="200" y="318" text-anchor="middle">Machining wins</text>  
<text x="470" y="318" text-anchor="middle">Casting wins</text>  
</g>  
</svg>

The **lower** line is the cheaper route. Casting starts higher but climbs more slowly, so it eventually passes underneath.

#### The same thing as algebra

Call the two fixed costs $F_M$ (machining) and $F_C$ (casting), and the two costs per part $v_M$ and $v_C$. At the crossover the totals are equal:

$$
F_M + v_M Q^{*} = F_C + v_C Q^{*}
$$

Move the quantity terms to one side and the fixed costs to the other:

$$
(v_M - v_C)\,Q^{*} = F_C - F_M
$$

Divide by the saving per part:

$$
Q^{*} = \frac{F_C - F_M}{v_M - v_C} = \frac{\text{tooling premium}}{\text{saving per part}}
$$

#### Worked example: the pump bracket

| Step | Action | Why this step |
| --- | --- | --- |
| 1. Gate | Confirm both routes meet the strength and tolerance requirements (assumed here) | A part that fails in service is not a bargain at any quantity |
| 2. Identify | Casting has the higher fixed cost | This is the route that has to earn its way back |
| 3. Premium | $6{,}400 - 400 = 6{,}000$ dollars | Only the **extra** fixed cost needs recovering |
| 4. Saving | $38 - 8 = 30$ dollars per part | This is what each part repays |
| 5. Divide | $6{,}000 \div 30 = 200$ parts | How many repayments clear the debt |
| 6. Verdict | Below 200, machine. Above 200, cast. At 200, tie | The route with less tooling wins short runs |
| 7. Check | $400 + 200 \times 38 = 8{,}000$ and $6{,}400 + 200 \times 8 = 8{,}000$ | Equal totals confirm the answer |

### Faded Example

> [!question] Fill in steps 3 to 7  
> A plastic cable clip can be **3D printed** (built up layer by layer, with no mold) or formed in a mold. Both routes give an acceptable clip.
>
| Route | Fixed cost | Cost per clip |
| --- | --- | --- |
| 3D printing | $100 | $14 |
| Mold | $4,750 | $5 |
>
> 1. Gate: both routes pass. ✔
> 2. Higher fixed cost: the mold. ✔
> 3. Tooling premium = ______
> 4. Saving per part = ______
> 5. $Q^{*}$ = ______
> 6. Smallest **whole** number of clips at which the mold is strictly cheaper = ______
> 7. Check the totals at the whole numbers just below and just above $Q^{*}$.

> [!check]- Answer & Why  
> 3. $4{,}750 - 100 = 4{,}650$ dollars. Subtract the printing fixed cost, because you would pay that much anyway if you printed.  
> 4. $14 - 5 = 9$ dollars per clip.  
> 5. $4{,}650 \div 9 \approx 516.7$ clips.  
> 6. **517.** You cannot make 0.7 of a clip, and at 516 the premium is not yet fully repaid, so round **up**.  
> 7. The check:
>
| Clips | Printing total | Mold total | Cheaper |
| --- | --- | --- | --- |
| 516 | $7,324 | $7,330 | Printing, by $6 |
| 517 | $7,338 | $7,335 | Mold, by $3 |

### Boundary Conditions & Failure Modes

#### One route can win at every quantity

The formula assumes a trade: you pay **more** up front in order to pay **less** per part. Without that trade, there is nothing to repay.

Suppose route X has a fixed cost of $300 and costs $12 per part. Route Y has a fixed cost of $2,000 and costs $15 per part. Y is worse on both counts, so X wins at every quantity.

If you divide anyway, you get $1{,}700 \div (-3) \approx -567$ parts. A negative order size is a warning that the lines never cross for any real quantity.

```mermaid
flowchart TD
    A["Two acceptable routes"] --> B{"Is one no worse on both costs<br/>and better on at least one?"}
    B -- "Yes" --> C["That route wins at every quantity<br/>above zero. Stop."]
    B -- "No" --> D{"Do both cost pairs match exactly?"}
    D -- "Yes" --> E["Tie at every quantity"]
    D -- "No" --> F["Crossover = tooling premium / saving per part"]
    F --> G["Below: lower fixed cost wins<br/>Above: lower cost per part wins"]
```

#### The mold can wear out

The line for casting assumes one mold lasts for the whole order. Say the $6,000 premium on the bracket is all mold, and a mold survives only **150** brackets.

Each mold then repays at most $150 \times 30 = 4{,}500$ dollars, less than the $6,000 it costs. Buying a second mold only adds another debt. Casting **never** wins, even though the simple formula said 200.

**Check:** the number of parts one mold can make must exceed the mold's cost divided by the saving per part, or that mold never pays for itself. If molds must be replaced, compare the totals directly, adding each new mold as you buy it.

#### Other ways the answer breaks

- **A route fails the requirements.** If a part would crack under repeated loading or miss its tolerance, remove that route before doing any arithmetic.
- **The cost per part changes with volume.** A bulk material discount bends the line. Recalculate using the price that applies in each quantity range.
- **The expected order is close to $Q^{*}$.** The money at stake is small. The gap between totals is (saving per part) × (distance from $Q^{*}$). For the bracket, being 10 parts away is worth $300.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: the gear housing  
> Both routes meet the requirements, and one mold lasts for any order here.
>
| Route | Fixed cost | Cost per housing |
| --- | --- | --- |
| Machining | $900 | $72 |
| Casting | $15,900 | $22 |
>
> Find the crossover quantity and say who wins on each side. Then state how much the better route saves on an order of **450**.

> [!check]- Answer & Why
>
> - Premium: $15{,}900 - 900 = 15{,}000$ dollars.
> - Saving: $72 - 22 = 50$ dollars per housing.
> - Crossover: $15{,}000 \div 50 = 300$ housings.
> - Below 300, machine. Above 300, cast. At 300, the two tie.
> - At 450, casting saves $50 \times (450 - 300) = 7{,}500$ dollars. The first 300 parts repay the premium, so only the remaining 150 are profit.
>
> **Direct check:** machining costs $33,300 and casting costs $25,800.

> [!question] Problem 2 (transfer): four quotes  
> All four routes make an acceptable part, and the tooling lasts for any order here.
>
| Route | Fixed cost | Cost per part |
| --- | --- | --- |
| A: 3D print | $100 | $60 |
| B: Machine | $700 | $40 |
| C: Cast | $5,700 | $15 |
| D: Outside shop | $2,000 | $45 |
>
> Which route should you use at each order size? A colleague says, "C has the lowest cost per part, so it is the best long-term choice for our 80-part order." Respond with numbers.

> [!check]- Answer & Why  
> **Remove D first.** B has both a lower fixed cost ($700 against $2,000) and a lower cost per part ($40 against $45). D can never beat it.
>
> **Compare neighbors in order of rising fixed cost:**
>
> - A to B: $600 \div 20 = 30$ parts.
> - B to C: $5{,}000 \div 25 = 200$ parts.
>
| Order size | Cheapest route |
| --- | --- |
| Below 30 | A: 3D print |
| 30 to 200 | B: Machine |
| Above 200 | C: Cast |
>
> At exactly 30, A and B tie. At exactly 200, B and C tie.
>
> **Why not use the A-to-C crossover?** It is $5{,}600 \div 45 \approx 124$ parts. A and C do tie there, but B is cheaper than both, so that crossing does not change your decision. With three or more routes, only crossings between the **cheapest** lines matter.
>
> **The colleague's claim:** at 80 parts, B costs $3,900, A costs $4,900 and C costs $6,900. C is $3,000 more expensive than B. "Long-term" helps C only if the total number of parts made with that same mold will actually pass 200. If repeat orders are certain and will reuse the mold, count them in the quantity.

### Retention Anchors

**Decision triggers**

- "This route is cheaper per part" → ask **"How many parts, and what extra did we pay up front?"**
- A mold or other tooling is proposed → calculate **premium ÷ saving per part**.
- Several quotes → first discard any route that another beats on both costs.

**Invariants**

- At $Q^{*}$, the two **totals** are equal, and so are the two unit costs.
- Below $Q^{*}$, the lower fixed cost wins. Above it, the lower cost per part wins.

**Common error traps**

| Trap | Correction |
| --- | --- |
| Lowest cost per part means cheapest | Only for a large enough quantity, unless its fixed cost is also no higher |
| Dividing the whole fixed cost by the saving | Divide the **difference** in fixed costs |
| Reporting a negative crossover | The routes never cross, so name the one that always wins |
| Rounding $Q^{*}$ to the nearest whole number | Round **up** for the first quantity where tooling strictly wins (if $Q^{*}$ is already whole, add 1) |
| Forgetting tool wear | Check that the tool lasts long enough to repay itself |
| Comparing costs before requirements | Remove unacceptable parts first |
