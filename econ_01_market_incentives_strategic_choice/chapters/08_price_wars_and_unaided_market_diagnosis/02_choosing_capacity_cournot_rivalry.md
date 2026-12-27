## Choosing Capacity: Cournot Rivalry

### Advance Organizer

**Where this sits.** *The Only Pharmacy in Town* had one seller choosing how much to sell. *Two Stalls, One Street* had two sellers whose best moves depended on each other. Here those ideas combine: **two sellers each decide how much to bring to market before knowing the price.** In this unit, "capacity" means that committed quantity.

**Three refreshers.**

- **Crossing lines:** the point that satisfies two straight-line rules at once is found by putting one rule into the other.
- **Monopoly output:** a lone seller expands until marginal revenue (extra money in from a little more output) equals marginal cost (extra money out), then charges the price buyers will pay for that amount.
- **Nash equilibrium:** a set of choices where nobody gains by changing theirs alone.

**Three new terms.**

- **Residual demand:** the demand left for you after your rival's quantity is accounted for.
- **Quantity best response:** your most profitable output for a given rival output.
- **Cournot equilibrium** (say "koor-NOH"): a pair of outputs where each is a best response to the other.

### The Case

A fishing harbor has two ice plants, North and South. Ice takes all night to freeze, so each plant picks its number of blocks the evening before. In the morning all the ice is sold at the one price that clears the market:

$$
P = 150 - Q
$$

Here $P$ is the price per block and $Q$ is the **total** number of blocks from both plants. Each block costs $30 to make, and there are no other costs.

A single owner of both plants would make 60 blocks and charge $90.

> [!question] Entry Prediction
>
> 1. If South raises its output from 20 blocks to 60, should North make more, fewer, or the same?
> 2. With two independent plants, will the price be above $90, between $30 and $90, or at $30?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **Fewer**: North's best output falls from 50 to 30. South's extra ice lowers the price North can get for every block, so blocks that were worth making stop being worth it.
> 2. **Between**: the price will be $70. Each plant expands further than a joint owner would, but neither expands until profit vanishes.

### Concrete-to-Abstract Model

#### Concrete: North's choices when South makes 40

| North's blocks | Price: $150 - 40 - q_N$ | Margin per block | North's profit |
| --- | --- | --- | --- |
| 20 | $90 | $60 | $1,200 |
| 30 | $80 | $50 | $1,500 |
| **40** | **$70** | **$40** | **$1,600** |
| 50 | $60 | $30 | $1,500 |
| 60 | $50 | $20 | $1,200 |

$q_N$ means North's quantity and $q_S$ means South's. "Margin" is price minus the $30 cost. More blocks means more sales at a thinner margin, and among these choices profit peaks at 40.

#### Representational: what is left over

South's 40 blocks push North's whole price line down by $40:

$$
P = \underbrace{(150 - 40)}_{\text{new starting height}} - q_N = 110 - q_N
$$

That leftover line is North's **residual demand**. On it, North behaves like the only pharmacy in town.

```mermaid
flowchart TD
    A["South makes more"] --> B["North's residual demand shifts down"]
    B --> C["North's marginal revenue falls"]
    C --> D["North's best quantity falls"]
    D --> E["South's residual demand shifts up"]
    E --> F["South's best quantity rises"]
    F --> G["Rest point: each quantity is best against the other"]
```

#### Abstract: the best-response rule

Suppose North adds one small step of output. It gains the price on that extra ice, but the price slips on all the ice **North** was already selling. With this demand line, the price drops $1 per block added, so:

$$
MR_N = P - q_N = (150 - q_S) - 2q_N
$$

Set marginal revenue ($MR$) equal to the $30 marginal cost:

$$
(150 - q_S) - 2q_N = 30 \quad\Longrightarrow\quad q_N = 60 - \frac{q_S}{2}
$$

| South makes | 0 | 20 | 40 | 60 | 120 |
| --- | --- | --- | --- | --- | --- |
| North's best response | 60 | 50 | 40 | 30 | 0 |

**Invariant:** your best quantity is the monopoly quantity on whatever demand your rival leaves you. It cannot go below zero.

### Worked Example: Solving the Harbor

**Step 1. Write each plant's rule.** The plants have the same costs and sell identical ice, so the rules mirror each other:

