## Straight-Line Rules and Where They Cross

### Advance Organizer

**Goal:** turn two observed price–quantity points into a formula, then find the one price and quantity that satisfy two such formulas at once.

**What you bring:**

- From *Plotting Price Against Quantity*: a point is written $(Q, P)$, with quantity $Q$ running across and price $P$ running up, and slope is rise over run.
- From equation rearranging: doing the same operation to both sides of a true equation keeps it true.

**Three new ideas:**

- A **linear price–quantity rule** is a formula that links price and quantity and draws as a straight line.
- **Setting two expressions equal** means requiring two formulas to give the same number.
- The **crossing point** is the one point that lies on both lines.

**When to use this:** you have two straight-line rules about the same item, in the same units, and want to know where they agree.

> [!question] Entry Prediction  
> A town has apartments for rent. All numbers in this unit are invented for practice.
>
| Apartments, $Q$ | Rent at which renters want this many ($ per month) | Rent at which landlords offer this many ($ per month) |
| --- | --- | --- |
| 100 | 1,400 | 800 |
| 300 | 1,000 | 1,400 |
>
> Each rent column follows a straight line. Do the two columns match at 200 apartments, halfway between the rows? If not, predict where they do.

> [!check]- Answer & Why  
> They do not match at 200. Halfway down each line, the renters' rent is $1,200 and the landlords' rent is $1,100.
>
> The match is at **220 apartments and $1,160**. The renters' figure starts $600 above the landlords' figure and ends $400 below it. That difference changes by $1,000 over 200 apartments, or $5 per apartment. Closing the first $600 therefore takes $600 / 5 = 120$ apartments beyond 100.
>
> "Halfway" would work only if the two columns were equally far apart at both ends.

### Conceptual Why + Worked Example

#### Why two points are enough

On a straight line, each extra unit of quantity changes the price by the **same amount**. That amount is the slope. Once you know the slope and one point, you know every other point.

We write the rule as

$$
P = a + bQ
$$

- $b$ is the slope: how much $P$ changes when $Q$ rises by 1.
- $a$ is the starting price: the value of $P$ the formula gives when $Q = 0$.

#### Step 1: Build the renters' rule from $(100, 1400)$ and $(300, 1000)$

| Move | Work | Why |
| --- | --- | --- |
| Find the slope | $b = \dfrac{1000 - 1400}{300 - 100} = \dfrac{-400}{200} = -2$ | Price change goes on top because price is the vertical axis. |
| Find the start | $1400 = a + (-2)(100)$, so $a = 1600$ | A point on the line must make the formula true. |
| Check the other point | $1600 - 2(300) = 1000$ ✓ | This point was not used to find $a$, so it tests the work. |

The renters' rule is $P = 1600 - 2Q$. The slope is negative: for renters to want one more apartment, rent must be $2 lower.

#### Step 2: Build the landlords' rule from $(100, 800)$ and $(300, 1400)$

| Move | Work | Why |
| --- | --- | --- |
| Find the slope | $b = \dfrac{1400 - 800}{300 - 100} = 3$ | Same order on top and bottom: second point minus first. |
| Find the start | $800 = a + 3(100)$, so $a = 500$ | The line must pass through this point. |
| Check | $500 + 3(300) = 1400$ ✓ | Both points fit. |

The landlords' rule is $P = 500 + 3Q$. The slope is positive: for landlords to offer one more apartment, rent must be $3 higher.

#### Step 3: Say what the equals sign claims

At the crossing, one rent and one quantity fit both rules. So we require:

$$
1600 - 2Q = 500 + 3Q
$$

A common reading is that "=" means "now compute the answer." Here it means **the left side and the right side must be the same number**. That is a condition, and most values of $Q$ fail it:

| $Q$ | Left: $1600 - 2Q$ | Right: $500 + 3Q$ | Same? |
| --- | --- | --- | --- |
| 100 | 1,400 | 800 | No |
| 200 | 1,200 | 1,100 | No |
| **220** | **1,160** | **1,160** | **Yes** |
| 300 | 1,000 | 1,400 | No |

Solving the equation means finding the $Q$ that makes the claim true, without testing values one by one.

#### Step 4: Solve, then find the price

