## Can a Newcomer Ever Get Big Enough?

### Advance Organizer

**Goal.** You will build a table comparing the costs of an **incumbent** (the firm already there) with those of an **entrant** (the newcomer), then predict whether entry can pay, both today and after the market grows.

**What you bring**

- From *Walmart and Kmart Revisited*: size protects only when it is concentrated where the costs are shared, so total size can mislead.
- From *Leaks in the Bucket*: a large, busy business such as an airline can still struggle to keep any profit.
- From *The Copy Machine*: rivals imitate what pays until profit erodes toward the cost of capital.

**When to use this procedure.** Use it when someone says "we're big, so nobody can catch us" or "you'd need a huge investment to compete with us." A scale moat is one possible way to stop the copy machine: a rival can see exactly what you do and still be unable to make money copying it.

> [!question] Entry Prediction  
> Two cement firms own identical plants. Each plant costs $12 million a year to have, whatever it produces, and can make up to 1 million tonnes a year.
>
> - **Island firm:** the only seller on an island that buys 1 million tonnes a year.
> - **Mainland firm:** one of ten sellers in a region that buys 10 million tonnes a year.
>
> Which firm, if either, is protected from newcomers by its large fixed cost? Commit to an answer and a reason.

> [!check]- Answer & Why  
> Only the island firm. A newcomer on the island must split a market that can fill just one plant. A newcomer on the mainland needs only a tenth of the market to fill its plant and match everyone's costs. The $12 million is the same in both places. What differs is **how big the market is compared with one well-used plant**.

### Conceptual Why + Worked Example

#### Why share matters

You already know that average cost per unit falls as a fixed cost is spread over more units:

$$
\text{average cost} = \frac{F}{q} + v
$$

Here $F$ is the yearly fixed cost, $q$ is the number of units one firm sells, and $v$ is the variable cost per unit. In this unit, $F$ also includes a normal return on the money tied up (the cost of capital). So any profit you calculate is profit **above** the cost of capital.

A newcomer's $q$ depends on how much of the market it can win. That gives three ideas:

| Idea | Plain meaning | How to get it |
| --- | --- | --- |
| **Minimum efficient scale (MES)** | The smallest output at which cost per unit is about as low as it can get | Here, one full plant |
| **Market size relative to efficient scale** | How many efficient-sized plants the market can keep busy | Market units ÷ MES |
| **Entrant's cost handicap** | How much more each unit costs the newcomer than the incumbent | Entrant's average cost − incumbent's average cost |

Real cost curves usually flatten gradually. Treating MES as "one full plant" is a simplification that keeps the arithmetic clear.

#### The procedure

```mermaid
flowchart TD
    A["1. Find F, v and efficient size (MES)"] --> B["2. Market ÷ MES: how many efficient plants fit?"]
    B --> C["3. Entrant share to units, then cost table"]
    C --> D{"4. Is entrant cost below the price that will hold?"}
    D -- "No" --> E["Entry does not pay at this share"]
    D -- "Yes" --> F["Entry can pay at this share"]
    E --> G["5. Grow the market and repeat steps 2 to 4"]
    F --> G
    G --> H["6. Name counter-moves that change price, share or costs"]
```

#### Worked example: the island cement firm

The numbers are invented for teaching. The price is $50 a tonne and $v$ is $30.

**Step 1: Costs.** $F$ = $12 million and MES = 1 million tonnes. A full plant costs $12 + 30 = \$42$ per tonne.  
*Why:* this is the best cost anyone can reach, so it is your benchmark.

**Step 2: Room in the market.** $1 \text{ million} \div 1 \text{ million} = 1$ efficient plant.  
*Why:* a second plant cannot be filled unless the first one is partly emptied.

Today the incumbent sells everything and earns $(50 - 42) \times 1\text{ million} = \$8$ million a year above its cost of capital, a 16% margin.