$$
q_N = 60 - \frac{q_S}{2} \qquad q_S = 60 - \frac{q_N}{2}
$$

**Step 2. Require both at once.** If only North's rule holds, South would want to change. Put South's rule inside North's:

$$
q_N = 60 - \frac{60 - q_N/2}{2} = 30 + \frac{q_N}{4} \quad\Longrightarrow\quad q_N = 40
$$

Then $q_S = 60 - 20 = 40$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 380" role="img" aria-label="(svg_diagram) Best-response lines of North and South cross at 40 blocks each" style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">  
 <title>(svg_diagram) Best-response lines</title>  
 <path d="M70 20 L70 330 L400 330" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <line x1="214" y1="330" x2="70" y2="42" stroke="`#2563eb`" stroke-width="2.5" />  
 <line x1="70" y1="186" x2="358" y2="330" stroke="`#d97706`" stroke-width="2.5" />  
 <line x1="70" y1="330" x2="232" y2="168" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" opacity="0.5" />  
 <circle cx="166" cy="234" r="5" fill="currentColor" />  
 <circle cx="142" cy="258" r="4" fill="none" stroke="currentColor" stroke-width="2" />  
 <circle cx="214" cy="186" r="4" fill="none" stroke="currentColor" stroke-width="2" />  
 <g fill="currentColor">  
 <text x="178" y="229">Cournot (40, 40)</text>  
 <text x="76" y="278">joint (30, 30)</text>  
 <text x="224" y="182">price = cost (60, 60)</text>  
 <text x="80" y="42">North's best response</text>  
 <text x="270" y="270">South's best response</text>  
 <text x="207" y="346">60</text>  
 <text x="350" y="346">120</text>  
 <text x="48" y="190">60</text>  
 <text x="42" y="46">120</text>  
 <text x="190" y="370">North's blocks</text>  
 <text transform="translate(20 230) rotate(-90)">South's blocks</text>  
 </g>  
</svg>

**Step 3. Find price and profit.** $Q = 80$, so $P = 150 - 80 = 70$. Each plant earns $(70 - 30) \times 40 = 1{,}600$ dollars.

**Step 4. Test a solo change.** With South fixed at 40, North's table shows that 30 or 50 blocks earns $1,500, which is less than $1,600. The same holds for South, so (40, 40) is the Cournot equilibrium.

#### Step 5. Compare three market outcomes

| Outcome | Total blocks | Price | Sellers' profit | Buyers' surplus | Deadweight loss |
| --- | --- | --- | --- | --- | --- |
| One seller (monopoly) | 60 | $90 | $3,600 | $1,800 | $1,800 |
| **Cournot, two plants** | **80** | **$70** | **$3,200** | **$3,200** | **$800** |
| Price driven to marginal cost | 120 | $30 | $0 | $7,200 | $0 |

Buyers' (consumer) surplus is the triangle $\tfrac12 \times Q \times (150 - P)$. Deadweight loss is the value of the worthwhile trades that never happen. Cournot rivalry lands **between** monopoly and the competitive outcome.

In the price-war unit, sellers chose **prices**, and a tiny undercut could win the buyers. Here they commit **quantities**, and the price adjusts to sell them.

#### Why not stop at 30 each?

Splitting the monopoly output gives each plant $1,800. Compare just two choices:

| North ↓ / South → | 30 | 40 |
| --- | --- | --- |
| **30** | 1,800 / 1,800 | 1,500 / 2,000 |
| **40** | 2,000 / 1,500 | 1,600 / 1,600 |

In each cell, North's profit comes first. Making 40 pays more whatever the other does **within this small table**, a prisoner's dilemma. With all quantities allowed, neither plant has a dominant strategy, because the best number changes with the rival's.

#### What if there are more plants?

With identical plants and these costs, each makes $120/(n+1)$ blocks, where $n$ is the number of plants. This comes from applying the same best-response rule to all of them.

| Plants | 1 | 2 | 3 | 9 |
| --- | --- | --- | --- | --- |
| Total blocks | 60 | 80 | 90 | 108 |
| Price | $90 | $70 | $60 | $42 |

More rivals move the market toward 120 blocks and a $30 price.

### Misconception Repair

> **"My rival's output has no effect on my best output. My costs haven't changed."**