| Line of work | Why |
| --- | --- |
| $1600 - 2Q = 500 + 3Q$ | Both formulas must give the same rent. |
| $1600 = 500 + 5Q$ | Add $2Q$ to **both** sides to collect $Q$ in one place. |
| $1100 = 5Q$ | Subtract 500 from both sides. |
| $Q = 220$ | Divide both sides by 5. |
| $P = 1600 - 2(220) = 1160$ | Quantity alone is half the answer; put it into a rule to get rent. |
| $500 + 3(220) = 1160$ ✓ | The other rule must give the same rent. |

Write one equation per line. A chain such as $1600 - 500 = 1100 \div 5 = 220$ is false, because its first "=" says that $1100$ equals $220$.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 390" width="100%" role="img" aria-label="Renters' line falls and landlords' line rises; they cross at 220 apartments and rent 1160 (svg_diagram)">  
<title>Two straight-line rules and their crossing point (svg_diagram)</title>  
<path d="M70 30 V340 H480" stroke="currentColor" stroke-width="1.5" fill="none" />  
<line x1="70" y1="73.3" x2="420" y2="190" stroke="`#2f7ed8`" stroke-width="3" />  
<line x1="70" y1="256.7" x2="420" y2="81.7" stroke="`#d9711c`" stroke-width="3" stroke-dasharray="10 4" />  
<line x1="70" y1="146.7" x2="290" y2="146.7" stroke="currentColor" stroke-dasharray="3 4" />  
<line x1="290" y1="146.7" x2="290" y2="340" stroke="currentColor" stroke-dasharray="3 4" />  
<circle cx="290" cy="146.7" r="5" fill="currentColor" />  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="12" y="20">Rent per month, P</text>  
<text x="380" y="375">Apartments, Q</text>  
<text x="62" y="78" text-anchor="end">1600</text>  
<text x="62" y="151" text-anchor="end">1160</text>  
<text x="62" y="261" text-anchor="end">500</text>  
<text x="62" y="344" text-anchor="end">0</text>  
<text x="290" y="358" text-anchor="middle">220</text>  
<text x="320" y="150">Crossing (220, 1160)</text>  
<text x="425" y="68" text-anchor="end">Landlords: P = 500 + 3Q</text>  
<text x="480" y="212" text-anchor="end">Renters: P = 1600 − 2Q</text>  
</g>  
</svg>

To the left of the crossing, the renters' line is higher. To the right, the landlords' line is higher. The lines trade places only once.

### Faded Example

A delivery app pays riders per delivery. Here $P$ is pay per delivery in dollars, and $Q$ is **hundreds** of deliveries per evening.

- The app's rule, already built: $P = 17 - 2Q$
- The riders' rule passes through $(2, 4)$ and $(6, 8)$.

> [!question] Fill the missing steps
>
> 1. Riders' slope: $b = $ ____
> 2. Starting pay: $a = $ ____
> 3. Condition for the crossing: ____ $=$ ____
> 4. Solve: $Q = $ ____ and $P = $ ____
> 5. Check in the other rule: ____

> [!check]- Answer & Why
>
> 1. $b = (8 - 4)/(6 - 2) = 1$. Each extra hundred deliveries offered goes with $1 more pay per delivery.
> 2. $4 = a + 1(2)$, so $a = 2$. The riders' rule is $P = 2 + Q$.
> 3. $17 - 2Q = 2 + Q$. Both sides stand for pay per delivery, so at the crossing they must match.
> 4. $15 = 3Q$, so $Q = 5$, which means **500 deliveries**. Then $P = 2 + 5 = 7$, or **$7 per delivery**.
> 5. $17 - 2(5) = 7$ ✓. Both rules give the same pay.

### Boundary Conditions & Failure Modes

#### A legal price limit can block the crossing

Suppose the town sets a **rent cap**, a legal maximum rent, of $950. The crossing rent of $1,160 is now illegal. Do not set the two rules equal. Put $950 into **each rule separately**:

| Side | Equation | Apartments |
| --- | --- | --- |
| Renters want | $950 = 1600 - 2Q$ | 325 |
| Landlords offer | $950 = 500 + 3Q$ | 150 |

A rental needs both a renter and an offered apartment, so only 150 can be rented. That leaves 175 households that want an apartment at $950 and do not get one.

So "a rent cap helps every renter it is meant for" does not follow. In this model, 150 households pay $210 less than the crossing rent, while the number of apartments rented falls from 220 to 150. Real rent laws differ in what they cover, so these two rules do not settle how any particular law works out.

A cap of $1,300 would be different: $1,160 is already below it, so the crossing is still allowed.