**Figure: cost per tonne for one plant (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 310" width="100%" role="img">  
<title>Average cost curve for one cement plant (svg_diagram): cost falls from 90 at 200,000 tonnes to 42 at 1,000,000 tonnes, crossing the price of 50 at 600,000 tonnes</title>  
<line x1="60" y1="260" x2="540" y2="260" stroke="currentColor" />  
<line x1="60" y1="15" x2="60" y2="260" stroke="currentColor" />  
<line x1="60" y1="180" x2="540" y2="180" stroke="`#d9822b`" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="460" y1="60" x2="460" y2="260" stroke="currentColor" stroke-dasharray="3 4" opacity="0.5" />  
<polyline points="140,20 160,68 180,100 220,140 260,164 300,180 340,191 380,200 420,207 460,212" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<circle cx="140" cy="20" r="4" fill="`#3b82f6`" /><circle cx="220" cy="140" r="4" fill="`#3b82f6`" /><circle cx="260" cy="164" r="4" fill="`#3b82f6`" /><circle cx="460" cy="212" r="4" fill="`#3b82f6`" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="150" y="24">200k t: 90</text>  
<text x="228" y="136">400k t: 60</text>  
<text x="266" y="158">500k t: 54</text>  
<text x="466" y="216">full: 42</text>  
<text x="476" y="174">price 50</text>  
<text x="452" y="52">one full plant</text>  
<text x="310" y="110">above price line: loses money</text>  
<text x="310" y="240">below price line: earns</text>  
<text x="34" y="24">90</text><text x="34" y="144">60</text><text x="34" y="184">50</text><text x="34" y="264">30</text>  
<text x="128" y="276">0.2M</text><text x="208" y="276">0.4M</text><text x="288" y="276">0.6M</text><text x="368" y="276">0.8M</text><text x="448" y="276">1.0M</text>  
<text x="220" y="298">tonnes per year (cost in USD per tonne)</text>  
</g>  
</svg>

**Step 3: The cost table today.** Try several shares for the entrant. The incumbent keeps the rest.

| Entrant share | Entrant tonnes | Entrant cost | Incumbent cost | Handicap | Entrant profit | Incumbent profit |
| --- | --- | --- | --- | --- | --- | --- |
| 20% | 200,000 | $90 | $45 | $45 | −$8M | +$4M |
| 40% | 400,000 | $60 | $50 | $10 | −$4M | $0 |
| 50% | 500,000 | $54 | $54 | $0 | −$2M | −$2M |

*Why the 20% row works this way:* the entrant spreads $12 million over 200,000 tonnes ($60 each) and adds $30. The incumbent spreads it over 800,000 tonnes ($15 each) and adds $30.

**Step 4: Can entry pay?** No, at any of these shares. We even assumed, generously, that price stays at $50 after a second seller arrives.

Look at the 50% row. The handicap has vanished, yet **both firms lose money**. A zero handicap does not mean entry pays. The entrant's cost must also be below the price.

#### Step 5: Grow the market

Now the island buys more. Each firm adds a plant, at another $12 million a year, only when it needs one.

| Market | Entrant tonnes (share) | Entrant cost | Incumbent cost | Handicap | Entrant profit |
| --- | --- | --- | --- | --- | --- |
| 2M | 500,000 (25%) | $54 | $46 | $8 | −$2M |
| 2M | 1,000,000 (50%) | $42 | $42 | $0 | +$8M |
| 4M | 1,000,000 (25%) | $42 | $42 | $0 | +$8M |

*Why this changes the verdict:* growth creates buyers the incumbent does not yet serve. The entrant may be able to fill a plant **without taking any existing customers**. Notice that a 25% share loses money in a 2 million tonne market and pays in a 4 million tonne one. Share gives you units only once you know the market size.

**Verdict:** the scale moat is real today and can disappear with growth, provided the entrant can actually win enough of the new demand.

#### The contrast: same plant, crushed margin

On the mainland, ten plants fit. A newcomer that fills one has a $42 cost, the same as everyone else. With sellers of near-identical cement free to copy each other, price tends to be pushed toward $42. At $42.50, the margin above the cost of capital is only about 1%.

Running the plant better helps, but it is not automatically a moat. If one firm cuts $v$ by $1 and rivals copy the method, price can fall by about as much, and customers get the gain. That is operational effectiveness, not a protected position.

### Faded Example

> [!question] Complete the table: a hotel linen laundry  
> One laundry plant costs $3 million a year (including a normal return on capital), washes up to 6 million sheets a year, and has a variable cost of $1.00 a sheet. The price is $1.80. A city's hotels send 6 million sheets a year, all to one incumbent. An entrant expects to win one third of the market.
>
> 1. Full-plant cost per sheet: $3\text{M} \div 6\text{M} + 1.00 =$ $1.50 *(done for you)*
> 2. Efficient plants the market can hold: ______
> 3. Entrant cost: ______ Incumbent cost: ______ Handicap: ______
> 4. Entrant yearly profit: ______ Can entry pay? ______
> 5. Tourism triples demand to 18 million sheets, and the entrant still wins one third. Repeat steps 2 to 4. Then work out the incumbent's profit and compare it with its profit before entry.

> [!check]- Answer & Why  
> **2.** $6 \div 6 = 1$ plant, so there is room for only one efficient laundry.
>
> **3.** The entrant washes 2M sheets: $3/2 + 1 = \$2.50$. The incumbent washes 4M: $3/4 + 1 = \$1.75$. The handicap is $0.75.
>
> **4.** $(1.80 - 2.50) \times 2\text{M} = -\$1.4\text{M}$. Entry does not pay, because the entrant's cost is above the price.
>
> **5.** Three plants now fit. The entrant washes 6M sheets at $1.50. The incumbent washes 12M with two plants, also at $1.50. The handicap is $0, and the entrant earns $0.30 \times 6\text{M} = +\$1.8\text{M}$.
>
> The incumbent earns $0.30 \times 12\text{M} = \$3.6\text{M}$, **double** its $1.8M before entry. Rising incumbent profit does not show that the barrier survived. Here profit rose while the barrier disappeared.

### Boundary Conditions & Failure Modes

**The incumbent charges too much.** A scale barrier protects only a limited range of prices. If the island firm charged $70, an entrant with 40\% share (cost $60) would earn $4 million a year.

**The price does not hold.** Once both plants are built, rivals may cut price toward variable cost to keep them busy. Judge entry using the price likely **after** the newcomer arrives.

**The incumbent builds first.** It may add capacity ahead of growth to serve the new buyers itself. A newcomer then faces a market with more plant than it needs.

**Technology shrinks the efficient size.** Smaller plants that are just as cheap per unit let more firms fit. In steel, small electric-furnace "mini-mills" became viable at far smaller sizes than traditional integrated mills.

**You measured the wrong market.** Cement is heavy and costly to ship, so national sales may say little about one island. Count the buyers whom one plant can actually serve.

**Cost has no clear floor.** With software or data, $F/q$ may keep falling as customers are added, so MES is fuzzy. Rely on the cost table and the price.

**The products differ.** The table assumes buyers see the two offers as close substitutes. An entrant serving a distinct segment at a higher price needs its own price in the table.

#### Two beliefs to discard

| Tempting belief | Why it fails | Ask instead |
| --- | --- | --- |
| "A large fixed cost is a moat." | If many efficient plants fit, a newcomer can reach the same cost. | How big is the market compared with MES? |
| "Our scale advantage will last as we grow." | A growing market can let rivals reach efficient size too. | Who can win the new demand? |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: the pitch  
> A direct-to-consumer pet food company (it sells straight to households) says: "Our $8 million-a-year automated packing centre is our moat." The fixed figure includes a normal return on capital. The centre can pack 2 million boxes a year, variable cost is $20 a box, and the price is $27. Households buy 40 million such boxes a year. A newcomer expects to win 5%.
>
> Judge the claim. What market size would make it more believable?

> [!check]- Answer & Why  
> Full-centre cost is $8/2 + 20 = \$24$. The market can hold $40 \div 2 = 20$ efficient centres. A 5\% share is 2 million boxes, exactly one full centre. So the newcomer's cost is $24, its handicap against an incumbent running full centres is zero, and it earns $(27 - 24) \times 2\text{M} = \$6\text{M}$ a year above its cost of capital, if the price holds.
>
> **The scale claim fails.** The investment is large in dollars but small compared with the market. It would be far more believable if the market were around 2 million boxes, where a second centre would have to split the demand needed to fill the first. This verdict covers scale only; it does not show that the company has no other advantage.

> [!question] Problem 2: transfer to a data service  
> A firm sells avalanche forecasts to ski resorts. Running its models and sensors costs $3 million a year (including a normal return on capital), however many customers it has. Serving each customer costs $2,000 a year, and the price is $10,000. There is no capacity limit.
>
> - **Today:** there are 500 customers, and an entrant could win 40%.
> - **Later:** road and rail operators start buying, taking the market to 2,000 customers, and an entrant could win 25%.
>
> (a) Can entry pay today? (b) Later? (c) Name one counter-move that changes the later answer.

> [!check]- Answer & Why  
> **(a) No.** The entrant has 200 customers: $3{,}000{,}000/200 + 2{,}000 = \$17{,}000$ each. It loses $7{,}000 \times 200 = \$1.4\text{M}$. The incumbent, with 300 customers, costs $12,000 each and loses money too. Before entry it cost $8,000 per customer and earned $1M.
>
> **(b) Yes, at the current price.** The entrant has 500 customers at $8,000 each and earns $2{,}000 \times 500 = \$1\text{M}$. The incumbent's cost is $4,000, so a $4,000 handicap remains. Entry still pays because the entrant's cost is below the price.
>
> **(c) The incumbent cuts the price**, for example to $7,000. The entrant then loses $500,000 a year, while the incumbent still earns $4.5M with its 1,500 customers. The cut is costly, since the incumbent earned $9M at $10,000, but it is able to make it. A newcomer should therefore not rely on $10,000 lasting. Growth has **weakened** the barrier without fully removing it.

### Retention Anchors

**Decision triggers**

- When you hear "huge investment," ask **how many efficient-sized firms the market can hold**.
- When you hear "fast-growing market," redo the table, because newcomers may now have room.
- When you hear "we're the biggest," ask biggest **in which market**, and compared with what efficient size.

**Invariants**

- Turn share into units before calculating cost.
- Entry pays only if the entrant's average cost is below the price that will hold after it enters.
- The handicap compares the two firms. Profit compares each firm with the price. Check both.

**Error traps**

- Treating a large dollar figure as proof of a barrier.
- Assuming that a zero handicap means both firms make money.
- Assuming today's scale moat will survive growth.
- Reading rising incumbent profit as proof that newcomers are still shut out.

**One sentence to keep:** a scale barrier holds when a newcomer cannot realistically win enough of the market to cover its costs at the price it will face.