Your costs are only half the decision. Your rival's output changes your **revenue**, because both outputs share one price.

Suppose North keeps making the solo amount, 60, while South makes 40. The price is $50 and North earns $1,200. Cutting to 40 raises North's profit to $1,600. Ignoring South costs North $400 a day.

The claim is nearly right only when the rival is so small that its output barely moves your residual demand.

### Faded Practice: Two Gravel Pits

Pits A and B sell identical gravel. Each commits its truckloads in advance. The price is $P = 100 - Q$, and each load costs $10.

- **Step 1 (given):** A's residual demand is $P = (100 - q_B) - q_A$.
- **Step 2 (given):** A's marginal revenue is $(100 - q_B) - 2q_A$.

> [!question] Your Turn  
> 3. Derive A's best-response rule.  
> 4. Write B's rule and solve for both quantities.  
> 5. Find the price and each profit. Then show that A does not gain by moving to 35 loads.

> [!check]- Answer & Why  
> **3.** Marginal revenue equals marginal cost: $(100 - q_B) - 2q_A = 10$, so $q_A = 45 - q_B/2$. Each extra load from B removes half a load from A's best output.
>
> **4.** $q_B = 45 - q_A/2$. Substituting gives $q_A = 45 - (45 - q_A/2)/2 = 22.5 + q_A/4$, so $q_A = 30$ and $q_B = 30$. Both rules must hold, or one pit would want to change.
>
> **5.** $Q = 60$, $P = 40$, and each earns $30 \times 30 = 900$ dollars. At $q_A = 35$, the price is $35 and A earns $25 \times 35 = 875$ dollars. The five extra loads do not make up for the lower price on A's other 30.

### Exit Check: Production and Transfer

> [!question] 1. Causal explanation  
> In two or three sentences, explain why two independent plants make more ice in total than one owner of both would.

> [!check]- Answer & Why  
> When North adds output, the price falls on North's blocks **and** on South's. North counts only the loss on its own blocks, while a single owner counts both. Because each plant ignores part of the harm to joint profit, each expands further than is jointly best. It resembles an external cost, except that it falls on the rival seller. Buyers benefit from it.

> [!question] 2. Novel case: a wage rise at one plant  
> Return to the harbor. A new labor agreement raises **South's** cost from $30 to $60 per block. North's stays at $30.
>
> First predict the direction of each output and the price. Then solve. Finally, explain what happens to North, whose own costs did not change.

> [!check]- Answer & Why  
> **South's new rule:** $(150 - q_N) - 2q_S = 60$, so $q_S = 45 - q_N/2$. North's rule stays $q_N = 60 - q_S/2$.
>
> **Solve:** $q_N = 60 - (45 - q_N/2)/2 = 37.5 + q_N/4$, so $q_N = 50$ and $q_S = 20$. Total output is 70 and the price is $80.
>
|  | North's blocks | South's blocks | Price | North's profit | South's profit |
| --- | --- | --- | --- | --- | --- |
| Before | 40 | 40 | $70 | $1,600 | $1,600 |
| After | 50 | 20 | $80 | $2,500 | $400 |
>
> **Why:** the first-order effect is that South cuts output. If North stayed at 40, South would drop to 25. The second-order effect is that North sees more residual demand and expands, which pushes South down further, to 20.
>
> North gains $900 although its costs never changed. Buyers lose because North replaces only part of the output South withdraws.

### Retention Anchors

**Core primitives**

- **Residual demand:** market demand after taking out the rival's quantity.
- **Best response:** set marginal revenue on residual demand equal to your marginal cost.
- **Cournot equilibrium:** both best-response rules hold at once.

**Causal edges**

- Rival makes more → your residual demand falls → your best output falls.
- Your cost rises → you make less → your rival makes more.
- Each seller ignores the price loss on the other's sales → total output exceeds the monopoly level.
- With identical costs, more rivals → more output and a lower price.

**Boundary conditions**

- Use this model when sellers of identical goods commit **quantities** without seeing the other's choice, and one price then clears the market.
- The analysis covers a single market day.
- The formulas here rely on straight-line demand falling $1 per unit and a constant cost per unit. For other cases, rebuild the rule from marginal revenue and marginal cost.
- Two sellers alone do not guarantee a competitive price.