#### Other ways the procedure breaks

| Situation | What you see | What it means |
| --- | --- | --- |
| Same slope, different start: $1600 - 2Q = 900 - 2Q$ | $1600 = 900$, which is false | The lines are parallel and never cross. |
| Crossing below zero: $400 - 2Q = 500 + 3Q$ | $Q = -20$ | No quantity of zero or more satisfies both rules. |
| One formula gives $P$, the other gives $Q$ | The two sides measure different things | Rearrange first so both give $P$. |
| Quantity is fixed, such as 500 seats | A vertical line, with no slope number | Put $Q = 500$ into the other rule. |
| The real relationship bends | A third observed point misses your line | A straight-line rule is a poor fit there. |

Two points always produce *a* line. They do not prove that the real relationship is straight, especially far outside the quantities you observed.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Phone screen repairs  
> $Q$ is repairs per week and $P$ is the price in dollars.
>
> - Customers' rule passes through $(10, 100)$ and $(40, 40)$.
> - Repair shops' rule passes through $(10, 30)$ and $(40, 75)$.
>
> Derive both rules and find the crossing point.

> [!check]- Answer & Why  
> **Customers:** $b = (40 - 100)/30 = -2$. Then $100 = a - 20$, so $P = 120 - 2Q$.
>
> **Shops:** $b = (75 - 30)/30 = 1.5$. Then $30 = a + 15$, so $P = 15 + 1.5Q$.
>
> **Crossing:** $120 - 2Q = 15 + 1.5Q$ gives $105 = 3.5Q$, so $Q = 30$ and $P = 60$.
>
> **Check:** $15 + 1.5(30) = 60$ ✓
>
> The answer is **30 repairs at $60**. It is the only pair that fits both lines.

> [!question] Problem 2: A minimum pay rule for dog walking  
> An app matches dog owners with walkers. $Q$ is **hundreds** of walks per week and $P$ is pay per walk in dollars.
>
> - Owners: $P = 30 - 2Q$
> - Walkers: $Q = P - 6$
>
> (a) Find the crossing point.  
> (b) The city requires pay of **at least** $20 per walk. How many walks do owners want, and how many do walkers offer?  
> (c) Evaluate the claim: "Every walker who wants work at $20 now earns $20 per walk."

> [!check]- Answer & Why  
> **(a)** First rewrite the walkers' rule as $P = 6 + Q$, so that both formulas give pay. Then $30 - 2Q = 6 + Q$, which gives $Q = 8$ and $P = 14$: **800 walks at $14**.
>
> **(b)** The $14 crossing is below the legal minimum, so use $20 in each rule separately.
>
> - Owners: $20 = 30 - 2Q$, so $Q = 5$, or **500 walks**.
> - Walkers: $Q = 20 - 6 = 14$, or **1,400 walks**.
>
> **(c)** The claim is false. Only 500 walks can be booked, because each booking needs an owner who wants it. That leaves 900 offered walks unbooked. Booked walks pay more ($20 instead of $14), but there are fewer of them (500 instead of 800). These two rules do not say which walkers get the bookings.
>
> This mirrors the rent cap. A maximum blocks prices above it, and a minimum blocks prices below it.

### Retention Anchors

```mermaid
flowchart TD
    A["Two points for each rule"] --> B["Slope: change in P divided by change in Q"]
    B --> C["Starting price: put one point into P = a + bQ"]
    C --> D["Check with the other point"]
    D --> E["Set the two price expressions equal and solve"]
    E --> F{"Is that price legal?"}
    F -- "Yes" --> G["Crossing point is where the rules agree"]
    F -- "No" --> H["Put the legal limit into each rule separately"]
    H --> I["Amount traded is the smaller quantity"]
```

**Decision triggers**

- "Two observed points, straight line" → find the slope, then the starting price.
- "Where do both rules hold?" → set the two price expressions equal.
- "The law sets a maximum or minimum price" → check whether it rules out the crossing price.

**Invariants**

- At a crossing, both rules give the **same price at the same quantity**.
- An equals sign states that both sides are the same number.

**Error traps**

- Putting quantity change on top of the slope.
- Losing the minus sign on a falling line.
- Stopping at $Q$ without finding $P$.
- Setting a $P$ formula equal to a $Q$ formula.
- Ignoring units, such as reading $Q = 5$ as 5 deliveries when it means 500.
