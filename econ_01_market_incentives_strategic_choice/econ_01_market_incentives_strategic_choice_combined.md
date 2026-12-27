# Econ 01 - Market Incentives & Strategic Choice

## Syllabus

### Market-Reading Tools
- Plotting Price Against Quantity
- Straight-Line Rules and Where They Cross
- Percent Change and Responsiveness Ratios
- Money Totals as Areas
- Chance-Weighted Averages

### Incentives, Margins, and Mutual Gains
- Four Markets That Surprise Us
- What One More Shift Really Costs
- One More Trip: Deciding at the Margin
- Why Both Sides of a Trade Can Gain
- From a Line of Buyers to Demand and Supply
- The Market-Clearing Price and What Moves It
- Surplus: Scoring Who Gains

### Price Controls and the Chain of Responses
- The Rent Cap: Who Gets the Flat?
- Rationing Without Price
- Side Doors: Quality Decay and Black Markets
- Elasticity: How Strongly Buyers Respond
- Does a Price Rise Pay?
- The Slow Burn: Supply Response and Time
- Price Floors and Unsold Surplus
- The Winners-and-Losers Ledger

### Spillovers and Shared Resources
- The Generator Next Door: Externalities
- Pricing or Capping the Harm
- Bargaining over Spillovers
- The Crowded Fishing Bay
- Public Goods and Free Riding

### Market Power and Industrial Organization
- The Only Pharmacy in Town
- Monopoly Output and Markup
- Same Product, Different Prices
- Why Rivals Do or Don't Show Up
- Platforms and Network Effects
- Regulating Market Power

### Work, Wages, and Platform Labor
- Why Hire One More Worker?
- Supplying Hours: The Surge-Pay Response
- Labor Shifts and Wage Gaps
- The One-Employer Town
- Minimum Wage: Diagnose Before You Predict
- Paying for Performance
- Platform Pay and Rider Flooding

### Hidden Information
- The Used Motorbike Nobody Trusts
- The Insurance Spiral
- Moral Hazard: Behavior After the Deal
- Signals and Screens
- Ratings, Reputation, and Certification

### Strategic Choice: Games and Auctions
- Two Stalls, One Street
- Dominance and Nash Equilibrium
- The Prisoner's Dilemma in Markets
- Coordination and Standoffs
- Inspectors and Rule-Breakers
- Moving First: Threats and Commitment
- Bidding in a Second-Price Auction
- First-Price Shading and the Winner's Curse

### Price Wars and Unaided Market Diagnosis
- Gas Stations Across the Road
- Choosing Capacity: Cournot Rivalry
- Escaping the Price War
- Repeat Rivals and Tacit Collusion
- Building Your Diagnosis Protocol
- Capstone: Unseen Cases, Unaided

---

# Market-Reading Tools

## Plotting Price Against Quantity

## Plotting Price Against Quantity

### Advance Organizer

**Goal.** Turn a price list into points on a graph, then say, with units, how much the price changes per extra unit.

**What you need already.** You need to subtract and divide, and to read a simple table.

**When to use this.** Use it whenever prices are listed next to "how many": rents and apartments, ticket prices and seats, pay rates and workers signing on. A city arguing about a rent cap, for example, first has to read numbers like these correctly.

Two words come first. **Price** is the amount of money for one unit (one ticket, one month in one apartment). **Quantity** is how many units.

> [!question] Entry Prediction  
> A concert organizer reports:
>
| Ticket price | Tickets people want |
| --- | --- |
| $20 | 900 |
| $30 | 700 |
>
> A friend calculates $(700-900) \div (30-20) = -20$ and says, "The price falls $20 for each extra ticket." Do you agree? Decide before opening the answer.

> [!check]- Answer & Why  
> No. The friend divided a change in **tickets** by a change in **dollars**, so the result is 20 fewer tickets per extra dollar.
>
> The question "how much does price change per extra ticket?" needs the price change on top:
>
> $$
> \frac{20-30}{900-700}=\frac{-10}{200}=-0.05
> $$
>
> The price is 5 cents lower for each extra ticket wanted. Check it: 200 extra tickets times 5 cents is $10, which matches the price drop. What goes on top of the division decides what your answer means.

### Conceptual Why + Worked Example

#### One row becomes one point

A graph has two ruler lines, called **axes**. One runs across (horizontal) and one runs up (vertical).

A **price–quantity point** is one row of a price list drawn as one dot. It is written **(quantity, price)**: first how far across, then how far up.

#### Price goes up the side

In economics, **price goes on the vertical axis and quantity on the horizontal axis**. This is a shared habit for drawing, usually traced to Alfred Marshall's 1890 textbook *Principles of Economics*.

You might think, "Price causes the quantity, and causes go across, so price goes across." Many science graphs do put the thing you control across. Economics graphs don't follow that rule, and an axis position proves nothing about cause.

At a rent listing, a landlord may set the price first, and renters respond. At a fish auction, the number of crates is fixed by the morning's catch, and the price comes out of the bidding. **Price goes up the side in both cases.**

#### Slope compares two points

**Slope** tells you how much the vertical value changes for each 1 unit you move across. Going from one point to another:

- **Rise** is the change going up or down, which here is the change in price. A fall is a negative rise.
- **Run** is the change going across, which here is the change in quantity.

$$
\text{slope}=\frac{\text{rise}}{\text{run}}=\frac{\text{change in price}}{\text{change in quantity}}
$$

Dividing by the run splits the whole price change evenly across the extra units. That is why the answer reads "dollars **per** extra unit".

#### Worked example: apartments in one neighborhood

| Monthly rent | Apartments renters want |
| --- | --- |
| $1,000 | 500 |
| $1,200 | 400 |
| $1,600 | 300 |

**Step 1: Name each number and its unit.** The price is monthly rent in dollars. The quantity is a number of apartments. *Why:* these become the units of your final answer.

**Step 2: Write each row as (quantity, price).**  
A = (300, 1600), B = (400, 1200), C = (500, 1000).  
*Why:* the table lists rent first, but a point lists quantity first. Swapping them here is an easy mistake.

**Step 3: Plot.** Go across to the quantity, then up to the rent. Space the marks on each axis evenly, so equal gaps mean equal amounts.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 420" width="100%" role="img" aria-label="(svg_diagram) Three rent and apartment points with rise and run steps between them" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>(svg_diagram) Monthly rent plotted against apartments wanted</title>  
<g stroke="currentColor" stroke-opacity="0.15">  
<line x1="80" y1="288.9" x2="600" y2="288.9" /><line x1="80" y1="217.8" x2="600" y2="217.8" /><line x1="80" y1="146.7" x2="600" y2="146.7" /><line x1="80" y1="75.6" x2="600" y2="75.6" />  
</g>  
<g stroke="currentColor" stroke-width="1.5">  
<line x1="80" y1="360" x2="610" y2="360" /><line x1="80" y1="360" x2="80" y2="30" />  
<line x1="165" y1="360" x2="165" y2="366" /><line x1="250" y1="360" x2="250" y2="366" /><line x1="335" y1="360" x2="335" y2="366" /><line x1="420" y1="360" x2="420" y2="366" /><line x1="505" y1="360" x2="505" y2="366" /><line x1="590" y1="360" x2="590" y2="366" />  
</g>  
<g text-anchor="middle">  
<text x="80" y="382">0</text><text x="165" y="382">100</text><text x="250" y="382">200</text><text x="335" y="382">300</text><text x="420" y="382">400</text><text x="505" y="382">500</text><text x="590" y="382">600</text>  
<text x="345" y="408" font-size="14">Quantity: apartments wanted</text>  
<text x="18" y="200" font-size="14" transform="rotate(-90 18 200)">Price: monthly rent</text>  
</g>  
<g text-anchor="end">  
<text x="72" y="293">$400</text><text x="72" y="222">$800</text><text x="72" y="151">$1,200</text><text x="72" y="80">$1,600</text>  
</g>  
<polyline points="335,75.6 420,146.7 505,182.2" fill="none" stroke="currentColor" stroke-opacity="0.45" stroke-width="1.5" />  
<g fill="none" stroke="`#d9730d`" stroke-width="2" stroke-dasharray="6 4">  
<polyline points="335,75.6 420,75.6 420,146.7" />  
<polyline points="420,146.7 505,146.7 505,182.2" />  
</g>  
<g fill="`#d9730d`">  
<text x="377" y="64" text-anchor="middle">run +100</text>  
<text x="428" y="113">rise −$400</text>  
<text x="462" y="138" text-anchor="middle">run +100</text>  
<text x="513" y="169">rise −$200</text>  
</g>  
<g fill="`#2f7ed8`">  
<circle cx="335" cy="75.6" r="6" /><circle cx="420" cy="146.7" r="6" /><circle cx="505" cy="182.2" r="6" />  
</g>  
<text x="325" y="80" text-anchor="end">A (300, $1,600)</text>  
<text x="410" y="164" text-anchor="end">B (400, $1,200)</text>  
<text x="505" y="204" text-anchor="middle">C (500, $1,000)</text>  
</svg>

*Figure (svg_diagram): Each dashed step goes across (run), then down (rise). The thin solid lines only show which two points are being compared.*

**Step 4: Find rise and run, subtracting in the same order.**

From A to B:

$$
\frac{1200-1600}{400-300}=\frac{-400}{100}=-4
$$

From B to C:

$$
\frac{1000-1200}{500-400}=\frac{-200}{100}=-2
$$

*Why the same order:* if the top is "second minus first", the bottom must be too. Mixing the order flips the sign.

**Step 5: Say it as a sentence with units.**

- From A to B, monthly rent is **$4 lower per extra apartment wanted**.
- From B to C, it is **$2 lower per extra apartment wanted**.

The minus sign means the points go **down** as you move right. The two slopes differ, so each one describes only its own pair of points.

**Step 6: Check by multiplying.** $-4 \times 100 = -400$, which is the rise from A to B. ✓

### Faded Example

Now look at the other side of the same neighborhood: how many apartments landlords are willing to rent out.

| Monthly rent | Apartments landlords offer |
| --- | --- |
| $900 | 200 |
| $1,200 | 350 |
| $1,500 | 400 |

> [!question] Fill in the blanks
>
> 1. Points: D = (200, 900), E = ( ____ , ____ ), F = ( ____ , ____ )
> 2. From D to E: rise $= 1200-900 = 300$, run $=$ ____ , slope $=$ ____
> 3. From E to F: rise $=$ ____ , run $=$ ____ , slope $=$ ____
> 4. Sentence for E to F: "Monthly rent is ______ per ______ ."
> 5. Do these points go up or down as you move right?

> [!check]- Answer & Why
>
> 1. E = (350, 1200) and F = (400, 1500). Quantity comes first, although the table lists rent first.
> 2. Run $=350-200=150$, so the slope is $300 \div 150 = 2$.
> 3. Rise $=300$, run $=50$, so the slope is $300 \div 50 = 6$.
> 4. "Monthly rent is **$6 higher** per **extra apartment offered**."
> 5. **Up.** Rent and quantity rise together, so both slopes are positive.
>
> The two rises are equal ($300), but the runs are not. The same rent increase goes with only 50 extra apartments in the second step, so the rent change **per apartment** is larger.

### Boundary Conditions & Failure Modes

| Situation | What happens | What to say |
| --- | --- | --- |
| Price changes, quantity doesn't (5,000 seats sold at $40 and at $60) | Run is 0, and you can't divide by 0 | The slope is **undefined**; the points line up vertically |
| Quantity changes, price doesn't ($8 per delivery for 10 or 50 couriers) | Rise is 0 | The slope is **0**; the points line up flat |
| Different pairs give different slopes | No single number fits the whole list | Name the two points you used |
| You want a value between or beyond the rows | The table doesn't tell you | Call it a guess |
| One graph is stretched taller than another | The line looks steeper, but the numbers are unchanged | Compare calculated slopes, not angles |
| Rows come from very different conditions (a holiday week and a normal week) | Something besides price may have changed | Don't read the slope as the effect of price |

Two more limits matter.

**Units change the number.** A slope of −4 dollars per apartment is the same as −400 dollars per 100 apartments. A slope without units can't be interpreted.

**Wanting is not getting.** The first table says renters want 500 apartments at $1,000 a month. It does not say 500 apartments exist at that rent, or who would get them. A rent cap of $1,000 would not by itself house all 500.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. A car wash price war  
> A car wash keeps matching a rival's price cuts and records:
>
| Price per wash | Washes per day |
| --- | --- |
| $15 | 40 |
| $12 | 60 |
| $9 | 100 |
>
> Write the three points. Say which value goes on which axis. Find both slopes and state each in a sentence with units.

> [!check]- Answer & Why  
> **Points:** (40, 15), (60, 12), (100, 9), with washes across and price up.
>
> **First pair:** $(12-15) \div (60-40) = -3 \div 20 = -0.15$. The price is **15 cents lower per extra daily wash**.
>
> **Second pair:** $(9-12) \div (100-60) = -3 \div 40 = -0.075$. The price is **7.5 cents lower per extra daily wash**.
>
> Both price cuts are $3, but the second goes with twice as many extra washes, so the price change per wash is half as large. These slopes don't tell you whether the car wash is better off after cutting its price.

> [!question] 2. Transfer: delivery app pay  
> An app's analyst reports that at $4 per delivery, 100 couriers log in, and at $6, 150 log in. The analyst draws pay **across** and couriers **up**, gets a slope of 25, and says, "Pay goes across because pay causes sign-ups."
>
> (a) What does 25 mean? (b) Using the economics convention, find the slope and state it. (c) Is the analyst's reason for the axes sound?

> [!check]- Answer & Why  
> **(a)** $(150-100) \div (6-4) = 25$: **25 more couriers per extra dollar of pay**. It is a correct number for the analyst's graph.
>
> **(b)** Pay per delivery is the price here, since it is what is paid for one unit of work. The points are (100, 4) and (150, 6):
>
> $$
> \frac{6-4}{150-100}=\frac{2}{50}=0.04
> $$
>
> Pay per delivery is **4 cents higher per extra courier logged in**. Swapping the axes turns the division upside down: $1 \div 25 = 0.04$.
>
> **(c)** No. Higher pay may well bring in more couriers, but the position of an axis can't show that. Economics puts pay (the price) up the side by convention. Two rows alone also don't rule out that something else changed, such as the time of day.

### Retention Anchors

```mermaid
flowchart TD
    A["Price list row"] --> B["Point: quantity across, price up"]
    B --> C["Pick two points"]
    C --> D{"Did quantity change?"}
    D -- "No, run is 0" --> E["Slope is undefined"]
    D -- "Yes" --> F["Price change divided by quantity change"]
    F --> G["State dollars per extra unit"]
    G --> H["Check: slope times run equals rise"]
```

**Decision trigger:** When you see prices listed next to "how many", write the rows as (quantity, price).

**Things that stay true:**

- Price goes up, quantity goes across.
- Slope is the price change divided by the quantity change, subtracted in the same order.
- A positive slope goes up to the right, a negative slope goes down, and zero is flat.

**Error traps:**

| Trap | Fix |
| --- | --- |
| Copying the table's order into the point | Put quantity first |
| Putting price across "because it is the cause" | The axis is a convention, not a claim about cause |
| Dividing quantity change by price change | Say the units aloud: you want **dollars per unit** |
| Reporting "the slope is −4" | Say "$4 lower per extra apartment" |

## Straight-Line Rules and Where They Cross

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

## Percent Change and Responsiveness Ratios

## Percent Change and Responsiveness Ratios

### Advance Organizer

**Goal.** By the end, you can take two before-and-after changes, measure each against a fair starting size, and say which one moved more in proportion.

**What you need.** Basic arithmetic: subtract, divide, and turn a decimal into a percent by multiplying by 100 (so $0.25 = 25\%$).

**When to use this.** Use it when one change seems to come with another, and the two are measured in different units or start at very different sizes:

- A city rule lowers **rent**, and the number of **apartments offered** changes.
- A delivery app raises **pay**, and the **hours** riders work change.
- One shop cuts its **price** in a price war, and a rival's **cups sold** change.

"Dollars of rent" and "number of apartments" can't be compared directly. Percentages can.

> [!question] Entry Prediction  
> A delivery app pays a rider $10 per delivery. It raises pay by 20%. A month later it cuts pay by 20%. Before reading on, what is the pay now? If you think a quick answer could go wrong, say where.

> [!check]- Answer & Why  
> The pay is **$9.60**, not $10.
>
> - The raise is 20% **of $10**, which is $2. Pay becomes $12.
> - The cut is 20% **of $12**, which is $2.40. Pay becomes $9.60.
>
> The two "20%" figures are shares of different amounts, so they are different amounts of money. A percent means nothing until you know what it is a percent *of*.

### Conceptual Why + Worked Example

#### Idea 1: Percent change from a base

A $5 increase can be huge or small. It depends on the price it lands on.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 180" width="100%" role="img">  
<title>Equal money changes compared with different starting prices (svg_diagram)</title>  
<g font-family="sans-serif" font-size="14" fill="currentColor">  
<text x="10" y="20">Short ride: $10 fare rises by $5, a 50% rise</text>  
<rect x="10" y="32" width="80" height="28" fill="`#8a9bb0`" />  
<rect x="90" y="32" width="40" height="28" fill="`#e07b39`" />  
<text x="140" y="51">new part is half the old bar</text>  
<text x="10" y="102">Airport ride: $50 fare rises by $5, a 10% rise</text>  
<rect x="10" y="114" width="400" height="28" fill="`#8a9bb0`" />  
<rect x="410" y="114" width="40" height="28" fill="`#e07b39`" />  
<text x="10" y="168">Gray = starting fare. Orange = the same $5 added.</text>  
</g>  
</svg>

The **base** is the amount you divide by. It answers the question "big compared with what?"

$$
\text{percent change from the start} = \frac{\text{new} - \text{old}}{\text{old}} \times 100\%
$$

A rise gives a positive number. A fall gives a negative number.

#### Idea 2: The midpoint base

Using the starting value as the base causes a problem when you compare two points. Going from 100 to 120 is $+20\%$. Going back from 120 to 100 is about $-16.7\%$. The gap is the same, but it gets two different sizes.

The fix is to divide by the **midpoint**, which is the value halfway between old and new:

$$
\text{midpoint percent change} = \frac{\text{new} - \text{old}}{(\text{old} + \text{new})/2} \times 100\%
$$

**Why it works:** swapping old and new flips the sign of the top, but leaves the average on the bottom unchanged. From 100 to 120 is $20/110 \approx +18.2\%$, and from 120 to 100 is about $-18.2\%$.

#### Idea 3: The ratio of two percent changes

$$
\text{responsiveness ratio} = \frac{\text{percent change in what responded}}{\text{percent change in what moved first}}
$$

It tells you how many percent the second thing moved for each 1% the first thing moved.

```mermaid
flowchart TD
    A["Get before and after values for two things"] --> B["Name what moved first and what responded"]
    B --> C{"Did the first thing actually change?"}
    C -- "No" --> D["Stop: there is no ratio"]
    C -- "Yes" --> E["Find each midpoint percent change"]
    E --> F["Divide the response by the first mover"]
    F --> G["Sign: same or opposite direction"]
    G --> H["Size: compare with 1"]
```

#### Worked example: a rent cap

The numbers here are invented for practice. A city rule lowers the monthly rent on a type of apartment from $1,000 to $800. A year later, the number of these apartments offered for rent has gone from 500 to 450.

**Step 1. Name the two roles.** Rent moved first, because the rule changed it. The number of apartments is the response.  
*Why:* this decides which goes on top of the ratio.

**Step 2. Find the percent change in rent.**

$$
\frac{800 - 1000}{(1000 + 800)/2} = \frac{-200}{900} \approx -22.2\%
$$

*Why:* dividing by the midpoint gives this move the same size in either direction.

**Step 3. Find the percent change in apartments.**

$$
\frac{450 - 500}{(500 + 450)/2} = \frac{-50}{475} \approx -10.5\%
$$

*Why:* both changes must use the same method, or the comparison is lopsided.

**Step 4. Divide the response by the first mover.**

$$
\frac{-10.5\%}{-22.2\%} \approx +0.47
$$

*Why:* the percent signs cancel, leaving a pure number with no dollars or apartments attached.

**Step 5. Read it.**

- **Sign:** positive, so both moved in the same direction (both fell).
- **Size:** less than 1, so apartments offered moved less, in proportion, than rent did. Over this stretch, it is about 0.47% fewer apartments for each 1% lower rent.

This ratio does not say who was helped or hurt. It only measures how strongly one number moved alongside the other.

#### Why not use the starting values?

| Same two points | Rent change | Apartment change | Ratio |
| --- | --- | --- | --- |
| Start base, $1,000 to $800 | $-20\%$ | $-10\%$ | $0.50$ |
| Start base, $800 back to $1,000 | $+25\%$ | $+11.1\%$ | $0.44$ |
| Midpoint base, either direction | $22.2\%$ in size | $10.5\%$ in size | $0.47$ |

The midpoint method gives one answer for one pair of points.

### Faded Example

> [!question] Fill in the missing steps  
> A delivery app raises pay from $4 to $6 per delivery. Total rider hours per week go from 900 to 1,100. (Invented numbers.)
>
> **Step 1 (done).** Pay moved first. Hours responded.
>
> **Step 2 (done).** Pay: $\dfrac{6 - 4}{5} = +40\%$
>
> **Step 3 (yours).** Hours: change = ____, midpoint = ____, percent change = ____
>
> **Step 4 (yours).** Ratio = ____ ÷ ____ = ____
>
> **Step 5 (yours).** In one sentence, what do the sign and size say?

> [!check]- Answer & Why  
> **Step 3.** The change is $+200$ and the midpoint is $1{,}000$, so hours changed by $+20\%$. The midpoint is used because pay was measured that way too.
>
> **Step 4.** $20\% \div 40\% = 0.5$. Hours go on top because they are the response.
>
> **Step 5.** Pay and hours moved in the same direction, and hours rose by half as much as pay in percentage terms.
>
> If you got 2, you flipped the ratio. That number answers "percent change in pay for each 1% change in hours," which is a different question.

### Boundary Conditions & Failure Modes

**The first thing did not change.** Its percent change is zero, and you can't divide by zero. There is no ratio.

**A value starts at zero.** The start-base percent change is undefined. The midpoint formula returns 200% for *any* move from zero to a positive number, so it can't tell a tiny launch from a huge one. Report the raw change instead.

**Other things changed too.** If a new office district opened while the rent rule took effect, the ratio mixes both influences. It describes what happened together. It does not prove that one change caused all of the other.

**You want to apply a single change.** "Cut $1,000 rent by 20\%" uses the starting value: $1000 \times 0.80 = 800$. The midpoint base is for measuring a move between two known points.

**You stretch one ratio to a different range.** Take the straight-line rule $Q = 100 - 10P$, where $Q$ is the number bought and $P$ is the price in dollars. Its slope is the same everywhere, but the ratio is not:

| Price move | Quantity move | Midpoint ratio |
| --- | --- | --- |
| $2 to $3 | 80 to 70 | about $-0.33$ |
| $8 to $9 | 20 to 10 | about $-5.67$ |

Each move adds $1 and loses 10 purchases. At low prices, $1 is a large share of the price and 10 is a small share of the quantity. At high prices, it is the reverse. **Slope compares raw changes; the ratio compares proportional changes.**

The minus sign means price and quantity moved in opposite directions. To compare strength, compare sizes without the sign: 5.67 is a much stronger response than 0.33.

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back.

> [!question] Problem: a coffee price war  
> Shop A cuts its price from $5 to $4 a cup. Shop B, across the street, keeps its price unchanged, and its daily cups sold go from 220 to 180. (Invented numbers.)
>
> Find the responsiveness ratio of Shop B's cups to Shop A's price. Explain its sign and size.

> [!check]- Answer & Why
>
> - Shop A's price: $\dfrac{-1}{4.5} \approx -22.2\%$
> - Shop B's cups: $\dfrac{-40}{200} = -20\%$
> - Ratio: $\dfrac{-20}{-22.2} = +0.90$
>
> **Sign:** positive, because A's price and B's sales both fell. **Size:** a little under 1, so B's sales fell by nearly as large a percentage as A's price did.
>
> Shop A's price goes on the bottom even though the response happened at a different shop. The roles depend on what moved first, not on who owns it.

> [!question] Transfer: two apps and a manager's claim  
> App X raises pay per trip from $8 to $10, and its drivers go from 200 to 250. App Y raises pay from $18 to $20, and its drivers go from 950 to 1,000.
>
> 1. A manager says, "Both added $2 and got 50 drivers, so they responded equally." Test this claim.
> 2. App X now wants pay back at $8. By what percent of the current $10 must it cut? Why isn't the answer the same as the percent it raised pay from $8?

> [!check]- Answer & Why  
> **1. The claim is wrong.**
>
| App | Pay change | Driver change | Ratio |
| --- | --- | --- | --- |
| X | $2/9 \approx 22.2\%$ | $50/225 \approx 22.2\%$ | $1.00$ |
| Y | $2/19 \approx 10.5\%$ | $50/975 \approx 5.1\%$ | $\approx 0.49$ |
>
> In proportion to pay, X's driver count responded about twice as strongly. Equal raw changes hide different starting sizes, for both pay and drivers.
>
> **2. A 20% cut**, because $2/10 = 20\%$. The raise was $2/8 = 25\%$. The $2 is the same both ways, but the base is different. This question applies a change from a current value, so use the starting base, not the midpoint.

### Retention Anchors

**Decision triggers**

- "Is this change big?" Ask **compared with what?**
- Two known points and you want a size that works both ways: **midpoint base**.
- One starting value and a stated percent to apply: **starting base**.
- "Which responded more strongly?" Compute **response ÷ first mover**.

**Invariants**

- Swapping old and new flips the sign of a midpoint percent change, never its size.
- The ratio has no units.
- Positive means same direction. Negative means opposite directions.

**Error traps**

- Thinking $+20\%$ then $-20\%$ returns you to the start. It leaves you at 96% of it.
- Treating equal money changes as equally big.
- Putting the first mover on top.
- Reading slope as if it were the ratio.
- Treating a ratio as proof of cause.

## Money Totals as Areas

## Money Totals as Areas

### Advance Organizer

**Goal.** Look at any shaded region on a price–quantity graph, work out its size in money, and say what that money is.

**Refresher (ch00.it01: Plotting Price Against Quantity).** A point (quantity, price) is read across for how many units and up for the price of each one.

**Use this procedure when** the vertical axis is a **price per unit**, the horizontal axis is a **number of units**, and the region has straight edges. Amounts here are in pesos (₱).

| New term | Plain meaning |
| --- | --- |
| **Revenue rectangle** | A box whose area is price × quantity, which is the total money buyers pay sellers (the **revenue**) |
| **Triangle area as half a rectangle** | A slanted region measured as half of the box around it |
| **Shaded region as money** | Any such area read as an amount of pesos |

> [!question] Entry Prediction  
> A city sets a **rent cap** (a legal maximum rent) of ₱6,000 a month.
>
> - Before: 100 flats were rented at ₱8,000 each.
> - After: 80 flats are rented at ₱6,000 each.
>
> A flyer says: "Renters keep ₱200,000 a month, because ₱2,000 × 100 flats."
>
> Predict two things. Does ₱2,000 × 100 count flats or money? Is the flyer's total right?

> [!check]- Answer & Why  
> **It counts money.** (₱ per flat) × (flats) leaves ₱.
>
> **The total is wrong.** The ₱2,000 reduction applies only to flats that are still rented: ₱2,000 × 80 = ₱160,000 a month. No reduced rent reaches anyone for the other 20 flats, because nobody is renting them. A price cap does not automatically help everyone it was aimed at.

### Conceptual Why + Worked Example

#### Why a rectangle is money

Picture one rented flat as a thin upright strip. It is **1 flat wide** and **₱8,000 tall**. Put 100 strips side by side and you get a rectangle whose area is the sum of 100 rents.

$$
\text{price per unit} \times \text{number of units} = \text{money}
$$

The **width** counts units. The **height** is pesos per unit. The **area** is pesos.

This rules out the idea that area counts units:

| Price | Quantity | Area |
| --- | --- | --- |
| ₱50 | 60 units | ₱3,000 |
| ₱100 | 30 units | ₱3,000 |
| ₱100 | 60 units | ₱6,000 |

The first two rows have different unit counts but equal areas. The last two prices and the first quantity show that the same 60 units can give different areas.

#### Worked Example 1: the rent cap

**Figure 1. Rent cap regions (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 320" width="100%" role="img">  
<title>Rent cap revenue regions (svg_diagram)</title>  
<rect x="70" y="110" width="280" height="150" fill="`#3b82f6`" fill-opacity="0.25" stroke="currentColor" />  
<rect x="70" y="60" width="280" height="50" fill="`#f59e0b`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="350" y="60" width="70" height="200" fill="`#9ca3af`" fill-opacity="0.35" stroke="currentColor" stroke-dasharray="4 3" />  
<line x1="70" y1="260" x2="450" y2="260" stroke="currentColor" />  
<line x1="70" y1="260" x2="70" y2="35" stroke="currentColor" />  
<g fill="currentColor" font-size="12" text-anchor="middle">  
<text x="210" y="180">K: ₱480,000</text>  
<text x="210" y="197">still paid</text>  
<text x="210" y="90">S: ₱160,000 price cut</text>  
<text x="385" y="160">L:</text>  
<text x="385" y="177">₱160,000</text>  
<text x="70" y="277">0</text>  
<text x="350" y="277">80</text>  
<text x="420" y="277">100</text>  
<text x="260" y="300">Flats rented</text>  
<text x="70" y="25">Rent (₱ per month)</text>  
</g>  
<g fill="currentColor" font-size="12" text-anchor="end">  
<text x="64" y="64">8,000</text>  
<text x="64" y="114">6,000</text>  
</g>  
</svg>

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Read the corners | (100, 8,000) before; (80, 6,000) after | Corners give width and height |
| 2. Rent before | ₱8,000 × 100 = ₱800,000 | Every rented flat paid the same rent |
| 3. Rent after | ₱6,000 × 80 = ₱480,000 (region K) | Only rented flats belong in the width |
| 4. Price-cut strip | ₱2,000 × 80 = ₱160,000 (region S) | Lower rent on flats still rented |
| 5. Lost block | ₱8,000 × 20 = ₱160,000 (region L) | Rent from flats no longer rented |
| 6. Check | 800,000 − 160,000 − 160,000 = 480,000 | The pieces must rebuild the total |

S and L are equal in size but mean different things. **S** is money that renters of 80 flats keep and landlords no longer receive. **L** is rent that landlords no longer receive because 20 flats are not rented. It is not a discount enjoyed by anyone living in those flats.

#### Why a triangle is half a rectangle

**Figure 2. One rectangle, two matching triangles (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 200" width="100%" role="img">  
<title>Rectangle split into two equal triangles (svg_diagram)</title>  
<polygon points="60,30 60,160 300,160" fill="`#3b82f6`" fill-opacity="0.3" stroke="currentColor" />  
<polygon points="60,30 300,30 300,160" fill="`#f59e0b`" fill-opacity="0.3" stroke="currentColor" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="130" y="130">Triangle 1</text>  
<text x="232" y="70">Triangle 2</text>  
<text x="180" y="185">width w</text>  
<text x="28" y="100">height h</text>  
</g>  
</svg>

Draw one diagonal across a rectangle. Turn Triangle 1 half a turn and it fits exactly on Triangle 2. Two identical pieces fill the whole box, so each is half:

$$
\text{triangle area} = \tfrac{1}{2} \times w \times h
$$

**Sideways triangles.** Suppose one side of length $b$ runs up the price axis, and the opposite tip sits a distance $w$ to the right, at a height between the two ends of that side. Cut horizontally through the tip. You get two right triangles with vertical sides $b_1$ and $b_2$, where $b_1 + b_2 = b$:

$$
\tfrac{1}{2}wb_1 + \tfrac{1}{2}wb_2 = \tfrac{1}{2}wb
$$

So the rule still works. The two measurements must be at right angles to each other. Never use the length of a slanted edge.

#### Worked Example 2: a falling-price auction

In a **falling-price auction**, the seller starts high and lowers the price. A buyer who claims an item pays the price showing at that moment. Six baskets of vegetables sell for ₱95, ₱85, ₱75, ₱65, ₱55 and ₱45.

Adding them gives **₱420**. Now get the same total from the graph.

**Figure 3. Six sales under one price rule (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 320" width="100%" role="img">  
<title>Auction revenue as rectangle plus triangle (svg_diagram)</title>  
<rect x="60" y="182" width="300" height="88" fill="`#3b82f6`" fill-opacity="0.25" stroke="none" />  
<polygon points="60,50 60,182 360,182" fill="`#f59e0b`" fill-opacity="0.35" stroke="none" />  
<g fill="none" stroke="currentColor" stroke-opacity="0.6">  
<rect x="60" y="61" width="50" height="209" />  
<rect x="110" y="83" width="50" height="187" />  
<rect x="160" y="105" width="50" height="165" />  
<rect x="210" y="127" width="50" height="143" />  
<rect x="260" y="149" width="50" height="121" />  
<rect x="310" y="171" width="50" height="99" />  
</g>  
<line x1="60" y1="50" x2="360" y2="182" stroke="currentColor" stroke-width="2.5" />  
<line x1="60" y1="182" x2="360" y2="182" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="60" y1="270" x2="390" y2="270" stroke="currentColor" />  
<line x1="60" y1="270" x2="60" y2="30" stroke="currentColor" />  
<g fill="currentColor" font-size="12" text-anchor="middle">  
<text x="112" y="164">Triangle ₱180</text>  
<text x="210" y="222">Rectangle ₱240</text>  
<text x="85" y="258">95</text>  
<text x="135" y="258">85</text>  
<text x="185" y="258">75</text>  
<text x="235" y="258">65</text>  
<text x="285" y="258">55</text>  
<text x="335" y="258">45</text>  
<text x="60" y="287">0</text>  
<text x="360" y="287">6</text>  
<text x="210" y="308">Baskets sold</text>  
<text x="70" y="20">Price (₱ per basket)</text>  
</g>  
<g fill="currentColor" font-size="12" text-anchor="end">  
<text x="54" y="54">100</text>  
<text x="54" y="186">40</text>  
</g>  
</svg>

The line is the linear price–quantity rule $P = 100 - 10Q$. Each bar's top is crossed by the line **at its middle**. The bit of bar sticking above the line matches the gap left under it, so the area under the line equals the six bars exactly.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. End heights | $Q = 0$ gives 100; $Q = 6$ gives 40 | These fix the corners |
| 2. Cut flat at 40 | Rectangle below, triangle above | Both shapes have known areas |
| 3. Rectangle | 6 × 40 = ₱240 | Money if all 6 had sold at ₱40 |
| 4. Triangle height | Slope size 10 × run 6 = 60 | Rise over run, rearranged |
| 5. Triangle | ½ × 6 × 60 = ₱180 | Extra money from the higher prices |
| 6. Total | 240 + 180 = **₱420** | Matches the six sales |

### Faded Example

> [!question] Fill the missing steps  
> A fish seller lowers the price smoothly while selling 15 kg in small scoops. The price rule is $P = 120 - 4Q$, in ₱ per kg.
>
> 1. Height at $Q = 0$ is 120. Height at $Q = 15$ is ______.
> 2. Rectangle: ______ × ______ = ______
> 3. Triangle: ½ × ______ × ______ = ______
> 4. Total revenue = ______
> 5. In one sentence, what money does the triangle stand for?

> [!check]- Answer & Why
>
> 1. $120 - 4(15) = 60$.
> 2. 15 × 60 = **₱900**. This is the part of the region that lies below the lowest price reached.
> 3. ½ × 15 × 60 = **₱450**. The height is the gap $120 - 60$, not 120.
> 4. 900 + 450 = **₱1,350**.
> 5. It is the extra money collected compared with selling all 15 kg at ₱60.
>
> If you got ½ × 15 × 120 = ₱900 for the whole region, you measured a triangle reaching down to zero. The region under this line stops at a height of 60 on the right, so it is a rectangle **plus** a triangle.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Curved edge | ½ × w × h is no longer exact | Call it an estimate |
| Vertical axis shows a total bill or a percentage | Width × height is not revenue | Convert to a price per unit first |
| Price axis does not start at 0 | The visible box leaves out money | Measure height from ₱0 |
| Units do not match (₱ per hour × days) | The product is meaningless | Convert so the units cancel |
| Units sold in whole steps | A smooth line may not match the bars | Add the bars, or check where the line crosses them |
| Different buyers pay different prices | One price × total quantity is wrong | Add the pieces separately |

**The step trap in numbers.** If the six baskets had sold at ₱90, ₱80, ₱70, ₱60, ₱50 and ₱40, the total would be ₱390, not ₱420. The line $P = 100 - 10Q$ would touch each bar at its right corner and include six small triangles of ₱5 that nobody paid.

**What an area cannot tell you:**

- **Profit.** Revenue is counted before the seller subtracts any expenses.
- **Who was left out.** A rectangle over 80 flats says nothing about what happened to people outside those 80.
- **That cash moved.** An area can also be money *not* paid or *not* received, as with regions S and L.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A water tanker service meters delivery in kilolitres (kL) and offers two billing plans. Each bit of water is billed at the price on the plan's rule at that point. Prices are in ₱ per kL.
>
> - Plan A: $P = 100 - 2Q$
> - Plan B: $P = 20 + 2Q$
>
> a) Where do the two rules cross?  
> b) For an order of that size, which plan bills more in total, and by how much? Use one shaded region.  
> c) What is Plan B's total bill?

> [!check]- Answer & Why  
> **a)** $100 - 2Q = 20 + 2Q$, so $Q = 20$ kL and $P = 60$.
>
> **b)** The region between the rules is a sideways triangle. Its side on the price axis is $100 - 20 = 80$, and its tip is 20 kL to the right. Area = ½ × 80 × 20 = **₱800**. **Plan A** bills more, because its rule lies above Plan B's over the whole order.
>
> **c)** Under Plan B: rectangle 20 × 20 = 400, plus triangle ½ × 20 × (60 − 20) = 400, for a total of **₱800**.
>
> **Check:** Plan A is 20 × 60 + ½ × 20 × 40 = ₱1,600. Then 1,600 − 800 = 800. The two totals and the triangle agree. The crossing point is where the two prices match, not where the two total bills match.

> [!question] Transfer: platform labor  
> A delivery app cuts rider pay from ₱60 to ₱50 per delivery. Completed deliveries rise from 400 to 440 a day. A manager says, "The rectangle got wider, so riders as a group now earn more."
>
> Draw the two rectangles, size every region that changed, and judge the claim. Then name one thing these areas cannot tell you.

> [!check]- Answer & Why  
> Here the "price" is pay per delivery, and the app is the one paying.
>
> - Before: ₱60 × 400 = ₱24,000
> - After: ₱50 × 440 = ₱22,000
> - Strip lost to the pay cut: ₱10 × 400 = **−₱4,000**
> - Block added by extra deliveries: ₱50 × 40 = **+₱2,000**
> - Net change: **−₱2,000 a day**
>
> **The claim is false.** The rectangle is wider but also shorter, and the lost strip is larger than the added block. Riders as a group receive less while completing more deliveries.
>
> **Not shown:** any one rider's earnings (the number of riders and their shares are missing), riders' expenses such as fuel, or the app's profit.

### Retention Anchors

**Decision flow**

```mermaid
flowchart TD
    A["Shaded region"] --> B{"Height is price per unit and width is units?"}
    B -- No --> C["Convert the axes before reading any money"]
    B -- Yes --> D{"Edges straight?"}
    D -- No --> E["Estimate and say so"]
    D -- Yes --> F["Cut into rectangles and triangles"]
    F --> G["Rectangle: w × h. Triangle: half of w × h"]
    G --> H["Add or subtract the pieces"]
    H --> I["State whose money it is, or whose it is not"]
```

**Triggers**

- "Price × how many" means draw a rectangle.
- A slanted edge means cut off a triangle.
- Before and after prices mean compare the strip with the block.

**Invariants**

- (₱ per unit) × units = ₱.
- A triangle is half the box built on its two right-angle measurements.
- The pieces must add back to the whole.

**Error traps**

- Reading area as a count of units.
- Forgetting the ½, or using the slanted edge as a side.
- Applying a price cut to units that are no longer bought or rented.
- Assuming that a wider rectangle means more money.
- Calling revenue profit.

## Chance-Weighted Averages

## Chance-Weighted Averages

### Advance Organizer

**Where you are:** Chapter 0, Market-Reading Tools. You are collecting tools for reading markets before using them on larger cases.

**Refresher:** Basic arithmetic means adding, multiplying and dividing, and it is all the calculation most of this unit needs.

**The problem this solves:** Many market choices involve a value you don't know yet.

| Situation | What is unknown |
| --- | --- |
| Bidding on a sealed storage locker at auction | What is inside |
| Accepting orders on a delivery app | What the next order will pay |
| Setting a price next to a rival shop | Whether the rival will cut its price |

This unit shows how to summarize such an uncertainty in **one number**, and what that number does *not* tell you.

---

> [!question] Entry Prediction  
> An auction house sells sealed lockers. Its records suggest that out of every 100 lockers:
>
> - 70 hold junk worth $10
> - 25 hold appliances worth $100
> - 5 hold a rare guitar worth $800
>
> Commit to two answers before reading on:
>
> 1. If you open **one** locker, what value are you most likely to find?
> 2. Across **many** lockers, what is the average value per locker: about $10, $72, $100 or $303?

> [!check]- Answer & Why
>
> 1. **$10.** Junk turns up more often than the other two contents combined.
> 2. **$72.** Each value has to count as often as it occurs.
>
> If you chose $303, you averaged the three values: (10 + 100 + 800) ÷ 3. That treats the guitar as being as common as junk. If you chose $10, you gave the most common result and left out the money in the rarer lockers.

---

### Concrete-to-Abstract Model

#### Step 1: What a "chance" means

A **chance** is the share of times something happens when the same kind of try is repeated very many times. This is called its **long-run frequency**.

"The chance of a guitar is 0.05" means that over a very large number of lockers, about 5 in every 100 hold one. It does *not* promise exactly 5 in your next 100.

Here is an invented run to show the pattern:

| Lockers opened | Guitars found | Share with a guitar |
| --- | --- | --- |
| 20 | 0 | 0.000 |
| 100 | 8 | 0.080 |
| 10,000 | 512 | 0.051 |

Small batches can stray far from 0.05. Very large batches tend to land close to it.

#### Step 2: Imagine 100 typical lockers

To find the average, picture a batch of 100 that matches the chances exactly. This is a thinking device, not a prediction about a real batch.

| Contents | Lockers out of 100 | Value each | Total value |
| --- | --- | --- | --- |
| Junk | 70 | $10 | $700 |
| Appliances | 25 | $100 | $2,500 |
| Guitar | 5 | $800 | $4,000 |
| **All** | **100** |  | **$7,200** |

Average per locker: $7,200 ÷ 100 = **$72**.

Notice that the rare guitar supplies more than half of the total.

#### Step 3: See it as a balance point

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 270" width="100%" role="img" aria-label="A beam showing values from 0 to 800 dollars, with weights of 70 at 10, 25 at 100 and 5 at 800, balancing at 72">  
<title>Locker average as a balance point (svg_diagram)</title>  
<text x="360" y="22" text-anchor="middle" font-size="16" fill="currentColor">Locker average as a balance point (svg_diagram)</text>  
<line x1="30" y1="190" x2="700" y2="190" stroke="currentColor" stroke-width="3" />  
<rect x="39" y="50" width="18" height="140" fill="`#4c78a8`" />  
<rect x="111" y="140" width="18" height="50" fill="`#f58518`" />  
<rect x="671" y="180" width="18" height="10" fill="`#54a24b`" />  
<text x="64" y="64" font-size="14" fill="currentColor">70 lockers worth 10 each</text>  
<text x="136" y="152" font-size="14" fill="currentColor">25 lockers worth 100 each</text>  
<text x="694" y="168" text-anchor="end" font-size="14" fill="currentColor">5 lockers worth 800 each</text>  
<polygon points="97.6,192 83,218 112,218" fill="`#e45756`" />  
<text x="83" y="238" font-size="14" fill="currentColor">balance point: 72</text>  
<text x="40" y="208" text-anchor="middle" font-size="12" fill="currentColor">0</text>  
<text x="360" y="208" text-anchor="middle" font-size="12" fill="currentColor">400</text>  
<text x="680" y="208" text-anchor="middle" font-size="12" fill="currentColor">800</text>  
<text x="360" y="262" text-anchor="middle" font-size="12" fill="currentColor">Position on the beam = value of contents in dollars</text>  
</svg>

Picture each value as a position on a beam, and how often it occurs as the weight placed there. The beam balances at 72. A few lockers far to the right pull the balance point well above 10.

The picture captures only the average. A real beam settles at its balance point, but a single locker never "settles" at $72.

#### Step 4: Turn the count into a formula

Start with the 100-locker calculation and split the division across the three groups:

$$
\frac{70 \times 10 + 25 \times 100 + 5 \times 800}{100} = 0.70 \times 10 + 0.25 \times 100 + 0.05 \times 800 = 7 + 25 + 40 = 72
$$

The number 100 has disappeared into the chances. In general, with chances $p_1, p_2, p_3, \dots$ and matching values $v_1, v_2, v_3, \dots$:

$$
\text{chance-weighted average} = p_1 v_1 + p_2 v_2 + p_3 v_3 + \dots
$$

A **chance-weighted average** adds up every possible value after multiplying each by its chance. Textbooks often call it the **expected value**. The name can mislead, because you may never see that value on any try.

```mermaid
flowchart LR
    A["List every outcome<br/>no overlaps, no gaps"] --> B["Give each a chance<br/>chances add to 1"]
    B --> C["Multiply each chance<br/>by its value"]
    C --> D["Add the pieces"]
    D --> E["Average per try<br/>over many repeats"]
    E -.-> F["Not a forecast<br/>of one try"]
```

**Two quick sanity checks:** the chances must add to 1, and the answer must fall between the smallest and largest values.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a delivery rider's next order

A rider's past records show that 60% of orders pay $4, 30\% pay $6 and 10% pay $15. What is the average pay per order?

| Step | Work | Why this step |
| --- | --- | --- |
| 1. List outcomes | $4, $6, $15 | Every order falls into exactly one group |
| 2. Write chances as decimals | 0.60, 0.30, 0.10 | They add to 1.00, so nothing is missing or counted twice |
| 3. Weight each value | 2.40, 1.80, 1.50 | Each pay level counts as often as it occurs |
| 4. Add | 2.40 + 1.80 + 1.50 = **$5.70** | The pieces together make the average for one order |
| 5. Interpret | 200 orders bring roughly $1,140 | The average is useful for totals over many tries |

No single order pays $5.70. This calculation also assumes future orders behave like the past records. If the app changes its pay rules, the old chances may no longer apply.

#### Your turn: finish the calculation

> [!question] Faded Practice  
> A reseller bids on sealed boxes of returned goods. A box resells for $20 with chance 0.5, for $60 with chance 0.4, and for $200 otherwise.
>
> - Chance of $200: $1 - 0.5 - 0.4 = \underline{\quad}$
> - Weighted pieces: $0.5 \times 20 = 10$, then $0.4 \times 60 = \underline{\quad}$, then $\underline{\quad} \times 200 = \underline{\quad}$
> - Average: $\underline{\quad}$
>
> Then say what this average means for someone buying 300 boxes.

> [!check]- Answer & Why
>
> - The missing chance is **0.1**, because the chances must add to 1.
> - The pieces are 10, **24** and **0.1 × 200 = 20**.
> - The average is **$54** per box.
>
> Over 300 boxes, resale money should be roughly 300 × 54 = **$16,200**. It is "roughly" because the actual mix of boxes will differ somewhat from the chances. No individual box resells for $54.

#### Misconception repair: "The average is what I'll probably get"

This idea blends three different things. For one locker:

| Question | Answer |
| --- | --- |
| What is the **most likely** value? | $10 |
| What is the **chance-weighted average**? | $72 |
| What will **this one locker** hold? | $10, $100 or $800, unknown until opened |

The average is not the most likely value here, and it cannot occur at all.

The difference matters when money is on the line. Suppose a locker sells for $60. The average value, $72, is $12 above the price. Yet with chance 0.70 you find junk and end up $50 behind.

- **Buying one locker:** you will probably lose money, even though the average is above the price.
- **Buying 1,000 lockers:** you will very likely come out ahead overall, because the guitars have many chances to show up. This assumes you can afford them all and that each locker's contents are unrelated to the others'.

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A friend says, "The average is $72, so my locker should hold about $72 worth of stuff." In two or three sentences, explain the error and say what $72 *does* describe.

> [!check]- Answer & Why  
> A strong answer includes these points:
>
> - One locker holds exactly one of $10, $100 or $800, so it cannot hold $72.
> - $72 blends all the possible values, each counted by how often it occurs.
> - It describes the value **per locker over very many lockers**, not the result of one.

> [!question] Apply it: a possible price war  
> You run a coffee kiosk next to one rival. You do not know whether the rival will cut its price tomorrow. You estimate these sales:
>
| Your price | If rival holds its price | If rival cuts its price |
| --- | --- | --- |
| $3.00 | 200 cups | 120 cups |
| $2.50 | 216 cups | 192 cups |
>
> The chance the rival cuts is 0.5.
>
> 1. Which of your prices gives the higher average revenue (price × cups)?
> 2. If you choose $2.50, what revenue can actually occur tomorrow?
> 3. At what chance of a rival cut would your two prices give the same average revenue?

> [!check]- Answer & Why  
> **1.** First turn each cell into revenue, because money is the value being averaged.
>
| Your price | Rival holds | Rival cuts | Average |
| --- | --- | --- | --- |
| $3.00 | $600 | $360 | 0.5 × 600 + 0.5 × 360 = **$480** |
| $2.50 | $540 | $480 | 0.5 × 540 + 0.5 × 480 = **$510** |
>
> $2.50 gives the higher average.
>
> **2.** Either **$540 or $480**. The $510 average will not occur on that day.
>
> **3.** Call the chance of a cut $p$, so the chance of holding is $1 - p$:
>
> $$
> 600(1-p) + 360p = 540(1-p) + 480p
> $$
>
>
>
> $$
> 600 - 240p = 540 - 60p \quad\Rightarrow\quad p = \tfrac{1}{3}
> $$
>
> Below one third, $3.00 has the higher average. Above it, $2.50 does. A rough estimate of the rival's behavior can therefore be enough, as long as you know which side of one third it falls on.
>
> **Limits:** This assumes the rival's chance of cutting stays the same whichever price you choose. If your cut makes theirs more likely, each price needs its own chance. Revenue is also money taken in, not money kept after expenses.

---

### Retention Anchors

**Core primitives**

- **Chance:** the share of times an outcome happens over very many repeats.
- **Chance-weighted average:** $p_1 v_1 + p_2 v_2 + \dots$, with the chances adding to 1.

**Causal edges**

- An outcome happens more often → its value gets more weight → the average moves toward that value.
- A rare but very large value → can pull the average far above the most likely result.
- More unrelated repeats with the same chances → the actual average per try tends to settle nearer the calculated one.

**Boundary conditions**

- The average does not forecast a single try.
- The answer is only as good as the chances and values you put in.
- Equal averages can hide very different spreads: a sure $72 and a sealed locker are not the same experience.
- If your own action changes the chances, recalculate with the new chances for that action.

**Memory hook:** *Weigh each value by how often it happens.*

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


# Incentives, Margins, and Mutual Gains

## Four Markets That Surprise Us

## Four Markets That Surprise Us

### Advance Organizer

This chapter is about how rewards and penalties shape what people do, and this unit gives you the first habit: **when a rule or price changes, ask who changes what they do next.**

It matters for judging pricing policies, regulations, pay schemes and rivalries between firms. The obvious effect of a change is often only part of the story.

**Quick refresher:** in everyday buying and selling, a seller sets terms and a buyer chooses whether to accept them. The money a seller takes in, its *revenue*, is price times the number sold.

> [!question] Entry Prediction: write these down and keep them  
> For each case, write (1) **who** changes behavior next, (2) **what** they do, and (3) your chance of being right, such as "60%". A wrong written prediction is useful, because you can see exactly what you missed.
>
> **A. Rent freeze.** A city bans rent increases on existing apartments. Does this help people who rent?
>
> **B. Sealed-bid auction.** Each buyer secretly writes down an offer (a *bid*), and the highest bid wins. The rule changes so the winner pays the *second-highest* bid instead of their own. Does the seller get less money?
>
> **C. Delivery bonus.** An app raises a rider's pay from $4 to $5 per delivery at dinner time. Does each rider earn more per shift?
>
> **D. Price war.** One of two neighboring coffee shops cuts its price from $5 to $4. Will it take in more money next month?

> [!check]- Answer & Why  
> These are not final verdicts. Each depends on how people respond.
>
> - **A:** Current tenants pay less than they otherwise would. Next, tenants decide whether to move and owners decide whether to keep renting. "People who rent" may not all be affected the same way.
> - **B:** With unchanged bids, the seller would get less. But bidders have a reason to bid differently.
> - **C:** With the same riders and orders, yes. But more riders may log on.
> - **D:** It depends first on customers and then on the other shop.
>
> Keep your original wording. Later units return to these cases with sharper tools.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the delivery bonus

Suppose that during one dinner shift, 20 riders share 200 deliveries at $4 each. Each rider makes 10 deliveries and earns $40.

The app raises the pay to $5, hoping to attract effort and speed up service. At first glance, each rider now earns $50.

But a $50 shift is more attractive than a $40 shift. Suppose 5 more people log on, while customers still place 200 orders. Now 25 riders make 8 deliveries each, and each earns $8 \times \$5 = \$40$.

#### Representational: separate the two steps

|  | Old rule | New rule, behavior held fixed | New rule, after riders respond |
| --- | --- | --- | --- |
| Pay per delivery | $4 | $5 | $5 |
| Riders | 20 | 20 | 25 |
| Deliveries per rider | 10 | 10 | 8 |
| Earnings per rider | $40 | $50 | $40 |
| App's total rider pay | $800 | $1,000 | $1,000 |

Read across the earnings row: first $+\$10$, then $-\$10$, for a total change of zero.

The app's bill behaves differently: first $+\$200$, then no further change, because the number of orders stayed at 200. **Always say whose result you are measuring.**

#### Abstract: name the parts

- An **incentive** is a reward or penalty attached to an action, which can make someone more or less likely to choose it. It may involve money, time, hassle or reputation.
- A **first-order effect** is what the change does if everyone keeps behaving as before.
- A **second-order effect** is the *additional* change that happens because people behave differently in response. Here it includes all later rounds of response.

$$
\text{Total effect} = \text{First-order effect} + \text{Second-order effect}
$$

For rider earnings: $0 = (+10) + (-10)$.

```mermaid
flowchart TD
    A["Rule or price changes"] --> B["First-order: apply it to old behavior"]
    A --> C["Incentives change"]
    C --> D["Some people act differently"]
    D --> E["Second-order: results shift again"]
    D --> F["Others now face a new situation"]
    F --> C
    B --> G["Total effect"]
    E --> G
```

The loop matters: one person's response can change someone else's incentives.

---

### First-Principles Mechanism & Misconceptions

#### Why responses happen

People choose actions partly according to what those actions bring them. Change what an action brings, and a different choice may now look better. Those new choices can change what is best for others, as when extra riders reduce the orders left for each existing rider.

A second-order effect can be large, small or zero. Check four things:

1. **Notice:** Do people know about the change?
2. **Ability:** Can they actually act differently?
3. **Size:** Is it worth the bother to them?
4. **Time:** How quickly can they respond?

If the app allows no new riders and nobody else changes behavior, the $50 result stands. If only 2 riders join, each of the 22 earns about $45. The size of the response matters, not just its direction.

#### Misconception 1: "A policy does what its designers intended"

> [!question] Predict  
> A daycare starts fining parents who collect their children late. The aim is fewer late pickups. Must late pickups fall?

> [!check]- Answer & Why  
> **No.** In a well-known field study of daycare centers in Israel (Gneezy and Rustichini, 2000), late pickups *increased* after a small fine was introduced.
>
> **Refute:** The designer's aim does not control how parents read the new rule.
>
> **Repair:** Ask what incentive parents actually experience. One explanation is that the fine made lateness feel like a service they could buy, replacing some of the guilt. That is an interpretation, and one study does not show that all fines backfire.

#### Misconception 2: "People behave the same after the rules change"

> [!question] Predict  
> A government taxes each house by its number of windows. It forecasts income by counting today's windows. What could go wrong?

> [!check]- Answer & Why  
> Owners can block up windows or build houses with fewer of them. This happened under England's historical window tax.
>
> **Refute:** The forecast used old behavior under a new rule, so it captured only the first-order effect.
>
> **Repair:** Ask who can avoid the tax, how, and how quickly. Do not jump to "everyone will respond": some owners may keep every window.

---

### Contrasting Cases

A second-order effect does not always defeat a policy. Compare these four cases.

| Change | First-order | Response | Second-order role |
| --- | --- | --- | --- |
| 10-cent bag charge, aimed at reducing bags | Shoppers using 1,000 bags pay $100 | Bag use falls to 400 | **Helps** the goal; charges collected fall to $40 |
| Rent freeze | Current tenants avoid an increase | Tenants and owners change plans | **Can work against** access for newcomers |
| Auction payment rule | Seller receives less at old bids | Bidders raise bids | **Offsets** the first-order fall |
| Non-example: $5,000 rent limit where all rents are near $1,000 | No rent changes | No reason to act differently while this stays true | **None expected** |

#### Looking closer: rent

Suppose a $1,000 rent would have risen to $1,100. A freeze first saves the current tenant $100 a month and costs the owner the same. The tenant now has more reason to stay. The owner has more reason to consider selling or redeveloping the apartment.

Real evidence comes from a San Francisco rule that *limited* rent increases, which is milder than a total freeze. Researchers found that covered renters became about 20 percent less mobile, and affected landlords cut rental housing by 15 percent. The same work concluded that the rule protected existing tenants in the short run but likely raised market rents over the long run. This helps some renters while potentially hurting others. Design details and local conditions can change the size of these effects. [aeaweb](https://www.aeaweb.org/doi/10.1257/aer.20181289)

#### Looking closer: auction

Three bidders can each resell an item: Ana for $100, Ben for $80, Cam for $60.

| Situation | Bids: Ana, Ben, Cam | Ana pays |
| --- | --- | --- |
| Winner pays own bid | $80, $65, $48 | $80 |
| New rule, old bids | $80, $65, $48 | $65 |
| New rule, new bids | $100, $80, $60 | $80 |

Why bid your full resale amount under the new rule? Your bid decides *whether* you win, while someone else's bid decides *what* you pay. Bidding lower can lose a profitable purchase. Bidding higher can win one at a loss. This assumes bidders understand the rule, care only about their own money and do not coordinate.

The first set of bids is illustrative, chosen to show an exact offset. A real auction could bring in more or less after the change.

---

### Faded Example: the coffee price war

Shops A and B each sell 100 cups at $5, so each takes in $500. A cuts its price to $4. We track revenue only, not what remains after paying expenses.

**Step 1, completed for you:** Hold all behavior fixed. A sells 100 cups at $4 and takes in $400. The first-order effect is $-\$100$, because each old sale now brings in less.

> [!question] Step 2: customers respond  
> A now sells 160 cups and B sells 40 at $5. What does each take in? Who has a reason to move next?

> [!check]- Answer & Why  
> A takes in $160 \times \$4 = \$640$. B takes in $40 \times \$5 = \$200$.
>
> B has a reason to respond because it has lost $300 of revenue. Stopping here would make A's price cut look like a success.

> [!question] Step 3: the rival responds  
> B also charges $4. Each shop now sells 110 cups. Find A's total change, then split it into first-order and second-order effects.

> [!check]- Answer & Why  
> A takes in $110 \times \$4 = \$440$, a total change of $-\$60$ from $500.
>
> The first-order effect is $-\$100$. The second-order effect is therefore $+\$40$: customers' move to A added $240, then B's response removed $200.
>
> Some new customers arrived, but not enough for either shop to recover its old revenue.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each explanation.

> [!question] 1. Mechanism recall  
> Why can a new rule's total effect differ from its first-order effect?

> [!check]- Answer & Why  
> The rule changes incentives, so some people may act differently. Their actions add a second-order effect and can change incentives for others. If nobody changes behavior, the total and first-order effects match.

> [!question] 2. Discrimination  
> A city doubles a parking fee. Classify each: (i) a driver parking for the same hours pays twice as much; (ii) some drivers now take the bus; (iii) nearby private lots react to the extra customers by changing their prices.

> [!check]- Answer & Why  
> (i) is **first-order** because behavior is unchanged. (ii) is **second-order** because drivers respond. (iii) is also **second-order** here, as a later round in which others respond to the drivers.

> [!question] 3. Novel transfer  
> A help line pays workers a $1 bonus for every call they finish. The manager wants more customers helped. Predict a first-order effect, a plausible second-order effect, and one thing you would check.

> [!check]- Answer & Why  
> **First-order:** at the old number of calls, the company pays an extra $1 per call.
>
> **Plausible second-order:** workers rush or end difficult calls early. Customers call back, so finished calls rise without more problems being solved.
>
> **Check:** repeat calls or the share of problems solved. Workers might instead just work more efficiently, so rushing is a prediction to test, not a certainty.

> [!question] 4. Link to chance-weighted averages  
> Return to the coffee shops. A estimates an 0.8 chance that B matches the $4 price. A takes in $440 if B matches and $640 if not. Should A expect more than its current $500?

> [!check]- Answer & Why
>
> $$
> 0.8(440) + 0.2(640) = \$480
> $$
>
> No. The expected revenue is below $500. The likely response of the rival belongs in the decision *before* the price is cut.
>
> If $p$ is the chance of matching, revenue is $640 - 200p$. It beats $500 only when $p < 0.7$. This uses the simplified case in which B either fully matches or does not move.

---

### Retention Anchors

**Primitives**

- **Incentive:** a reward or penalty attached to an action.
- **First-order effect:** new rule, old behavior.
- **Second-order effect:** the additional change from responses.

**Causal chain**

- Rule changes → incentives change → some people respond → others may respond to them.

**Refuted beliefs**

- "Intentions determine results." Responses help determine results.
- "Behavior stays put." Check who notices, who can act, whether it is worth it and how long it takes.
- "Second-order effects always backfire." They can help, offset, oppose or be absent.

**Question to carry forward:** *Who changes behavior next?* Keep your four predictions with their confidence levels so you can revise them later.

## What One More Shift Really Costs

## What One More Shift Really Costs

### Advance Organizer

**Where this fits:** Chapter 1 of 9, *Incentives, Margins, and Mutual Gains*.

**Refresher from *Four Markets That Surprise Us*:** a price or rule changes people's **incentives** (their reasons to act one way or another), so results can differ from a first guess.

**The problem this unit solves:** a ride-hailing app (a company that matches riders with passengers and keeps a cut of each fare) raises Sunday pay. *Who* shows up? To answer, you need to know what each person gives up by showing up.

**You will learn three ideas:** scarcity, trade-off and opportunity cost. All people and peso amounts below are invented for illustration.

> [!question] Entry Prediction  
> Jomar, a motorcycle taxi rider, has one free 5-hour block on Sunday. He can do **only one** of these:
>
> - Ride: ₱900 in fares after the app's cut, minus ₱150 for fuel
> - Tutor a neighbor's children: ₱600, no expenses
> - Help at his aunt's food stall: ₱400, no expenses
> - Rest: he says a free afternoon is worth ₱300 to him
>
> What does riding **really** cost him: ₱150, ₱600, ₱750 or ₱1,450? Commit to one before opening the answer.

> [!check]- Answer & Why  
> **₱750.** He pays ₱150 for fuel, and he also gives up the ₱600 he could have had from tutoring.
>
> - ₱150 misses what he could have done with the time.
> - ₱600 is what he gives up, but leaves out the fuel.
> - ₱1,450 adds tutoring, the stall and rest, although he could only ever have had one of them.
>
> Riding still wins: ₱900 is ₱150 more than ₱750.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete squeeze

Jomar would like the fare money, the tutoring money *and* the rest. He has only one 5-hour block.

- **Scarcity** means there is not enough of something (time, money, space) for every use you have for it.
- A **trade-off** is what scarcity forces: more of one thing means less of another. An hour spent riding is an hour not spent tutoring.
- **Opportunity cost** is the value of the best option you give up. A standard textbook puts it as the value of the next best alternative. [lib.umn.edu](https://publishing.lib.umn.edu/openmicro/02_choice_with_scarcity.html)

#### Step 2: The picture

"Take-home" means money in minus money out.

| Option | Money in | Money out | Take-home or value to Jomar |
| --- | --- | --- | --- |
| Ride | ₱900 | ₱150 | ₱750 |
| Tutor | ₱600 | ₱0 | **₱600** (best one given up) |
| Food stall | ₱400 | ₱0 | ₱400 |
| Rest | none | ₱0 | ₱300 |

```mermaid
flowchart TD
    S["One 5-hour block"] --> R["Chosen: ride<br/>take-home ₱750"]
    S -. given up .-> T["Tutor: ₱600"]
    S -. given up .-> V["Food stall: ₱400"]
    S -. given up .-> N["Rest: ₱300"]
    T == "best one given up" ==> OC["Opportunity cost<br/>of riding: ₱600"]
    R --> D{"Is 750 more than 600?"}
    OC --> D
    D -- yes --> Y["Ride: ahead by ₱150"]
```

#### Step 3: The rule

Let $E$ be what the shift earns, $F$ the money the shift makes you spend, and $A$ the take-home (or value) of the best option you give up. $A$ is the opportunity cost.

Take the shift when its take-home beats that option:

$$
E - F > A
$$

Add $F$ to both sides:

$$
E > F + A
$$

The right side, $F + A$, is the **full cost** of the shift: money paid out plus opportunity cost. It is the bar that pay must clear. If $E$ equals $F + A$, the person is equally happy either way.

Some accounts fold the money paid out into "opportunity cost" as well. Economists have noted that different ways of doing this accounting exist. This unit keeps $F$ and $A$ separate. Whichever you use, count each peso once. [econpapers.repec.org](https://econpapers.repec.org/RePEc:wly:soecon:v:79:y:2012:i:2:p:248-256)

### First-Principles Mechanism & Misconceptions

#### Why it works this way

Scarcity is the cause. Because the 5 hours can be used only once, choosing one use removes all the others. But without the shift, Jomar would not have enjoyed all the others. He would have picked **one**, presumably the best. That one is what the shift actually takes from him.

Three limits on the rule:

1. **Only real options count.** A tutoring job that nobody is offering on Sunday is not given up.
2. **Value need not be cash.** Rest, safety and family time count, at the value the chooser puts on them.
3. **The cost belongs to the person.** The same shift can cost two riders very different amounts.

#### Misconception 1: "Cost means only the money I pay out"

> [!question] Predict  
> Next Sunday, fares and fuel are the same, but tutoring now pays ₱850. Jomar says: "The shift still costs ₱150, so nothing has changed." Is he right?

> [!check]- Answer & Why  
> **Refute:** riding still takes home ₱750, but tutoring now gives ₱850. Riding leaves him ₱100 worse off than he could be. Counting only fuel cannot see any difference between the two Sundays.
>
> **Repair:** full cost is now 150 + 850 = ₱1,000, which is more than the ₱900 the shift earns. He should tutor. A cost can rise without a single extra peso leaving his pocket.

#### Misconception 2: "Add up everything I give up"

> [!question] Predict  
> Back to the first Sunday. A friend now offers Jomar ₱100 to wash a motorcycle during the same block. Does riding become ₱100 more expensive?

> [!check]- Answer & Why  
> **No.**
>
> **Refute:** if costs added up, every poor offer would make riding dearer. A long enough list of tiny jobs would make any shift look like a bad deal, though nothing better had appeared.
>
> **Repair:** Jomar would never wash the bike while tutoring is on offer, so riding does not take it from him in any way that matters. The opportunity cost stays ₱600.

People with training can slip here too. In a 2005 study, only 21.6% of 199 PhD economists chose the intended answer to an opportunity cost question. Later authors argued that the question's framing was flawed and that every answer to the multiple‐choice question is defensible. The safe habit is to write down each option and say what you are counting. [news.gallup.com](https://news.gallup.com/businessjournal/107584/relearning-economics.aspx)[econpapers.repec.org](https://econpapers.repec.org/RePEc:wly:soecon:v:79:y:2012:i:2:p:248-256)

### Predicting Who Takes the Shift

#### Worked example

Four riders are offered the same Sunday shift. Each pays ₱150 for fuel and is free to say no.

**Step 1: find each person's best other option.** This is where people differ.

**Step 2: add fuel to get the bar, $F + A$.** This is the pay that leaves them equally happy either way.

| Rider | Best other option ($A$) | Bar ($150 + A$) |
| --- | --- | --- |
| Ana | Tutoring, ₱600 | ₱750 |
| Ben | Rest, worth ₱300 | ₱450 |
| Carla | Selling food, ₱850 | ₱1,000 |
| Dan | Family day, worth ₱1,100 | ₱1,250 |

**Step 3: compare pay with each bar.** A person rides only if pay is above it.

| Shift pay | Who rides | Why the group changed |
| --- | --- | --- |
| ₱900 | Ana, Ben | Only their bars are below 900 |
| ₱1,100 | Ana, Ben, Carla | Pay passed Carla's bar |
| ₱1,300 | All four | Pay passed Dan's bar |

**Step 4: change an alternative, holding pay at ₱900.** If Ana's tutoring rises to ₱800, her bar becomes ₱950 and she stops riding. The app changed nothing, yet it lost a rider.

```mermaid
flowchart LR
    P["Shift pay rises"] --> C["Pay passes more<br/>people's bars"]
    C --> M["Riders can only<br/>stay or increase"]
    A["Other options improve"] --> B["Some bars rise"]
    B --> L["Riders can only<br/>stay or decrease"]
```

A change moves someone only if it takes pay from one side of their bar to the other. Each arrow assumes everything else stays the same.

#### Faded example 1: uncertain pay

> [!question] Finish the calculation  
> Ella's shift earns ₱1,000 on a dry day (chance 0.7) and ₱600 on a rainy day (chance 0.3). Fuel is ₱150. Her other options are a laundry job at ₱500 or rest worth ₱350.
>
> **Given:** the chance-weighted average of her earnings is $0.7 \times 1000 + 0.3 \times 600 = 880$.
>
> **You do:** find $A$, the full cost, her choice and how far ahead she is on average.

> [!check]- Answer & Why
>
> - $A = 500$. Laundry is the better of the two options she gives up. Rest is not added.
> - Full cost $= 150 + 500 = 650$.
> - She rides, because $880 > 650$.
> - She is ahead by ₱230 **on average**.
>
> On a rainy day she would get 600 − 150 = ₱450, less than the laundry job. This calculation uses the average only. Someone who badly needs a sure ₱500 might reasonably choose laundry.

#### Faded example 2: a bonus

> [!question] You do all the steps  
> Shift pay is ₱900. Using the four riders' original table, what bonus would bring in Carla? What bonus would bring in all four?

> [!check]- Answer & Why
>
> - **Carla:** more than ₱100, since 900 + 100 only equals her ₱1,000 bar.
> - **All four:** more than ₱350, since Dan's bar is ₱1,250.
>
> The person with the best other option is the hardest to attract.

### Contrasting Cases

A barangay (village district) is deciding whether to use its covered court for a free Saturday vaccination drive. The drive would use ₱200 of electricity.

|  | Case A: a league wants the court | Case B: no one else wants it | Non-example of the rule |
| --- | --- | --- | --- |
| What else could happen | League pays ₱3,000 and uses ₱200 of power | Court sits locked | Adding the league, a dance class and a fair together |
| Opportunity cost | ₱2,800 | About ₱0 | Wrong, because only one could use the slot |
| Full cost of the drive | ₱3,000 | ₱200 | Overstated |
| Real trade-off over the court? | Yes | No | Miscounted |

In all cases the barangay charges nothing for the drive, and the building is identical. What differs is what the court could otherwise do.

A high opportunity cost does **not** mean "cancel the drive." In Case A, it means the drive should be worth more than ₱3,000 to the community to be the better use. That value includes health benefits that bring in no cash.

### Exit Check (Unassisted Production)

Answer each one before opening it.

#### Mechanism recall

> [!question] Question 1  
> Explain, starting from scarcity, why opportunity cost counts only the best option given up.

> [!check]- Answer & Why  
> Time, money or space is limited, so it cannot serve every use. That forces a trade-off. Without the chosen option, the resource could still have gone to only **one** other use, and the best of those is what was really lost.

#### Discrimination

> [!question] Question 2  
> Lito has a free ticket to a Sunday game. Going means giving up either a shift with ₱700 take-home or rest worth ₱250. He says: "The ticket was free, so going costs nothing." What is the opportunity cost of going?

> [!check]- Answer & Why  
> **₱700.** A free ticket means no money paid for entry, but the afternoon could still have been used for the shift. It is not ₱950, because he could not both ride and rest. He should go only if the game is worth more than ₱700 to him, ignoring any travel expense.

#### Novel transfer

> [!question] Question 3  
> A warehouse starts offering ₱800 for packing work in the same Sunday block, with no expenses. All four riders in the original table can take it. Who rides at ₱900? Who rides at ₱1,100?

> [!check]- Answer & Why  
> Replace a person's $A$ only if packing beats their old best option.
>
| Rider | New $A$ | New bar | Rides at ₱900? | Rides at ₱1,100? |
| --- | --- | --- | --- | --- |
| Ana | 800 | 950 | No | Yes |
| Ben | 800 | 950 | No | Yes |
| Carla | 850 | 1,000 | No | Yes |
| Dan | 1,100 | 1,250 | No | No |
>
> At ₱900, **nobody** rides. At ₱1,100, the same three ride as before. The new job raised bars, but that changes behavior only where a bar moves past the pay.

#### Spiral link: second-order effects

> [!question] Question 4  
> Pay is ₱900 in fares, with Ana and Ben riding. The app adds a ₱200 bonus. With a third rider on the road sharing the same passengers, each rider's fares fall to ₱850. What is the **first-order effect** (the immediate response) and the **second-order effect** (the knock-on response)? Does Carla still ride?

> [!check]- Answer & Why
>
> - **First-order:** pay looks like 900 + 200 = ₱1,100, which clears Carla's ₱1,000 bar, so she signs up.
> - **Second-order:** more riders mean fewer passengers each, so actual pay is 850 + 200 = ₱1,050.
> - **Carla still rides**, but her advantage over selling food shrinks from ₱100 to ₱50.
>
> If fares fell below ₱800, pay would drop below ₱1,000 and riding would no longer be worth it to her. An incentive can weaken itself through the response it causes.

### Retention Anchors

**Primitives**

- **Scarcity:** not enough for every use.
- **Trade-off:** more of one means less of another.
- **Opportunity cost:** value of the best option given up.
- **The bar:** money paid out plus opportunity cost.

**Causal links**

- Scarcity → trade-off → every choice gives something up.
- Higher pay → passes more bars → as many riders or more.
- Better alternatives → higher bars → as many riders or fewer.
- More riders sharing the same passengers → lower fares each → weaker pull.

**Refuted**

- ~~Cost is only the money paid out.~~ Time and space have other uses.
- ~~Add up every option given up.~~ You could have had only one.
- ~~A shift costs everyone the same.~~ Their other options differ.

**Next:** *One More Trip: Deciding at the Margin* zooms in from a whole shift to a single extra trip.

## One More Trip: Deciding at the Margin

## One More Trip: Deciding at the Margin

### Advance Organizer

**Where you are:** Chapter 1, *Incentives, Margins, and Mutual Gains*. *Four Markets That Surprise Us* raised the puzzle of markets behaving in unexpected ways. This unit gives you one tool for explaining such surprises.

**What you need first:**

- **From *What One More Shift Really Costs*:** the cost of working more includes your **opportunity cost**, the value of the best thing you give up, as well as the cash you pay.
- **Reading a simple table:** find the row you care about, then read across it.

**The problem:** a delivery rider can always take one more trip. Where should she stop, and how can a pay rule move that stopping point?

**Your path:** we price *one* trip first, because a stopping rule needs something to compare. Then we add a bonus, and finally we deal with money already spent. All people and numbers here are invented for teaching.

> [!question] Entry Prediction  
> Mara has finished 6 trips. A $10 bonus arrives if she finishes 7. Trip 7 pays a $7 fare, and it costs her $10 in fuel, time, and tiredness. This morning she also paid a $20 fee that cannot be refunded.
>
> Should she take trip 7? Which of these numbers did you use?

> [!check]- Answer & Why  
> **Take it.** Trip 7 brings $7 + $10 = $17 and costs $10, so she ends up $7 better off than if she stopped. The $20 fee is gone whether she rides or goes home, so it cannot favor either choice.

### Concrete-to-Abstract Model

#### Start with one trip

Mara earns a $7 fare per trip. Each trip costs her more than the one before, because she grows tired and gives up more valuable evening time. The cost figures are the money value *she* puts on fuel, time, and effort.

- **Marginal benefit** is the *extra* benefit from one more unit. Here, it is what one more trip brings in.
- **Marginal cost** is the *extra* cost of one more unit. Here, it is what one more trip takes from her.

"Marginal" simply means "for the next one."

| Trip | Marginal benefit | Marginal cost | This trip adds | Money left over if she stops here |
| --- | --- | --- | --- | --- |
| 1 | $7 | $3 | +$4 | $4 |
| 2 | $7 | $4 | +$3 | $7 |
| 3 | $7 | $5 | +$2 | $9 |
| 4 | $7 | $6 | +$1 | **$10** |
| 5 | $7 | $8 | −$1 | $9 |
| 6 | $7 | $9 | −$2 | $7 |
| 7 | $7 | $10 | −$3 | $4 |
| 8 | $7 | $12 | −$5 | −$1 |

The money left over peaks after **trip 4**. Trips 1 to 4 each add something, and every later trip takes something away.

> [!question] Checkpoint  
> Mara's first 5 trips cost $26 in total. What is the marginal cost of trip 5?

> [!check]- Answer & Why  
> **$8.** The first 4 trips cost $18, and the first 5 cost $26. The difference, $8, is what trip 5 *alone* adds. The $26 is a total, not a marginal cost.

#### From the table to a rule

**Continue while benefit covers cost:** take the next trip if its marginal benefit is at least as large as its marginal cost. If the two are exactly equal, she does equally well either way.

This one-step rule works when the trips after a losing trip are also losers. A bonus can break that pattern, so we add a look ahead.

```mermaid
flowchart TD
    A["Look at the next trip"] --> B{"Does its benefit cover its cost?"}
    B -- Yes --> C["Take it"]
    C --> A
    B -- No --> D{"Is a bonus or other lump payment ahead?"}
    D -- No --> E["Stop"]
    D -- Yes --> F{"Does the whole stretch up to the lump cover its whole cost?"}
    F -- Yes --> G["Ride the whole stretch"]
    G --> A
    F -- No --> E
```

The idea underneath both checks is this: **compare only what changes because of the choice in front of you.**

### Worked → Faded Practice + Misconception Repair

#### Worked example: the 7-trip bonus

The platform now pays an extra $10 for finishing 7 trips. A count you must reach to unlock a payment is called a **threshold**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" width="100%" role="img" aria-label="Marginal benefit and marginal cost for eight trips. Trip 7 benefit is much taller because it includes the bonus.">  
<title>(svg_diagram) Mara's marginal benefit and marginal cost with a 7-trip bonus</title>  
<text x="320" y="20" text-anchor="middle" font-size="15" fill="currentColor">(svg_diagram) One bonus makes trip 7 stand out</text>  
<line x1="45" y1="280" x2="610" y2="280" stroke="currentColor" />  
<line x1="45" y1="280" x2="45" y2="46" stroke="currentColor" />  
<g font-size="12" fill="currentColor" text-anchor="end">  
<text x="38" y="284">0</text><text x="38" y="206">6</text><text x="38" y="128">12</text><text x="38" y="50">18</text>  
</g>  
<g fill="`#4c8bd6`">  
<rect x="63" y="189" width="34" height="91" /><rect x="133" y="189" width="34" height="91" /><rect x="203" y="189" width="34" height="91" /><rect x="273" y="189" width="34" height="91" /><rect x="343" y="189" width="34" height="91" /><rect x="413" y="189" width="34" height="91" /><rect x="483" y="189" width="34" height="91" /><rect x="553" y="189" width="34" height="91" />  
</g>  
<rect x="483" y="59" width="34" height="130" fill="`#e8a33d`" />  
<polyline points="80,241 150,228 220,215 290,202 360,176 430,163 500,150 570,124" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<g fill="`#d9534f`">  
<circle cx="80" cy="241" r="5" /><circle cx="150" cy="228" r="5" /><circle cx="220" cy="215" r="5" /><circle cx="290" cy="202" r="5" /><circle cx="360" cy="176" r="5" /><circle cx="430" cy="163" r="5" /><circle cx="500" cy="150" r="5" /><circle cx="570" cy="124" r="5" />  
</g>  
<g font-size="12" fill="currentColor" text-anchor="middle">  
<text x="80" y="297">1</text><text x="150" y="297">2</text><text x="220" y="297">3</text><text x="290" y="297">4</text><text x="360" y="297">5</text><text x="430" y="297">6</text><text x="500" y="297">7</text><text x="570" y="297">8</text>  
<text x="320" y="314">Trip number (vertical axis: dollars)</text>  
<text x="500" y="52">17 with bonus</text>  
</g>  
<g font-size="12" fill="currentColor">  
<rect x="150" y="322" width="12" height="12" fill="`#4c8bd6`" /><text x="168" y="333">Fare</text>  
<rect x="250" y="322" width="12" height="12" fill="`#e8a33d`" /><text x="268" y="333">Bonus</text>  
<rect x="350" y="326" width="18" height="4" fill="`#d9534f`" /><text x="374" y="333">Marginal cost</text>  
</g>  
</svg>

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Apply the one-step rule | Trip 5: $7 < $8 | On its own, trip 5 loses $1. |
| 2. Look ahead | Bonus lands on trip 7 | She cannot reach trip 7 without trips 5 and 6. |
| 3. Total the stretch's benefit | $7 + $7 + $17 = $31 | These are the extra receipts from trips 5 to 7. |
| 4. Total the stretch's cost | $8 + $9 + $10 = $27 | These are the extra costs of the same trips. |
| 5. Compare | $31 > $27 | The stretch adds $4, so ride it. |
| 6. Check trip 8 | $7 < $12 | The bonus is already earned, so stop at 7. |

Check with totals: stopping at 4 leaves $10, stopping at 7 leaves **$14**, and stopping at 8 leaves $9.

**Why one trip matters so much:** the whole bonus is attached to the trip that completes the count. With 6 trips done, trip 7 has a marginal benefit of $17, while trips 6 and 8 bring only $7 each.

**Connect the ideas:** the bonus is an **incentive**. Its **first-order effect** is extra pay for reaching 7. A **second-order effect** is that Mara now accepts trips 5 and 6, which lose money when viewed alone. A rider for whom the whole stretch costs too much would not change her stopping point.

#### Faded practice: your turn

> [!question] Finish Jun's decision  
> Jun earns $8 per trip and gets a $9 bonus for finishing 5 trips.
>
| Trip | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Marginal cost | $4 | $5 | $7 | $9 | $11 | $13 |
>
> **Done for you:** trips 1 to 3 each cover their cost. Trip 4 does not ($8 < $9), but a bonus lies ahead.
>
> **You finish:** test the stretch, check trip 6, and say where Jun stops.

> [!check]- Answer & Why  
> **Stretch (trips 4 and 5):** benefit is $8 + ($8 + $9) = $25, and cost is $9 + $11 = $20. The stretch adds $5, so ride it.
>
> **Trip 6:** $8 < $13, with no further bonus. **Jun stops after 5.**
>
> Stopping at 3 leaves $8, while stopping at 5 leaves $13.

#### Misconception 1: "Compare the averages"

The tempting idea is to keep riding while average benefit per trip beats average cost per trip.

| Mara has done | Average benefit | Average cost | What the last trip added |
| --- | --- | --- | --- |
| 7 trips | $59 ÷ 7 ≈ $8.43 | $45 ÷ 7 ≈ $6.43 | +$7 |
| 8 trips | $66 ÷ 8 = $8.25 | $57 ÷ 8 ≈ $7.13 | **−$5** |

The averages still look healthy after trip 8, yet that trip lost $5. Good early trips and the bonus are blended in, which hides the bad one. An average describes the trips *as a group*; your choice is about the trips *still ahead*.

#### Misconception 2: "I've already paid, so I should keep going"

A **sunk cost** is a cost already paid that you cannot recover, whatever you do next. Mara's $20 morning fee is one. Subtract it from the bonus-day totals:

| Stop after | Before the fee | After the $20 fee |
| --- | --- | --- |
| 4 trips | $10 | −$10 |
| 7 trips | $14 | **−$6** (best) |
| 8 trips | $9 | −$11 |

Trip 7 is still the best place to stop. If Mara rides trip 8 to "win back" the fee, her loss grows from $6 to $11.

**Boundary:** *before* she pays, the fee is not sunk, so it belongs in the decision. If she knew these numbers that morning, she should not have paid it: even her best day ends $6 behind not working at all.

> [!question] Checkpoint  
> Mara says, "My first 6 trips are in the past, so they can't matter to trip 7." Is she right?

> [!check]- Answer & Why  
> **Only partly.** The effort already spent is sunk. But those trips put her *one trip from the bonus*, which raises what trip 7 can bring from $7 to $17. Past spending is irrelevant; your present position can still change future benefits and costs.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences: why does Mara take trip 7 with the bonus but not without it, and why does she still refuse trip 8?

> [!check]- Answer & Why  
> Without the bonus, trip 7 brings $7 and costs $10. With the bonus, the stretch from trip 5 to trip 7 brings $31 and costs $27, so reaching trip 7 pays. Trip 8 comes after the bonus is earned, so it brings only $7 against a $12 cost.
>
> A complete answer mentions both the *extra* benefit and the *extra* cost. "The bonus makes her earn more" leaves out the comparison that drives the choice.

> [!question] 2. Apply it somewhere new  
> Dana picks berries for $5 per basket and has filled 10. She gets an $8 bonus for filling 12. She also bought a $15 hat this morning that she cannot return.
>
> Basket 11 will cost her $7 in effort and time, basket 12 will cost $9, and basket 13 will cost $10.
>
> - **A.** How many baskets should she fill?
> - **B.** Suppose that before basket 11, rain raises the cost of basket 12 to $12. What now?
> - **C.** Suppose the rain news arrives *after* she has filled basket 11. What now?

> [!check]- Answer & Why  
> **A. Fill 12.** Baskets 11 and 12 bring $5 + $13 = $18 and cost $7 + $9 = $16, adding $2. Basket 13 brings $5 and costs $10, so she stops. The hat is a sunk cost.
>
> **B. Stop at 10.** The stretch still brings $18, but now costs $7 + $12 = $19, so it would lose $1.
>
> **C. Fill basket 12.** It brings $13 and costs $12, adding $1. The $7 spent on basket 11 is now sunk, and she is one basket from the bonus.
>
> B and C have the same prices and costs but different answers, because Dana is deciding from a different position.

### Retention Anchors

**Core ideas**

- **Marginal benefit:** what one more unit brings.
- **Marginal cost:** what one more unit takes, including opportunity cost.
- **Continue while benefit covers cost:** compare the next step, not the averages.
- **Sunk cost:** already paid and unrecoverable, so it should not steer the next step.

**Cause and effect**

- Rising marginal cost with a flat fare → a later trip stops covering its cost → the rider stops.
- Bonus threshold → a large marginal benefit on the completing trip → the rider may accept earlier trips that lose money on their own.

**Boundary conditions**

- When a lump payment lies ahead, test the **whole stretch** before stopping.
- A fee can matter *before* you pay it and become sunk *after*.
- Past effort does not count as a cost again, but the position it put you in does matter.

**Next:** *Why Both Sides of a Trade Can Gain* applies this benefit-and-cost comparison to two people at once.

## Why Both Sides of a Trade Can Gain

## Why Both Sides of a Trade Can Gain

### Advance Organizer

This chapter is about how people choose and why those choices can leave them better off. In *What One More Shift Really Costs*, the cost of one more choice was what you newly give up by making it, including your best alternative, and not money already spent.

Now put **two** choosers face to face, with one item between them. This unit answers three questions:

1. Will a sale happen?
2. Which prices could work?
3. Who gets how much out of it?

These questions come before any pricing rule or regulation, because a rule about price can change who benefits and whether the deal happens at all. The next unit lines up many buyers and sellers.

> [!question] Entry Prediction  
> Maya owns a used phone. She will part with it for no less than $120. Dev would pay as much as $200 for it. They agree on $150.
>
> Commit to answers before reading on. Who is better off? Has any value been created, given that no new phone was made?

> [!check]- Answer & Why  
> **Both are better off.** Maya receives $150 for something she would have given up for $120, so she is $30 ahead. Dev pays $150 for something worth $200 to him, so he is $50 ahead.
>
> **Value has been created: $80 of it.** The phone did not change, but it moved from someone who valued it at $120 to someone who values it at $200.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

Two new terms do most of the work.

- **Willingness to pay** is the *most* money a buyer would give up to get something. Dev's is $200.
- **Willingness to accept** is the *least* money an owner would take to give it up. Maya's is $120.

At exactly these amounts, the person is equally happy with or without the deal. Maya's $120 is an opportunity cost: it measures what she gives up by no longer having the phone.

To see what the sale does, add up what the two of them hold, valuing each item by what it is worth **to the person holding it**. Cash counts at face value. Dev starts with $200.

| Holder | Before the sale | After a $150 sale |
| --- | --- | --- |
| Maya | Phone, worth $120 to her | $150 cash |
| Dev | $200 cash | Phone, worth $200 to him, plus $50 cash |
| **Combined** | **$320** | **$400** |

There is still one phone and still $200 in cash. Yet the combined figure rose by $80.

Compare that with a $20 bet on a coin flip. The winner is up $20 and the loser is down $20, so the combined cash does not change.

<!-- tapestry-visual:start id=ch01.it04.v1 -->
![Before a sale, Maya holds a phone worth $120 to her and Dev holds $200, for a total of $320. After it, Maya holds $150 and Dev holds the phone, worth $200 to him, plus $50, for a total of $400. A separate coin-flip bet shows one person gaining $20 and the other losing $20.](Attachments/ch01_it04_v1.jpg)
*Same phone, same cash: the sale raises combined value by $80. The bet only shifts $20 between people.*
<!-- tapestry-visual:end id=ch01.it04.v1 -->

#### Step 2: The picture of all possible prices

Put price on a line. Maya's minimum and Dev's maximum mark off the stretch where neither of them objects.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" width="100%" role="img" aria-label="Price line showing the workable range and split (svg_diagram)" fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle">  
<title>Price line: workable range and split (svg_diagram)</title>  
<line x1="40" y1="100" x2="600" y2="100" stroke="currentColor" stroke-width="2" />  
<rect x="133" y="62" width="140" height="34" fill="currentColor" fill-opacity="0.12" stroke="currentColor" />  
<rect x="273" y="62" width="234" height="34" fill="currentColor" fill-opacity="0.28" stroke="currentColor" />  
<text x="203" y="84">Maya's gain $30</text>  
<text x="390" y="84">Dev's gain $50</text>  
<line x1="133" y1="55" x2="133" y2="108" stroke="currentColor" stroke-width="2" />  
<line x1="273" y1="45" x2="273" y2="108" stroke="currentColor" stroke-width="3" />  
<line x1="507" y1="55" x2="507" y2="108" stroke="currentColor" stroke-width="2" />  
<text x="273" y="36">Agreed price</text>  
<text x="86" y="92">Maya refuses</text>  
<text x="554" y="92">Dev refuses</text>  
<text x="133" y="126">Maya's minimum $120</text>  
<text x="273" y="145">Price $150</text>  
<text x="507" y="126">Dev's maximum $200</text>  
<path d="M133 155 V163 H507 V155" fill="none" stroke="currentColor" />  
<text x="320" y="185">Gains from trade: $80</text>  
</svg>

Slide the price and watch what changes.

| Price | Maya's gain | Dev's gain | Sum | Does it happen? |
| --- | --- | --- | --- | --- |
| $100 | −$20 | $100 | $80 | No, Maya refuses |
| $120 | $0 | $80 | $80 | Possible, Maya is indifferent |
| $150 | $30 | $50 | $80 | Yes |
| $180 | $60 | $20 | $80 | Yes |
| $200 | $80 | $0 | $80 | Possible, Dev is indifferent |
| $230 | $110 | −$30 | $80 | No, Dev refuses |

In the rows where no sale happens, the $80 is only what *would* be on paper. With no sale, nobody gets any of it.

#### Step 3: The general rule

Call the buyer's willingness to pay $B$, the seller's willingness to accept $S$, and the price $P$.

$$
\text{Buyer's gain} = B - P \qquad \text{Seller's gain} = P - S
$$

$$
(B - P) + (P - S) = B - S
$$

The price cancels out. **Gains from trade** are the value created by the exchange, $B - S$. The rule has three parts:

1. **Whether:** both can gain only if $B > S$.
2. **Which prices:** from $S$ to $B$. Strictly between them, both come out ahead.
3. **Who gets what:** the price splits $B - S$. A higher price shifts more of it to the seller.

For Maya at $150, her share is $30/80 = 37.5\%$, and Dev's is the other $62.5\%$.

For now, assume that both people know what is being traded, both are free to refuse, completing the deal costs nothing, and nobody else is affected. Each assumption is tested below.

#### Worked example: hiring help through an app

Lena wants a wardrobe assembled and would pay up to $75. Omar could do it in two hours. His best other use of that time is a delivery run that would net him $40. Getting to Lena's costs him $6 in fare. He bought his toolkit last year for $80. Assume he finds both jobs equally pleasant.

| Step | Working | Why this step |
| --- | --- | --- |
| 1. Find Omar's minimum | $40 + 6 = 46$ dollars | He must be repaid for the run he gives up and the fare he newly spends. |
| 2. Leave out the toolkit | $80 is ignored | It is sunk: taking or refusing this job does not change it. |
| 3. Test for a deal | $75 > 46$ | Lena's maximum clears Omar's minimum, so prices exist that suit both. |
| 4. State the range | $46 to $75 | Below it Omar declines; above it Lena does. |
| 5. Size the gain | $75 - 46 = 29$ dollars | This is the value the deal creates. |
| 6. Split at a $60 price | Omar $60 - 46 = 14$; Lena $75 - 60 = 15$ | The price divides the $29, and $14 + 15 = 29$ confirms it. |

> [!question] Your turn (faded example)  
> Kai paid $80 for a concert ticket. Today, going to the show is worth the same to him as $35 in cash, and he has no other buyer. Noor would pay up to $60. They settle on $45.
>
> Fill in: Kai's minimum = ___. Workable range = ___. Gains from trade = ___. Kai's gain = ___. Noor's gain = ___.

> [!check]- Answer & Why
>
> - **Kai's minimum: $35.** It reflects what he gives up *now*. The $80 is sunk.
> - **Range: $35 to $60.**
> - **Gains from trade:** $60 - 35 = \$25$.
> - **Kai's gain:** $45 - 35 = \$10$.
> - **Noor's gain:** $60 - 45 = \$15$.
>
> Kai may feel that he "lost $35" because he paid $80. That compares today with a past he cannot change. Compared with his real alternative today, keeping the ticket, he is $10 ahead.

### First-Principles Mechanism & Misconceptions

#### Why it works

People place different values on the same thing, because their needs, skills and alternatives differ. A voluntary trade moves the item from someone who values it less to someone who values it more. The difference is the new value. The freedom to refuse is what protects each side: an informed person says yes only if the deal looks at least as good as walking away.

```mermaid
flowchart TD
    A["Find buyer's maximum B and seller's minimum S"] --> C{"Is B above S?"}
    C -- "No" --> N["No price makes both better off"]
    C -- "Yes" --> R["Prices between S and B suit both"]
    R --> M["Item moves to the person who values it more"]
    M --> T["Combined value rises by B minus S"]
    R --> P["The chosen price divides that rise"]
```

#### Misconception 1: "The seller's gain is the buyer's loss"

This is called **zero-sum** thinking: whatever one side wins, the other loses.

> [!question] Predict  
> Maya bargains the price up from $150 to $180. She gains $30 more. What happens to Dev? Does this show that the trade is zero-sum?

> [!check]- Answer & Why  
> Dev gains $30 less. **The haggling over price is zero-sum**, which is why the idea feels right. **The trade itself is not**: at $180, Maya is still $60 ahead and Dev $20 ahead, compared with no sale.

**Repair:** keep two comparisons apart.

| Comparison | What changes | Zero-sum? |
| --- | --- | --- |
| One price against another price | Only the split | Yes |
| Trade against no trade | The total as well | No, when $B > S$ |

#### Misconception 2: "No value is created unless something new is made"

> [!question] Predict  
> Ana has a rice cooker she never uses. Ben has a desk lamp he never uses. Each wants what the other has, and they swap. No money changes hands and nothing is manufactured. Is anyone better off?

> [!check]- Answer & Why  
> **Both are.** Each gives up something worth little to them and receives something worth more. Production is one way to create value. Moving an existing thing to a person who gets more out of it is another.

**Repair:** value depends on the match between a thing and its holder, not only on the thing.

#### Where the rule stops working

| Assumption that fails | Example | What goes wrong |
| --- | --- | --- |
| Both know what is traded | Maya knows the battery is faulty; Dev does not. The phone is really worth $90 to him. | At $150, Dev is down $60 and Maya up $30. Combined value *falls* by $30, and freedom to refuse did not prevent it. |
| Both are free to refuse | Someone takes the phone by force. | Nothing ensures the taker values it more, and the owner is not repaid. |
| Nobody else is affected | A drum kit is sold to someone with thin apartment walls. | Buyer and seller gain, but the neighbors' lost quiet is missing from the sum. |
| The deal is costless | Dev must pay a courier $10. | The gain shrinks to $70, and the highest price he will pay Maya drops to $190. |

One more limit: $B > S$ makes a deal **possible**, not certain. If both hold out for a bigger share, they can walk away and lose the whole gain.

### Contrasting Cases

| Case | What moves | Both better off? | The deciding feature |
| --- | --- | --- | --- |
| Phone: $B = 200$, $S = 120$ | Phone for cash | Yes, at prices between | The buyer values it more |
| Phone: $B = 100$, $S = 120$ | Nothing | No deal to be had | The owner already values it more |
| Rice cooker for lamp | Two objects, no cash | Yes | Each values the other's item more |
| **Non-example:** $20 coin-flip bet | Cash only | No, one wins and one loses | Money changes hands and the total stays put |
| **Non-example:** forced handover | Phone | Not assured | No freedom to refuse |

The second row is not a failure. With $B = 100$ and $S = 120$, forcing a sale would move the phone to someone who values it less and destroy $20 of value.

In the bet, each player's chance-weighted money result before the flip is $0.5 \times 20 + 0.5 \times (-20) = 0$. People may still enjoy betting, but the money alone creates nothing.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Explain the mechanism  
> Without using numbers, explain why changing the price does not change the gains from trade, assuming the sale still happens.

> [!check]- Answer & Why  
> The price is money leaving one person and arriving with the other. Each extra unit of price helps the seller exactly as much as it hurts the buyer. What creates value is the item moving to someone who values it more, and that move is the same at any agreed price.

> [!question] 2. Discriminate  
> A seller's minimum is $50 and a buyer's maximum is $40. A friend says, "Agree on $45 and split the difference, so both win." Is the friend right?

> [!check]- Answer & Why  
> **No.** At $45 the seller receives $5 less than the minimum, and the buyer pays $5 more than the maximum. Both lose. Splitting a difference helps only when the buyer's maximum is *above* the seller's minimum.

> [!question] 3. Transfer to a new rule  
> Return to Lena (maximum $75) and Omar (minimum $46). To raise workers' pay, the app now requires at least $80 for this job. What happens, and does the rule help Omar here?

> [!check]- Answer & Why  
> **Lena declines, so no job happens.** The required price is above her maximum. Omar gets no $80; he does his delivery run and misses the chance to be better off by as much as $29.
>
> A price rule can change more than the split: it can remove the deal. This result is about this pair. A customer with a maximum above $80 would still hire, and that worker could earn more than at a lower price.

> [!question] 4. Link back to "one more shift"  
> Rosa can work a Saturday shift paying $90, with $8 in travel, or help a neighbor move, with no travel. She also paid $40 last month for a course she cannot get refunded. She finds both options equally tiring. The neighbor would pay up to $100. Find Rosa's minimum, the price range and the gains from trade.

> [!check]- Answer & Why
>
> - **Rosa's minimum: $82.** By helping, she gives up the shift's net $90 - 8 = 82$ dollars.
> - **The course fee is irrelevant.** It is sunk under either choice.
> - **Range: $82 to $100.**
> - **Gains from trade:** $100 - 82 = \$18$.

### Retention Anchors

**Primitives**

- **Willingness to pay ($B$):** the most a buyer would give up.
- **Willingness to accept ($S$):** the least an owner would take, based on what they give up now.
- **Gains from trade:** $B - S$, when the item moves from seller to buyer.

**Causal edges**

- $B > S$ → a price range exists that suits both.
- Item moves to the higher valuer → combined value rises.
- Higher price, sale still happening → seller gets more, buyer gets less, total unchanged.
- Price forced outside the range → one side refuses → the gain is lost.
- Hidden faults, force or harm to others → "they traded" no longer shows that value rose.

**Refuted**

- "Trade is zero-sum." Only the fight over price is.
- "Nothing new was made, so nothing was gained." Changing who holds a thing can create value.

## From a Line of Buyers to Demand and Supply

## From a Line of Buyers to Demand and Supply

### Advance Organizer

**Where you are.** You have looked at one person deciding and at one trade between two people. Now you line up many people at once.

**What you need first**, because each step below leans on it:

- **Plotting price against quantity:** each point pairs a price (vertical axis) with a number of units (horizontal axis).
- **Deciding at the margin:** take one more step if its extra benefit covers its extra cost.
- **Gains from trade:** a trade can help both sides when the price lies between the least the seller will accept and the most the buyer will pay.

**The problem this solves.** Someone announces a price for concert tickets, or a delivery app announces a pay rate. Who says yes, who says no, and who is closest to changing their mind?

**Ground rules for this unit.** All names and numbers are invented for illustration. A **posted price** is one announced price that anyone may accept or refuse. Each person buys or sells at most one unit unless stated otherwise. If someone's number exactly equals the price, we count them as saying yes.

> [!question] Entry Prediction  
> Ana is a devoted fan who says she *needs* to be at the concert. She would pay at most $30. Ben is only mildly curious, but he would pay up to $80. The posted price is $50.
>
> Who buys? Does knowing how badly each one wants to go settle it?

> [!check]- Answer & Why  
> **Ben buys and Ana does not.** The decision compares each person's willingness to pay with the price. Ana's strong feeling does not get her in if the most she will pay is $30.
>
> Her limit may be low because she has little money. So willingness to pay is **not** a measure of who needs or deserves the ticket most.

### Concrete-to-Abstract Model

#### Step 1: Line the buyers up

Six fans each want one ticket. Sort them from the highest willingness to pay to the lowest.

| Place in line | 1st | 2nd | 3rd | 4th | 5th | 6th |
| --- | --- | --- | --- | --- | --- | --- |
| Buyer | Ben | Cleo | Dev | Eli | Ana | Fay |
| Most they will pay | $80 | $70 | $55 | $45 | $30 | $20 |

Now picture the posted price as a horizontal bar. Anyone whose amount reaches the bar buys. Everyone below it walks away.

<!-- tapestry-visual:start id=ch01.it05.v1 -->
![Six people stand on pedestals of descending height. A horizontal price bar leaves the three tallest pedestals above it, whose occupants hold tickets, and the three shortest below it, whose occupants do not.](Attachments/ch01_it05_v1.jpg)
*Raise the price bar and fewer pedestals reach it; lower it and more do. Sketch only, not to scale.*
<!-- tapestry-visual:end id=ch01.it05.v1 -->

In the picture, **height** stands for the most someone will pay, not body size or need. The person marked **last one in** will matter shortly. Real buyers do not stand in order or announce their limits, so the line is a thinking tool.

#### Step 2: Turn the line into a staircase

Give each buyer one step, one ticket wide, at a height equal to their willingness to pay. This is a **staircase plot**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 345" width="100%" role="img" aria-label="Demand staircase with a posted price of 50 dollars (svg_diagram)" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Demand staircase (svg_diagram)</title>  
<line x1="60" y1="290" x2="500" y2="290" stroke="currentColor" />  
<line x1="60" y1="290" x2="60" y2="20" stroke="currentColor" />  
<path d="M60,50 H130 V80 H200 V125 H270 V155 H340 V200 H410 V230 H480" fill="none" stroke="currentColor" stroke-width="3" />  
<line x1="60" y1="140" x2="480" y2="140" stroke="currentColor" stroke-dasharray="6 5" />  
<text x="486" y="144">50</text>  
<text x="95" y="42" text-anchor="middle">Ben 80</text>  
<text x="165" y="72" text-anchor="middle">Cleo 70</text>  
<text x="235" y="117" text-anchor="middle">Dev 55</text>  
<text x="305" y="172" text-anchor="middle">Eli 45</text>  
<text x="375" y="217" text-anchor="middle">Ana 30</text>  
<text x="445" y="247" text-anchor="middle">Fay 20</text>  
<g text-anchor="middle"><text x="60" y="307">0</text><text x="130" y="307">1</text><text x="200" y="307">2</text><text x="270" y="307">3</text><text x="340" y="307">4</text><text x="410" y="307">5</text><text x="480" y="307">6</text></g>  
<text x="270" y="333" text-anchor="middle">Quantity (tickets)</text>  
<text x="66" y="16">Price in dollars</text>  
<text x="486" y="128" font-size="11">posted</text>  
</svg>

**To read it:** find the price on the vertical axis, move across, and count the steps at or above that height. At $50 there are 3.

#### Step 3: Name what you built

| Posted price | $90 | $75 | $60 | $50 | $45 | $25 | $15 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Buyers who say yes | 0 | 1 | 2 | 3 | 4 | 5 | 6 |

**Demand** is this *whole pairing* of each possible price with the number willing to buy. The staircase is its picture.

The **quantity demanded** is the count at *one* price. At $50, the quantity demanded is 3.

The rule that stays the same:

$$
\text{quantity demanded at price } P = \text{number of buyers with willingness to pay} \ge P
$$

With thousands of buyers, the steps become so fine that a smooth line, like the linear price–quantity rules you know, can stand in for them.

> [!question] Checkpoint  
> What is the quantity demanded at $70? At $71?

> [!check]- Answer & Why  
> **2 at $70** (Ben and Cleo) and **1 at $71** (Ben). Cleo's limit is exactly $70, so she is in at $70 and out just above it.

#### Step 4: The mirror image, a line of sellers

We need marginal cost next, because it is what decides whether a seller says yes.

A delivery app posts a pay rate per delivery. Here the **riders are the sellers** and the app is the buyer, so the "price" is the pay.

Each rider's **marginal cost** is what one more delivery costs *that rider*: fuel, plus the value of what they give up to do it (opportunity cost). This is the least they will accept.

| Rider | Gia | Hal | Ivy | Jo | Kim | Lou |
| --- | --- | --- | --- | --- | --- | --- |
| Marginal cost | $4 | $5 | $7 | $9 | $12 | $15 |

This time sort from **lowest to highest**, because the cheapest sellers are the first to say yes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 345" width="100%" role="img" aria-label="Supply staircase with posted pay of 8 dollars (svg_diagram)" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Supply staircase (svg_diagram)</title>  
<line x1="60" y1="290" x2="500" y2="290" stroke="currentColor" />  
<line x1="60" y1="290" x2="60" y2="30" stroke="currentColor" />  
<path d="M60,230 H130 V215 H200 V185 H270 V155 H340 V110 H410 V65 H480" fill="none" stroke="currentColor" stroke-width="3" />  
<line x1="60" y1="170" x2="480" y2="170" stroke="currentColor" stroke-dasharray="6 5" />  
<text x="486" y="174">8</text>  
<text x="486" y="158" font-size="11">posted</text>  
<text x="95" y="248" text-anchor="middle">Gia 4</text>  
<text x="165" y="233" text-anchor="middle">Hal 5</text>  
<text x="235" y="203" text-anchor="middle">Ivy 7</text>  
<text x="305" y="147" text-anchor="middle">Jo 9</text>  
<text x="375" y="102" text-anchor="middle">Kim 12</text>  
<text x="445" y="57" text-anchor="middle">Lou 15</text>  
<g text-anchor="middle"><text x="60" y="307">0</text><text x="130" y="307">1</text><text x="200" y="307">2</text><text x="270" y="307">3</text><text x="340" y="307">4</text><text x="410" y="307">5</text><text x="480" y="307">6</text></g>  
<text x="270" y="333" text-anchor="middle">Quantity (deliveries)</text>  
<text x="66" y="24">Pay in dollars</text>  
</svg>

**Supply** is the whole pairing of each possible price with the number willing to sell. The **quantity supplied** is the count at one price. At $8 pay it is 3: Gia, Hal and Ivy, whose steps are at or *below* the price line.

```mermaid
flowchart TB
    P["One posted price"]
    subgraph D["Demand side"]
        A1["Each unit a buyer wants: willingness to pay"] --> A2["Sort highest first"] --> A3["Keep values at or above price"] --> A4["Count: quantity demanded"]
    end
    subgraph S["Supply side"]
        B1["Each unit a seller could offer: marginal cost"] --> B2["Sort lowest first"] --> B3["Keep costs at or below price"] --> B4["Count: quantity supplied"]
    end
    P --> A3
    P --> B3
```

#### Step 5: Find the person at the edge

- The **marginal buyer** is the last one in: of those who buy, the one with the *lowest* willingness to pay. At a $50 ticket price, that is **Dev** ($55).
- The **marginal seller** is the last one in on the other side: of those who sell, the one with the *highest* cost. At $8 pay, that is **Ivy** ($7).

"Marginal" means **at the edge**. Raise the ticket price from $50 to $56 and Dev drops out. Ben and Cleo pay more, but their yes does not change.

A small change does not always move anyone. From $50 to $53, the same three still buy, because no one's limit lies in that gap.

#### Steps belong to units, not people

One rider could offer a first, second and third delivery, each with its own marginal cost. She then gets three steps. This is your "one more trip" decision repeated, with every unit taking its own place in the sorted line. Buyers who want several units work the same way.

### Worked → Faded Practice + Misconception Repair

#### Worked example: sellers, from raw facts

An app posts $10 per delivery. Each rider can make one.

| Rider | Fuel for this trip | Value of time given up | Gear fee already paid, no refund |
| --- | --- | --- | --- |
| Mo | $2 | $9 | none |
| Nia | $3 | $3 | none |
| Oz | $1 | $7 | $5 |
| Pat | $4 | $9 | none |

1. **Add only the costs this delivery causes.** Mo $11, Nia $6, Oz $8, Pat $13. *Why:* Oz's $5 is a sunk cost. He has lost it whether he rides or not.
2. **Sort lowest first.** Nia $6, Oz $8, Mo $11, Pat $13. *Why:* this puts the most willing sellers at the front.
3. **Compare with $10.** Nia and Oz are at or below it. *Why:* the pay covers their marginal cost.
4. **Count.** Quantity supplied is 2.
5. **Find the edge.** Oz is the marginal seller. Mo is first outside and would join at $11.

Counting Oz's fee would give him a cost of $13 and a wrong count of 1.

#### Faded example: your turn on the buyer side

Museum-night tickets have a posted price of $15. The sorting is done for you.

| Buyer | Uma | Rae | Sol | Quin | Tam |
| --- | --- | --- | --- | --- | --- |
| Willingness to pay | $30 | $25 | $18 | $12 | $9 |

> [!question] Complete the last three steps
>
> 1. What is the quantity demanded?
> 2. Who is the marginal buyer?
> 3. In whole dollars, what is the lowest price that makes this buyer drop out?

> [!check]- Answer & Why
>
> 1. **3**, because Uma, Rae and Sol have limits at or above $15.
> 2. **Sol**, who has the lowest limit among those buying.
> 3. **$19.** At $18 Sol still buys under our tie rule. She leaves once the price exceeds her limit.

#### Misconception repair: "Demand is how badly people need it"

This reading leaves out the price. All six fans may want to go, yet the quantity demanded is 1 at $75 and 5 at $25. No single number is "the demand." Demand is the whole list of price and count pairs. Wanting matters only through what each person is willing to pay.

#### Misconception repair: "Supply is how much stock exists"

Six people already hold one ticket each. Selling means giving up the show, so each holder's marginal cost is what attending is worth to them.

| Holder | Vic | Wen | Xia | Yan | Zed | Bo |
| --- | --- | --- | --- | --- | --- | --- |
| Least they will accept | $35 | $40 | $55 | $65 | $90 | $120 |

Six tickets **exist**. At a posted price of $50, the quantity supplied is only **2** (Vic and Wen). The other four would rather keep theirs. For goods not yet made, such as tomorrow's deliveries, there is no pile of stock at all, but there is still supply.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Each person's own numbers stay the same. Why can a higher posted price never *raise* the quantity demanded, and never *lower* the quantity supplied?

> [!check]- Answer & Why  
> A higher price is a harder test for buyers: anyone who passes it would also have passed the lower one. So no new buyer appears, and some may leave.
>
> For sellers it is an easier test to meet: anyone whose cost was covered before is still covered. So no seller leaves, and some may join.
>
> The count stays the same if no one's number is crossed.

> [!question] 2. New case: several units per person  
> A platform posts $10 per dog walk. Lia's marginal costs for her first, second and third walks are $5, $8 and $12. Max's costs for his first and second walks are $6 and $14.
>
> Find the quantity supplied and the unit at the margin.

> [!check]- Answer & Why  
> Sort the **walks**, not the people: $5 (Lia 1st), $6 (Max 1st), $8 (Lia 2nd), $12 (Lia 3rd), $14 (Max 2nd).
>
> The quantity supplied is **3 walks**. The marginal unit is **Lia's second walk** at $8. Lia is the marginal seller, supplying 2 walks, and Max supplies 1. Counting 2 people would miss that each extra walk is its own decision.

> [!question] 3. Diagnose a policy claim  
> A city planner says: "There are 200 empty driveways, so the supply of daytime parking is 200. There are 900 commuters who need parking, so demand is 900. This is true at whatever price we post."
>
> What is wrong, and what information would you collect?

> [!check]- Answer & Why  
> The planner has counted driveways and commuters, not willing sellers and buyers at a price.
>
> Some owners may not accept a low payment for the bother of a stranger's car. Some commuters may take the bus instead of paying a high one.
>
> Collect each owner's least acceptable payment and each commuter's willingness to pay. Sort both lists, then read each count at the proposed price. The two counts need not be equal.

### Retention Anchors

**Core primitives**

- **Demand:** willingness to pay for each unit, ranked high to low.
- **Supply:** marginal cost of each unit, ranked low to high.
- **Marginal buyer or seller:** the one at the edge of saying yes at a given price.

**Cause and effect**

- Higher posted price → quantity demanded falls or stays the same.
- Higher posted price → quantity supplied rises or stays the same.
- A price change alters a count only when it crosses someone's number.

**Boundary conditions**

- Always state the price before stating a quantity demanded or supplied.
- Willingness to pay reflects means as well as wants, so it does not rank need or deservingness.
- Sunk costs stay out of marginal cost.
- A staircase shows who is *willing* at a price. By itself it does not show that every willing person finds a trading partner.

**One-line test:** *At this price, which units say yes, and which one is at the edge?*

## The Market-Clearing Price and What Moves It

## The Market-Clearing Price and What Moves It

### Advance Organizer

You have built two lists. **Demand** ranks buyers by *willingness to pay* (the most each would give up for one unit). **Supply** ranks units by *marginal cost* (the extra cost of providing one more). You have also found where two straight-line rules cross by setting their expressions equal.

This unit puts those tools together to answer one question: **when something in the world changes, which way do price and quantity go?**

| Already built | Added here | Next |
| --- | --- | --- |
| Demand and supply lines; crossing points | The price where the two sides match, the pressure when they don't, and what moves the lines | Scoring who gains |

> [!question] Entry Prediction  
> Many stalls at a Saturday market sell identical crates of tomatoes. Fuel gets dearer, so bringing **each** crate to market now costs growers $2 more.
>
> Once the market settles, does the price per crate rise by **more than $2**, **exactly $2**, or **less than $2**? Commit to an answer and a one-sentence reason.

> [!check]- Answer & Why  
> **Less than $2**, when buyers purchase fewer at higher prices and sellers offer more at higher prices. If the price rose by the full $2, growers would want to bring as many crates as before, but some buyers would no longer want one. Unsold crates would push the price back down. Worked Example B shows the numbers.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: an auction for tomatoes

Picture an auctioneer who calls out one price for all crates.

- At **$4**, buyers want 80 crates, but growers will bring only 40. Too many hands stay up, so she calls a higher price.
- At **$8**, growers will bring 80 crates, but buyers want only 40. Crates sit unsold, so she calls a lower price.
- At **$6**, buyers want 60 and growers bring 60. Neither side has a reason to push.

A real market usually has no auctioneer. Sellouts and leftovers send the same signals, often over several weeks, as growers decide how many crates to pick and haul.

#### Representational: the table

The demand rule is $Q_d = 120 - 10P$ and the supply rule is $Q_s = 10P$. Here $P$ is the price per crate, $Q_d$ is the number buyers want, and $Q_s$ is the number sellers offer.

| Price | Wanted $Q_d$ | Offered $Q_s$ | Gap | Pressure on price |
| --- | --- | --- | --- | --- |
| $4 | 80 | 40 | 40 too few | Up |
| $5 | 70 | 50 | 20 too few | Up |
| **$6** | **60** | **60** | **none** | **None** |
| $7 | 50 | 70 | 20 extra | Down |
| $8 | 40 | 80 | 40 extra | Down |

Three names for what you see:

- **Market-clearing price** (also called the *equilibrium* price): the price at which quantity wanted equals quantity offered. Here it is $6.
- **Shortage pressure:** more is wanted than offered, which pushes the price up.
- **Surplus pressure:** more is offered than wanted, which pushes the price down.

In this unit, the price is free to move, so these gaps are signals that change it. "Surplus" here means only *leftover units*. The next unit uses the same word differently.

```mermaid
flowchart TD
    A["Current price"] --> B{"Compare wanted with offered"}
    B -->|"Wanted is larger"| C["Shortage pressure"]
    B -->|"Offered is larger"| D["Surplus pressure"]
    B -->|"Equal"| E["Market clears: no push on price"]
    C --> F["Price is bid up"]
    D --> G["Price is cut"]
    F --> A
    G --> A
```

#### Abstract: the invariant rule

The market-clearing price $P^*$ solves

$$
Q_d(P^*) = Q_s(P^*)
$$

For our market:

$$
120 - 10P = 10P \;\Rightarrow\; P^* = 6, \quad Q^* = 60
$$

---

### First-Principles Mechanism & Misconceptions

#### Why the price moves

At $4, only 40 crates are offered. Reading the two lists at the 50th crate:

- The 50th buyer is willing to pay $7.
- The 50th crate costs $5 to provide.

That trade is not happening, yet **both sides would gain** at any price between $5 and $7. So the buyer has a reason to offer more than $4, and a grower has a reason to accept.

At $8, the logic runs in reverse. A grower with an unsold crate that would cost $5 to bring does better by asking $7 than by not selling.

At $6, the **marginal buyer and seller** (the last pair who trade) have a value and a cost of $6. The next buyer values a crate at slightly less than $6, while the next crate costs slightly more. No further trade benefits both.

#### Movement along versus shift

This is the distinction that does most of the work.

- **Movement along a curve:** the good's own price changes, and people respond using the *same* list of values or costs.
- **Shift of a curve:** something *other than this price* changes values or costs, so the list is rewritten. The quantity is different at **every** price.

Ask: **whose values or costs changed?**

| What changed | Curve that shifts | Price | Quantity |
| --- | --- | --- | --- |
| Buyers value the good more | Demand, rightward | Up | Up |
| Buyers value the good less | Demand, leftward | Down | Down |
| Sellers' costs fall | Supply, rightward | Down | Up |
| Sellers' costs rise | Supply, leftward | Up | Down |

"Rightward" means more units at each price. For supply, a cost increase moves the line *up* on the graph, which is the same as moving it *left*.

#### Worked Example A: buyers' values change

A popular recipe makes shoppers keener on tomatoes. Demand becomes $Q_d = 150 - 10P$.

1. **Who changed?** Buyers' values. Growers' costs did not. So demand shifts and supply stays.
2. **Check the old price.** At $6, buyers want 90 and growers offer 60. There is shortage pressure of 30 crates.
3. **Solve again.** $150 - 10P = 10P$, so $P = 7.50$ and $Q = 75$.
4. **Trace the response.** The higher price leads growers to offer 75 instead of 60. This is a movement *along* supply. It also trims the amount wanted from 90 to 75, a movement *along the new* demand line.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 390" role="img" aria-label="Demand shift (svg_diagram): demand moves right, price rises from 6 to 7.5 and quantity from 60 to 75" style="max-width:520px;width:100%;font-family:sans-serif">  
<title>Demand shift (svg_diagram)</title>  
<rect width="520" height="390" fill="`#ffffff`" />  
<text x="260" y="20" text-anchor="middle" font-size="14" fill="`#111111`">Demand shift (svg_diagram)</text>  
<path d="M60 32 V340 H490" stroke="`#111111`" stroke-width="1.5" fill="none" />  
<path d="M60 208 H240 V340 M60 175 H285 V340 M330 208 V340" stroke="`#888888`" stroke-dasharray="4 4" fill="none" />  
<line x1="60" y1="76" x2="420" y2="340" stroke="`#1f5fbf`" stroke-width="2.5" />  
<line x1="150" y1="76" x2="480" y2="318" stroke="`#1f5fbf`" stroke-width="2.5" stroke-dasharray="9 5" />  
<line x1="60" y1="340" x2="420" y2="76" stroke="`#b5521b`" stroke-width="2.5" />  
<line x1="240" y1="208" x2="330" y2="208" stroke="`#b00020`" stroke-width="5" />  
<path d="M125 120 H200 M192 115 L202 120 L192 125" stroke="`#111111`" stroke-width="1.5" fill="none" />  
<circle cx="240" cy="208" r="4.5" fill="`#111111`" />  
<circle cx="285" cy="175" r="4.5" fill="`#111111`" />  
<g font-size="12" fill="`#111111`">  
<text x="66" y="68">D1 before</text>  
<text x="154" y="68">D2 after</text>  
<text x="426" y="74">Supply</text>  
<text x="196" y="202">E1</text>  
<text x="285" y="162" text-anchor="middle">E2</text>  
<text x="342" y="205">gap of 30 at old price</text>  
<text x="52" y="212" text-anchor="end">6</text>  
<text x="52" y="179" text-anchor="end">7.5</text>  
<text x="240" y="356" text-anchor="middle">60</text>  
<text x="285" y="356" text-anchor="middle">75</text>  
<text x="330" y="356" text-anchor="middle">90</text>  
<text x="275" y="380" text-anchor="middle">Crates per Saturday</text>  
<text x="18" y="190" text-anchor="middle" transform="rotate(-90 18 190)">Price per crate</text>  
</g>  
</svg>

*The demand line moves from D1 to D2. The market then travels up the unchanged supply line from E1 to E2.*

#### Worked Example B: sellers' costs change

Now return to the original demand and add $2 to the cost of every crate.

1. **Who changed?** Growers' costs, so supply shifts. Shoppers value tomatoes as before.
2. **Rewrite supply.** Each quantity now needs a price $2 higher: $Q_s = 10(P - 2) = 10P - 20$.
3. **Check the old price.** At $6, buyers want 60 and growers offer 40. There is shortage pressure of 20.
4. **Solve.** $120 - 10P = 10P - 20$, so $P = 7$ and $Q = 50$.

Costs rose by $2, but the price rose by only **$1**. The other $1 comes out of what growers keep per crate after the added cost. The one-half split is specific to these lines: in general it depends on their slopes.

> [!question] Faded Example: finish the reasoning  
> Start again from the original market. A new tool **lowers** the cost of every crate by $2.
>
> **Step 1 (done):** Growers' costs changed, so supply shifts to $Q_s = 10P + 20$.
>
> **Step 2:** What pressure exists at the old price of $6?
>
> **Step 3:** Find the new price and quantity.
>
> **Step 4:** Which side shifted, and which side only moved along its line?

> [!check]- Answer & Why  
> **Step 2:** Growers offer 80 and buyers want 60, so there is surplus pressure of 20. Crates that are now cheaper to provide are worth selling even at a somewhat lower price.
>
> **Step 3:** $120 - 10P = 10P + 20$ gives $P = 5$ and $Q = 70$.
>
> **Step 4:** Supply shifted. Buyers moved along their unchanged demand line, buying 70 instead of 60 *because* the price fell.

#### Misconception 1: "A higher price shifts the demand curve"

> [!question] Predict  
> In Worked Example B, the price rose from $6 to $7 and fewer crates sold. Did demand fall?

> [!check]- Answer & Why  
> **No.** The demand rule is still $120 - 10P$. No shopper's willingness to pay changed.

**Refute.** The demand line already answers "how many would be wanted at $7?" The answer is 50. Moving from the $6 row to the $7 row reads a different entry from the same list. It does not rewrite the list.

**Repair.** Say "**quantity demanded** fell" for a movement along the line. Keep "**demand** fell" for a shift. A useful causal order is: *outside change → one curve shifts → price adjusts → the other side moves along its curve.*

**Boundary.** If a price rise makes people *expect* even higher prices next week, they may value buying today more. Demand for today can then shift. The cause is the changed expectation, which alters willingness to pay.

#### Misconception 2: "Competitive sellers can charge whatever they choose"

A **competitive market** here means many sellers offer the same thing, none is large enough to set the going price, and buyers can easily compare them.

> [!question] Predict  
> Every other stall charges $6. One stall asks $8 for an identical crate. What happens? What if *all* stalls agree to ask $8?

> [!check]- Answer & Why  
> The lone $8 stall loses its buyers to neighbors charging $6. If all ask $8, sellers offer 80 crates but buyers want 40. A seller left with stock, whose cost is below the price, gains by undercutting the others, so the agreement tends to break.

**Refute.** A seller can write any number on a sign, but cannot make anyone buy.

**Repair.** Competition limits the price through two choices: buyers can go elsewhere, and rival sellers can undercut.

**Boundary.** This conclusion weakens when there are few sellers, the goods differ, comparing is costly, sellers can enforce an agreement, or buyers cannot judge quality. The match-up model should not be assumed to fix problems caused by hidden information.

---

### Contrasting Cases

A delivery app connects many customers with many riders. To keep it simple, assume the fee moves freely and goes entirely to the rider. Customers are the buyers and riders are the sellers.

| Case | Whose values or costs changed? | What shifts | Fee | Deliveries |
| --- | --- | --- | --- | --- |
| **A.** Exam week: more students want dinner delivered | Customers' values | Demand, right | Up | Up |
| **B.** School break: many students become riders | The set of people willing to ride grows | Supply, right | Down | Up |
| **C.** Fuel gets dearer | Riders' costs | Supply, left | Up | Down |
| **Non-example.** The app raises the fee; nothing else changes | Nobody's | **Neither curve** | Higher by the app's choice | Down, with more riders waiting |

- **A versus B:** deliveries rise in both, but the fee moves in opposite directions. Quantity alone cannot tell you which curve shifted.
- **A versus the non-example:** both show a higher fee. In A, customers want more deliveries at every fee. In the non-example, they order fewer because the fee is higher, while more riders seek work. That is surplus pressure.
- **A second-order effect:** in A, the higher fee draws more riders online. This is movement along supply, not a supply shift.

**When both curves shift.** If A and B happen together, deliveries rise for certain. The fee could rise, fall, or stay the same, depending on which shift is stronger.

---

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Without using the words "shortage" or "the model says," explain why $4 cannot last in the tomato market when the price is free to move.

> [!check]- Answer & Why  
> At $4, buyers want 80 crates and growers offer 40. Some buyers who go without value a crate above what it would cost a grower to provide one more. Both gain by trading at a higher price, so buyers offer more and growers ask more. A full answer names **who** acts and **why it benefits them**.

> [!question] 2. Discrimination  
> For each, name the curve that shifts, or say "movement along."
>
> 1. Frost destroys part of a coffee crop.
> 2. A theater cuts its ticket price and more people attend.
> 3. A widely believed study says coffee improves memory (coffee market).
> 4. Bakers get cheaper-to-run ovens (bread market).

> [!check]- Answer & Why
>
> 1. **Supply left.** Fewer units are available at each price.
> 2. **Movement along demand.** Only the ticket's own price changed for buyers.
> 3. **Demand right.** Buyers' values rose.
> 4. **Supply right.** The cost of providing bread fell.

> [!question] 3. Novel transfer: a labor market  
> Many cafés hire baristas of similar skill, and wages move freely. A new employer in town offers attractive jobs that many baristas could take.
>
> 1. What happens to the café wage and the number of baristas employed?
> 2. At the same time, a tourism boom makes cafés want more baristas. What can you now say for certain?

> [!check]- Answer & Why  
> Here **workers are sellers** of labor and cafés are buyers.
>
> 1. Working at a café now has a higher opportunity cost. Labor supply shifts left, so the wage rises and café employment falls.
> 2. Labor demand also shifts right. Both changes push the **wage up**. Employment is **uncertain**: the supply shift lowers it and the demand shift raises it.

> [!question] 4. Spiral link: lines and margins  
> A market has $Q_d = 90 - 5P$ and $Q_s = 10P - 30$.
>
> 1. Find the market-clearing price and quantity.
> 2. What are the marginal buyer's willingness to pay and the marginal seller's cost?
> 3. What pressure exists at a price of $10?

> [!check]- Answer & Why
>
> 1. $90 - 5P = 10P - 30$ gives $P = 8$ and $Q = 50$.
> 2. Both are **$8**, because the 50th unit sits where the demand and supply lists meet.
> 3. Buyers want 40 and sellers offer 70. Surplus pressure of 30 pushes the price down.

---

### Retention Anchors

**Primitives**

- **Market-clearing price:** quantity wanted equals quantity offered.
- **Shortage pressure:** wanted exceeds offered, pushing a free price up.
- **Surplus pressure:** offered exceeds wanted, pushing a free price down.
- **Movement versus shift:** own price moves you along a line; other changes to values or costs move the line.

**Causal edges**

- Values up → demand right → price up, quantity up.
- Costs up → supply left → price up, quantity down.
- One curve shifts → price adjusts → the other side moves along its curve.
- Both curves shift → one of price or quantity may be uncertain without sizes.

**Refuted misconceptions**

- ✗ "A higher price shifts demand." ✓ It changes the quantity demanded along the same line.
- ✗ "Competitive sellers charge what they like." ✓ Buyers can leave and rivals can undercut.

**One question to carry forward:** *Whose values or costs changed?*

## Surplus: Scoring Who Gains

## Surplus: Scoring Who Gains

### Advance Organizer

**Where you are:** Chapter 1, on incentives, margins and mutual gains. You know that trade can help both sides, and you can find the price where buyers and sellers match.

**Two quick refreshers:**

- **Money as areas:** a price times a quantity can be drawn as a rectangle, so a shaded region on a price-quantity plot stands for money.
- **Market-clearing price:** the price at which the number buyers want equals the number sellers offer.

**The problem this solves:** an app announces a new pricing rule and calls it "good for the market." Good for whom, by how much, and did a worthwhile trade get lost?

> [!question] Entry Prediction  
> A household would pay up to $60 for a home cleaning. A cleaner would do the job for as little as $20. App A sets the price at $30, and App B sets it at $50. The cleaning happens either way.
>
> Which app creates more gain for the two people *combined*?

> [!check]- Answer & Why  
> **Neither. Both create $40.**
>
> - App A: the household gains 60 − 30 = 30, and the cleaner gains 30 − 20 = 10.
> - App B: the household gains 60 − 50 = 10, and the cleaner gains 50 − 20 = 30.
>
> The price moves money from one person to the other. The combined gain depends on what the job is worth to the household and what it costs the cleaner.

### Concrete-to-Abstract Model

#### 1. Concrete: a cleaning app

Five households and five cleaners are ranked below. A cleaner's "least" is their marginal cost: what doing that job makes them give up.

| Rank | Household will pay at most | Cleaner will accept at least |
| --- | --- | --- |
| 1 | $60 | $20 |
| 2 | $48 | $24 |
| 3 | $34 | $30 |
| 4 | $28 | $40 |
| 5 | $20 | $46 |

At a price of $32, three households want a cleaning and three cleaners offer one. Now score each booking.

- **Consumer surplus** is the buyers' gain: the most each would pay, minus what they actually pay, added up.
- **Producer surplus** is the sellers' gain: what each receives, minus the least they would accept, added up.
- **Total surplus** is all the gains added together.

(Last unit, "surplus pressure" meant unsold goods pushing a price down. Here, **surplus means gain**.)

| Booking | Household gain | Cleaner gain | Together |
| --- | --- | --- | --- |
| 1 | 60 − 32 = 28 | 32 − 20 = 12 | 40 |
| 2 | 48 − 32 = 16 | 32 − 24 = 8 | 24 |
| 3 | 34 − 32 = 2 | 32 − 30 = 2 | 4 |
| **Total ($)** | **46** | **22** | **68** |

Should a fourth booking happen? Household 4 values it at $28, but cleaner 4 needs $40. Forcing it would *subtract* $12 from the total.

#### 2. Picture: the gains are areas

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 395" width="100%" role="img" aria-label="Cleaning app gains shown as shaded areas (svg_diagram)" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Cleaning app gains shown as shaded areas (svg_diagram)</title>  
<g fill="`#2563eb`" fill-opacity="0.28">  
<rect x="70" y="70" width="100" height="126" />  
<rect x="170" y="124" width="100" height="72" />  
<rect x="270" y="187" width="100" height="9" />  
</g>  
<g fill="`#ea580c`" fill-opacity="0.28">  
<rect x="70" y="196" width="100" height="54" />  
<rect x="170" y="196" width="100" height="36" />  
<rect x="270" y="196" width="100" height="9" />  
</g>  
<path d="M70 25 V340 H570" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M70 70 H170 V124 H270 V187 H370 V214 H470 V250 H570" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<path d="M70 250 H170 V232 H270 V205 H370 V160 H470 V133 H570" fill="none" stroke="`#ea580c`" stroke-width="3" />  
<line x1="70" y1="196" x2="570" y2="196" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 4" />  
<text x="578" y="200">price 32</text>  
<g text-anchor="middle" font-weight="bold">  
<text x="120" y="138">28</text>  
<text x="220" y="165">16</text>  
<text x="320" y="180">2</text>  
<text x="120" y="228">12</text>  
<text x="220" y="219">8</text>  
<text x="320" y="221">2</text>  
</g>  
<g text-anchor="end">  
<text x="62" y="74">60</text>  
<text x="62" y="164">40</text>  
<text x="62" y="254">20</text>  
<text x="62" y="344">0</text>  
</g>  
<g text-anchor="middle">  
<text x="120" y="360">1</text>  
<text x="220" y="360">2</text>  
<text x="320" y="360">3</text>  
<text x="420" y="360">4</text>  
<text x="520" y="360">5</text>  
<text x="320" y="385">booking (ranked)</text>  
</g>  
<text x="30" y="18">dollars</text>  
<line x1="330" y1="35" x2="360" y2="35" stroke="`#2563eb`" stroke-width="3" />  
<text x="368" y="39">most a household will pay</text>  
<line x1="330" y1="57" x2="360" y2="57" stroke="`#ea580c`" stroke-width="3" />  
<text x="368" y="61">least a cleaner will accept</text>  
</svg>

Blue is consumer surplus, orange is producer surplus, and all the shading together is total surplus. Slide the price line a little up or down while keeping the same three bookings: one color grows, the other shrinks, and the outer edges stay put.

#### 3. Abstract: the invariant

For one completed trade, the price cancels out:

$$
(\text{most buyer pays} - \text{price}) + (\text{price} - \text{least seller accepts}) = \text{most buyer pays} - \text{least seller accepts}
$$

A market outcome is **efficient** when total surplus is as large as it can be. That means every trade worth at least its cost happens, and no trade costing more than it is worth happens.

```mermaid
flowchart TD
    A["A price or rule changes"] --> B{"Do the same people still trade?"}
    B -->|"Yes"| C["Money may move between them, total is unchanged"]
    B -->|"No"| D["Total may change"]
    D --> E["For each trade gained or lost, compare buyer value with seller cost"]
    C --> F["Ask separately who got how much"]
    E --> F
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a tutoring app

With many buyers and sellers, the small steps can be drawn as straight lines. $Q$ is hours booked per day and $P$ is dollars per hour.

- Buyers: $P = 60 - 2Q$ (the most someone will pay for that hour)
- Tutors: $P = 12 + Q$ (the least someone will accept for that hour)

**Step 1. Find the crossing.** *Why:* it tells you which hours happen.

$$
60 - 2Q = 12 + Q \;\Rightarrow\; Q = 16,\quad P = 28
$$

**Step 2. Consumer surplus.** *Why:* it is the area below the buyers' line and above the price. That is a triangle, half of a rectangle.

$$
\tfrac12 \times 16 \times (60 - 28) = 256
$$

**Step 3. Producer surplus.** *Why:* it is the area above the tutors' line and below the price.

$$
\tfrac12 \times 16 \times (28 - 12) = 128
$$

**Step 4. Total.** 256 + 128 = **$384 per day**.

**Step 5. Look for trades left undone.** *Why:* this is the efficiency test. Hour 17 is worth 26 to a buyer but costs a tutor 29, so it should not happen. No worthwhile trade remains.

**Step 6. Change the rule.** The app now allows only 10 hours, filled by the buyers who value them most and the lowest-cost tutors. At hour 10, value is 40 and cost is 22, a gap of 18. That gap shrinks to zero at hour 16, so the lost triangle is:

$$
\tfrac12 \times (16 - 10) \times 18 = 54
$$

Total surplus falls from $384 to $330. The $54 is gain that **nobody** receives.

#### Faded example: your turn

> [!question] Weekend photo shoots  
> Buyers follow $P = 90 - Q$, and photographers follow $P = 30 + 2Q$. Step 1 is done for you: the lines cross at $Q = 20$, $P = 70$.
>
> 1. Find consumer, producer and total surplus.
> 2. If only 12 shoots happen (highest-value buyers, lowest-cost photographers), how much gain is left undone?

> [!check]- Answer & Why
>
> 1. Consumer surplus: ½ × 20 × (90 − 70) = **200**. Producer surplus: ½ × 20 × (70 − 30) = **400**. Total: **$600**. Each triangle uses the distance from its own starting price to the price paid.
> 2. At shoot 12, value is 90 − 12 = 78 and cost is 30 + 24 = 54, a gap of 24. Lost gain is ½ × (20 − 12) × 24 = **$96**, leaving $504. Only the shoots that disappear create the loss.

#### Misconception repair: "Efficient means fair or equal"

Return to the cleaning app and compare three arrangements.

| Arrangement | Households | Cleaners | App | Total | Efficient? |
| --- | --- | --- | --- | --- | --- |
| One price of $32, three bookings | 46 | 22 | 0 | 68 | Yes |
| App charges each household its maximum, pays each cleaner their minimum, three bookings | 0 | 0 | 68 | 68 | Yes |
| Only booking 1 happens, at $40 | 20 | 20 | 0 | 40 | No |

- **Efficient can be very unequal.** In row two, the app takes every dollar of gain, yet no worthwhile trade is missing. The app is a person or firm too, so its gain counts in the total.
- **Equal can be inefficient.** Row three splits the gain evenly but throws away $28.
- **Fairness is a separate question.** Surplus measures the *size* of the gains. Judging the *split* requires a view about who deserves what.
- **Willingness to pay is not the same as need.** Household 5 may offer only $20 because it has little money. Total surplus counts dollars and does not ask whose they are.

This also sharpens "one side's gain is the other's loss." That is true of a price change **when the same trades happen**. It is false of trading itself, which created the $68 in the first place.

### Exit Check (Production & Transfer)

> [!question] A limit on rides  
> In a town, riders' willingness to pay for motorbike-taxi trips follows $P = 50 - Q$, and drivers' costs follow $P = 10 + Q$, where $Q$ is rides per hour.
>
> A new licence rule allows only 12 rides per hour. The fare becomes $38. The 12 riders who value a ride most are served by the 12 lowest-cost drivers.
>
> 1. Find consumer, producer and total surplus before and after the rule.
> 2. A drivers' group says, "We earn more now, so the rule is good for the market." Diagnose that claim.
> 3. Explain why the fare cancels out of each ride's total gain, yet this rule still changes total surplus.

> [!check]- Answer & Why  
> **1.** Before the rule, the lines cross at 20 rides and a $30 fare.
>
| Dollars per hour | Consumer | Producer | Total |
| --- | --- | --- | --- |
| Before | 200 | 200 | 400 |
| After | 72 | 264 | 336 |
>
> After the rule, consumer surplus is ½ × 12 × (50 − 38) = 72. The cost of ride 12 is 22, so producer surplus is a rectangle, 12 × (38 − 22) = 192, plus a triangle, ½ × 12 × (22 − 10) = 72. That gives 264.
>
> **2.** The group is right that drivers' combined gain rose by $64. But riders lost $128, so total surplus fell by $64. Rides 13 to 20 were worth at least their cost and no longer happen. A rule can reward one side while shrinking the total, which gives that side a reason to support it. The gain is also a group total: a driver who no longer gets rides is not better off.
>
> **3.** On a completed ride, the rider's payment is the driver's receipt, so it cancels. A ride that never happens has no gain to split. The rule changes *how many* rides occur, so it changes the total. The higher fare also shifts money from riders to drivers on the 12 rides that remain.
>
> **Limit of this verdict:** the two lines count only riders and drivers. If extra rides harmed bystanders, for example through congestion, that cost would have to be counted before calling 20 rides efficient.

### Retention Anchors

**Core primitives**

- **Consumer surplus:** willingness to pay minus price paid, added over completed purchases.
- **Producer surplus:** price received minus marginal cost, added over completed sales. It is not take-home profit, because costs already sunk are not subtracted.
- **Total surplus:** all gains to everyone counted, including any middleman.

**Causal edges**

- Price changes, same trades → the split changes, the total does not.
- A worthwhile trade is blocked → total surplus falls.
- A trade costing more than it is worth is forced → total surplus also falls.

**Boundary conditions**

- Efficient does not mean fair, equal or good for every person.
- The crossing point is efficient only if the two lines capture the real benefits and costs. Harm to outsiders, or buyers misled about what they are getting, can break that conclusion.

**Three-question diagnosis:** Which trades happen? Who gets how much? Is any worthwhile trade left undone?

**Next:** a city limits the rent on flats, and you will use this scorecard to ask who actually gains.

## Chapter 1 Synthesis: Incentives, Margins, and Mutual Gains

The chapter follows one thread: **people compare what a choice brings with what it takes, and prices and rules change that comparison.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Scarcity: not enough for every use"] --> B["Trade-off: choosing one thing gives up another"]
    B --> C["Opportunity cost: best option given up"]
    C --> D["The bar: money paid out + opportunity cost"]
    I["Incentives: rewards and penalties"] --> E["Marginal test: does the next step's benefit cover its cost?"]
    D --> E
    X["Sunk cost"] -. "leave out" .-> E

    E --> F["Buyer's willingness to pay"]
    E --> G["Seller's willingness to accept"]
    F --> H["Gain from trade when B is above S"]
    G --> H

    F --> J["Demand: buyers ranked high to low"]
    G --> K["Supply: marginal costs ranked low to high"]
    Z["Values or costs change"] -->|"shifts demand"| J
    Z -->|"shifts supply"| K

    J --> L["Market-clearing price"]
    K --> L
    L --> M["Which trades happen"]
    H --> M
    M --> N["Surplus: who gains, how much, what is left undone"]
    L -->|"price acts as an incentive"| O["Who changes behavior next?"]
    O --> I
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A:** Money cost **B:** Opportunity cost | Counting what is paid out | Asking what else the time, space or item could have done | Calling something "free" because no cash changes hands |
| **A:** Marginal **B:** Average | Deciding whether to take one more step | Summarizing how the whole set went | Doing a losing trip because the day's average looks good |
| **A:** Marginal cost **B:** Sunk cost | The cost can still be avoided | It is paid and cannot be recovered | Continuing "to get your money's worth" |
| **A:** First-order effect **B:** Second-order effect | Holding old behavior fixed | Adding how people respond | Assuming nobody reacts, or that reactions always backfire |
| **A:** Movement along a line **B:** Shift of a line | The good's own price changes | Values or costs change for another reason | Saying "a higher price reduced demand" |
| **A:** Scarcity **B:** Shortage | There is not enough for every use | At this price, more is wanted than offered | Thinking a market-clearing price removes scarcity |
| **A:** Change in the split **B:** Change in total surplus | Price changes but the same people trade | Which trades happen changes | Counting one side's gain as a gain to everyone |
| **A:** Producer surplus **B:** Profit | Comparing price with marginal cost | All costs, including sunk ones, must be subtracted to judge take-home results | Reading surplus as money in the seller's pocket |
| **A:** Efficient **B:** Fair | Asking whether worthwhile trades are left undone | Asking who *should* get the gains | Treating a large total as proof of a good outcome for all |

### Interleaved Practice Set

Decide which idea applies before you calculate. All amounts are in the same currency.

> [!question] 1. Two more trips  
> Ana paid 150 to rent a bike for today, with no refund. She has done 8 trips. Completing trip 10 pays a bonus of 200. Each trip pays a fare of 80 and uses 25 of fuel. She values the time for trip 9 at 60, trip 10 at 70 and trip 11 at 80. Assume she can certainly finish any trip she starts.
>
> Her friend says: "Trip 9 loses money, so stop now." Ana says: "I must keep riding until I earn back the rental."
>
> How many more trips should she do, and what is wrong with each argument?

> [!check]- Answer & Why  
> **Two more trips, then stop.**
>
> - Trip 9 alone: 80 − 25 − 60 = **−5**.
> - Trips 9 and 10 together: benefits are 80 + 80 + 200 = 360. Costs are 85 + 95 = 180. The stretch gains **180**.
> - Trip 11: 80 − 25 − 80 = **−25**, so stop.
>
> The friend tests one step when a lump payment lies just ahead, so the whole stretch must be tested. Ana is counting a sunk cost. The 150 is gone whether she rides or not.

> [!question] 2. Same number of sales, same result?  
> Four buyers, each wanting one item, would pay up to 90, 70, 50 and 30. Four sellers, each with one item, have marginal costs of 20, 40, 60 and 80.
>
> (a) At a price of 55, what is total surplus?  
> (b) An organizer forces the price down to 45. Someone says: "Still two sales, so total surplus is unchanged." Are they right?  
> (c) Would forcing a third sale help?

> [!check]- Answer & Why  
> **(a)** Two buyers and two sellers say yes. Consumer surplus is 35 + 15 = 50. Producer surplus is 35 + 15 = 50. **Total = 100.**
>
> **(b) Only if the same buyers get the items.** At 45, three buyers want to buy but only two sellers offer, which is a shortage.
>
> - If the 90 and 70 buyers get them, total surplus stays 100, but more of it goes to buyers.
> - If the 90 buyer misses out and the 50 buyer gets one, total surplus is (70 − 20) + (50 − 40) = **60**.
>
> The number of sales is not enough. You also need to know *who* trades.
>
> **(c) No.** Matching the 50 buyer with the 60 seller adds 50 − 60 = −10.

> [!question] 3. A rainy evening  
> Heavy rain arrives. More people want motorcycle rides, and riding becomes more unpleasant and risky for riders. Fares are free to move. A friend predicts: "Fares rise, the higher fare cuts demand, so fares fall back to where they were."
>
> What can you say about the fare and the number of rides? Where does the friend go wrong?

> [!check]- Answer & Why  
> Demand shifts right because values changed. Supply shifts left because costs changed. **The fare rises. The number of rides could rise, fall or stay the same**, depending on the sizes of the two shifts.
>
> The friend confuses a movement with a shift. A higher fare reduces the *quantity demanded* along the new demand line. It does not move demand back. While the rain lasts, the reasons for the higher fare remain.

> [!question] 4. The "free" ticket  
> Ben won a concert ticket. Going is worth 1,000 to him. Carla would pay up to 1,800 for it and offers 1,500. Ben says: "I'll go, since it cost me nothing."
>
> (a) What does going actually cost him? (b) Who gains what if he sells? (c) What happens to these gains under an enforced ban on resale?

> [!check]- Answer & Why  
> **(a) 1,500**, the best option he gives up. Since going is worth only 1,000 to him, selling is better, assuming he has no other reason to attend.
>
> **(b)** Ben gains 1,500 − 1,000 = 500. Carla gains 1,800 − 1,500 = 300. The total is **800**, which equals 1,800 − 1,000.
>
> **(c)** The trade is blocked and the 800 gain is lost. This scorecard counts only Ben and Carla. A full judgment would ask whether the ban protects someone else or serves another goal.

### Novel Transfer Challenge

> [!question] The New Year's Eve shift swap  
> A hospital lets nurses pay each other to swap the New Year's Eve shift. Each swap moves one shift.
>
| Rostered on, would pay to get off | Rostered off, least they'd accept to cover |
| --- | --- |
| Dina: 3,000 | Gio: 800 |
| Eli: 2,000 | Hana: 1,500 |
| Fe: 900 | Ivan: 2,500 |
>
> (a) Find a market-clearing payment, the number of swaps and the total surplus.  
> (b) A manager caps the payment at 1,000 "so it's fair". What changes?  
> (c) With no cap, a big street party is announced, so everyone values a free evening more. What happens to the payment and the number of swaps?  
> (d) Who might change behavior next year, and what could make "they agreed to swap" a poor sign that value was created?

> [!check]- Answer & Why  
> **(a)** A payment of **1,700** works, as does any payment above 1,500 and below 2,000. Dina and Eli pay, and Gio and Hana cover, giving **two swaps**. Total surplus is (3,000 + 2,000) − (800 + 1,500) = **2,700**.
>
> **(b)** Dina and Eli want swaps, but only Gio will cover. There is a shortage and **one swap**. Total surplus is 2,200 if Dina gets it and 1,200 if Eli does. Either way it is below 2,700. The cap may still reflect a view about fairness, but it has a cost: a worthwhile swap is lost.
>
> **(c)** Demand for getting off shifts right. Supply of cover shifts left. **The payment rises, while the number of swaps is uncertain.**
>
> **(d)** Some nurses who don't mind working the holiday might try harder to be rostered *off* so they can be paid to cover. Others might ask for leave less often, expecting to buy a swap. These are possibilities to check, not certainties.
>
> The gain becomes doubtful if a senior nurse pressures a junior one to accept, if nurses don't know what the shift involves, or if covering leaves someone so tired that patients are put at risk.

**Before moving on,** try asking these of any new case: *What is given up? What does the next step add? Whose values or costs changed? Who trades, who gains, and who responds next?*


# Price Controls and the Chain of Responses

## The Rent Cap: Who Gets the Flat?

## The Rent Cap: Who Gets the Flat?

### Advance Organizer

**Where you are:** Chapter 2 of 9, *Price Controls and the Chain of Responses*.

**Refresher:** The **market-clearing price** is the price at which the number of units wanted equals the number offered. A shift in demand or supply moves it.

**What is new:** A law can now stop the price from reaching that level. In *Four Markets That Surprise Us*, you practised looking past what happens first to how people respond. Here you turn that habit into a count.

**The problem you will be able to solve:** A city announces a limit on rents. Does it change anything? If it does, how many flats (apartments) get rented, and how many households want one but cannot get it?

> [!question] Entry Prediction  
> In a small town, flats rent for $800 a month and 60 are rented. The council bans any rent above $600.
>
> 1. Will the number of flats rented go up, stay at 60, or go down?
> 2. If the limit were $1,000 instead, what would the rent be?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why  
> In the town below, (1) the number **goes down** to 40, because some owners no longer find it worth renting out at $600. Meanwhile, more households want a flat. (2) The rent **stays at $800**. A limit of $1,000 forbids nothing that was happening.

### Intuition to Formalism (Concreteness Fading)

#### 1. The concrete town

Assume every flat is identical. Each household has a **willingness to pay**, the most it would pay per month. Each owner has a **marginal cost** of letting one flat: upkeep, hassle, and what they give up by not using it themselves.

Counting who is willing at each rent gives this table:

| Rent per month | Flats wanted | Flats offered |
| --- | --- | --- |
| $500 | 105 | 30 |
| **$600** | **90** | **40** |
| $700 | 75 | 50 |
| **$800** | **60** | **60** |
| $900 | 45 | 70 |
| $1,000 | 30 | 80 |

With no law, the rent settles at $800, where 60 are wanted and 60 are offered.

#### 2. Worked example: cap the rent at $600

| Step | Action | Result | Why this step |
| --- | --- | --- | --- |
| 1 | Compare the limit with the market rent | $600 is below $800 | Only a limit below $800 forbids the current rent |
| 2 | Count flats wanted at $600 | 90 | 30 more households now find a flat worth it |
| 3 | Count flats offered at $600 | 40 | 20 owners have costs above $600 and drop out |
| 4 | Find flats actually rented | 40 | A rental needs both a willing renter and a willing owner, so the smaller count wins |
| 5 | Subtract offered from wanted | 90 − 40 = 50 | These households want a flat at this rent and cannot get one |

The gap of 50 has two sources: **30 extra households wanting** flats and **20 fewer flats offered**.

#### 3. See the people in the gap

In the picture below, the **capped-rent flat** has **only one key**. The **eligible applicants** (households willing and able to pay the capped rent) far outnumber it, and **most go without**.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![A single key is held at the open door of a flat while a long line of applicants stretches back into the distance; most will not get this flat.](Attachments/ch02_it01_v1.jpg)
*One key, many willing renters: the cap lowers the rent but creates no extra flat.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

The scene zooms in on one flat. The town has 40 such flats and 90 households wanting them. "Going without" means without a capped flat, not necessarily without any home. The picture also does not say that the person at the front gets the key. The cap alone does not settle who does.

#### 4. The same facts as a diagram

**Figure: A rent cap on the demand and supply picture (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 420" width="100%" role="img" aria-label="Demand slopes down and supply slopes up, crossing at rent 800 and 60 flats. A cap at 600 leaves 40 offered and 90 wanted. A cap at 900 lies above the crossing and changes nothing.">   
<title>Rent cap on demand and supply (svg_diagram)</title>   
<rect x="0" y="0" width="640" height="420" fill="`#ffffff`" />   
<g stroke="#222" stroke-width="1.5"><line x1="70" y1="360" x2="610" y2="360" /><line x1="70" y1="360" x2="70" y2="30" /></g>   
<line x1="205" y1="60" x2="542.5" y2="310" stroke="`#1f5fbf`" stroke-width="3" />   
<line x1="205" y1="310" x2="430" y2="60" stroke="`#b85c00`" stroke-width="3" />   
<line x1="70" y1="260" x2="590" y2="260" stroke="`#b00020`" stroke-width="3" />   
<line x1="70" y1="110" x2="590" y2="110" stroke="#666" stroke-width="2" stroke-dasharray="8 6" />   
<g stroke="#888" stroke-width="1" stroke-dasharray="3 4"><line x1="250" y1="260" x2="250" y2="360" /><line x1="340" y1="160" x2="340" y2="360" /><line x1="475" y1="260" x2="475" y2="360" /><line x1="70" y1="160" x2="340" y2="160" /></g>   
<g fill="#222"><circle cx="340" cy="160" r="5" /><circle cx="250" cy="260" r="5" /><circle cx="475" cy="260" r="5" /></g>   
<path d="M250 272 L250 280 L475 280 L475 272" fill="none" stroke="`#b00020`" stroke-width="2" />   
<g font-family="sans-serif" font-size="14" fill="#222">   
<text x="362" y="300" text-anchor="middle" fill="`#b00020`">shortage: 90 − 40 = 50</text>   
<text x="590" y="250" text-anchor="end" fill="`#b00020`">cap $600: binds</text>   
<text x="590" y="101" text-anchor="end" fill="#555">cap $900: does nothing</text>   
<text x="548" y="328" fill="`#1f5fbf`">wanted</text>   
<text x="436" y="58" fill="`#b85c00`">offered</text>   
<text x="352" y="164">market: $800, 60</text>   
<text x="62" y="265" text-anchor="end">$600</text>   
<text x="62" y="165" text-anchor="end">$800</text>   
<text x="62" y="115" text-anchor="end">$900</text>   
<text x="62" y="364" text-anchor="end">$400</text>   
<text x="250" y="378" text-anchor="middle">40</text>   
<text x="340" y="378" text-anchor="middle">60</text>   
<text x="475" y="378" text-anchor="middle">90</text>   
<text x="340" y="405" text-anchor="middle">Number of flats</text>   
<text x="20" y="25">Rent per month (axis starts at $400)</text>   
</g>   
</svg>

#### 5. The abstract rule

- A **price ceiling** is a legal maximum price. Here it is written $\bar P$.
- A ceiling is **binding** if it is *below* the market-clearing price $P^*$. It is **non-binding** if it is at or above $P^*$.
- A **shortage** is the amount by which quantity wanted, $Q_d$, exceeds quantity offered, $Q_s$, at the going price.

$$
\text{price charged} = \text{the smaller of } P^* \text{ and } \bar P
$$

$$
\text{shortage under a binding ceiling} = Q_d(\bar P) - Q_s(\bar P)
$$

Here $Q_d(\bar P)$ means "quantity wanted when the price is $\bar P$." The town's table follows $Q_d = 180 - 0.15P$ and $Q_s = 0.1P - 20$. At $P = 600$, that gives $90 - 40 = 50$.

### First-Principles Mechanism & Misconceptions

#### Why the gap stays

Without a law, a gap like this removes itself:

**households cannot find flats → some offer more → rent rises → fewer want one and more are offered → gap closes**

A binding ceiling blocks the second arrow from reaching the third: offering more is illegal. The pressure remains, but the rent cannot move.

Notice also that the cap **shifts neither curve**. Households' willingness to pay and owners' costs are unchanged. The town moves *along* both curves to a different price.

#### Misconception 1: "A cap helps every renter it is meant to help"

> [!question] Predict  
> Sixty households rented at $800. After the $600 cap, what is the *smallest* number of those 60 who no longer rent one of these flats?

> [!check]- Answer & Why  
> **At least 20.** Only 40 flats are now offered, so at most 40 of the original 60 households can hold one.

**Refute:** The cap cannot help a household with a discount on a flat it does not get. There are 90 households seeking and 40 flats.

**Repair:** A binding cap helps those who *obtain* a flat: each pays $200 less than the old market rent. Others can be worse off, including some who would gladly have paid $800.

**A real-world check.** A study of San Francisco's 1994 expansion of rent control found that it reduced displacement of existing renters in the short run, a benefit supporters emphasise. It also concluded that the policy likely raised market rents over the longer term, through responses this unit does not model. Many real laws, including that one, mainly limit how fast a current tenant's rent can rise. That differs from the simple cap here. [aeaweb](https://www.aeaweb.org/doi/10.1257/aer.20181289)

#### Misconception 2: "Any cap lowers the price"

> [!question] Predict  
> The council sets the cap at $1,000. An owner says, "Great, $1,000 is the legal rent now." What happens?

> [!check]- Answer & Why  
> The rent stays at **$800**. At $1,000 only 30 households want a flat while 80 are offered. Owners with empty flats would cut their asking rent until it returned to $800, which the law allows.

**Refute:** A ceiling says "no more than," not "charge this."

**Repair:** Always compare the cap with the market price *first*.

#### Boundary condition: a harmless cap can start to bind

Suppose the cap is $900, doing nothing. Then newcomers arrive and demand shifts to $Q_d = 230 - 0.15P$. The market-clearing rent becomes $1,000, so the same law now binds. At $900, 95 flats are wanted and 70 offered: a shortage of 25.

These results assume identical flats, many renters and owners, unchanged supply and demand rules unless stated, and a law that everyone obeys.

### Contrasting Cases

|  | A: Rent cap $600 | B: Rent cap $1,000 | C: Concert ticket cap $50 | D: Non-example: newcomers, no cap |
| --- | --- | --- | --- | --- |
| Market price without cap | $800 | $800 | $90 | Rises from $800 to $1,000 |
| Binding? | Yes | No | Yes | No ceiling exists |
| Units wanted | 90 | 60 at $800 | 8,000 | 80 at $1,000 |
| Units offered | 40 | 60 at $800 | 5,000 seats, fixed | 80 at $1,000 |
| Lasting shortage | 50 | 0 | 3,000 | 0 |

- **A versus B:** The same kind of law has opposite consequences depending on which side of $800 it falls.
- **A versus C:** Both have shortages. With fixed seats, the whole gap comes from more people wanting tickets; the number of seats does not fall.
- **A versus D:** A temporary gap after a demand shift closes because the price is free to rise. A binding ceiling keeps the gap open.

#### Your turn, with support

> [!question] Faded Example: a bread price cap  
> Loaves wanted per day: $Q_d = 500 - 50P$. Loaves offered: $Q_s = 100P - 100$. The government caps bread at $3.
>
> - **Step 1 (done):** Set $500 - 50P = 100P - 100$, so the market price is $4 and 300 loaves are sold.
> - **Step 2 (done):** $3 is below $4, so the cap binds.
> - **Step 3 (yours):** Find loaves wanted and offered at $3.
> - **Step 4 (yours):** Find loaves sold and the shortage.

> [!check]- Answer & Why  
> Wanted: $500 - 150 = 350$. Offered: $300 - 100 = 200$. **Sold: 200**, because buyers cannot buy loaves that are not offered. **Shortage: 150**, made of 50 extra loaves wanted and 100 fewer offered, compared with 300.

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why does a shortage under a binding ceiling not close by itself?

> [!check]- Answer & Why  
> Closing it needs the price to rise, which would reduce the quantity wanted and raise the quantity offered. The law forbids that rise, so both quantities stay where they are.

> [!question] 2. Discrimination  
> A good has a market price of $12. Which of these creates a lasting shortage: a cap of $15, a cap of $12, or a cap of $9?

> [!check]- Answer & Why  
> **Only $9.** It forbids the market price. A $15 cap leaves room above $12, and a $12 cap permits exactly the price already charged.

> [!question] 3. Novel transfer: ride app fares  
> A city caps fares at $10 per ride.
>
| Fare | Rides wanted, dry evening | Rides wanted, rainy evening | Rides drivers offer |
| --- | --- | --- | --- |
| $10 | 60 | 130 | 60 |
| $14 | 30 | 100 | 100 |
>
> What does the cap do on each evening? Then judge this claim: "The cap makes rainy-night travel better for riders."

> [!check]- Answer & Why  
> **Dry:** The market fare is $10 (60 wanted, 60 offered), so the cap is non-binding.
>
> **Rainy:** The market fare would be $14 with 100 rides. The cap binds: 130 wanted, 60 offered, 60 rides taken, shortage 70.
>
> **The claim is too broad.** The 60 riders served save $4 compared with $14, but 40 fewer rides happen. Drivers for those rides were willing at $14 and are not willing at $10.

> [!question] 4. Spiral link: shifts and second-order effects  
> Return to the flats with the $600 cap. (a) Name its first-order effect and a second-order effect. (b) New building then shifts supply to $Q_s = 0.1P + 30$, with demand unchanged. What happens to the shortage?

> [!check]- Answer & Why  
> **(a)** First-order: the legal rent falls from $800 to $600. Second-order: households and owners respond, so 90 want flats and only 40 are offered.
>
> **(b)** Set $180 - 0.15P = 0.1P + 30$, giving $P = 600$. The market price now equals the cap, so the cap is **non-binding** and the shortage is **zero**, with 90 flats rented. The law did not change; the market moved to meet it.

### Retention Anchors

**Primitives**

- **Price ceiling:** a legal maximum price.
- **Binding:** the ceiling is below the market price.
- **Shortage:** quantity wanted minus quantity offered, at the going price.

**Causal edges**

- Binding cap → lower price → more wanted and, if supply can respond, fewer offered → shortage.
- Blocked price rise → shortage persists.
- Demand or supply shifts → market price moves → a cap can start or stop binding.

**Refuted beliefs**

- "Every intended renter gains." Only those who get a flat receive the lower rent.
- "Every cap lowers the price." A cap at or above the market price changes nothing.

**Open question:** There are 40 flats and 90 households, and the rent is not allowed to sort them. So who gets the key? That is the next unit.

<!-- Repair note: removed the trailing visual marker that caused the "Extra data" error. Also removed stray backticks from SVG color values (they break rendering) and kept the ride-fare table inside its question callout. -->

## Rationing Without Price

## Rationing Without Price

### Advance Organizer

**Where this fits.** In the last unit, a rent cap set below the market-clearing rent was *binding*: it created a **shortage**, with more people wanting flats than there were flats.

**The problem now.** The shortage does not say *who* gets a flat. Price is no longer allowed to settle that, so something else must. This unit follows who ends up housed, and what people use up while competing.

**Refresher on surplus.** A renter's surplus is the most they would pay minus what the flat costs them. The landlord's surplus is the rent minus the landlord's cost. Total surplus adds the two.

> [!question] Entry Prediction  
> A city caps rent at $600 a month. There are **3 identical flats** and **6 renters**. The flats go first come, first served.
>
| Renter | Most they would pay for the month | What one hour of their time is worth to them |
| --- | --- | --- |
| Ana | $1,100 | $50 |
| Ben | $1,000 | $10 |
| Cora | $900 | $25 |
| Dev | $800 | $5 |
| Eli | $750 | $5 |
| Fay | $700 | $20 |
>
> "What one hour is worth" is the opportunity cost: what the person gives up by spending that hour in a line.
>
> **Commit before reading on:** Which three get the flats? Do they pay only $600?

> [!check]- Answer & Why  
> **Ben, Dev and Eli** get the flats after a 12-hour wait, so each pays more than $600 once time is counted. Ana values a flat most but gets none, because each hour in line is very expensive for her. The line rewards a large gain *relative to the cost of waiting*.

### Intuition to Formalism (Concreteness Fading)

**Simplifying assumptions.** The number of flats stays at 3, so we can study only *who gets them*. Each lease lasts one month. The landlords have no extra cost for letting a flat. Winners live in the flats themselves.

#### Step 1: When price is allowed to decide

With no cap, rent rises until only three people still want a flat. That happens at any rent above $800 and up to $900. Take **$850**.

Ana, Ben and Cora rent the flats. Price did two jobs: it **picked who** got a flat, and it **collected** the payment.

With the cap at $600, all six want a flat. Six people want three flats, so the shortage is 3. The first job is now undone.

**Non-price rationing** means deciding who gets a scarce good by some rule other than who will pay more. Examples are a line, a lottery, personal connections, or a landlord choosing among applicants (called *screening*).

#### Step 2: Worked example, the line

Think of the line as bidding with **hours** instead of dollars.

**(a) How long would each person wait at most?** The gain from a flat is their value minus $600. Divide that by the cost of one hour.

$$
\text{maximum hours}=\frac{\text{value of flat}-600}{\text{cost of one hour}}
$$

| Renter | Gain before waiting | Hour cost | Maximum hours |
| --- | --- | --- | --- |
| Ben | $400 | $10 | **40** |
| Dev | $200 | $5 | **40** |
| Eli | $150 | $5 | **30** |
| Cora | $300 | $25 | 12 |
| Ana | $500 | $50 | 10 |
| Fay | $100 | $20 | 5 |

**(b) How long must the winners wait?** The required wait grows until only three people still find it worthwhile. At 12 hours, Cora is just indifferent and walks away. We assume everyone can tell in advance how long the wait must be.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" width="100%" role="img" aria-label="Bar chart of the most hours each renter would wait, with a 12 hour cutoff">  
<title>Who outlasts the line (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="50" y="22" font-size="15" font-weight="bold">Maximum hours each would wait (svg_diagram)</text>  
<line x1="50" y1="250" x2="620" y2="250" stroke="currentColor" stroke-width="1.5" />  
<rect x="70" y="50" width="60" height="200" fill="currentColor" fill-opacity="0.55" />  
<rect x="160" y="50" width="60" height="200" fill="currentColor" fill-opacity="0.55" />  
<rect x="250" y="100" width="60" height="150" fill="currentColor" fill-opacity="0.55" />  
<rect x="340" y="190" width="60" height="60" fill="none" stroke="currentColor" />  
<rect x="430" y="200" width="60" height="50" fill="none" stroke="currentColor" />  
<rect x="520" y="225" width="60" height="25" fill="none" stroke="currentColor" />  
<line x1="50" y1="190" x2="620" y2="190" stroke="currentColor" stroke-width="2" stroke-dasharray="7 5" />  
<text x="620" y="178" text-anchor="end" font-weight="bold">required wait: 12 h</text>  
<g text-anchor="middle">  
<text x="100" y="43">40 h</text>  
<text x="190" y="43">40 h</text>  
<text x="280" y="93">30 h</text>  
<text x="370" y="183">12 h</text>  
<text x="460" y="212">10 h</text>  
<text x="550" y="218">5 h</text>  
<text x="100" y="270">Ben</text>  
<text x="190" y="270">Dev</text>  
<text x="280" y="270">Eli</text>  
<text x="370" y="270">Cora</text>  
<text x="460" y="270">Ana</text>  
<text x="550" y="270">Fay</text>  
<text x="190" y="297">filled: gets a flat</text>  
<text x="460" y="297">outlined: goes without</text>  
</g>  
</g>  
</svg>

**(c) What does each winner really gain?** Subtract both the rent and the value of 12 hours.

| Winner | Value | Rent | Waiting cost | Net gain |
| --- | --- | --- | --- | --- |
| Ben | $1,000 | $600 | 12 × $10 = $120 | $280 |
| Dev | $800 | $600 | 12 × $5 = $60 | $140 |
| Eli | $750 | $600 | 12 × $5 = $60 | $90 |
| **Total** | **$2,550** | **$1,800** | **$240** | **$510** |

#### Step 3: Add up the whole market

|  | Price decides ($850) | Cap plus line |
| --- | --- | --- |
| Renters' total gain | $450 | $510 |
| Landlords' total gain | $2,550 | $1,800 |
| **Total surplus** | **$3,000** | **$2,310** |

The $690 fall has two separate causes.

1. **Misallocation** is when a unit goes to someone who values it less than someone who went without. The three highest values add to $3,000, but the winners' values add to $2,550. The loss is **$450**.
2. **Search and waiting costs** are the time, money and effort spent finding the good and competing for it: queuing, travelling to viewings, filling in forms. Here the loss is **$240**. No landlord or other renter receives those hours.

#### Step 4: The general rule

$$
\text{total surplus}=\text{value to those who get the flats}-\text{search and waiting costs}
$$

This short form works because landlords have no extra cost here. Rent drops out of the total, since what the renter pays is what the landlord receives.

```mermaid
flowchart TD
    A["Binding rent cap"] --> B["Shortage: more renters than flats"]
    B --> C["A non-price rule picks winners"]
    C --> D["Who passes the rule?"]
    C --> E["What do people spend to pass it?"]
    D --> F["Possible misallocation"]
    E --> G["Search and waiting costs"]
    F --> H["Lower total surplus"]
    G --> H
```

**Invariant:** when a binding cap stops price from choosing, always ask two questions: *what test now picks the winners*, and *what does passing it use up?*

### First-Principles Mechanism & Misconceptions

**Why the costs appear.** A capped flat is worth more to many renters than it costs, so getting one is like winning a prize. People will spend time and effort on the prize as long as the expected benefit covers that cost. When there are too few prizes, this competition continues until enough people give up.

In the line, the first person shut out (Cora) sets the required wait. This is the "marginal buyer" idea again, with hours taking the place of dollars.

> [!question] Predict: does the neediest renter get the cheap flat?  
> Someone says, "The cap makes flats cheap, so they go to the people who need them most." Test this against the line.

> [!check]- Answer & Why  
> **Refuted.** The line never asks about need. It selects people whose gain is large compared with the cost of their time. Eli wins and Ana loses, although Ana values a flat $350 more.
>
> **A careful limit:** "value" here means willingness to pay, which depends on income as well as need. A high-paying renter is not necessarily a needy one, so price rationing does not find the neediest either.
>
> **Repair:** identify the test (price, patience, luck, friendship, landlord's preference), then ask what that test actually measures.

> [!question] Predict: is waiting free?  
> Dev stands in line for 12 hours and hands over no money for his place. What did the place cost him?

> [!check]- Answer & Why  
> **It cost him $60**, the value of what he gave up, such as part of a paid shift. So his flat really costs $660.
>
> **Repair:** real cost = rent paid + search and waiting costs. Unlike rent, the waiting cost reaches no one.

**Does the cap help every renter it targets?** No. Compare each person's gain with the $850 market.

| Renter | Market rent | Cap plus line | Result |
| --- | --- | --- | --- |
| Ana | $250 | $0 | worse off |
| Ben | $150 | $280 | better off |
| Cora | $50 | $0 | worse off |
| Dev | $0 | $140 | better off |
| Eli | $0 | $90 | better off |
| Fay | $0 | $0 | unchanged |

Renters as a group gain $60 here ($450 to $510), but that total hides winners and losers.

#### What research shows

The usual textbook analysis of price controls assumes goods still reach the right people despite shortages. Glaeser and Luttmer (2003) tested this for New York City and concluded that a significant share of apartments appears to be misallocated across demographic groups. [econpapers.repec.org](https://econpapers.repec.org/RePEc:aea:aecrev:v:93:y:2003:i:4:p:1027-1046)

For waiting, Deacon and Sonstelie (1989) studied price controls with lines. Their abstract argues that the costs of competing, including queuing time, may exceed the amount the controls shift from suppliers to consumers. Note the word "may": it is not true of every line. I checked both studies through their abstracts, not their full texts. [ideas.repec.org](https://ideas.repec.org/a/oup/ecinqu/v27y1989i2p179-96.html)

### Contrasting Cases

The six renters and three flats stay the same. Only the rule or the numbers change.

**Equal time costs.** Suppose every renter's hour is worth $10. The maximum waits become 50, 40, 30, 20, 15 and 10 hours. The required wait is 20 hours, set by Dev. Ana, Ben and Cora win, and each burns $200.

**Connections.** The building manager hands the flats to her friends Dev, Eli and Fay. Assume nobody spends anything to befriend her.

| Rule | Winners | Misallocation | Waiting cost | Total surplus |
| --- | --- | --- | --- | --- |
| Price at $850 | Ana, Ben, Cora | $0 | $0 | $3,000 |
| Line, unequal time costs | Ben, Dev, Eli | $450 | $240 | $2,310 |
| Line, equal time costs | Ana, Ben, Cora | $0 | $600 | $2,400 |
| Connections | Dev, Eli, Fay | $750 | $0 | $2,250 |

The equal-cost line reaches the "right" people and still wastes $600. Each winner's real cost is $800, far above the $600 cap.

**Screening.** A landlord picks applicants who seem least likely to pay late. This selects on what matters to the landlord, which need not match who values the flat most. Applicants may also spend time gathering documents and attending viewings. The size of each loss depends on the details.

**Non-example.** Set the cap at $950 instead. The $850 market rent is below it, so the cap is **not binding**. Price still picks Ana, Ben and Cora, and the cap causes no non-price rationing.

> [!question] Faded Example: a lottery  
> The city draws three names at random. Entering requires a 2-hour visit to register.
>
> **Step 1 (done for you).** If all six enter, each has a 3/6 = 0.5 chance. Ana's expected gain is 0.5 × $500 = $250. Her entry cost is 2 × $50 = $100. She enters.
>
> **Step 2.** Does Fay enter?
>
> **Step 3.** Find the total entry cost for all six.
>
> **Step 4.** Find the expected total value of the flats to the winners, then the expected total surplus.

> [!check]- Answer & Why  
> **Step 2:** Yes. Her expected gain is 0.5 × $100 = $50, above her cost of $40. Checking the others the same way shows that all six enter.
>
> **Step 3:** $100 + $20 + $50 + $10 + $10 + $40 = **$230**. Losers pay this too.
>
> **Step 4:** Each value has a 0.5 chance of receiving a flat: 0.5 × $5,250 = **$2,625**. Expected total surplus is $2,625 − $230 = **$2,395**. Expected misallocation is $375.
>
> Here the lottery beats the unequal-cost line ($2,310) but not the price outcome ($3,000). The ranking between non-price rules depends on the numbers.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a binding cap can lower total surplus even when the number of flats does not change.

> [!check]- Answer & Why  
> More people want flats than can have them, so a non-price rule must choose. The rule may give flats to people who value them less than others who go without (**misallocation**). People may also use up time and money to pass the rule (**search and waiting costs**). Both can happen with the same number of flats.

> [!question] 2. Discrimination  
> Which of these is non-price rationing caused by a shortage?  
> (a) A theatre raises ticket prices until demand just matches the seats.  
> (b) A free clinic has 30 slots a day, far fewer than the people wanting them, and serves whoever arrives first.  
> (c) A shop has stock for every customer at its price, but has a short line at the single cashier.

> [!check]- Answer & Why  
> **Only (b).** Arrival order decides who gets a scarce slot. In (a), price does the choosing. In (c), the line costs time, but everyone still gets the good, so it is not deciding who goes without.

> [!question] 3. Novel transfer  
> Two concert tickets sell at $20 each to the first in line.
>
| Person | Value of ticket | Hour cost |
| --- | --- | --- |
| P | $120 | $40 |
| Q | $80 | $10 |
| R | $60 | $5 |
| S | $50 | $15 |
>
> Find the winners, the required wait, the total waiting cost and the misallocation.

> [!check]- Answer & Why  
> Maximum waits: P = 100/40 = 2.5 h, Q = 60/10 = 6 h, R = 40/5 = 8 h, S = 30/15 = 2 h.
>
> **Q and R** win. The third-longest wait, P's **2.5 hours**, sets the line.
>
> **Waiting cost:** 2.5 × $10 + 2.5 × $5 = **$37.50**.
>
> **Misallocation:** the best pair is P and Q, worth $200. The winners' values are $140, so the loss is **$60**. P values the ticket most but has the most expensive time.

> [!question] 4. Spiral link: one more shift  
> Return to the flats. Dev is offered extra work, so his hour is now worth $20. Who wins, how long is the wait, and does a shorter line mean less is burned?

> [!check]- Answer & Why  
> Dev's maximum wait falls to $200 / $20 = **10 hours**. The ranking is now Ben 40, Eli 30, Cora 12, then Ana and Dev at 10. The required wait falls to **10 hours**, and **Ben, Eli and Cora** win.
>
> **Waiting cost:** $100 + $50 + $250 = **$400**, up from $240.
>
> The line is **shorter but more expensive**, because Cora's hours are worth more than Dev's. Count the value of the time, not only the hours. A change in one person's opportunity cost changed both the winners and the wait.

### Retention Anchors

**Primitives**

- **Non-price rationing:** a rule other than willingness to pay more picks who gets the scarce good.
- **Search and waiting costs:** what people use up to find the good and compete for it.
- **Misallocation:** someone who values the unit less gets it while someone who values it more goes without.

**Causal edges**

- Binding cap → shortage → another rule must choose.
- Rule → who wins → possible misallocation.
- Rule → what competitors spend → lost surplus.
- Time is costlier to someone → they will wait fewer hours.

**Refuted misconceptions**

- "The cheap flat goes to whoever needs it most." The rule selects for whatever it tests.
- "Waiting costs nothing." The time has an opportunity cost.
- "A cap helps every renter it targets." Some gain, some lose, and some are unaffected.

## Side Doors: Quality Decay and Black Markets

## Side Doors: Quality Decay and Black Markets

### Advance Organizer

**Where this fits:** price cap → shortage → rationing without price → **owners and tenants change the deal itself** → next, how strongly buyers respond.

**Problem it solves:** a rent law can fix the number written on the lease. It does not automatically fix what the tenant gets, what else she pays, or whether the flat stays for rent.

**Refreshers**

- **Deciding at the margin:** take one more action only if its extra benefit covers its extra cost.
- **Rationing without price:** when a cap creates a shortage, queues, search and personal connections help decide who gets a unit.

**Three side doors**

| New idea | Plain meaning | Housing example |
| --- | --- | --- |
| Quality as a hidden price | You pay the same money for less | Repairs are skipped |
| Side payments and black markets | Extra payment outside the legal price, or trade on forbidden terms | **Key money:** a fee demanded just to get the keys |
| Exit to uncontrolled uses | The owner moves the property somewhere the rule does not reach | A flat becomes a **condo** (a unit sold to someone who owns it) |

The link back to *Four Markets That Surprise Us* is a habit: look past the headline rule to what people do next.

> [!question] Entry Prediction  
> Market rent is $1,000. A city caps it at $700. Maya gets a capped flat. Over her stay, what is the most likely result?
>
> - A. She gets the same flat and pays $300 less, with nothing else changing.
> - B. She pays $700 on paper, but may bear other costs in money, quality or time.
> - C. The owner simply ignores the law and charges $1,000.

> [!check]- Answer & Why  
> **B.** The cap creates a gap between the legal rent and what renters are willing to pay for the few flats available. That gap gives people a reason to adjust whatever the law does not control or cannot enforce. A can happen for a particular tenant with a well-protected lease, but it is not guaranteed. C is only one possible route, and it carries legal risk.

### Intuition to Formalism

#### 1. Concrete: one flat, three changes

Maya's lease says $700. Then:

1. The broken heater stays broken.
2. A friend looking next door is asked for $3,600 in key money.
3. The building across the street stops renting and sells its flats.

None of these changes the legal rent. All of them change the housing market.

#### 2. Representational: find the room for hidden charges

Let $P$ be monthly rent and $Q$ the number of flats.

- Demand (renters ranked by willingness to pay): $P = 1600 - Q$
- Supply (flats ranked by marginal cost, including what else the owner could do with them): $P = 400 + Q$

| Step | Calculation | Why this step |
| --- | --- | --- |
| Market-clearing point | $1600 - Q = 400 + Q$, so $Q = 600$, $P = 1000$ | Gives the no-cap benchmark |
| Flats offered at $700 | $700 = 400 + Q$, so $Q = 300$ | Owners decide how many to offer |
| Flats wanted at $700 | $700 = 1600 - Q$, so $Q = 900$ | Shows a shortage of 600 |
| Value to the 300th renter | $1600 - 300 = 1300$ | Only 300 flats exist at the cap |
| Room for hidden charges | $1300 - 700 = 600$ per month | That renter would bear up to this much more |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 370" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Rent cap and the room for hidden charges (svg_diagram)</title>  
<text x="270" y="18" text-anchor="middle" fill="currentColor" font-weight="bold">Room for hidden charges (svg_diagram)</text>  
<path d="M60 35 V320 H500" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="40" x2="480" y2="215" stroke="`#3b82f6`" stroke-width="2.5" />  
<line x1="60" y1="250" x2="480" y2="75" stroke="`#10b981`" stroke-width="2.5" />  
<line x1="60" y1="197.5" x2="480" y2="197.5" stroke="`#ef4444`" stroke-width="2.5" />  
<line x1="186" y1="92.5" x2="186" y2="197.5" stroke="`#f59e0b`" stroke-width="5" />  
<path d="M186 92.5 H60 M186 197.5 V320 M312 145 V320 M438 197.5 V320 M312 145 H60" fill="none" stroke="currentColor" stroke-dasharray="4 4" opacity="0.45" />  
<circle cx="186" cy="92.5" r="4" fill="`#f59e0b`" />  
<circle cx="312" cy="145" r="4" fill="currentColor" />  
<g fill="currentColor">  
<text x="52" y="96" text-anchor="end">1300</text>  
<text x="52" y="149" text-anchor="end">1000</text>  
<text x="52" y="202" text-anchor="end">700</text>  
<text x="52" y="254" text-anchor="end">400</text>  
<text x="186" y="336" text-anchor="middle">300</text>  
<text x="312" y="336" text-anchor="middle">600</text>  
<text x="438" y="336" text-anchor="middle">900</text>  
<text x="290" y="358" text-anchor="middle">Number of flats</text>  
<text x="8" y="30">Monthly rent</text>  
<text x="486" y="219">Demand</text>  
<text x="486" y="78">Supply</text>  
<text x="486" y="201">Cap</text>  
<text x="196" y="90">Hidden-charge room: 600</text>  
<text x="312" y="215" text-anchor="middle">Shortage: 300 to 900</text>  
</g>  
</svg>

The orange bar is **room**, not a guaranteed charge. It is what *could* be squeezed out if only 300 flats are available.

#### 3. Abstract: the invariant rule

$$
\text{Full price} = \text{legal rent} + \text{side payments} + \text{value of lost quality} + \text{search and waiting costs}
$$

Measure every term per month, against the same original-quality flat.

**Exit works differently.** It is not another fee on Maya's flat. It reduces how many flats are available to renters.

### First-Principles Mechanism & Misconceptions

#### Door 1: Quality as a hidden price

**Worked example.** A repair costs the owner $100 a month. A tenant values it at $120 a month.

| Question at the margin | No cap | Binding cap with a queue |
| --- | --- | --- |
| Extra rent the repair can bring | Up to $120 | $0 |
| Extra cost | $100 | $100 |
| Owner's choice on these numbers | Repair | Skip |

**Why:** under the cap, the owner cannot charge for the improvement, and the flat fills without it.

If the repair is skipped, Maya pays $700 and also loses $120 of value. Her full price for original-quality housing is **$820**, before any other costs. No extra money reaches the owner; the owner gains by spending $100 less.

#### Door 2: Side payments and black markets

**Worked example.** Maya is also asked for $3,600 in key money. She expects to stay 24 months, and searching cost her $480. Ignore interest.

| Component | Monthly amount | Why |
| --- | --- | --- |
| Legal rent | $700 | Written on the lease |
| Lost repair | $120 | Value she no longer receives |
| Key money | $150 | $3,600 ÷ 24 |
| Search cost | $20 | $480 ÷ 24 |
| **Full price** | **$990** | Far above the $700 label |

**Would the owner risk asking?** Suppose key money is illegal, the chance of being caught is 10%, and the fine is $10,000. The chance-weighted fine is $0.10 \times 10{,}000 = \$1{,}000$, which is less than the $3,600 gained. On money alone, the owner asks. At a 50\% chance, the expected fine is $5,000, so the owner does not.

A **black market** is trade on terms the law forbids. Not every side door is one: a permitted fee or a lawful sale is not black-market trade.

#### Door 3: Exit to uncontrolled uses

**Worked example.** Selling the flat as a condo is worth $750 a month to the owner, after conversion costs. Full upkeep costs $150 a month; upkeep without the repair costs $50. Assume enforcement is weak enough to ignore.

| Owner's option | Monthly gain after upkeep |
| --- | --- |
| Rent at market rate, before the cap | $1000 - 150 = \$850$ |
| Capped rent, full repairs | $700 - 150 = \$550$ |
| Capped rent, skip repair | $700 - 50 = \$650$ |
| Capped rent, skip repair, take key money | $700 + 150 - 50 = \$800$ |
| Convert and sell | **$750** |

Before the cap, renting beats selling. After it, the owner sells **unless both side doors** keep renting worthwhile.

This gives a second-order effect: enforcing the key-money ban alone leaves $650 from renting, so this owner converts. Closing one door can push an owner through another.

On the graph, this is a **movement along** the supply curve. The lower legal price makes the other use the better choice for some flats.

#### The causal map

```mermaid
flowchart TD
    A["Binding rent cap"] --> B["Shortage"]
    A --> C["Legal rent earns owner less"]
    B --> D["Renters compete for scarce flats"]
    D --> E["Skip repairs: flat still fills"]
    D --> F["Demand key money or extra fees"]
    C --> G["Convert or redeploy the property"]
    E --> H["Full price rises above legal rent"]
    F --> H
    G --> I["Fewer flats for rent"]
    I --> B
```

#### Faded example

> [!question] Complete the chain  
> A flat's market rent was $1,300 and is now capped at $900. Full upkeep costs $200 a month. Skipping a repair lowers upkeep to $120; the tenant valued that repair at $110. Key money is $4,800 over a 24-month stay. An uncapped use earns the owner $1,050 a month after costs. Ignore search costs and penalties.
>
> 1. What is the tenant's full price if she accepts the neglect and key money?
> 2. What does the owner gain from that deal?
> 3. Which use does the owner choose?

> [!check]- Answer & Why
>
> 1. $900 + 200 + 110 = \$1{,}210$. The $200 is monthly key money; the $110 is lost quality.
> 2. $900 + 200 - 120 = \$980$. The tenant's lost $110 is not money received by the owner.
> 3. **Exit**, because $1,050 exceeds $980. A side door being available does not mean it is the owner's best option.

#### Misconception: "The legal price is the full price"

**Predict.** Two tenants each have a $700 lease. Must their housing cost the same?

**Refute.** No. One has working heat and paid no extra fee. The other has no heat and paid key money. The same legal rent hides different full prices.

**Repair.** Ask four questions: *What must I pay? What do I receive? What did getting it cost me? Is it still offered at all?*

A second error is "a cap helps every intended renter." It can help a renter who holds a protected flat while hurting one who cannot find a flat.

#### Boundary conditions

- **Non-binding cap:** if the cap is $1,200 and market rent is $1,000, it creates none of these cap-driven pressures.
- **Enforcement:** inspections and fines can make neglect or side payments too costly, but need detection to work.
- **Remaining reasons to repair:** an owner may still fix a leak that would damage the building.
- **Rule design:** allowing rent increases for verified improvements restores some reward for making them.
- **Magnitude:** the logic shows which responses become attractive, not how large each will be in a particular city.

#### What real cases show

- A study of San Francisco's 1994 expansion found large benefits to covered tenants. It also found that affected landlords cut rental housing supply by 15%, raising rents city-wide by 5.1%. [nber](https://www.nber.org/papers/w24181)
- In San Francisco, payments also ran in the other direction: many landlords paid tenants to leave, with an average buyout above $30,000. [gsb.stanford.edu](https://www.gsb.stanford.edu/index%2ephp/insights/rent-controls-winners-losers)
- Research on Massachusetts found that rent control worsened rental quality, mainly in smaller items of physical damage. Quality decay is therefore real in that evidence, but should not be read as every controlled building falling apart. [bvbvf1.bib-bvb.de](https://bvbvf1.bib-bvb.de/vufind/PrimoRecord/cdi_proquest_miscellaneous_36462060)

### Contrasting Cases

| Case | What changes | Diagnosis |
| --- | --- | --- |
| Capped taxi fare; rider must add a compulsory cash "tip" to get a ride | More money outside the fare | Side payment; black market if forbidden |
| Capped plain bread; loaf gets smaller at the same price | Less product per dollar | Quality or quantity used as a hidden price |
| Capped plain bread; baker switches flour into uncapped pastries | Product leaves the controlled category | Exit to an uncontrolled use |
| **Non-example:** rent cap of $1,200 with market rent of $1,000; a careless owner ignores paint | Quality is poor, but the cap does not bind | Not evidence of cap-driven decay |

The test is not simply "something got worse." Ask whether a **binding rule** made that change attractive or possible.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why might an owner skip a repair under a binding cap even though tenants value it above its cost?

> [!check]- Answer & Why  
> The owner decides using the extra benefit **to the owner**. If the cap blocks a rent increase and the flat fills anyway, the tenant's value no longer becomes extra rent. The repair still costs money, so the owner may skip it.

> [!question] 2. Discrimination  
> Classify each response to a rent cap: (a) a compulsory overpriced furniture rental, (b) turning flats into offices not covered by the rule, (c) ending free cleaning of shared halls.

> [!check]- Answer & Why  
> (a) **Side payment:** the extra charge is bundled under another name. Whether it is illegal depends on the rule. (b) **Exit:** the space leaves controlled rental use. (c) **Quality as a hidden price:** tenants receive less for the same rent.

> [!question] 3. Calculate the room  
> Demand is $P = 2000 - 2Q$, supply is $P = 200 + Q$, and the cap is $500. Find the shortage and the maximum hidden-charge room for the marginal renter at the available quantity.

> [!check]- Answer & Why  
> Flats supplied: $500 = 200 + Q$, so $Q = 300$. Flats demanded: $500 = 2000 - 2Q$, so $Q = 750$. The shortage is **450**.
>
> The 300th renter values a flat at $2000 - 2(300) = 1400$. The room is $1400 - 500 = \$900$. Use supply to find how many flats exist, then demand to find what the last available flat is worth.

> [!question] 4. Novel transfer: delivery platforms  
> A city caps the commission a delivery app charges restaurants at 15%, down from 30%, and the cap binds. Predict one response through each side door.

> [!check]- Answer & Why  
> Possible responses:
>
> - **Lower quality:** slower restaurant support or less prominent listings for the same commission.
> - **Side payment:** a new compulsory "marketing" or "processing" fee.
> - **Exit:** the app stops serving costly areas or shifts effort to services the cap does not cover.
>
> These are predictions to check, not certainties. Each depends on what the law covers, what it enforces and what earns the app more.

> [!question] 5. Spiral link: deciding at the margin  
> An owner says, "I spent $500,000 on this building, so I must keep renting it." Renting now gains $650 a month; conversion is worth $750 a month after all future conversion costs. What should guide the choice?

> [!check]- Answer & Why  
> Compare the future gains: $750 versus $650, which favours conversion. The $500,000 already spent is a **sunk cost** if neither choice gets it back. The $750 sale option is also the opportunity cost of continuing to rent.

### Retention Anchors

**Primitives**

- **Legal price:** what the rule limits.
- **Full price:** money, lost quality and access costs together.
- **Exit:** the item is no longer offered in the controlled use.

**Causal edges**

- Binding cap → shortage → less need to please the next renter → possible quality decay.
- Scarce flats + willingness to pay above the cap → possible side payments.
- Controlled use earns less than another use → possible exit → fewer rental flats.
- Enforcement changes which response pays.

**Refuted**

- "$700 on the lease means housing costs $700."
- "Everyone the cap aims to help gets the lower price."
- "Banning one workaround ends the response."

## Elasticity: How Strongly Buyers Respond

## Elasticity: How Strongly Buyers Respond

### Advance Organizer

**Where you are:** Chapter 2, on price controls and the chains of response they set off. You know that a binding price cap creates a shortage. This unit helps you judge how *large* the buyers' side of that response will be.

**What you bring:**

- **Percent change with a midpoint base:** divide a change by the average of the starting and ending values.
- **Demand:** buyers ranked by willingness to pay. As price rises, those whose limit is now below the price stop buying.
- **Plotting convention:** price goes on the vertical axis and quantity on the horizontal axis.

**The problem:** "A higher price means fewer purchases" gives a direction. A policymaker or a seller also needs the strength of the response. Do a few buyers leave, or most of them?

> [!question] Entry Prediction  
> A regulator raises the ride-hail fare from $10 to $12 in two neighborhoods. Each starts with 1,000 rides a day. Riverside has a train station nearby. Hillcrest has no train and few buses.
>
> Which neighborhood loses a bigger share of its rides, and what fact about the riders decides it? Commit to an answer before reading on.

> [!check]- Answer & Why  
> **Riverside.** Its riders have another way to make much the same trip. When the fare rises, the train becomes the better deal for many of them. Hillcrest riders face the same $2 rise, but leaving would cost them more in time or trouble, so most stay.
>
> The size of the fare rise is identical. What differs is what each rider can do *instead*.

### Concrete-to-Abstract Model

#### Start with five riders

A **substitute** is another option that does much the same job. Your next-best option limits how much you are willing to pay for a ride. All numbers in this unit are invented for illustration.

| Rider | Situation | Most they would pay | At $10 | At $12 |
| --- | --- | --- | --- | --- |
| Ana | Lives near the train | $10.50 | Rides | Leaves |
| Ben | Has a direct bus | $11.00 | Rides | Leaves |
| Cara | Can bike the trip | $11.50 | Rides | Leaves |
| Dev | Works nights, no late bus | $25.00 | Rides | Stays |
| Eli | Carries heavy equipment | $30.00 | Rides | Stays |

The riders who leave had limits only slightly above the old fare, because a decent substitute was available. Dev and Eli stay, but staying does not mean they are unharmed: each loses $2 of consumer surplus on every ride.

#### Draw the mechanism

```mermaid
flowchart TD
    A["Price of one option rises"] --> B{"Is a substitute now the better deal for this buyer?"}
    B -->|"Yes"| C["Buyer leaves"]
    B -->|"No"| D["Buyer stays and pays more"]
    C --> E["If many answer yes: large percent drop in quantity"]
    D --> F["If most answer no: small percent drop in quantity"]
```

#### Measure it

Raw counts can mislead. Losing 100 rides is huge for a service with 200 rides and tiny for one with 100,000. So we compare percent changes.

**Price elasticity of demand** ($E_d$) is the percent change in quantity demanded (how many units buyers want) divided by the percent change in price:

$$
E_d=\frac{\%\text{ change in quantity demanded}}{\%\text{ change in price}}
$$

Because price and quantity demanded move in opposite directions, $E_d$ is normally negative. To judge strength, look at its size without the minus sign, written $|E_d|$.

| Size | Name | Meaning over the stretch measured |
| --- | --- | --- |
| $\lvert E_d\rvert > 1$ | **Elastic** | Quantity changes by a larger percent than price |
| $\lvert E_d\rvert < 1$ | **Inelastic** | Quantity changes by a smaller percent than price |
| $\lvert E_d\rvert = 1$ | Unit elastic (the dividing line) | The two percents match |

#### See both neighborhoods

**Figure: same fare rise, different response (svg_diagram).** Both lines start at the same point. Axes do not start at zero.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 320" role="img" aria-label="Two demand lines through 1000 rides at fare 10. When the fare rises to 12, Riverside falls to 600 rides and Hillcrest falls to 900." style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">  
<line x1="70" y1="40" x2="70" y2="270" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="270" x2="490" y2="270" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="190" x2="370" y2="190" stroke="currentColor" stroke-dasharray="4 4" opacity="0.5" />  
<line x1="70" y1="110" x2="320" y2="110" stroke="currentColor" stroke-dasharray="4 4" opacity="0.5" />  
<line x1="170" y1="110" x2="170" y2="270" stroke="currentColor" stroke-dasharray="4 4" opacity="0.5" />  
<line x1="320" y1="110" x2="320" y2="270" stroke="currentColor" stroke-dasharray="4 4" opacity="0.5" />  
<line x1="370" y1="190" x2="370" y2="270" stroke="currentColor" stroke-dasharray="4 4" opacity="0.5" />  
<line x1="120" y1="90" x2="470" y2="230" stroke="`#2f7ed8`" stroke-width="3" />  
<line x1="295" y1="70" x2="395" y2="230" stroke="`#d9730d`" stroke-width="3" />  
<circle cx="370" cy="190" r="5" fill="currentColor" />  
<circle cx="170" cy="110" r="5" fill="`#2f7ed8`" />  
<circle cx="320" cy="110" r="5" fill="`#d9730d`" />  
<text x="80" y="78" fill="`#2f7ed8`">Riverside (train nearby)</text>  
<text x="300" y="60" fill="`#d9730d`">Hillcrest (no train)</text>  
<text x="48" y="114" fill="currentColor">12</text>  
<text x="48" y="194" fill="currentColor">10</text>  
<text x="20" y="28" fill="currentColor">Fare (dollars)</text>  
<text x="158" y="288" fill="currentColor">600</text>  
<text x="308" y="288" fill="currentColor">900</text>  
<text x="355" y="288" fill="currentColor">1,000</text>  
<text x="420" y="308" fill="currentColor">Rides per day</text>  
</svg>

**The invariant:** buyers leave when the price passes their limit. Close, affordable, easy-to-switch-to substitutes put many buyers' limits near the current price, which makes demand more elastic. Substitutes are a key driver, though not the only one.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Riverside

Fare goes from $10 to $12, and rides go from 1,000 to 600.

**Step 1. Check that the two observations are comparable.** Assume only the fare changed. If the train had also improved that week, part of the drop would be a shift of demand, not a movement along it.

**Step 2. Find the percent change in price.** The midpoint base gives the same size of answer whether the fare rises or falls.

$$
\frac{12-10}{(10+12)/2}=\frac{2}{11}\approx +18.2\%
$$

**Step 3. Find the percent change in quantity.** Use the same method so the two percents can be compared.

$$
\frac{600-1000}{(1000+600)/2}=\frac{-400}{800}=-50\%
$$

**Step 4. Divide quantity by price.** We are asking how much buyers moved *per unit of price movement*, so price goes on the bottom.

$$
E_d=\frac{-50\%}{18.18\%}\approx -2.75
$$

**Step 5. Interpret.** $|E_d| = 2.75 > 1$, so demand is elastic. Over this stretch, the percent fall in rides is 2.75 times the percent rise in fare.

**Step 6. Predict who left.** Expect mainly riders who could use the train at little extra cost or hassle. The two totals do not prove this; it is a prediction you could check by asking riders.

#### Your turn: Hillcrest

> [!question] Faded Step  
> The fare goes from $10 to $12, and rides go from 1,000 to 900.
>
> 1. Percent change in price: already found, about $+18.2\%$.
> 2. Percent change in quantity: ______
> 3. $E_d$: ______
> 4. Elastic or inelastic, and why would riders behave this way?

> [!check]- Answer & Why  
> 2. $\dfrac{900-1000}{950}\approx -10.5\%$. The base is the average, 950, not the starting 1,000.  
> 3. $E_d = \dfrac{-10.5\%}{18.2\%}\approx -0.58$.  
> 4. **Inelastic**, since $0.58 < 1$. With no train and few buses, most riders' next-best option is still worse than paying $12.

#### Misconception 1: "Elasticity is just the slope"

Take the demand rule $Q = 100 - 10P$. It is a straight line. With price on the vertical axis, its slope is $-0.1$ everywhere. Now raise the price by $1 in two places:

| Price change | Quantity change | Percent price change | Percent quantity change | $\lvert E_d\rvert$ |
| --- | --- | --- | --- | --- |
| $2 to $3 | 80 to 70 | 40% | 13.3% | **0.33** |
| $8 to $9 | 20 to 10 | 11.8% | 66.7% | **5.67** |

The slope never changes, yet demand is inelastic in one place and elastic in the other. Losing 10 units is a small share of about 75 but a large share of about 15. Adding $1 is a big jump from $2 but a modest one from $8.

Slope compares **raw changes**, while elasticity compares **percent changes**. Measuring price in cents would change the slope's number but leave elasticity the same.

The figure above is a special case. When two straight demand lines pass **through the same point**, the flatter one is more elastic *at that point*. Flatness alone does not settle it elsewhere.

#### Misconception 2: "Necessities never respond to price"

Suppose water rises from $2 to $3 per cubic meter, and a household cuts use from 20 to 18 cubic meters.

$$
E_d=\frac{-2/19}{1/2.5}\approx -0.26
$$

Demand is inelastic, but **not zero**. The household keeps drinking and cooking, while it may shorten showers or water the garden less. "Necessity" describes some uses of a good, not every unit bought.

It also matters *which* good you mean. Water as a whole has few substitutes. Bottled water from one stall, with two other stalls beside it, has close substitutes. If that stall alone raises its price, many of its buyers can walk a few steps. A product can be essential while demand for **one seller's** version is highly elastic.

#### Back to price caps

A binding cap lowers the price, so elasticity now tells you how many *extra* buyers want the good. Compare two markets that start at the same price and quantity, offer the same number of units, and face the same cap. The one with more elastic demand gets the larger shortage.

A lower posted price therefore does not help everyone who wants it. Those who get no unit do not receive the bargain, and more seekers can mean longer searches.

One trap: under a binding cap, the number of units actually rented or sold is limited by what sellers offer. It is **not** the quantity demanded, so do not use it to calculate demand elasticity.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> A city rule raises the delivery fee on one app, Alpha, from $4 to $5. Other apps do not change their fees. Alpha's daily orders fall from 600 to 360.
>
> 1. Calculate $E_d$ for Alpha and classify it.
> 2. Explain, buyer by buyer, what causes a response of that strength.
> 3. Now suppose the same rule had applied to **every** delivery app. Would Alpha likely lose a larger or smaller share of orders? Why?
> 4. Two towns cap rent at the same level below the same market rent. Both start with equal numbers of renters and offer equal, unchanged numbers of apartments. Town A is an easy commute from several other towns; Town B is isolated. Where do you expect the bigger shortage?

> [!check]- Answer & Why
>
> 1. Price change: $1/4.5 \approx +22.2\%$. Quantity change: $-240/480 = -50\%$. So $E_d = -2.25$, which is **elastic**.
> 2. Each customer compares Alpha with the next-best option. With rival apps still charging their old fees, a $1 rise pushes Alpha past the limit for many of them, and they switch.
> 3. **A smaller share.** Switching to a rival no longer avoids the rise. Customers could still cook or pick up food, so some would leave, but demand for one app is likely more elastic than demand for delivery apps as a group.
> 4. **Town A.** A cheaper apartment there pulls in people who could otherwise live in the nearby towns. Substitutes matter for price cuts too: buyers move *toward* the option that got cheaper. This assumes the commute options make Town A's demand more elastic, as the description suggests.

### Retention Anchors

**Core primitives**

- **Price elasticity of demand:** percent change in quantity demanded divided by percent change in price.
- **Elastic:** size above 1. **Inelastic:** size below 1.
- **Substitute:** another option that does much the same job.

**Causal edges**

- Closer and easier substitutes → more buyers switch after a price rise → more elastic demand.
- More elastic demand → more extra buyers when a cap lowers price → a larger shortage, with the same starting point and units offered.

**Boundary conditions**

- An elasticity applies to the stretch you measured, not automatically to the whole line.
- The two observations must reflect a price change with other influences on demand held fixed.
- Inelastic does not mean zero response.
- Slope and elasticity are different measurements.

**Recall hook:** *Who has somewhere else to go?* Those buyers are the likeliest to leave.

## Does a Price Rise Pay?

## Does a Price Rise Pay?

### Advance Organizer

**Goal.** Given a proposed rise (or cut) in a fare, fee or rent, you will work out whether the seller takes in more money or less, and explain why.

**What you already have**

- **Money as area** (ch00.it04): a price times a quantity is a rectangle. Height is the price, width is the number sold, and area is money.
- **Elasticity** (ch02.it04): how strongly buyers respond, measured as the percent change in quantity divided by the percent change in price, using midpoint bases. Here we drop the minus sign and compare sizes only.

**When to use this.** Use it when one seller's price changes and you know, or can estimate, how many units sell before and after.

> [!question] Entry Prediction  
> A bus line carries 1,000 riders a day at $2.00. It raises the fare by 25\%, to $2.50. A manager says, "We'll take in 25% more money."
>
> What must be true for the manager to be right? Could the line take in *less* than before?

> [!check]- Answer & Why  
> The manager is right only if **all 1,000 riders stay**: $2.50 \times 1000 = 2500$, up from $2000$.
>
> The line can take in less. If only 700 stay, it gets $2.50 \times 700 = 1750$. A higher price brings more money from each rider who stays and nothing from each rider who leaves. The price alone cannot tell you which matters more.

### Conceptual Why + Worked Example

#### Two forces pull against each other

**Total revenue** is all the money buyers pay the seller, before any costs are taken out:

$$
\text{Total revenue} = \text{price} \times \text{quantity sold}
$$

A price rise changes it in two ways:

- **Price effect:** each unit *still sold* now brings in more. For a rise, this is a gain.
- **Quantity effect:** some units are *no longer sold*. For a rise, this is a loss.

Suppose 900 riders stay at $2.50. Each of those 900 pays $0.50 more. Each of the 100 who leave takes away the $2.00 they used to pay.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" width="100%" role="img" aria-label="Gain and loss rectangles for a bus fare rise (svg_diagram)">  
<title>Gain and loss rectangles for a bus fare rise (svg_diagram)</title>  
<rect x="70" y="100" width="450" height="200" fill="`#9e9e9e`" fill-opacity="0.25" stroke="currentColor" />  
<rect x="70" y="50" width="450" height="50" fill="`#2e7d32`" fill-opacity="0.45" stroke="currentColor" />  
<rect x="520" y="100" width="50" height="200" fill="`#c62828`" fill-opacity="0.45" stroke="currentColor" />  
<line x1="520" y1="50" x2="570" y2="100" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="70" y1="300" x2="610" y2="300" stroke="currentColor" stroke-width="2" />  
<line x1="70" y1="300" x2="70" y2="25" stroke="currentColor" stroke-width="2" />  
<g fill="currentColor" font-family="sans-serif" font-size="14">  
<text x="62" y="55" text-anchor="end">2.50</text>  
<text x="62" y="105" text-anchor="end">2.00</text>  
<text x="62" y="305" text-anchor="end">0</text>  
<text x="12" y="20">Fare (dollars)</text>  
<text x="295" y="80" text-anchor="middle">GAIN: 0.50 × 900 = 450</text>  
<text x="295" y="205" text-anchor="middle">Paid both before and after: 2.00 × 900 = 1800</text>  
<text x="578" y="195">LOSS</text>  
<text x="578" y="214">200</text>  
<text x="520" y="320" text-anchor="middle">900</text>  
<text x="575" y="320" text-anchor="middle">1000</text>  
<text x="330" y="342" text-anchor="middle">Riders per day</text>  
</g>  
</svg>

The grey area is collected at either fare, so it cannot change the answer. Only the **green gain** and the **red loss** matter.

#### Worked Example A: the bus fare

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Old revenue | $2.00 \times 1000 = 2000$ | Gives a base to compare against |
| 2. Gain | $0.50 \times 900 = 450$ | Only riders who **stay** pay the extra |
| 3. Loss | $2.00 \times 100 = 200$ | Riders who **leave** had been paying the old fare |
| 4. Net | $450 - 200 = +250$ | Gain is bigger, so revenue rises |
| 5. Check | $2.50 \times 900 = 2250$ | Equals $2000 + 250$ |

#### Worked Example B: one smoothie stall among many

A stall raises its price from $4 to $5. Daily sales fall from 200 cups to 120. Similar stalls stand nearby, so buyers have easy substitutes.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Old revenue | $4 \times 200 = 800$ | Base |
| 2. Gain | $1 \times 120 = 120$ | Extra dollar on cups still sold |
| 3. Loss | $4 \times 80 = 320$ | Old price on cups no longer sold |
| 4. Net | $120 - 320 = -200$ | Loss is bigger, so revenue **falls** |
| 5. Check | $5 \times 120 = 600$ | Equals $800 - 200$ |

Both sellers raised their price. One gained and one lost. "A higher price means more revenue" is therefore false.

#### The shortcut: elasticity picks the winner

Compare the two percent changes, using midpoint bases:

| Case | Quantity change | Price change | Elasticity | Revenue |
| --- | --- | --- | --- | --- |
| Bus | $100 / 950 = 10.5\%$ fall | $0.50 / 2.25 = 22.2\%$ rise | $0.47$ | Rose |
| Smoothie | $80 / 160 = 50\%$ fall | $1 / 4.50 = 22.2\%$ rise | $2.25$ | Fell |

This is the **elasticity revenue rule**:

| Buyer response | Elasticity | Price rise | Price cut |
| --- | --- | --- | --- |
| Inelastic (weak) | below 1 | revenue rises | revenue falls |
| Unit elastic (balanced) | exactly 1 | unchanged | unchanged |
| Elastic (strong) | above 1 | revenue falls | revenue rises |

**Why it works.** Write $\bar P$ and $\bar Q$ for the midpoint (average) price and quantity, and $\Delta$ for "new minus old." The change in revenue splits exactly into

$$
\Delta \text{Revenue} = \bar Q \,\Delta P + \bar P \,\Delta Q
$$

Divide both sides by the positive number $\bar P \bar Q$:

$$
\frac{\Delta \text{Revenue}}{\bar P \bar Q} = \frac{\Delta P}{\bar P} + \frac{\Delta Q}{\bar Q}
$$

The right side is the percent change in price plus the percent change in quantity (which is negative when quantity falls). So revenue rises exactly when the percent rise in price is **bigger** than the percent fall in quantity.

#### The procedure

```mermaid
flowchart TD
    A["A price change is proposed"] --> B{"Do buyers' choices set the number sold?"}
    B -- "Yes" --> C["Find quantity before and after"]
    B -- "No: a limit is binding" --> D["Find units actually sold at each price"]
    C --> E["Compare price effect with quantity effect"]
    D --> E
    E --> F{"Which is larger?"}
    F -- "The gain" --> G["Revenue rises"]
    F -- "The loss" --> H["Revenue falls"]
    F -- "Equal" --> I["Revenue unchanged"]
```

### Faded Example

A parking garage raises its daily fee from $10 to $12. Cars per day fall from 300 to 240. The owner says, "Price up 20%, cars down 20%. It's a wash."

> [!question] Fill the missing steps
>
> 1. Old revenue: $10 \times 300 = 3000$ *(done for you)*
> 2. Gain = ______ × ______ = ______
> 3. Loss = ______ × ______ = ______
> 4. Net change = ______
> 5. Midpoint elasticity = ______
> 6. Is the owner right? Why or why not?

> [!check]- Answer & Why  
> 2. Gain: $2 \times 240 = 480$. The extra $2 applies only to cars that still come.  
> 3. Loss: $10 \times 60 = 600$. Each missing car had been paying $10.  
> 4. Net: $480 - 600 = -120$. Check: $12 \times 240 = 2880$.  
> 5. Quantity: $60/270 = 22.2\%$. Price: $2/11 = 18.2\%$. Elasticity: $22.2/18.2 \approx 1.22$, which is elastic.  
> 6. The owner is wrong. A 20% rise followed by a 20% fall multiplies revenue by $1.2 \times 0.8 = 0.96$, a 4% loss. Percent changes from the starting values hid this. The midpoint comparison gets the direction right.

### Boundary Conditions & Failure Modes

#### 1. Something other than demand limits the number sold

A city caps rent at $800, below the market-clearing rent of $1,200. All 500 flats offered are rented, and people are waiting. The cap rises to $900.

The cap still binds, so there is still a shortage. If one renter declines, another takes the flat. A higher cap gives owners no reason to offer fewer flats, so at least 500 are still rented. Revenue rises from $400,000 to at least $450,000.

Here the quantity effect is not a loss, however strongly any one renter reacts. **Count units actually rented, not the number of people who want one.** The same applies to a concert that stays sold out after a ticket price rise.

#### 2. One measurement does not cover every price

Take the linear rule $Q = 100 - 10P$. Its slope never changes, but its elasticity does.

| Price | Quantity | Revenue |
| --- | --- | --- |
| 2 | 80 | 160 |
| 4 | 60 | 240 |
| 5 | 50 | **250** |
| 6 | 40 | 240 |
| 8 | 20 | 160 |

Raising the price from 4 to 5 adds revenue. Raising it from 5 to 6 loses revenue. Jumping straight from 4 to 6 shows no change and hides the higher point in between.

#### 3. Other limits on the rule

- **Who raises the price matters.** One stall raising alone loses buyers to its neighbours. If all stalls raise together, that escape is gone, so each is likely to lose fewer.
- **Other things may change too.** If a rival closes on the day you raise your price, demand shifts. The sales you observe then mix a shift with a movement along the curve.
- **Revenue is not profit** (the money left after costs). Suppose each smoothie costs $3 to make. At $4, the amount left is $1 \times 200 = 200$. At $5, it is $2 \times 120 = 240$. Revenue fell, yet the stall keeps more.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A delivery app raises its fee from $3 to $4. Daily orders fall from 5,000 to 3,500.
>
> a. Find the price effect, the quantity effect and the net change in fee revenue.  
> b. An analyst says, "Orders fell 30% and the fee rose 33%, so demand is inelastic and we gained." Diagnose the error.  
> c. If orders would return to 5,000, what does cutting the fee back to $3 do to revenue?

> [!check]- Answer & Why  
> **a.** Price effect: $1 \times 3500 = +3500$. Quantity effect: $3 \times 1500 = -4500$. Net: $-1000$, from 15,000 to 14,000.
>
> **b.** The analyst used starting values as bases. With midpoints, orders fell $1500/4250 = 35.3\%$ and the fee rose $1/3.5 = 28.6\%$. Elasticity is about $1.24$, so demand is elastic over this range and revenue fell.
>
> **c.** The cut raises revenue by 1,000. The price effect is now a loss of $1 \times 3500$, and the quantity effect is a gain of $3 \times 1500$. With elastic demand, a price cut raises revenue.

> [!question] Transfer: a rent cap moves  
> A city caps rent at $600. Owners rent out all 1,000 flats offered, and there is a long waiting list. The market-clearing rent is $900.
>
> a. The council raises the cap to $700. A commentator says, "Renters have an elasticity of 1.8, so owners will collect less rent." Evaluate this.  
> b. The council instead raises the cap to $1,100. Will rent revenue be $1,100 times the number of flats?

> [!check]- Answer & Why  
> **a.** The claim fails. The cap still binds, so people are still waiting and the number rented is set by the flats offered. At least 1,000 are rented, so revenue rises from $600,000 to at least $700,000. The elasticity of demand would matter if buyers' choices limited the number rented, and here they do not.
>
> **b.** No. A cap is a maximum, not a required price. At $1,100 it is above the market-clearing level, so it no longer binds. Rent would move to about $900, not $1,100. Since at least 1,000 flats would be offered and rented at $900, revenue would be at least $900,000.

### Retention Anchors

**Decision triggers**

- Hear "raise the price to raise more money"? Ask: **how many stop buying?**
- See a cap or a sold-out sign? Ask: **what is limiting the number sold?**

**Invariants**

- Revenue = price × units actually sold.
- Price effect = price gap × the **smaller** quantity.
- Quantity effect = quantity gap × the **lower** price.
- For a price rise along a demand curve: inelastic means revenue up, elastic means revenue down. A cut reverses this.

**Common error traps**

- Multiplying the new price by the old quantity.
- Judging elasticity from the slope alone.
- Using starting-value percentages when the answer is close to 1.
- Treating one elasticity as true at every price.
- Reading a revenue gain as a profit gain.

## The Slow Burn: Supply Response and Time

## The Slow Burn: Supply Response and Time

### Advance Organizer

So far in this chapter, a rent cap set below the market rent has created a **shortage**: more people want flats than there are flats offered. Owners and renters then found side doors, such as worse upkeep, secret payments and moving flats to uncapped uses. You have also measured how strongly **buyers** respond to price.

This unit asks the matching question about **sellers**, and adds a clock: *how strongly do sellers respond, and how long does that response take?*

It solves a common diagnostic problem. A policy can pass its first-year review and still be doing large damage that hasn't shown up yet.

**Two refreshers:**

- **Side doors:** when the posted price is capped, the real deal can still change through quality, side payments or leaving the capped market.
- **Elasticity of demand:** it is the percent change in quantity demanded divided by the percent change in price, usually read as a positive size.

> [!question] Entry Prediction  
> A district has 1,000 rental flats at $1,000 a month. The city caps rent at $800, including for new buildings. One year later there are 990 rental flats.
>
> Where will the number be in year ten if the cap stays and nothing else changes?  
> **A.** About 990, because owners have shown how they respond.  
> **B.** Back to 1,000, because the market adjusts and recovers.  
> **C.** Well below 990, because some responses take years.
>
> Commit to one, and name the reason.

> [!check]- Answer & Why  
> **C.** In year one, most flats already exist, many tenants have leases and some new buildings are half finished. Few decisions can change yet. As time passes, more of them can. **A** treats the first response as the whole response. **B** fails because the cap still holds the rent down, so the reason to leave the rental market never goes away.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one street, two dates

Picture one street in that district. The numbers in this unit are invented to show the logic; they are not data.

In **year 1**, the street looks almost the same as before. The flats are occupied, the paint is fine and a crane is finishing a building that was started before the cap.

By **year 10**, some paint is peeling. One rental block has been converted and its flats sold to people who live in them. Another is now offices. A lot where a new apartment building was planned is still empty.

<!-- tapestry-visual:start id=ch02.it06.v1 -->
![Side-by-side view of one street. In year one the rental buildings are well kept and construction is finishing. In year ten one building has peeling paint, one has become owner-occupied homes, one has become offices, and a planned building lot is still empty.](Attachments/ch02_it06_v1.jpg)
*Same street, same cap (covering new buildings too): the rental stock shrinks one decision at a time.*
<!-- tapestry-visual:end id=ch02.it06.v1 -->

#### Representational: count the flats

The number of rental flats that exist at a given moment is called the **stock**. It changes only through what flows in (new flats) and what flows out (flats converted, sold to owner-occupiers or worn out).

**Stock adjustment** is the gradual movement of that total, through these yearly flows, toward a new level.

$$
\text{stock at year end} = \text{stock last year} + \text{added} - \text{lost}
$$

Before the cap, 20 flats were added and 20 were lost each year, so the stock stayed at 1,000. At the capped rent, assume renters want 1,100 flats and that this number holds steady.

| Year | Added | Lost | Rental flats | Shortage at $800 |
| --- | --- | --- | --- | --- |
| 1 | 20 (already underway) | 30 | 990 | 110 |
| 2 | 10 (last old projects) | 40 | 960 | 140 |
| 3 | 5 | 25 | 940 | 160 |
| 5 | 5 | 25 | 900 | 200 |
| 10 | 5 | 25 | 800 | 300 |

From year 3 onward, each year adds 5 and loses 25.

```mermaid
graph LR
    CAP["Binding rent cap"] -->|"cuts, after a delay"| IN["Flats added per year"]
    CAP -->|"raises, as leases end"| OUT["Flats converted, sold or worn out"]
    IN -->|"adds to"| STOCK["Stock of rental flats"]
    OUT -->|"subtracts from"| STOCK
    STOCK -->|"smaller stock, bigger gap"| SHORT["Shortage"]
```

#### Worked example: measuring the sellers' response

**Price elasticity of supply** measures how strongly the quantity sellers offer responds to price:

$$
E_s = \frac{\%\ \text{change in quantity supplied}}{\%\ \text{change in price}}
$$

We use the midpoint base, which divides each change by the average of the old and new values.

**Step 1: the price change.** It is the same in every year, because the cap doesn't move.

$$
\frac{800-1000}{900} = -22.2\%
$$

**Step 2: the year 1 quantity change.**

$$
\frac{990-1000}{995} = -1.0\%
$$

**Step 3: divide.** $E_s = 1.0 / 22.2 \approx 0.05$. The two minus signs cancel. Supply is very **inelastic**: a large price cut has barely moved the quantity.

**Step 4: repeat for year 10.**

$$
\frac{800-1000}{900} = -22.2\%, \qquad E_s = \frac{22.2}{22.2} = 1.0
$$

The same price cut now produces a response about twenty times as large. A value above 1 is elastic and below 1 is inelastic. At exactly 1, quantity and price change by the same percentage.

> [!question] Faded example: year 5  
> The stock is 900 flats. The rent change is still $-22.2\%$. Find the midpoint percent change in quantity, then $E_s$. Is supply elastic or inelastic?

> [!check]- Answer & Why  
> Quantity change: $(900-1000)/950 = -10.5\%$. So $E_s = 10.5/22.2 \approx 0.47$, which is **inelastic**. It sits between 0.05 and 1.0 because only part of the adjustment has had time to happen.

#### Abstract: the same start, two supply curves

The **short run** is a period too brief for some important things to change, such as the number of buildings. The **long run** is long enough for them to change. Neither is a fixed number of months; it depends on the market.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 670 400" role="img" style="max-width:100%;height:auto;font-family:sans-serif" font-size="13">  
<title>Short-run and long-run rental supply under a rent cap (svg_diagram)</title>  
<line x1="80" y1="340" x2="600" y2="340" stroke="currentColor" />  
<line x1="80" y1="340" x2="80" y2="35" stroke="currentColor" />  
<line x1="340" y1="40" x2="600" y2="340" stroke="`#e06c3c`" stroke-width="2.5" />  
<line x1="385.5" y1="340" x2="411.5" y2="40" stroke="`#3b82f6`" stroke-width="2.5" />  
<line x1="80" y1="302.5" x2="535" y2="40" stroke="`#10a37f`" stroke-width="2.5" />  
<line x1="80" y1="265" x2="600" y2="265" stroke="`#9b5de5`" stroke-width="2" stroke-dasharray="7 5" />  
<circle cx="405" cy="115" r="4" fill="currentColor" />  
<circle cx="145" cy="265" r="4" fill="currentColor" />  
<circle cx="392" cy="265" r="4" fill="currentColor" />  
<circle cx="535" cy="265" r="4" fill="currentColor" />  
<path d="M392 283v12M392 289H535M535 283v12" fill="none" stroke="currentColor" />  
<path d="M145 314v12M145 320H535M535 314v12" fill="none" stroke="currentColor" />  
<g fill="currentColor">  
<text x="402" y="28" text-anchor="end">Supply, short run (year 1)</text>  
<text x="541" y="38">Supply, year 10</text>  
<text x="588" y="312">Demand</text>  
<text x="604" y="269">Cap</text>  
<text x="416" y="112">Start</text>  
<text x="463" y="305" text-anchor="middle">Year 1 shortage: 110</text>  
<text x="270" y="336" text-anchor="middle">Year 10 shortage: 300</text>  
<text x="72" y="119" text-anchor="end">1,000</text>  
<text x="72" y="269" text-anchor="end">800</text>  
<text x="145" y="358" text-anchor="middle">800</text>  
<text x="275" y="358" text-anchor="middle">900</text>  
<text x="405" y="358" text-anchor="middle">1,000</text>  
<text x="535" y="358" text-anchor="middle">1,100</text>  
<text x="340" y="388" text-anchor="middle">Number of rental flats (axis does not start at zero)</text>  
<text x="10" y="22">Monthly rent</text>  
</g>  
</svg>

The short-run curve is steep: rent changes a lot, quantity hardly at all. The long-run curve is flatter: given time, the same rent change moves quantity much more.

**Invariant rule:** *When sellers have more time, more of their choices can change, so supply usually becomes more elastic. A binding cap's shortage can therefore grow while the cap itself stays the same.*

### First-Principles Mechanism & Misconceptions

#### Why exits arrive slowly

Take one owner. Upkeep costs $300 a month per flat. Renting the space as an office would earn $600 a month after costs.

|  | Market rent | Capped rent |
| --- | --- | --- |
| Rent | $1,000 | $800 |
| Left after upkeep | $700 | $500 |
| Office alternative | $600 | $600 |
| Better choice each month | Keep renting | Office, by $100 |

Converting costs $6,000 once. At $100 extra a month, it takes 60 months to earn that back (ignoring interest). The owner converts only if the cap is expected to last longer than that, and may also have to wait for the tenant to leave.

Another owner with a $3,000 conversion cost breaks even in 30 months and moves sooner. **Owners face different costs and lease dates, so they leave one at a time.**

#### Why different margins move at different speeds

- **Upkeep** can be cut quickly, but the damage builds up slowly.
- **Conversion or sale** waits for leases to end and needs a one-time payment to make sense.
- **New construction** responds when builders decide on *future* projects. Projects already underway usually get finished, because money already spent is sunk.

A builder who hasn't started yet has sunk nothing. The full construction cost counts, and a capped rent may no longer cover it.

#### Boundary conditions

- A cap **above** the market rent is non-binding, so this chain doesn't start.
- If new buildings are **exempt**, the construction channel is much weaker. Conversion and upkeep can still respond.
- If conversion is banned, or almost no building was possible anyway, long-run supply stays less elastic.
- A change in expected rents can affect **plans and permits** before the stock visibly moves.

#### Refutation: "The first year shows the effect"

> [!question] Predict  
> An official says: "Rental flats fell only 1%. We have tested the cap, and its effect on supply is small." What is wrong with this inference?

> [!check]- Answer & Why  
> **Refute:** the 1% is the response of the choices that could change within a year. In our model the fall reaches 20% by year 10 under the same cap.
>
> **Repair:** ask what is still locked in: leases, unfinished projects, conversions not yet paid back. Then watch the **flows** (permits, conversions, units lost), which can signal trouble while the total still looks normal.

#### Who is helped?

A second tempting claim is "a rent cap helps renters." A renter who keeps a capped flat pays $200 less each month, which is a real gain, though poorer upkeep can reduce it. A newcomer in year 10 faces 800 flats instead of 1,000 and may get none. Always ask **which renter, and when**.

### Contrasting Cases

#### Varied examples and a non-example

|  | Capped rental flats | Delivery riders after a pay cut | Non-example: cap of $1,200 when rent is $1,000 |
| --- | --- | --- | --- |
| Is the price limit or cut binding? | Yes | Yes | No |
| Can sellers leave quickly? | Mostly no | Often yes, if they use their own bicycle and have other work | No reason to |
| Short-run supply | Usually inelastic | Can be fairly elastic | Unchanged by the cap |
| What time adds | Conversions and missing buildings | New riders stop joining; others find other jobs | Nothing, unless the market rent rises above $1,200 |

The riders show that "short run" does not automatically mean "almost no response". Ask what is actually locked in.

#### What real cities show

**San Francisco.** The 1994 expansion limited rent increases during a tenancy, but not between tenants. Diamond, McQuade and Qian found that affected landlords cut the rental housing they supplied by 15%, which raised rents across the city by 5.1%, partly by selling to owner-occupants and redeveloping. Covered tenants also gained: the policy made them about 20 percent less likely to move and reduced displacement. Both results belong in the diagnosis. [what does economic evidence tell us about the effects of rent control +3](https://www.brookings.edu/articles/what-does-economic-evidence-tell-us-about-the-effects-of-rent-control/)

**Cambridge and the Boston area.** Here new buildings were exempt. Sims found that rent control had little effect on new construction, but pushed units out of renting and cut rents substantially, with some decline in quality. This matches the exemption boundary above. [brookings](https://www.brookings.edu/research/what-does-economic-evidence-tell-us-about-the-effects-of-rent-control/)[bvbvf1.bib-bvb.de](https://bvbvf1.bib-bvb.de/vufind/PrimoRecord/cdi_proquest_miscellaneous_36462060)

**St. Paul, Minnesota.** Voters passed a cap in 2021 that covered new buildings, and construction fell sharply soon after. The city later exempted new construction. How much of the fall the cap caused is less certain, since building costs and interest rates were also high. A before-and-after change alone does not prove the cause. [therealdeal](https://therealdeal.com/national/2025/05/14/st-paul-further-weakens-landmark-rent-control-law)[Axios](https://www.axios.com/local/twin-cities/2024/12/12/st-paul-rent-control-delay-melvin-carter)

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> The cap never changed, yet $E_s$ rose from 0.05 to 1.0. Explain why, using the words *stock* and *flows*.

> [!check]- Answer & Why  
> The **stock** of flats already exists and can't change all at once. It moves through yearly **flows** of additions and losses. Early on, leases and unfinished projects keep those flows close to normal. Later, more owners can convert and fewer new flats arrive. The yearly gaps accumulate, so the same price cut shows a larger total response.

> [!question] 2. Discrimination  
> Which one is a long-run **supply response to the cap**?  
> **A.** Owners sell flats to owner-occupiers as leases end.  
> **B.** A new train line makes more people want to live in the district.  
> **C.** Steel becomes costlier and construction falls in a city with no cap.  
> **D.** A renter pays a secret fee to get a capped flat.

> [!check]- Answer & Why  
> **A.** The capped rent changes what owners choose to supply, and the change waits on lease dates. **B** shifts demand. **C** shifts supply, since something other than the rent changed what builders will offer, and there is no cap. **D** is a side payment that raises the real price of getting a flat; it adds no flats and removes none.

> [!question] 3. Novel transfer: platform drivers  
> A city caps ride-hail fares, cutting the typical fare from $12 to $10. There are 600 drivers, many with cars leased for a year. After one month there are 588 drivers; after one year, 450. Assume nothing else changed.  
> Compute both supply elasticities with midpoint bases, and explain the difference.

> [!check]- Answer & Why  
> Price change: $(10-12)/11 = -18.2\%$.  
> One month: $(588-600)/594 = -2.0\%$, so $E_s \approx 0.11$ (inelastic).  
> One year: $(450-600)/525 = -28.6\%$, so $E_s \approx 1.57$ (elastic).
>
> A driver still owing lease payments can't avoid them by quitting, so keeps driving if fares cover the *avoidable* costs, such as fuel and the value of their time. When the lease ends, renewing is a fresh choice and the lease cost counts again. Some drivers don't renew, and some would-be drivers never sign.

> [!question] 4. Spiral link: flats and buyers over time  
> In year 10 there are 800 flats. Suppose cheap rent has also led more people to move out of shared homes, so renters now want 1,200 flats instead of 1,100. What is the shortage? What does this say about demand elasticity, and how might flats now be allocated?

> [!check]- Answer & Why  
> The shortage is $1200 - 800 = 400$, up from 300. Buyers have also responded more strongly with time, so demand is **more elastic** in the long run here. The gap widens from both sides. Since rent can't rise to sort who gets a flat, expect waiting lists, long searches, personal connections or side payments. Some flats may stay with people who value them less than someone left waiting.

### Retention Anchors

**Primitives**

- **Price elasticity of supply:** percent change in quantity supplied ÷ percent change in price.
- **Short run / long run:** defined by what can still be changed, not by a fixed calendar length.
- **Stock adjustment:** a total moves gradually as yearly additions and losses pile up.

**Causal edges**

- Binding cap → renting and building pay less → conversions rise and new projects fall → the stock shrinks → the shortage grows.
- More time → more choices can change → supply usually becomes more elastic.
- Leases, sunk building costs and one-time conversion costs → delayed response.

**Refuted**

- "The first-year effect is the full effect." The slowest decisions may not have changed yet.
- "A rent cap helps all renters." Those who keep capped flats can gain while later searchers lose access.

## Price Floors and Unsold Surplus

## Price Floors and Unsold Surplus

### Advance Organizer

In [ch02.it01, The Rent Cap](#), a legal **maximum** price left more people wanting flats than there were flats on offer. In [ch02.it02, Rationing Without Price](#), queues, searching and side payments then decided who got them.

This unit flips the law to a legal **minimum** price. The problem to solve: if a rule says nobody may pay less than a set amount, **who still gets to sell, and what do the other sellers do?**

> [!question] Entry Prediction  
> Food-delivery riders in a town earn $6 per delivery, and 5 deliveries happen each hour. The city orders that no delivery may pay less than $8.
>
> Will the riders, all added together, earn more, less, or is it impossible to say yet? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **Impossible to say yet.** Each completed delivery pays more, but customers may order fewer. Total earnings are price times the number **actually bought**, so you need to know how strongly customers react. If you answered "more", you assumed the number of orders stays at 5, and a law about price does not force anyone to order.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: eight customers, eight riders

Each customer wants at most one delivery per hour, and each rider can make at most one. **Willingness to pay** is the most a customer would pay. **Willingness to accept** is the least a rider would work for.

| Rank | Customer pays at most | Rider accepts at least |
| --- | --- | --- |
| 1 | $10 | $2 |
| 2 | $9 | $3 |
| 3 | $8 | $4 |
| 4 | $7 | $5 |
| 5 | $6 | $6 |
| 6 | $5 | $7 |
| 7 | $4 | $8 |
| 8 | $3 | $9 |

A **price floor** is a legal minimum price: trading below it is forbidden. It is **binding** (it actually changes something) only when set **above** the market-clearing price.

#### Worked example: a floor of $8

1. **Find the starting point.** At $6, five customers will pay and five riders will work. *Why first:* a floor can only be judged against the price it replaces.
2. **Check whether it binds.** $8 is above $6, so it binds. *Why:* the old price is now illegal.
3. **Count buyers.** Only customers valuing delivery at $8 or more remain, so there are **3**. *Why:* ranks 4 and 5 now find it too expensive.
4. **Count willing sellers.** Riders accepting $8 or less number **7**. *Why:* higher pay draws in riders who stayed home before.
5. **Find what actually trades.** Only **3** deliveries happen. *Why:* a trade needs both sides, and nobody can force a customer to order.
6. **Measure the gap.** $7 - 3 = 4$ riders want work at $8 and get none. This is **excess supply**: the amount sellers offer beyond what buyers take, also called a **surplus** or glut.
7. **Count the money.** Before: $5 \times 6 = 30$. After: $3 \times 8 = 24$. Riders as a group collect **less**.

"Surplus" here means unsold supply. It is different from *producer surplus*, which means a seller's gain above the least they would accept.

#### Representational: the same market as a picture

The table's two lists follow straight-line rules: demand is $P = 11 - Q$ and supply is $P = 1 + Q$, where $P$ is price and $Q$ is deliveries per hour.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 360" role="img" aria-label="Price floor in the delivery market (svg_diagram)" width="100%" style="max-width:520px" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Price floor in the delivery market (svg_diagram)</title>  
<line x1="60" y1="310" x2="490" y2="310" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="310" x2="60" y2="15" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="24" x2="480" y2="284" stroke="`#2563eb`" stroke-width="2.5" />  
<line x1="60" y1="284" x2="480" y2="24" stroke="`#d97706`" stroke-width="2.5" />  
<line x1="60" y1="102" x2="480" y2="102" stroke="`#dc2626`" stroke-width="2" stroke-dasharray="8 4" />  
<line x1="186" y1="102" x2="354" y2="102" stroke="`#dc2626`" stroke-width="7" />  
<line x1="186" y1="102" x2="186" y2="310" stroke="currentColor" stroke-dasharray="3 4" opacity="0.6" />  
<line x1="354" y1="102" x2="354" y2="310" stroke="currentColor" stroke-dasharray="3 4" opacity="0.6" />  
<line x1="60" y1="154" x2="270" y2="154" stroke="currentColor" stroke-dasharray="3 4" opacity="0.6" />  
<circle cx="270" cy="154" r="5" />  
<circle cx="186" cy="102" r="5" />  
<circle cx="354" cy="102" r="5" />  
<text x="270" y="90" text-anchor="middle">excess supply = 4</text>  
<text x="484" y="106">floor</text>  
<text x="420" y="270">demand</text>  
<text x="420" y="40">supply</text>  
<text x="280" y="158">old price</text>  
<text x="50" y="106" text-anchor="end">8</text>  
<text x="50" y="158" text-anchor="end">6</text>  
<text x="186" y="327" text-anchor="middle">3 bought</text>  
<text x="270" y="327" text-anchor="middle">5</text>  
<text x="354" y="327" text-anchor="middle">7 offered</text>  
<text x="275" y="350" text-anchor="middle">Deliveries per hour</text>  
<text x="18" y="165" text-anchor="middle" transform="rotate(-90 18 165)">Price (dollars)</text>  
</svg>

Read across the floor line: it hits demand first (3) and supply later (7). The thick segment between them is the glut.

#### Abstract: the invariant rule

Let $F$ be the floor, $P^*$ the market-clearing price, $Q_d(F)$ the amount buyers want at $F$, and $Q_s(F)$ the amount sellers offer at $F$.

- If $F \le P^*$: nothing changes.
- If $F > P^*$: the amount traded is $Q_d(F)$, and excess supply is $Q_s(F) - Q_d(F)$.

This assumes the floor is enforced and nobody, such as a government, steps in to buy the leftovers.

#### Faded example: your turn

A market has $Q_d = 100 - 5P$ and $Q_s = 10P - 20$. A floor of $10 is imposed.

**Step 1 (done for you).** Set the rules equal: $100 - 5P = 10P - 20$, so $P^* = 8$ and $Q = 60$. The floor of $10 binds.

> [!question] Step 2  
> Find the amount traded and the excess supply.

> [!check]- Answer & Why  
> $Q_d(10) = 50$ and $Q_s(10) = 80$. **50 units trade** and excess supply is **30**. Buyers limit the trade because no one can make them buy the other 30.

> [!question] Step 3  
> Do sellers' total receipts rise or fall? Explain using elasticity.

> [!check]- Answer & Why  
> They rise from $8 \times 60 = 480$ to $10 \times 50 = 500$. Using midpoint percent changes, quantity bought falls about 18% while price rises about 22%. The ratio is about 0.82, so demand is **inelastic** over this range: the higher price outweighs the lost sales. This is the opposite of the delivery case, so a floor has no fixed effect on total receipts.

---

### First-Principles Mechanism & Misconceptions

#### Why the glut does not clear itself

Normally, a rider left without work would offer to deliver for a little less. The price would drift down, some customers would return, and some riders would leave. The floor makes that offer illegal.

Price can no longer decide who sells, so something else must. This is **rationing the right to sell**: the rule or contest that picks which willing sellers get the limited number of buyers.

```mermaid
flowchart TD
    A["Floor set above market price"] --> B["Buyers want fewer"]
    A --> C["Sellers offer more"]
    B --> D["Excess supply"]
    C --> D
    D --> E["Price is not allowed to fall"]
    E --> F["Something else picks who sells"]
    F --> G["Waiting and searching"]
    F --> H["Favouritism or licences"]
    F --> I["Extras that attract buyers"]
    F --> J["Hidden discounts below the floor"]
    D --> K["Some sellers leave for other work"]
```

#### Who gets the three slots matters

A rider's gain is the pay minus their willingness to accept. Before the floor, the five working riders gained $4+3+2+1+0 = \$10$ in total. Now 7 riders want 3 slots at $8.

| How slots are handed out | Riders' total gain | Why |
| --- | --- | --- |
| Three lowest-cost riders get them | $15 | $6+5+4$ |
| Random draw among the 7 | $9 on average | Their average minimum is $5, so $3 \times (8-5)$ |
| Waiting contest | $6 | $15$ minus about $3 \times 3$ spent waiting |

For the waiting contest, assume every rider's time is worth the same. The fourth-cheapest rider gains $3 from a slot ($8 minus $5), so would wait up to $3 worth of time. The winners must each spend about that much to stay ahead.

The floor **can** raise riders' total gain, but only under some ways of choosing. A random draw can give a slot to the $8 rider while the $2 rider sits idle, which is **misallocation** on the selling side.

#### Competing by other means

Sellers who cannot cut the posted price look for something else to offer: faster service, extra items, free waiting time, or a secret refund to the buyer. Extra quality works as a **hidden price cut**.

|  | Price ceiling | Price floor |
| --- | --- | --- |
| Binds when set | Below market price | Above market price |
| Gap created | Shortage | Excess supply |
| Who limits trade | Sellers | Buyers |
| What is rationed | Right to buy | Right to sell |
| Who competes by other means | Buyers | Sellers |
| Hidden adjustment | Waiting, side payments, worse quality | Waiting, secret discounts, added extras |

Time widens the gap. In the **short run**, the pool of riders and customer habits change little. In the **long run**, more people buy bikes and sign up, while customers learn to cook or collect their own food. Both sides respond more, so the glut tends to grow.

#### Misconception: "A floor raises every seller's income"

> [!question] Predict  
> Assume the three cheapest riders get the slots. Name a rider who is worse off than before the floor, and a customer who is worse off too.

> [!check]- Answer & Why  
> **Refute:** the rider who accepts $5 earned $6 before, a gain of $1, and now gets nothing. The customer willing to pay $7 also used to gain $1 and now goes without.
>
> **Repair:** a floor raises the price **on trades that still happen**. It does not guarantee any particular seller a trade.
>
> This also shows why "one side's loss is the other side's gain" fails. That rider and that customer could both benefit at $6, but the law forbids the deal, and **both** lose it.

The same care applies to ceilings: a rent cap does not help every would-be tenant, only those who actually get a flat.

#### Boundary conditions

- **Floor at or below the market price:** no effect for now. It can start binding if the market price later falls.
- **Government buys the leftovers:** sellers can sell all they offer at the floor, but someone must pay for the extra goods and store or dispose of them.
- **Simple-model assumption:** there are many buyers and sellers, and none can set the price alone.

A **minimum wage** is a price floor on work, so the model flags a risk of fewer jobs or hours. The size of that effect in real labor markets is disputed. One major review by Neumark and Wascher found a wide range of estimates and no consensus, while judging that the most credible studies mostly point to job losses. A 2019 review by Dube concluded that the weight of the evidence suggests the employment effects are modest. The diagram alone cannot tell you the size. [nber](https://www.nber.org/papers/W12663)[publishing.service.gov.uk](https://assets.publishing.service.gov.uk/media/6960e4e656321405090869aa/impacts_of_minimum_wages_review_of_the_international_evidence_Arindrajit_Dube_web.pdf?)

---

### Contrasting Cases

#### Same floor, different customers

Keep the riders from before. Now it is late at night and customers have few other ways to get food. Their top five values are $20, $18, $16, $14 and $6, and the rest are below $6.

|  | Evening customers | Late-night customers |
| --- | --- | --- |
| Deliveries at $6 | 5 | 5 |
| Deliveries at $8 | 3 | 4 |
| Total rider receipts | $30 → $24 | $30 → $32 |
| Riders wanting work but idle at $8 | 4 | 3 |

Late-night demand is inelastic here, so total receipts rise. **Even then**, one delivery disappears and three willing riders get nothing.

#### A historical case: airline fares

Before 1978, US airlines could not cut fares below the minimums set by the Civil Aeronautics Board. They competed instead on food, cabin crew quality, and how often they flew. In the early 1970s, only about half of seats were filled. [Airline Deregulation Act of 1978 +2](https://www.independent.org/article/2014/10/24/airline-deregulation-act-of-1978/)

The empty seats are the unsold supply, and the meals are competition by other means. This was not a floor alone, since the Board also controlled which airlines could enter or leave. [econlib](https://www.econlib.org/?p=1464)

#### Two non-examples

| Situation | Why it is not a binding price floor |
| --- | --- |
| A $5 minimum when deliveries already pay $6 | It is legal to keep trading at $6, so nothing changes |
| An auction seller refuses bids under $50 for her own lamp | This is one seller's choice (a *reserve price*). She can lower it, and no law stops others selling lamps for less |

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a binding floor creates excess supply that does not disappear.

> [!check]- Answer & Why  
> The higher price makes buyers want less and sellers offer more. The usual repair would be for unsold sellers to accept a lower price, but the floor forbids it. Both halves matter: the two responses **create** the gap, and the legal block **keeps** it there.

> [!question] 2. Discrimination  
> Which is a binding price floor?  
> (a) A legal maximum fare set below the going fare.  
> (b) A legal minimum fare set below the going fare.  
> (c) A legal minimum haircut price set above the going price.  
> (d) A stallholder who chooses not to sell mangoes under $3.

> [!check]- Answer & Why  
> **(c).** It is a legal minimum and it rules out the current price. (a) is a ceiling, (b) does not bind, and (d) is one seller's own willingness to accept, not a rule on the market.

> [!question] 3. Novel transfer  
> A town's haircut market has $Q_d = 90 - 3P$ and $Q_s = 6P - 45$. A legal minimum of $20 is set. Find the number of haircuts, the excess supply and the change in barbers' total receipts. Then predict two ways barbers might compete.

> [!check]- Answer & Why  
> Market clearing: $90 - 3P = 6P - 45$, so $P^* = 15$ and $Q = 45$. At $20, $Q_d = 30$ and $Q_s = 75$. So **30 haircuts** happen and excess supply is **45**. Receipts fall from $675 to $600 because demand is elastic over this range (midpoint ratio about 1.4).
>
> Barbers might add a free wash or beard trim, stay open longer, spend on a nicer shop, or quietly give money back. Each makes one barber more attractive without changing the posted price. These extras cost something, so a barber's gain is smaller than $20 minus the old cost suggests.

> [!question] 4. Spiral link  
> A rent cap and a delivery-pay floor both leave people disappointed. For each, say who is disappointed, what picks the winners, and what "hidden price" can appear.

> [!check]- Answer & Why  
> **Rent cap:** would-be tenants are disappointed. Queues, landlord choice or connections pick winners, and search time or side payments raise the true price of a flat.
>
> **Pay floor:** would-be riders are disappointed. Waiting, app rankings or favouritism might pick winners, and unpaid waiting or secret kickbacks lower the true pay per delivery.
>
> The shared logic: when the posted price cannot move to sort people, the sorting happens somewhere less visible.

---

### Retention Anchors

**Primitives**

- **Price floor:** a legal minimum price, binding only above the market price.
- **Excess supply:** $Q_s(F) - Q_d(F)$, the offers that find no buyer.
- **Rationing the right to sell:** whatever picks which willing sellers get to trade.

**Causal edges**

- Binding floor → fewer bought and more offered → glut.
- Price cannot fall → sellers compete by waiting, extras or hidden discounts.
- Inelastic demand → total receipts rise; elastic demand → total receipts fall.
- Longer time → larger responses → usually a larger glut.

**Refuted**

- "A floor raises every seller's income." Sellers who keep selling get a higher posted price; others lose their sales.
- "If total receipts rise, sellers all benefit." A group total can hide individuals who get nothing.

**One-line model:** a floor protects a **price**, not a **place in the market**.

## The Winners-and-Losers Ledger

## The Winners-and-Losers Ledger

### Advance Organizer

In [ch01.it07] you learned to score gains. **Consumer surplus** is what a buyer was willing to pay minus what they paid. **Producer surplus** is what a seller received minus the least they would have accepted. **Total surplus** is the two added together.

You also have three tools from this chapter:

- [ch02.it05]: whether a price rise raises total revenue depends on how strongly buyers cut back (elasticity).
- [ch02.it06]: sellers usually respond more when given more time.
- [ch02.it07]: a binding price floor (a legal minimum that actually bites) leaves unsold surplus.

The problem left to solve is bookkeeping. When a price rule changes who pays what, **which amounts moved to someone else, and which simply vanished?**

> [!question] Entry Prediction  
> Six people each want one room. Six landlords each have one room. Figures are monthly rent in dollars.
>
| Position | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Renter's maximum (A to F) | 1000 | 900 | 800 | 700 | 600 | 500 |
| Landlord's minimum (L1 to L6) | 300 | 400 | 500 | 600 | 700 | 800 |
>
> The market rent is 650, and four rooms are rented. A law now caps rent at 450, and unwilling landlords withdraw their rooms. Landlords as a group lose 600. Do renters as a group gain **more than, exactly, or less than** 600? Commit before opening.

> [!check]- Answer & Why  
> **Less.** At best, renters gain 200. Only L1 and L2 still offer rooms. The two renters who get them save money, but two others who used to have rooms now have none. Part of what landlords lost reached renters, and part reached nobody.

### Concrete-to-Abstract Model

#### The grounded case

Before the cap, A through D rent from L1 through L4 at 650.

| Group | Surplus calculation | Total |
| --- | --- | --- |
| Renters | 350 + 250 + 150 + 50 | 800 |
| Landlords | 350 + 250 + 150 + 50 | 800 |
| **Both** |  | **1600** |

After the cap, suppose the two rooms go to A and B, the renters willing to pay most.

| Group | Surplus calculation | Total |
| --- | --- | --- |
| Renters | (1000 − 450) + (900 − 450) | 1000 |
| Landlords | (450 − 300) + (450 − 400) | 200 |
| **Both** |  | **1200** |

Total surplus fell by 400. To see where everything went, split the changes into two kinds.

- A **transfer** is value that moves from one person to another. A and B each pay 200 less, and L1 and L2 each receive 200 less. The 400 that moved still exists.
- **Destroyed value** is a gain that used to exist and now goes to nobody. C and L3 no longer trade (a gain of 300 gone). D and L4 no longer trade (100 gone).

Economists call the fall in total surplus **deadweight loss**: value the market could have created but now does not. Many textbooks reserve the term for the missing trades and list other waste separately. In this course it covers all destroyed value.

#### The picture

**Rent cap ledger (svg_diagram), amounts in dollars per month**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 360" width="100%" role="img" aria-label="Step supply and demand for six rooms. A cap at 450 moves 400 from landlords to renters and destroys 400 from two lost trades." font-family="sans-serif" font-size="12">  
<rect x="60" y="185" width="140" height="60" fill="`#3b82f6`" opacity="0.3" />  
<rect x="200" y="140" width="70" height="90" fill="`#ef4444`" opacity="0.3" />  
<rect x="270" y="170" width="70" height="30" fill="`#ef4444`" opacity="0.3" />  
<path d="M60,30 V320 H500" fill="none" stroke="currentColor" />  
<path d="M60,80 H130 V110 H200 V140 H270 V170 H340 V200 H410 V230 H480" fill="none" stroke="`#3b82f6`" stroke-width="2.5" />  
<path d="M60,290 H130 V260 H200 V230 H270 V200 H340 V170 H410 V140 H480" fill="none" stroke="`#f59e0b`" stroke-width="2.5" />  
<path d="M60,185 H340" stroke="currentColor" stroke-dasharray="5 4" />  
<path d="M60,245 H480" stroke="`#ef4444`" stroke-width="2" />  
<g fill="currentColor">  
<text x="54" y="189" text-anchor="end">650</text>  
<text x="54" y="249" text-anchor="end">450</text>  
<text x="486" y="249">Cap</text>  
<text x="135" y="76">Demand: renter maximum</text>  
<text x="480" y="132" text-anchor="end">Supply: landlord minimum</text>  
<text x="130" y="219" text-anchor="middle">Moved: 400</text>  
<text x="235" y="165" text-anchor="middle">Lost 300</text>  
<text x="305" y="182" text-anchor="middle">100</text>  
<text x="200" y="338" text-anchor="middle">2</text>  
<text x="340" y="338" text-anchor="middle">4</text>  
<text x="480" y="338" text-anchor="middle">6</text>  
<text x="280" y="355" text-anchor="middle">Rooms</text>  
<text x="60" y="22" text-anchor="middle">Rent</text>  
</g>  
</svg>

The blue rectangle changes owner. The red areas disappear.

#### The invariant

$$
\text{Change in total surplus} = \text{Change for renters} + \text{Change for landlords}
$$

$$
-400 = (+200) + (-600)
$$

Each transfer appears once as a plus and once as a minus, so **transfers cancel in the total**. Whatever remains is value created or destroyed.

#### The response-chain ledger

A **response-chain ledger** is a six-line record that follows a rule from its first effect to its final score.

```mermaid
flowchart TD
    A["1. Direct effect: does the rule bite? Who is short?"] --> B["2. Rationing: who gets the scarce thing?"]
    B --> C["3. Responses: what do people now do?"]
    C --> D["4. Time path: what changes later?"]
    D --> E["5. Transfers: who pays whom?"]
    D --> F["6. Destroyed value: what does nobody get?"]
```

### Worked → Faded Practice + Misconception Repair

#### Worked example: the full rent-cap ledger

**1. Direct effect.** The cap of 450 is below the market rent of 650, so it bites. Six renters want rooms. In the long run, two are offered. The shortage is 4.  
*Why first:* a cap above 650 would change nothing, and the rest of the ledger would be empty.

**2. Rationing method.** Price can no longer decide who gets a room, so something else must: a queue, a lottery, personal connections or landlord screening.  
*Why it matters:* nothing guarantees A and B win. If E and F get the rooms, total surplus is only (600 − 300) + (500 − 400) = 400.

**3. Behavioral responses.** Renters search and queue. Some offer side payments. Landlords may cut upkeep, or move rooms to uses the cap does not cover.  
*Why:* people who still value a room above 450 look for other ways to compete for it.

**4. Time path.** Suppose the landlord minimums above apply once owners have time to sell or convert. In the first month an empty room earns nothing, so all four stay rented.

|  | First month | Later |
| --- | --- | --- |
| Rooms rented | 4 | 2 |
| Moved from landlords to renters | 800 | 400 |
| Lost from missing trades | 0 | 400 |

*Why:* supply responds more with time. This table assumes rooms go to those who value them most.

**5. Transfers (later).** L1 and L2 transfer 400 to the renters who get their rooms.

**6. Destroyed value (later).** At least 400. Add 800 if E and F hold the rooms instead of A and B, which is called **misallocation**. Add the value of time spent queuing, because nobody receives those lost hours.

A side payment differs from a queue. A 200 "key fee" handed to a landlord is a transfer. Waiting time worth 200 is destroyed.

#### Misconception repair

**"Price controls only move money around, so one side's loss is the other's equal gain."**

Here landlords lose 600 while renters gain 200. The 400 gap is not hidden in anyone's pocket. It is the value of two trades that no longer happen. From [ch01.it04], both sides gain from a voluntary trade, so blocking one costs both.

**"A cap helps the renters it is aimed at."** It helps A and B. C and D had rooms and now have none. A group can gain overall while many of its members lose.

A ledger does not settle whether a policy is fair. Surplus counts willingness to pay, which depends partly on income. Someone may accept destroyed value to protect particular tenants. The ledger shows what that choice costs and who bears it.

#### Faded practice: ice after a storm

The weekly market for bags of ice follows these linear rules, where $P$ is dollars per bag and $Q$ is bags.

- Demand: $P = 20 - Q$
- Supply: $P = 4 + Q$

The city caps the price at $9. Assume the available bags go to those who value them most.

**Given:** Setting $20 - Q = 4 + Q$ gives $Q = 8$ and $P = 12$. At $9, sellers offer $9 - 4 = 5$ bags and buyers want $20 - 9 = 11$. The shortage is 6 bags. A line forms.

> [!question] Your step  
> Calculate (a) the transfer, (b) the value destroyed by missing trades, and (c) state what the waiting line adds.

> [!check]- Answer & Why  
> **(a)** The transfer is $(12 - 9) \times 5 = 15$ dollars. Only the 5 bags still sold carry the lower price from seller to buyer.
>
> **(b)** At 5 bags, demand's price is $20 - 5 = 15$ and supply's price is $9$. The lost triangle has height $15 - 9 = 6$ and width $8 - 5 = 3$, so its area is $\tfrac{1}{2} \times 6 \times 3 = 9$ dollars.
>
> **(c)** The value of the time spent in line is also destroyed. The seller does not receive it. The size of this loss cannot be calculated without knowing how long people wait and what that time is worth to them.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A customer pays $3 extra to a delivery courier. Another spends time worth $3 waiting for a delivery. Why does only one count as destroyed value, assuming the same delivery happens either way?

> [!check]- Answer & Why  
> The extra fee leaves the customer and arrives with the courier. One loses 3, the other gains 3, and total surplus is unchanged. The waiting costs the customer 3 and gives nobody anything, so total surplus falls by 3.

> [!question] 2. Write a new ledger  
> An app-based delivery market has many customers and couriers. Each wants to buy or make at most one delivery per hour.
>
| Position | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Customer's maximum fee | 16 | 14 | 12 | 10 | 6 |
| Courier's minimum fee | 2 | 4 | 6 | 8 | 10 |
>
> The market fee is $9, with 4 deliveries. A rule sets a minimum fee of $11, all paid to the courier. The three couriers with the lowest minimums get the orders, but each must wait online for time worth $3 to get one.
>
> Write all six ledger lines. Are couriers as a group better off?

> [!check]- Answer & Why
>
> 1. **Direct effect:** the floor bites. Customers want 3 deliveries and 5 couriers offer, so 2 couriers are surplus.
> 2. **Rationing:** the right to make a delivery goes to those who wait for orders. Here they are the three with the lowest minimums.
> 3. **Responses:** couriers stay online longer to compete for orders. One customer stops ordering.
> 4. **Time path:** a fee of 11 may attract more couriers over time, lengthening waits. The size of that response is not given.
> 5. **Transfers:** customers pay couriers $(11 - 9) \times 3 = 6$ more.
> 6. **Destroyed value:** the fourth trade is lost, worth $10 - 8 = 2$. Waiting destroys $3 \times 3 = 9$. The total is 11.
>
> **Couriers are worse off.** Before, their surplus was $7 + 5 + 3 + 1 = 16$. After, it is $(11-2) + (11-4) + (11-6) - 9 = 12$. The higher fee looks like a gain, but waiting and the lost delivery more than use it up. This result depends on the numbers. With little or no waiting, couriers as a group would gain.
>
> **Check:** customer surplus falls from 16 to 9. The combined change is $(-7) + (-4) = -11$, which matches line 6.

### Retention Anchors

**Core primitives**

- **Transfer:** one person's loss is another's equal gain.
- **Destroyed value:** someone loses a gain that nobody else receives.
- **Deadweight loss:** the fall in total surplus.
- **Response-chain ledger:** direct effect, rationing, responses, time path, transfers, destroyed value.

**Causal edges**

- Binding cap → shortage → another rationing method → waiting, side payments or lower quality.
- More time → larger supply response → often fewer trades and a larger loss.
- Binding floor → excess supply → competition to be chosen → possible waste that eats the gain.

**Boundary conditions**

- A non-binding cap or floor leaves the market price and quantity unchanged in this model.
- The smallest-loss case requires the scarce units to reach those who gain most from them.
- These scores assume a competitive market where each trade affects only its buyer and seller. The next unit, *The Generator Next Door*, asks what changes when a neighbor also has to live with the noise.

## Chapter 2 Synthesis: Price Controls and the Chain of Responses

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Price control"] --> B{"Is it binding?"}
    B -->|No| C["No change to price or quantity"]
    B -->|"Yes: ceiling below market price"| D["Shortage"]
    B -->|"Yes: floor above market price"| E["Excess supply"]

    X["Demand or supply shifts"] --> B
    F["Elasticity of demand and supply"] --> D
    F --> E
    T["More time to adjust"] --> F

    D --> G["Another rule picks the buyers"]
    D --> H["Side doors: lower quality, side payments, exit"]
    G --> I["Waiting and search costs"]
    G --> J["Possible misallocation"]
    H -->|"Exit reduces supply"| D

    E --> K["Another rule picks the sellers"]
    E --> L["Waiting, extras, hidden discounts"]

    F --> M["Total receipts after a price change"]

    C --> N["Winners and losers ledger"]
    I --> N
    J --> N
    H --> N
    K --> N
    L --> N
    M --> N
    N --> O["Transfers: one gains what another loses"]
    N --> P["Destroyed value: nobody receives it"]
```

**The chapter in one line:** check whether the control binds, find the gap, ask how people respond over time, then sort gains and losses.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Ceiling** vs **floor** | A legal maximum binds *below* the market price | A legal minimum binds *above* the market price | Thinking "ceiling" means a high price |
| **Binding** vs **non-binding** | The rule blocks the market price | The market price is already allowed | Predicting a shortage or glut just because a rule exists |
| **Shortage** vs **excess supply** | Buyers cannot find units | Sellers cannot find buyers | Subtracting in the wrong order, or rationing the wrong side |
| **Legal price** vs **full price** | Asking what the rule limits | Asking what the buyer really gives up | Ignoring waiting, fees and lost quality |
| **Elasticity** vs **slope** | Comparing *percentage* responses | Comparing changes in *units* of price and quantity | Calling demand inelastic only because the line looks steep |
| **Demand elasticity** vs **supply elasticity** | Asking how strongly buyers respond | Asking how strongly sellers respond | Explaining fewer units offered with buyer behavior |
| **Short run** vs **long run** | Some important choices are still locked in | More of those choices can change | Treating the first effect as the full effect |
| **Total receipts** vs **individual gain** | Adding up price × units sold | Asking which seller actually sells | "Revenue rose, so every seller gained" |
| **Transfer** vs **destroyed value** | Someone else receives what was lost | Nobody receives it | Counting a discount as new value, or waiting as a payment to the seller |

### Interleaved Practice Set

For each one, decide which idea applies before calculating.

> [!question] Problem 1: The drought  
> Water drums sell for $6. The town sets a maximum price of $8. Months later, a drought raises demand, and without the rule the price would be $11.
>
> What does the rule do before and during the drought? During the drought, name two ways people might respond.

> [!check]- Answer & Why  
> **Before:** the cap is not binding. $8 is above the market price of $6, so drums still sell for $6.
>
> **During:** the cap becomes binding because $8 is below $11. More drums are wanted than offered at $8, so there is a shortage.
>
> **Possible responses:** queues, sales to friends first, under-filled drums, required "delivery fees," or sellers taking water to places without the cap.
>
> **Why:** a rule that did nothing yesterday can start to matter when demand or supply shifts.

> [!question] Problem 2: The haircut minimum  
> Haircuts cost $10, and 100 are sold each week. A minimum price of $12 is set. Buyers now want 90, and barbers offer 120.
>
> A barber says, "Demand is inelastic, so all of us are better off." Check both halves of the claim.

> [!check]- Answer & Why  
> **Elasticity (midpoint method):**
>
> - Quantity change: 10 ÷ 95 ≈ 10.5%
> - Price change: 2 ÷ 11 ≈ 18.2%
> - Size: 10.5 ÷ 18.2 ≈ 0.58, so demand is **inelastic** over this stretch.
>
> **Receipts:** they rise from $10 × 100 = $1,000 to $12 × 90 = $1,080.
>
> **"All of us are better off":** this does not follow. Barbers offer 120 haircuts but sell only 90, leaving 30 unsold. A barber who keeps enough customers can gain, while another may lose most or all of them.
>
> Higher receipts also do not show higher profit, especially if barbers now spend money competing for customers.

> [!question] Problem 3: Same cap, different goods  
> Goods A and B each sell 200 units at $10. Each gets a cap of $8.
>
| At $8 | Good A | Good B |
| --- | --- | --- |
| Quantity demanded | 260 | 210 |
| Quantity supplied, first month | 180 | 180 |
| Quantity supplied, after two years | 120 | 120 |
>
> Which has the more elastic demand? Which has the larger shortage? Does the larger shortage mean that more trades have disappeared?

> [!check]- Answer & Why  
> **Demand:** A is more elastic. Using midpoints, A is about **1.17** and B is about **0.22**.
>
> **Shortages:**
>
|  | A | B |
| --- | --- | --- |
| First month | 80 | 30 |
| After two years | 140 | 90 |
>
> **Lost trades:** they are the same for both goods, 20 in the first month and 80 after two years. The number traded is limited by what sellers offer.
>
> A has the larger shortage because more *extra* buyers want it at $8. Those extra requests are not trades that existed before. The money value of the lost trades could still differ between A and B.
>
> Supply becomes more elastic with time (about 0.47 at first, then 2.25).

> [!question] Problem 4: Fill in the ledger  
> A meal sells for $10, and 100 are sold. A $7 cap cuts sales to 80. Each successful buyer now waits in line, at a time cost of $2.
>
> The 20 lost meals were worth $220 to buyers and cost sellers $170 to make. Assume the 80 meals go to those who value them most, and nobody else waits.
>
> How much is transferred, and how much total value is destroyed?

> [!check]- Answer & Why  
> **Transfer:** ($10 − $7) × 80 = **$240** from sellers to buyers.
>
> **Destroyed value:**
>
> - Lost trades: $220 − $170 = $50
> - Waiting: $2 × 80 = $160
> - Total: **$210**
>
> **Why:** the discount moves money between people. The waiting time and the missed trades give nobody a matching gain.
>
> **Check by group:** buyers gain $240, lose $160 by waiting and lose $20 on missed meals, for a net gain of $60. Sellers lose $240 plus $30, or $270. Together: $60 − $270 = −$210.

### Novel Transfer Challenge

> [!question] The exam-season tutors  
> Private tutoring costs $20 an hour, and 500 hours are taught each month. Just before exams, a town caps the price at $12. Tutors can also teach online to students elsewhere, where the cap does not apply.
>
| At $12 | Hours |
| --- | --- |
| Wanted by local students | 700 |
| Offered this month | 460 |
| Offered next year | 300 |
>
> 1. Find the shortage now and next year, assuming demand does not change.
> 2. An official says, "Students will save $8 × 500 = $4,000 a month." What is wrong with this for next year?
> 3. Some tutors add a required $5 "materials fee" for materials that are worth nothing to students. What is the full money price?
> 4. The town bans the fee. Does that solve the problem?
> 5. Name one transfer and two possible sources of destroyed value.

> [!check]- Answer & Why  
> **1. Shortage:** 700 − 460 = **240 hours** now, and 700 − 300 = **400 hours** next year. More tutors have had time to move online or change jobs.
>
> **2. The savings claim:** only 300 hours can be bought at the capped rate next year. The price effect is at most $8 × 300 = **$2,400**, before fees, waiting or lower quality. It also leaves out the students who lost access.
>
> **3. Full money price:** $12 + $5 = **$17** an hour. Search, travel and waiting costs would add to this.
>
> **4. Banning the fee:** it closes one side door, but the shortage remains. Tutors might enlarge classes, prepare less, choose students through personal ties or move more hours online. Enforcement changes which response pays.
>
> **5. The ledger:**
>
> - **Transfer:** the lower price on hours still taught moves money from tutors to students. A materials fee moves some of it back.
> - **Destroyed value:** worthwhile lessons that no longer happen, and time spent searching or waiting. Lower quality can destroy value too, if students lose more than tutors save.
>
> **Carry this forward:** "Who pays less?" is only the first question. Also ask who can still buy, what they give up and what happens after people have time to respond.


# Spillovers and Shared Resources

## The Generator Next Door: Externalities

## The Generator Next Door: Externalities

### Advance Organizer

So far you have scored a deal by what the **buyer** and **seller** get from it. This unit adds a person the scorecard left out: someone who feels the effects of the deal but had no say in it. Call that person a **bystander**.

This opens Chapter 3, on spillovers (effects that spill onto others). It answers one question: **when everyone in a deal is happy, can the deal still make people worse off overall, and which way will the quantity be wrong?**

Two refreshers:

- **Deciding at the margin (ch01.it03):** keep doing "one more" while its extra benefit covers its extra cost.
- **Surplus (ch01.it07):** the gain from a sale is the buyer's value minus the seller's cost, and the price only splits that gain between them.

> [!question] Entry Prediction  
> A food stall runs on a smoky generator. A buyer values one plate at $8. It costs the vendor $6 to make. They trade at $7. The smoke from making that plate does $4 of damage to a neighbor's drying laundry.
>
> Did this sale make the three people, taken together, better or worse off? By how much? Commit to a number.

> [!check]- Answer & Why  
> **Worse off by $2.** The buyer gains $8 − $7 = $1. The vendor gains $7 − $6 = $1. The neighbor loses $4. The total is 1 + 1 − 4 = −2.
>
> Both people who agreed to the sale gained, which is why it happens. The loss sits with the person who was never asked.

---

### Intuition to Formalism

#### The concrete scene

The **buyer** hands over money and the **vendor** hands over a plate. That is **the deal**. Meanwhile **generator smoke** drifts over the fence onto the **neighbor's laundry**, and she has to wash it again. She is **not in the deal**: she neither pays nor gets paid.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![A buyer and vendor exchange a plate at a food stall while smoke from the stall's generator drifts over a fence onto a neighbor's drying laundry.](Attachments/ch03_it01_v1.jpg)
*The deal has two parties. The damage lands on a third.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

The damage to the neighbor is an **external cost**: a cost that lands on someone other than the people making the decision. We measure it in money as the smallest payment that would leave her just as well off as without the smoke (her willingness to accept).

#### Worked example: how many plates?

These are toy numbers. Each line is one more plate, and each plate's smoke costs the neighbor $4.

| Plate | Buyer's value | Vendor's cost | Gain to the two traders | Neighbor's harm | Gain to all three |
| --- | --- | --- | --- | --- | --- |
| 1st | $14 | $3 | +$11 | $4 | +$7 |
| 2nd | $12 | $4 | +$8 | $4 | +$4 |
| 3rd | $10 | $5 | +$5 | $4 | +$1 |
| 4th | $8 | $6 | +$2 | $4 | **−$2** |
| 5th | $6 | $7 | −$1 | $4 | −$5 |

1. **What happens?** Traders look at their own gain. It stays positive through plate 4, so **4 plates** are sold. Plate 5 fails because it isn't worth it even to them.
2. **What would be best for all three?** Count the neighbor too. The gain stays positive only through plate 3, so **3 plates** is best.
3. **Why the gap?** Plate 4 is worth $2 to the traders but costs the neighbor $4. It passes their test and fails the wider one.
4. **What is lost?** At 3 plates the total gain is 7 + 4 + 1 = $12. At 4 plates it is $10. The missing $2 is **deadweight loss**: value destroyed, which nobody receives.

#### The invariant rule

Now name the two margins.

- The **private margin** counts only what reaches the decider. It predicts what *will* happen.
- The **social margin** counts what reaches anyone, decider included. It tells you what *would be best* for total surplus.

"Social" here just means "everybody affected." Writing MPC for marginal private cost, MEC for marginal external cost and MSC for marginal social cost:

$$
MSC = MPC + MEC
$$

The same move works for benefits. An **external benefit** is a gain that lands on a bystander. With MPB, MEB and MSB for the private, external and social marginal benefits:

$$
MSB = MPB + MEB
$$

> **Rule:** People continue while $MPB \ge MPC$. Total surplus is largest if they continue while $MSB \ge MSC$. Wherever those two tests disagree, the quantity is wrong.

#### The same idea as a picture

When there are many stalls and buyers, the steps in the table smooth into lines.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 340" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Private versus social cost (svg_diagram)</title>  
<line x1="60" y1="290" x2="490" y2="290" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="290" x2="60" y2="20" stroke="currentColor" stroke-width="1.5" />  
<polygon points="180,122 220,98 220,146" fill="`#f0a030`" fill-opacity="0.55" />  
<line x1="60" y1="50" x2="420" y2="266" stroke="`#2b7bd6`" stroke-width="2.5" />  
<line x1="60" y1="242" x2="420" y2="26" stroke="`#2e9e5b`" stroke-width="2.5" />  
<line x1="60" y1="194" x2="340" y2="26" stroke="`#d9534f`" stroke-width="2.5" />  
<line x1="180" y1="122" x2="180" y2="290" stroke="currentColor" stroke-dasharray="4 4" />  
<line x1="220" y1="98" x2="220" y2="290" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="180" y="307" text-anchor="middle" fill="currentColor">best</text>  
<text x="232" y="307" text-anchor="middle" fill="currentColor">market</text>  
<text x="425" y="270" fill="currentColor">Buyers' value</text>  
<text x="420" y="45" fill="currentColor">Sellers' own cost</text>  
<text x="235" y="22" fill="currentColor">Social cost</text>  
<text x="245" y="122" fill="currentColor">Deadweight loss</text>  
<line x1="242" y1="119" x2="212" y2="121" stroke="currentColor" />  
<text x="275" y="330" text-anchor="middle" fill="currentColor">Quantity (plates)</text>  
<text x="20" y="160" text-anchor="middle" fill="currentColor" transform="rotate(-90 20 160)">Price or cost per plate (svg_diagram)</text>  
</svg>

The vertical gap between the two cost lines is the neighbors' harm per plate. The shaded triangle is the value destroyed by plates whose social cost is higher than their value to buyers.

#### Faded example: your turn

> [!question] Fill in steps 2 to 4  
> Buyers' willingness to pay follows $P = 20 - Q$. Sellers' own marginal cost follows $P = 4 + Q$. Each plate also does $4 of harm to neighbors.
>
> 1. *(Done for you)* Market: $20 - Q = 4 + Q$, so $Q = 8$ and $P = 12$.
> 2. Social marginal cost rule: $P = $ ____
> 3. Best quantity: ____
> 4. Deadweight loss (a triangle): ____

> [!check]- Answer & Why  
> 2. $P = 4 + Q + 4 = 8 + Q$. You add the external cost on top of the sellers' own cost because both are real costs of the plate.  
> 3. $20 - Q = 8 + Q$, so $Q = 6$. The market makes 2 plates too many.  
> 4. At $Q = 8$, social cost is 16 and buyers' value is 12, a gap of 4. The excess quantity is 2. The area is $\frac{1}{2} \times 2 \times 4 = 4$, so **$4**.
>
> The loss is not the whole $32 of harm (8 plates × $4). Much of that harm comes with plates that are worth more than their full cost.

---

### First-Principles Mechanism & Misconceptions

#### Why it happens

A decider responds to the costs and benefits that **reach** them. Fuel reaches the vendor because he pays for it. The smoke damage does not, so it never enters his "one more plate?" test. The price can't carry it either: buyers and sellers settle the price from their own values and costs.

```mermaid
flowchart LR
    B["Buyer's value"] --> D{"One more plate?"}
    C["Vendor's own cost"] --> D
    D -- "yes" --> G["Generator runs"]
    G --> S["Smoke"]
    S --> N["Neighbor's cost"]
    N -. "does not feed back" .-> D
```

Competition does not repair this. More stalls competing can push the price toward the sellers' **own** cost, and the neighbor's cost is still missing from it.

#### Boundary conditions

- **Who bears it matters.** Smoke that stings the vendor's own eyes is a private cost. He already weighs it.
- **Harm through prices is different.** If a cheaper stall takes your customers, you are hurt, but what you lose shows up as gains to the buyers and the new seller. That is mainly a transfer (plus any new gains), and it is not an external cost.
- **A small spillover may change nothing.** In the table, if the harm were $1 per plate, plate 4 would still give +$1 overall. The market's 4 plates would be best, although the neighbor is still hurt.

So the precise prediction is: an external cost leads to **too much or just right**, and an external benefit leads to **too little or just right**.

#### Misconception 1

> [!question] Predict  
> "Both sides agreed freely, so the trade can't harm anyone." True or false? What exactly does agreement prove?

> [!check]- Answer & Why  
> **Refute:** False. Plate 4 was freely traded and cost the neighbor $4.
>
> **Repair:** Free agreement is good evidence that *the people agreeing* expect to gain. It says nothing about people who were never asked. Trade is not a fixed pie where one side's gain is the other's loss, but a gain for both traders can still come with a loss for a third person.

#### Misconception 2

> [!question] Predict  
> "Smoke is harmful, so the right number of plates is zero." Use the table to test this.

> [!check]- Answer & Why  
> **Refute:** At 0 plates the total gain is $0. At 3 plates it is $12, even after subtracting all the smoke damage. Banning the activity would throw that away.
>
> **Repair:** Ask whether the **next unit's** benefit covers its **full** cost. Zero is right only if even the first unit fails that test. Here, a harm of $12 per plate would do it: 14 − 3 − 12 = −1.

---

### Contrasting Cases

#### Worked example: a benefit that spills over

A shop owner chooses how many hours to leave a bright lamp on after closing. Electricity costs $3 an hour. The lamp also lights a dark bus stop, worth $2 an hour to the people waiting there.

| Hour | Owner's benefit | Cost | Benefit to people at the stop | Social benefit |
| --- | --- | --- | --- | --- |
| 1st | $6 | $3 | $2 | $8 |
| 2nd | $4 | $3 | $2 | $6 |
| 3rd | $2 | $3 | $2 | $4 |
| 4th | $0 | $3 | $2 | $2 |

1. The owner compares her own benefit with $3, so she stops after **2 hours**.
2. Counting the bus stop, hour 3 is worth $4 and costs $3. Hour 4 is worth only $2. So **3 hours** is best.
3. The lamp is **under-used**, and $1 of possible gain is lost. The cause is the same as with smoke: an effect missing from the decider's margin, this time a good one.

#### Side by side

| Case | Who decides | Effect outside the decision | Prediction |
| --- | --- | --- | --- |
| Generator smoke | Buyer and vendor | Cost to neighbor | Possibly too much |
| Lamp at the bus stop | Shop owner | Benefit to people waiting | Possibly too little |
| Flu shot | Person choosing the shot | Can lower others' chance of catching flu | Possibly too little |
| **Non-example:** cheaper rival stall opens | Rival and buyers | Old vendor loses sales through the market | Not an externality |

**The test:** name the decider, then name anyone affected *directly* (not just through prices) whose gain or loss the decider does not feel.

---

### Exit Check

Answer from memory before opening each one.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain *why* an external cost can lead to too much of an activity. Use the words "private" and "social."

> [!check]- Answer & Why  
> The decider continues while private benefit covers private cost. Social cost is higher because it also includes the harm to bystanders. So some units pass the private test while failing the social one, and those units destroy value.
>
> If your answer was "because people are selfish," sharpen it. The key is which costs enter the comparison. Even a kind vendor who doesn't know about the laundry would make the same choice.

> [!question] 2. Discrimination  
> Which are externalities, and in which direction?  
> (a) A drummer practices late beside a light sleeper.  
> (b) Another bidder outbids you at an auction.  
> (c) A homeowner plants a front garden that passers-by enjoy.

> [!check]- Answer & Why  
> (a) **External cost.** The sleeper bears it and doesn't choose it, so practice may run too long.  
> (b) **Not an externality.** Your disappointment comes through the price. The item goes to someone who bid more for it, which is how the auction is meant to sort buyers.  
> (c) **External benefit.** The homeowner may plant less than would be best.

> [!question] 3. Novel transfer  
> A delivery app offers a rider a $2 bonus to rush one trip. Assume the faster arrival is also worth $2 to the customer. Rushing gives the rider a 1-in-1,000 chance of a $1,000 injury to herself, and a 1-in-1,000 chance of a $3,000 injury to a pedestrian. Assume she judges these risks accurately and pays nothing for the pedestrian's injury.
>
> Will she rush? Should she, by total surplus? Would your answer change if speed were worth $6 to the customer and the bonus were $6?

> [!check]- Answer & Why  
> Use chance-weighted averages. Her own expected cost is $\frac{1}{1000} \times 1000 = 1$ dollar. The pedestrian's is $\frac{1}{1000} \times 3000 = 3$ dollars.
>
> **Will she?** Yes: $2 bonus is more than $1 private cost.  
> **Should she?** No: $2 value is less than $1 + $3 = $4 social cost. This is over-doing.  
> **At $6:** she still rushes, and now it is also best, since $6 is more than $4. The risk to the pedestrian is still real, but the benefit covers the full cost.
>
> The bonus itself is money moving to the rider. What rushing *creates* is the value of speed to the customer.

> [!question] 4. Spiral link (ch01.it03 and ch01.it04)  
> On plate 4 (value $8, vendor's cost $6, harm $4), could a different price between $6 and $8 make the sale good for all three together?

> [!check]- Answer & Why  
> **No.** Any price in that range lets both traders gain, and it only moves their combined $2 between them. The neighbor still loses $4, so the total stays −$2. The problem is that this extra plate is made at all, not how its gain is split.

---

### Retention Anchors

**Primitives**

- **External cost:** harm to a bystander, missing from the decider's margin.
- **External benefit:** gain to a bystander, also missing from it.
- **Private margin** predicts behavior. **Social margin** judges it.

**Causal edges**

- Cost escapes the decider → activity can be over-done → deadweight loss.
- Benefit escapes the decider → activity can be under-done → gains left unclaimed.

**Refuted**

- "Voluntary means harmless." Voluntary speaks only for those who agreed.
- "Harmful means the right amount is zero." Compare the next unit's full cost with its benefit.

**Next (ch03.it02):** how to get the decider to take the harm into account, by pricing it or capping it.

## Pricing or Capping the Harm

## Pricing or Capping the Harm

### Advance Organizer

**Where you are.** In *The Generator Next Door*, you saw that an **external cost** is harm that falls on people outside a decision, so the private cost of an activity sits below its social cost. This unit asks which policy closes that gap, and at what cost.

**Tools you will reuse.**

- From *One More Trip*: keep going while the benefit of the next step covers its cost.
- From *Elasticity*: elasticity compares the percent change in a quantity with the percent change in a price.

**The problem.** Two ice plants run smoky generators beside a neighborhood. Cutting smoke costs the plants money, while the benefit goes to the neighbors. Left alone, a competitive ice market gives neither plant a reason to cut. The city must decide **who cuts, and by how much**.

Economists call cutting pollution **abatement**.

> [!question] Entry Prediction  
> Each plant releases 10 tonnes of smoke a month. Plant A can cut smoke cheaply, while Plant B finds it expensive. The city wants 8 fewer tonnes in total.
>
> 1. Is it cheapest for each plant to cut 4?
> 2. If the city instead charges for every tonne released, without assigning any cuts, which plant cuts more?

> [!check]- Answer & Why
>
> 1. No, not when their costs differ. Moving a tonne of cutting from the expensive plant to the cheap one leaves total smoke unchanged and saves money.
> 2. Plant A. Each plant cuts a tonne when cutting costs less than paying the charge, and A has more tonnes that pass this test.

### Concrete-to-Abstract Model

#### Concrete: the cost of each next tonne

The **marginal abatement cost** is the extra cost of cutting one more tonne.

| Tonne cut | Plant A | Plant B |
| --- | --- | --- |
| 1st | $10 | $30 |
| 2nd | $20 | $60 |
| 3rd | $30 | $90 |
| 4th | $40 | $120 |
| 5th | $50 | $150 |
| 6th | $60 | $180 |
| 7th | $70 | $210 |
| 8th | $80 | $240 |

**Uniform rule (each cuts 4).** A spends $10 + 20 + 30 + 40 = $100. B spends $30 + 60 + 90 + 120 = $300. The total is **$400**.

**Cheapest 8 tonnes.** Pick the eight smallest entries from both columns together. That takes six from A ($210) and two from B ($90), for a total of **$300**.

This is **least-cost abatement**: reaching a given total cut with the smallest total cutting cost.

#### Representational: one price, two different answers

Suppose the city charges $60 for every tonne released. A plant cuts a tonne if cutting costs $60 or less, and otherwise pays the charge. A cuts 6 and B cuts 2.

The picture below is a smooth version of the table.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" aria-label="Plant A's flat cost line reaches the charge of 60 at 6 tonnes. Plant B's steep cost line reaches it at 2 tonnes. At 4 tonnes each, A's next-tonne cost is 40 and B's is 120.">  
 <title>One price, unequal cuts (svg_diagram)</title>  
 <line x1="70" y1="300" x2="600" y2="300" stroke="currentColor" stroke-width="1.5" />  
 <line x1="70" y1="300" x2="70" y2="35" stroke="currentColor" stroke-width="1.5" />  
 <line x1="70" y1="300" x2="590" y2="213.3" stroke="`#1c7ed6`" stroke-width="3" />  
 <line x1="70" y1="300" x2="590" y2="40" stroke="`#e8590c`" stroke-width="3" />  
 <line x1="70" y1="235" x2="590" y2="235" stroke="`#2f9e44`" stroke-width="2.5" />  
 <line x1="200" y1="235" x2="200" y2="300" stroke="currentColor" stroke-dasharray="3 3" />  
 <line x1="460" y1="235" x2="460" y2="300" stroke="currentColor" stroke-dasharray="3 3" />  
 <line x1="330" y1="170" x2="330" y2="300" stroke="currentColor" stroke-dasharray="7 5" opacity="0.6" />  
 <circle cx="200" cy="235" r="5" fill="`#e8590c`" />  
 <circle cx="460" cy="235" r="5" fill="`#1c7ed6`" />  
 <circle cx="330" cy="170" r="4" fill="`#e8590c`" />  
 <circle cx="330" cy="256.7" r="4" fill="`#1c7ed6`" />  
 <g font-family="sans-serif" font-size="13" fill="currentColor">  
 <text x="70" y="24">Cost of next tonne cut (dollars)</text>  
 <text x="495" y="72" text-anchor="end">Plant B (steep)</text>  
 <text x="590" y="203" text-anchor="end">Plant A (flat)</text>  
 <text x="76" y="228">Charge = 60</text>  
 <text x="322" y="160" text-anchor="end">Equal cuts: 4 each</text>  
 <text x="339" y="183">120</text>  
 <text x="339" y="274">40</text>  
 <text x="62" y="239" text-anchor="end">60</text>  
 <text x="62" y="174" text-anchor="end">120</text>  
 <text x="62" y="109" text-anchor="end">180</text>  
 <text x="62" y="44" text-anchor="end">240</text>  
 <text x="70" y="318" text-anchor="middle">0</text>  
 <text x="200" y="318" text-anchor="middle">2</text>  
 <text x="330" y="318" text-anchor="middle">4</text>  
 <text x="460" y="318" text-anchor="middle">6</text>  
 <text x="590" y="318" text-anchor="middle">8</text>  
 <text x="330" y="343" text-anchor="middle">Tonnes cut by one plant</text>  
 </g>  
</svg>

At 4 tonnes each, B's last tonne costs $120 while A's costs only $40. That gap is wasted money.

#### Two instruments that use a price

A **corrective per-unit charge** (also called a Pigouvian tax) is a fee on each unit of harm, set equal to the external cost of that unit. Here, assume each tonne does $60 of harm to neighbors. The $60 charge makes each plant face that harm in its own decision.

A **tradable permit cap** limits total pollution by issuing a fixed number of permits. Each permit allows one tonne, and plants may buy and sell them. Here the cap is 12 permits.

```mermaid
flowchart TD
    G["Goal: less smoke from two plants"]
    G --> U["Uniform rule: each cuts 4"]
    G --> C["Charge: 60 per tonne released"]
    G --> P["Cap: 12 tradable permits"]
    U --> U1["Regulator decides who cuts"]
    U1 --> U2["12 tonnes released, cutting cost 400"]
    C --> C1["Each plant cuts while cost is 60 or less"]
    C1 --> C2["A cuts 6, B cuts 2, cutting cost 300"]
    P --> P1["Permits trade while both sides gain"]
    P1 --> P2["A cuts 6, B cuts 2, cutting cost 300"]
```

#### Abstract: the invariant

Write the cost lines as $MC_A = 10q_A$ and $MC_B = 30q_B$, where $q$ is tonnes cut. To cut 8 at least cost:

$$
10q_A = 30q_B, \qquad q_A + q_B = 8
$$

$$
10q_A = 30(8 - q_A) \;\Rightarrow\; q_A = 6,\; q_B = 2,\; MC = 60
$$

> [!important] Invariant  
> At least cost, the last tonne cut costs the same at every plant that still has room to adjust either way. A common price produces this, because each plant compares its own cost with the same number.

**Elasticity check.** Raise the charge from $60 to $90, and A goes from 6 to 9 tonnes while B goes from 2 to 3. A adds more tonnes, but both rise by the same percentage (40% on the midpoint base, matching the 40% price rise). Both have an elasticity of 1. The flatter line means more **tonnes per dollar**, which is not the same as a larger **percent response**.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: trading the 12 permits

**Step 1: Set the start.** The city gives each plant 6 free permits. Each releases 10 tonnes without cutting, so each must first cut 4.  
*Why:* this is the same starting point as the uniform rule.

**Step 2: Look for a gain.** A can cut one extra tonne and sell the freed permit. B can buy it and cut one tonne less.  
*Why:* a trade happens when B's saving exceeds A's extra cost.

| Trade | A's extra cost | B's saving | Joint gain |
| --- | --- | --- | --- |
| 1st permit | $50 (5th tonne) | $120 (4th tonne) | $70 |
| 2nd permit | $60 (6th tonne) | $90 (3rd tonne) | $30 |
| 3rd permit | $70 (7th tonne) | $60 (2nd tonne) | −$10, no trade |

**Step 3: Find the price.** Any price from $60 to $70 supports exactly two trades. Take $65.  
*Why:* A will sell two permits but not a third, and B wants two but not a third.

**Step 4: Check both sides.**

| Plant | Cutting cost | Permit money | Net cost | Without trade |
| --- | --- | --- | --- | --- |
| A | $210 | receives $130 | $80 | $100 |
| B | $90 | pays $130 | $220 | $300 |

Both gain, so trade here is not "one side wins what the other loses." Smoke released is 4 + 8 = **12 tonnes**, exactly the cap.

**Step 5: Compare with the charge.** The cuts are identical, but the bills differ. Under the $60 charge, A also pays $240 on its remaining smoke and B pays $480. That $720 is a **transfer** to the city, not resources used up.

Cutting 8 tonnes avoids $480 of harm. Net of cutting costs, society gains $180 with a price instrument and $80 with the uniform rule.

#### Faded step: your turn

> [!question] A print shop and a dye shop  
> Each releases 12 units. The k-th unit cut costs $20k at shop C and $30k at shop D. So C's costs run 20, 40, 60, … and D's run 30, 60, 90, …
>
> The city wants 10 units cut.
>
> 1. **Given:** the uniform rule makes each cut 5, at a cost of $300 for C and $450 for D.
> 2. **You:** under a $120 charge, how much does each cut?
> 3. **You:** what is the total cutting cost, and the saving over the uniform rule?
> 4. **You:** with 7 permits each, who sells, how many, and in what price range?

> [!check]- Answer & Why
>
> - **Cuts:** C cuts 6 and D cuts 4, because those are the last units costing $120 or less.
> - **Cost:** C spends $420 and D spends $300, a total of $720. The uniform rule costs $750, so the saving is $30.
> - **Trade:** C sells 1 permit to D. C's extra cut costs $120, and D avoids a $150 cut.
> - **Price:** $120 to $140. Above $140, C would want to sell a second permit. Below $120, D would want to buy a second one, and C would not sell even the first.
> - **Why:** the plants' costs determine who cuts. The starting permits determine who has to buy from whom.

#### Misconception repair

> [!warning] "Making every firm cut equally is the cheapest route"  
> Equal cuts make the **quantities** match. Least cost needs the **marginal costs** to match. In the ice case, equal quantities cost $400 and equal marginal costs cost $300. The two coincide only if the cost conditions happen to make equal cuts equalize marginal costs, as with identical plants.

> [!warning] "Permit trading lets total pollution rise above the cap"  
> A buyer may release more, but only because the seller must release less. A went from 6 permits to 4, and B went from 6 to 8. The total stayed at 12.
>
> This depends on enforcement. If smoke is not measured, or cheating is not penalized, actual releases can exceed the permits held.

**Where the fixed total is not enough.** A cap controls *how much* is released, not *where*. If B sits beside a school and buys permits, local harm can rise while the total stays the same. Trading works best when a tonne does similar harm wherever it is released.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> The regulator does not know either plant's costs. Why can a single price still split the cutting at least cost?

> [!check]- Answer & Why  
> Each plant knows its own costs and cuts every tonne that is cheaper to cut than to pay for. Both compare with the **same price**, so their marginal costs line up. No cheaper reshuffling of cuts remains.
>
> Under a charge, the regulator still needs cost information to predict the **total** cut. Under a cap, the total is fixed, and trading reveals the price.

> [!question] 2. A new filter arrives  
> A new filter halves every entry in the ice-plant cost table. Each plant still starts with 10 tonnes of smoke. Predict cuts and price under (a) the unchanged $60 charge and (b) the unchanged 12-permit cap.

> [!check]- Answer & Why  
> The new cost lines are $5q_A$ and $15q_B$.
>
> **(a) Charge:** A cuts all 10 tonnes, since even its 10th costs only $50. B cuts 4. Releases fall to 6 tonnes, and the price stays at $60. A has hit a limit, so its marginal cost need not equal B's.
>
> **(b) Cap:** total cutting stays at 8, so $5q_A = 15(8 - q_A)$. A cuts 6, B cuts 2, releases stay at 12, and the permit price falls to about $30.
>
> **Why:** a charge holds the price steady and lets quantity respond. A cap holds quantity steady and lets price respond.

> [!question] 3. Charging the wrong thing  
> A city taxes each block of ice instead of each tonne of smoke. Would a plant install a smoke filter? When would total smoke barely fall?

> [!check]- Answer & Why  
> The tax gives no reason to install a filter, because a cleaner block pays the same tax as a dirty one. Smoke falls only if ice output falls. If ice buyers respond weakly to price (inelastic demand), output and smoke barely change, although the city still collects revenue.
>
> **Why:** an incentive changes the behavior it is attached to. Charge the harm to reward every way of reducing it.

### Retention Anchors

| Instrument | City fixes | Market decides | A cost surprise shows up in |
| --- | --- | --- | --- |
| Uniform rule | each plant's cut | no reallocation | total cutting cost |
| Per-unit charge | price of releasing | cuts and total releases | total releases |
| Tradable cap | total releases | permit price and who cuts | permit price |

**Core primitives**

- **Corrective per-unit charge:** a fee per unit of harm, equal to its external cost.
- **Tradable permit cap:** a fixed total, with permits that can be bought and sold.
- **Least-cost abatement:** matching marginal cutting costs across sources.

**Causal edges**

- Common price → each firm cuts while cost is at or below price → cheap cutters cut more.
- Differing marginal costs → gain from shifting cuts → permit trade.
- Lower cutting costs → more cutting under a charge, or a lower permit price under a binding cap.

**Boundary conditions**

- Releases must be measured and the rules enforced.
- Location must matter little, or trading may concentrate harm.
- A charge is "corrective" only if it matches the external cost. A cap can also be set too loose or too tight.
- A cap looser than what firms would release anyway does not bind.
- These examples hold ice output fixed. A charge or permit price can also raise ice prices and reduce output, a second-order effect that depends on elasticity.

## Bargaining over Spillovers

## Bargaining over Spillovers

### Advance Organizer

In *The Generator Next Door*, you saw that an **external cost** (a cost landing on someone who did not choose the activity) can make an activity run past the efficient level. You also met two public fixes: a per-unit charge and a tradable permit cap.

This unit asks whether **the neighbors can fix the problem themselves**. You will learn to predict three things:

- the level they end up at
- who pays whom
- when no deal happens at all

**One refresher:** in *Why Both Sides of a Trade Can Gain*, a trade helps both sides when the buyer's willingness to pay is above the seller's willingness to accept, at any price in between.

Three new terms:

| Term | Plain meaning |
| --- | --- |
| **Property-right assignment** | The rule saying who gets to decide, such as "Ben may run his generator" or "Ana is entitled to quiet" |
| **Coase bargaining** | A voluntary deal where one side pays the other to change how much of the spillover happens (named after economist Ronald Coase) |
| **Transaction costs** | What it costs to make and keep a deal, beyond the payment itself: finding people, meeting, measuring harm, writing terms, enforcing them |

### Entry Prediction

> [!question] Commit before reading on  
> Ben runs a generator in the evening to keep his shop open. The noise and fumes disrupt Ana's tutoring next door.
>
| Hour of running | Ben's extra benefit | Ana's extra harm |
| --- | --- | --- |
| 1st | $50 | $15 |
| 2nd | $40 | $20 |
| 3rd | $25 | $30 |
| 4th | $10 | $35 |
>
> Ana and Ben can talk easily. How many hours will the generator run if **Ben** has the right to run it? How many if **Ana** has the right to quiet? Write down both numbers and who pays.

> [!check]- Answer & Why  
> **2 hours in both cases.** If Ben holds the right, Ana pays him to cut hours 3 and 4. If Ana holds the right, Ben pays her to allow hours 1 and 2.
>
> The level matches because both deals compare the same benefit and harm for each hour. The money flows in opposite directions.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Find the efficient level

An hour adds to total surplus only if Ben's benefit is at least Ana's harm.

- Hour 1: $50 against $15, so it adds $35.
- Hour 2: $40 against $20, so it adds $20.
- Hour 3: $25 against $30, so it loses $5.
- Hour 4: $10 against $35, so it loses $25.

The efficient level is **2 hours**, with a total net benefit (benefits minus harms) of $55.

#### Step 2: Worked example, Ben holds the right

1. **Starting point: 4 hours.** Every hour benefits Ben, and Ana's harm does not come out of his pocket.
2. **Hour 4:** Ben would accept anything above $10 to switch off. Ana would pay up to $35. A deal exists.
3. **Hour 3:** Ben needs at least $25. Ana would pay up to $30. A deal exists.
4. **Hour 2:** Ben needs at least $40. Ana would pay only $20. No deal.
5. **Result:** 2 hours, and **Ana pays Ben**.

#### Step 3: Worked example, Ana holds the right

1. **Starting point: 0 hours.** Ana chooses quiet unless she is paid.
2. **Hour 1:** Ben would pay up to $50. Ana would accept anything above $15. A deal exists.
3. **Hour 2:** Ben would pay up to $40. Ana needs at least $20. A deal exists.
4. **Hour 3:** Ben would pay only $25. Ana needs at least $30. No deal.
5. **Result:** 2 hours, and **Ben pays Ana**.

#### Step 4: See both paths

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" width="100%" role="img" aria-label="Two bargaining paths meet at two hours. When Ben holds the right, the level falls from four hours to two. When Ana holds the right, it rises from zero hours to two.">  
<title>Two starting points, one destination (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="80" y1="115" x2="560" y2="115" />  
<line x1="80" y1="108" x2="80" y2="122" />  
<line x1="200" y1="108" x2="200" y2="122" />  
<line x1="320" y1="108" x2="320" y2="122" />  
<line x1="440" y1="108" x2="440" y2="122" />  
<line x1="560" y1="108" x2="560" y2="122" />  
<line x1="320" y1="40" x2="320" y2="104" stroke-dasharray="5 5" />  
<line x1="320" y1="148" x2="320" y2="180" stroke-dasharray="5 5" />  
<line x1="560" y1="75" x2="336" y2="75" />  
<line x1="80" y1="165" x2="304" y2="165" />  
</g>  
<g fill="currentColor">  
<polygon points="324,75 340,68 340,82" />  
<polygon points="316,165 300,158 300,172" />  
<circle cx="560" cy="75" r="5" />  
<circle cx="80" cy="165" r="5" />  
<g font-size="14" text-anchor="middle" font-family="sans-serif">  
<text x="320" y="28">Efficient level: 2 hours</text>  
<text x="445" y="62">Ben has right: Ana pays</text>  
<text x="195" y="192">Ana has right: Ben pays</text>  
<text x="80" y="140">0 h</text>  
<text x="200" y="140">1 h</text>  
<text x="320" y="140">2 h</text>  
<text x="440" y="140">3 h</text>  
<text x="560" y="140">4 h</text>  
</g>  
</g>  
</svg>

#### Step 5: The general rule

A unit of activity changes hands through bargaining when:

$$
\text{buyer's willingness to pay} > \text{seller's willingness to accept}
$$

- **The right sets the starting point and the direction of payment.** The side without the right pays the side with it.
- **The benefits and harms set the destination.** Bargaining continues until no further change helps both sides.
- **Transaction costs decide whether the trip happens.** A deal is worth making only if its total gain exceeds the cost of making it.

#### Faded example: your turn

> [!question] Complete the steps  
> Carlo's woodshop is next to Dina's photo studio. **Dina has the right to quiet.**
>
| Hour of sawing | Carlo's extra benefit | Dina's extra harm |
| --- | --- | --- |
| 1st | $70 | $10 |
| 2nd | $55 | $20 |
| 3rd | $40 | $30 |
| 4th | $15 | $45 |
>
> Given: the start is 0 hours. For hour 1, a deal exists at any price between $10 and $70.
>
> Now find: (a) the final number of hours, (b) who pays whom, (c) the price range for the 3rd hour, and (d) what changes if Carlo holds the right.

> [!check]- Answer & Why  
> (a) **3 hours.** Hours 2 and 3 have benefit above harm, while hour 4 does not ($15 against $45).
>
> (b) **Carlo pays Dina**, because she holds the right he needs.
>
> (c) **Between $30 and $40.** Below $30 Dina refuses, and above $40 Carlo refuses.
>
> (d) The start becomes 4 hours, and Dina pays Carlo between $15 and $45 to drop the 4th hour. The level is still 3.

### First-Principles Mechanism & Misconceptions

#### Why bargaining can work

If the current level is inefficient, one more change would create more value for one side than it takes from the other. That difference is money left on the table. A payment can split it so both sides come out ahead of where they started.

This is a gain from trade. The thing traded is **permission to make noise, or a promise to stop**.

#### Why a clear right matters

You cannot sell what nobody knows you own. If Ana and Ben disagree about who may decide, they argue about who should pay before they can discuss hours. Courts, laws and contracts make the right clear and the deal enforceable.

#### Misconception 1: "Only a government mandate can correct a spillover"

> [!question] Predict  
> Instead of letting Ana and Ben bargain, a council orders **zero** generator hours. Compare the total net benefit with their deal.

> [!check]- Refute & Repair  
> **Refute:** the ban gives a total of $0. Their deal gives $55. The ban removes Ana's harm but also removes benefits that were larger than that harm.
>
> **Repair:** a mandate is one tool among several. It can work well when bargaining fails, but choosing the right level requires knowing the benefits and harms. Government can also help by defining and enforcing the right, then letting people trade.

#### Misconception 2: "Same level, so it matters to nobody who holds the right"

> [!question] Predict  
> Suppose each hour's price is set halfway between the two sides' limits. Measured against a silent evening with no payments, how does each person do under each assignment?

> [!check]- Refute & Repair  
> **Refute:**
>
| Who holds the right | Payment | Ben's result | Ana's result | Total |
| --- | --- | --- | --- | --- |
| Ben | Ana pays $22.50 + $27.50 = $50 | $90 + $50 = **$140** | −$35 − $50 = **−$85** | $55 |
| Ana | Ben pays $32.50 + $30 = $62.50 | $90 − $62.50 = **$27.50** | −$35 + $62.50 = **$27.50** | $55 |
>
> Ben is $112.50 better off when he holds the right, and Ana is that much worse off.
>
> **Repair:** separate two questions. **Efficiency** asks how large the total is. **Distribution** asks who gets it. Bargaining can give the same answer to the first and very different answers to the second. Which assignment is *fair* is not settled by the efficiency calculation.

#### When bargaining collapses

In Ben and Ana's case, moving from Ben's starting point to 2 hours gains $30. Moving from Ana's starting point to 2 hours gains $55.

Now suppose making any deal costs $40:

- **Ben holds the right:** $30 is less than $40, so there is no deal. The generator runs **4 hours**.
- **Ana holds the right:** $55 is more than $40, so they deal. It runs **2 hours**.

So when transaction costs are large enough to matter, **the assignment can change the level, not only the money**.

Large numbers are a common source of such costs. Suppose a factory has the right to run a night shift worth $3,000 to it. The shift causes $5,000 of harm, so stopping it would gain $2,000.

| Who bears the $5,000 harm | Cost of organizing, at $15 per household | Result |
| --- | --- | --- |
| 2 households | $30 | Gain exceeds cost, so a deal is likely |
| 200 households | $3,000 | Cost exceeds the $2,000 gain, so the shift runs |

The total harm is identical. What changes is the number of people who must be found, informed, collected from and kept to the terms.


```mermaid
flowchart TD
    A["A spillover between parties"] --> B{"Is the right clear and enforceable?"}
    B -- "No" --> C["Dispute: unclear what can be bought or sold"]
    B -- "Yes" --> D{"Is the gain from a deal larger than the cost of making it?"}
    D -- "Yes" --> E["Bargain: the side without the right pays, level moves toward efficient"]
    D -- "No" --> F["Level stays where the right holder chooses"]
```

#### Boundary conditions

The prediction of "same level either way" is weaker when:

- **Money limits or attitudes change the values.** Ana might be unable to pay much for quiet, yet demand a lot to give up quiet she already has.
- **Each side misjudges or bluffs about the other's limit.** Even two people can then fail to agree.
- **Someone affected is left out.** A deal between Ana and Ben ignores harm to a third neighbor.
- **The parties can change over time.** A second-order effect of paying people to tolerate noise could be that more people set up where they can collect payment.

### Contrasting Cases

| Case | What is present | Prediction | Why |
| --- | --- | --- | --- |
| **A.** A farm's runoff harms one fish pond downstream; a contract can be checked with a water test | Two parties, clear right, cheap to verify | Deal likely | The gain can easily exceed the cost of dealing |
| **B.** Exhaust from thousands of drivers harms thousands of residents | Huge numbers, hard to trace harm to each driver | Private bargaining very unlikely | Transaction costs swamp the process; a charge or other public rule may do better |
| **C.** Two neighbors dispute whether a shared wall may carry loud speakers | Two parties, unclear right | Deal may stall | Neither knows who should be paying |
| **Non-example.** A new bakery sells cheaper bread and the old bakery loses customers | A loss that arrives through buyers' choices and prices | Not the kind of spillover this unit treats | The old seller's lost sales move to the new seller and buyers gain from the lower price; no pollution-like harm bypasses the market |

Small numbers help, but they are not enough on their own. Compare A with C.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why bargaining can reach the same level under either assignment. What condition must hold?

> [!check]- Answer & Why  
> Under either assignment, a change happens only when it is worth more to one side than it costs the other. Both deals therefore compare the same benefits and harms. The right changes the starting point and who pays.
>
> Key conditions: the right is clear, transaction costs are small compared with the gain, and the assignment does not substantially change how much each side values the hours.

> [!question] 2. Discrimination  
> Which is most likely to be solved by private bargaining?  
> (i) A café's late music bothers the one tenant upstairs, and the lease says the tenant is entitled to quiet after 10 pm.  
> (ii) Airport noise affects 40,000 homes.  
> (iii) Two shop owners disagree about who controls an alley where one parks a noisy truck.

> [!check]- Answer & Why  
> **(i).** It has two parties and a clear right, so the café knows whom to pay. Case (ii) faces large organizing costs. Case (iii) has few parties but an unclear right.

> [!question] 3. Novel transfer  
> A gym's evening classes shake a clinic below.
>
| Class | Gym's extra benefit | Clinic's extra harm |
| --- | --- | --- |
| 1st | $80 | $30 |
| 2nd | $50 | $35 |
| 3rd | $20 | $60 |
>
> Making any deal costs $50 in legal work. For each assignment, find the number of classes and the total net benefit after deal costs. Is reaching the efficient class count always better here?

> [!check]- Answer & Why  
> **Gym holds the right:** it starts at 3 classes. Dropping the 3rd gains $60 − $20 = $40, which is less than $50. No deal occurs. Total: $150 − $125 = **$25**.
>
> **Clinic holds the right:** it starts at 0. Allowing two classes gains ($80 − $30) + ($50 − $35) = $65, which exceeds $50. They deal. Total: $65 − $50 = **$15**.
>
> **No.** The clinic-right case reaches 2 classes but uses $50 to get there. The gym-right case stays at 3 and ends with more net benefit. Deal costs use up real time and effort, so they count in the total.

> [!question] 4. Spiral link to gains from trade  
> Ben holds the right, and Ana pays him $30 to drop the 4th hour (benefit to Ben $10, harm to Ana $35). Someone says, "Ben gained $30, so Ana must have lost." Evaluate.

> [!check]- Answer & Why  
> Compare each with **no deal**. Ben receives $30 and gives up $10, so he gains $20. Ana pays $30 and avoids $35 of harm, so she gains $5. Both are better off, and the total gain is $25.
>
> The $30 payment is a transfer. The $25 gain comes from stopping an hour whose harm was larger than its benefit. Ana can still resent that Ben holds the right, but agreeing to the deal improves her position given that rule.

### Retention Anchors

**Primitives**

- **Property-right assignment:** who gets to decide.
- **Coase bargaining:** paying to change the level of a spillover.
- **Transaction costs:** the costs of making and keeping the deal.

**Causal edges**

- Clear right → a known starting point and a known payer.
- Gain larger than deal cost → movement toward the efficient level.
- More affected parties → usually higher deal costs → bargaining more likely to fail.
- High deal costs → the assignment can determine the level.

**Refuted misconceptions**

- "Only a mandate works." Private deals can work when rights are clear and dealing is cheap.
- "Same level means the right doesn't matter." It can shift large sums between people.

**Next:** *The Crowded Fishing Bay*.

## The Crowded Fishing Bay

## The Crowded Fishing Bay

### Advance Organizer

**Where this fits.** In the generator unit, one person's choice pushed a cost onto a neighbor who had no say. Here the people causing the harm and the people suffering it are **the same group**, all taking from one shared stock.

**The problem it solves.** You will be able to look at a shared thing (fish, groundwater, a free road), predict how heavily it gets used, and test whether a proposed rule changes that.

**Two refreshers**

- **Deciding at the margin** (One More Trip): take one more step only while its added benefit covers its added cost.
- **External cost** (The Generator Next Door): a cost that lands on someone other than the decision maker, so the private margin (what the chooser counts) differs from the social margin (what everyone together bears).

**Three words for this unit**

- **Fish stock:** the fish alive in the water now.
- **Regrowth:** the new fish the stock produces each season.
- **Fleet:** all the boats fishing the bay.

> [!question] Entry Prediction  
> A bay is open to anyone. Running a boat costs $50 a day, including what its owner could have earned elsewhere. With 4 boats, each brings in $140 of fish. Each extra boat lowers every boat's catch by $20.
>
> Where will the number of boats stop? Will the fleet as a whole gain more there than it did with 4 boats? Commit to a number and a yes or no.

> [!check]- Answer & Why  
> It stops at **8 boats**, and the fleet gains far **less**: $80 a day in total, compared with $360 at 4 boats. Each new owner compares only their own catch with their own $50. The catch they take away from everyone else never enters that comparison.

### Intuition to Formalism

#### Step 1: The concrete bay

Assumptions: each owner has one identical boat, anyone may fish, and the selling price of fish does not change with how much this bay supplies.

The table shows the **settled daily catch**, meaning what each fleet size brings in after the fish stock has had several seasons to adjust to it.

| Boats | Catch per boat | Total catch | Total added by this boat | Total running cost | Fleet's leftover gain |
| --- | --- | --- | --- | --- | --- |
| 1 | 200 | 200 | +200 | 50 | 150 |
| 2 | 180 | 360 | +160 | 100 | 260 |
| 3 | 160 | 480 | +120 | 150 | 330 |
| 4 | 140 | 560 | +80 | 200 | **360** |
| 5 | 120 | 600 | +40 | 250 | 350 |
| 6 | 100 | 600 | 0 | 300 | 300 |
| 7 | 80 | 560 | −40 | 350 | 210 |
| 8 | 60 | 480 | −80 | 400 | **80** |
| 9 | 40 | 360 | −120 | 450 | −90 |

All money figures are dollars per day. "Leftover gain" is total catch minus total running cost.

#### Step 2: Worked example, the 5th owner

1. **Her own comparison.** She would catch 120 and spend 50. She gains 70, so she goes. *Why:* this is the only money that reaches or leaves her pocket.
2. **What happens to the others.** Each of the 4 existing boats drops from 140 to 120. Together they lose $4 \times 20 = 80$. *Why:* the same stock is now split among more boats and supports less catch for each.
3. **The bay's comparison.** Her boat adds only $120 - 80 = 40$ to the total catch, but costs 50 to run. The fleet's leftover gain falls from 360 to 350.
4. **The gap.** The trip is worth $+70$ to her and $-10$ to the fleet. The difference, 80, is the external cost.

#### Step 3: Your turn, the 7th owner

> [!question] Faded Example  
> Six boats are fishing. (a) Does a 7th owner go? (b) How much catch do the other six lose together? (c) By how much does the fleet's leftover gain change?

> [!check]- Answer & Why  
> (a) **Yes.** Her catch of 80 beats her cost of 50.  
> (b) $6 \times 20 = 120$.  
> (c) Her boat adds $80 - 120 = -40$ to the total catch and also burns 50 in running cost, so the change is $-90$ (from 300 to 210).  
> *Why it still happens:* she receives the whole 80 of her catch, while the 120 loss is spread over other people.

The 8th owner also goes (60 is more than 50). The 9th stays home (40 is less than 50). **The fleet stops growing at 8.**

#### Step 4: How the stock gets depleted

A newly arrived boat does not see the settled numbers at first. The fish are still there in the first season, so its catch looks better than the table says. The shrinking stock shows up later, after the owner has already bought the boat.

**Figure: the depletion loop**

```mermaid
flowchart TD
    A["Owner compares own catch with own running cost"] -->|"catch covers cost"| B["One more boat goes out"]
    B --> C["More fishing pressure on the same fish"]
    C --> D["Fewer fish left to breed"]
    D --> E["Stock settles lower"]
    E --> F["Every boat catches less"]
    F -->|"next owner checks again"| A
    A -->|"catch no longer covers cost"| G["Fleet stops growing"]
```

#### Step 5: Two views of the next boat

**Figure: own catch versus what the boat adds to the total (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" width="100%" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Own catch versus added total catch by boat number (svg_diagram)</title>  
<g stroke="currentColor" fill="none">  
<line x1="70" y1="30" x2="70" y2="350" />  
<line x1="70" y1="230" x2="610" y2="230" opacity="0.4" />  
<line x1="70" y1="180" x2="610" y2="180" stroke-dasharray="10 4 2 4" />  
<line x1="302" y1="30" x2="302" y2="350" stroke-dasharray="2 5" opacity="0.6" />  
<line x1="534" y1="30" x2="534" y2="350" stroke-dasharray="2 5" opacity="0.6" />  
</g>  
<polyline fill="none" stroke="`#2f7ed8`" stroke-width="3" points="128,30 186,50 244,70 302,90 360,110 418,130 476,150 534,170 592,190" />  
<polyline fill="none" stroke="`#d9534f`" stroke-width="3" stroke-dasharray="8 5" points="128,30 186,70 244,110 302,150 360,190 418,230 476,270 534,310 592,350" />  
<g text-anchor="end">  
<text x="62" y="34">200</text>  
<text x="62" y="134">100</text>  
<text x="62" y="234">0</text>  
<text x="62" y="334">−100</text>  
</g>  
<g text-anchor="middle">  
<text x="128" y="370">1</text>  
<text x="186" y="370">2</text>  
<text x="244" y="370">3</text>  
<text x="302" y="370">4</text>  
<text x="360" y="370">5</text>  
<text x="418" y="370">6</text>  
<text x="476" y="370">7</text>  
<text x="534" y="370">8</text>  
<text x="592" y="370">9</text>  
<text x="340" y="392">Boat number</text>  
<text x="302" y="20">Best for fleet: 4</text>  
<text x="534" y="20">Open access: 8</text>  
</g>  
<text x="380" y="92" fill="`#2f7ed8`">Own catch (solid)</text>  
<text x="220" y="272" fill="`#d9534f`">Added to total (dashed)</text>  
<text x="80" y="196">Running cost: 50</text>  
</svg>

Owners follow the **solid** line until it drops below cost. The fleet would do best by following the **dashed** line.

#### Step 6: The invariant rule

Let $c(n)$ be the catch per boat with $n$ boats, and $k$ the cost of running one boat.

- **An owner goes** if $c(n) \geq k$.
- **The fleet gains** from that boat only if its added total catch is at least $k$:

$$
\underbrace{c(n)}_{\text{own catch}} - \underbrace{(n-1)\times[c(n-1)-c(n)]}_{\text{catch taken from others}} \geq k
$$

The first test leaves out the second term. That omission is the whole problem.

### First-Principles Mechanism & Misconceptions

#### Naming what you just saw

A **common resource** is something that (1) many people can take from, with no one easily able to stop them, and (2) is used up as it is taken, so one person's take leaves less for others.

The **tragedy of the commons** is the overuse that follows: each user collects the full gain from taking more but bears only part of the damage, so total use runs past the level that is best for the group.

Note what this does **not** require. Nobody has to be foolish, dishonest, or unaware that the stock is shrinking.

#### Predict, refute, repair

> [!question] Predict  
> "These families depend on the bay, so they will naturally conserve it." Suppose there are 8 boats and one owner, Ana, stays home to protect the stock. What happens?

> [!check]- Answer & Why  
> **Refute:** Ana gives up her $10 of leftover gain. Settled catch for the other 7 rises from 60 to 80, so her sacrifice goes to them. Because access is open, an 8th boat now expects 60 or more and takes her place.  
> **Repair:** Depending on a resource gives you a reason to want **everyone** to hold back. It does not make holding back alone pay. A fish you leave in the water is not saved for you. Restraint works when the others, including newcomers, are bound too.

#### Where the result changes

| Condition | Effect | Why |
| --- | --- | --- |
| One owner controls the whole bay and can keep others out | Stops at 4 boats | The harm to the other boats is now the owner's own loss |
| Running cost rises to $190 | Only 1 boat, no overuse | No second boat covers its cost |
| Running cost falls to $30 | 9 boats | Cheaper trips make smaller catches worth taking |
| A nearby factory closes | Likely more boats | Owners' outside earnings fall, so the opportunity cost of fishing falls |
| A small, stable group can watch each other | Overuse can be prevented | They can make rules, spot cheating, and penalize it |

The tragedy is a risk of **open, unmanaged** use, not a law of nature. Elinor Ostrom, who received the 2009 Nobel Memorial Prize in economics, documented communities that managed fisheries, forests and irrigation water for generations with their own rules and monitoring.

Could the fishers simply pay each other to stay home, as in Coase bargaining? With open access, paying one owner to stay home invites another to show up. Without a way to exclude newcomers, and with many people to organize, transaction costs can sink the deal.

#### Which rule stops it?

**Access rules** limit who may fish, when, where, or with what gear. A **quota** limits how much may be taken, either as one shared total or as individual shares. Test every rule with one question: **what does it do to the next boat's comparison?**

**Worked test 1: a daily charge per boat.** The 5th boat's external cost is 80, so charge $80.

- 4th boat: $140 - 50 - 80 = +10$, so it goes.
- 5th boat: $120 - 50 - 80 = -10$, so it stays home.

The fleet stops at 4. But the authority collects $4 \times 80 = 320$, leaving fishers only 40 in total, **less than the 80 they had before**. Total gain rose to 360, yet fishers lose unless the money comes back to them. Expect them to oppose it.

**Worked test 2: one shared catch limit of 560 a day.** Assume this keeps the stock healthy and boats split the 560 evenly.

- With 11 boats, each gets about 51, which covers 50, so the 11th goes.
- With 12 boats, each gets about 47, so the 12th stays home.

The stock is protected, but 11 boats spend 550 to catch 560. The gain is almost entirely burned in running costs. Real fleets would also race to catch their fill before the limit closes the day.

> [!question] Faded Test: individual quotas  
> Now the 8 current owners each get the right to 70 of the 560, and no one else may fish. (a) What does each owner gain? (b) If these rights can be rented between owners and one boat can land 140, what happens?

> [!check]- Answer & Why  
> (a) $70 - 50 = 20$ each, or 160 in total. A newcomer has no share, so the fleet cannot grow, and no one needs to race.  
> (b) An owner staying ashore would accept anything above 20 for their share. A second owner gains $(140-50) - 20 = 70$ by adding it, so will pay up to 70. Both benefit at any price in between. Four boats end up fishing and the total gain reaches 360.  
> *Why:* this works like a tradable permit cap. The limit protects the stock, and trading removes unnecessary boats.

**What can still go wrong**

- **Limiting only the number of boats:** owners may buy bigger engines or nets, or fish longer. Pressure moves to whatever is not limited.
- **Closed seasons:** they can protect breeding fish, but boats may fish much harder on open days.
- **Quotas set too high:** a rule that is obeyed can still deplete the stock.
- **Weak monitoring:** an unchecked limit leaves each owner's comparison nearly unchanged.

### Contrasting Cases

| Case | Hard to stop users? | Does one's take leave less? | Common resource? | What to look at |
| --- | --- | --- | --- | --- |
| Farms pumping from one underground water source | Often, yes | Yes | **Yes** | Pumping limits or charges per unit |
| A free city road at rush hour | Yes | Yes, road space and travel time | **Yes** | A charge for peak-hour use |
| A family's privately owned fishpond | No, outsiders can be kept out | Yes | **No** | The owner bears the future loss |
| Downloading a public-domain book | Yes | No | **No** | Nothing gets used up |

**A real warning.** Canada halted northern cod fishing off Newfoundland in 1992 after the stock collapsed. Catch limits had existed, but they were set too high, partly on overly hopeful stock estimates. Having a quota is not the same as having a quota that protects the stock.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain why the 8th boat goes out even though it lowers the bay's total catch.

> [!check]- Answer & Why  
> Its owner receives all 60 of its catch and pays 50, so going pays. It also lowers 7 other boats by 20 each, a loss of 140 that the owner does not bear. The boat therefore adds $60 - 140 = -80$ to total catch. A good answer names both the **private comparison** and the **harm left out**.

> [!question] 2. Discrimination  
> Which is a common resource?  
> (a) A village pasture any household may graze  
> (b) A rice field one family owns and farms  
> (c) An online video that any number can watch without slowing it for others  
> (d) Bread on sale in a shop

> [!check]- Answer & Why  
> **(a).** Households are hard to keep out, and grass eaten by one animal is gone for the rest. In (b) and (d), others can be stopped from taking. In (c), one viewing leaves no less for the next.

> [!question] 3. Novel transfer: a pricing policy  
> To help fishers, the government pays $40 of each boat's $50 daily cost, with open access. Using the table pattern, find the new fleet size, the fishers' total gain, and the public spending. Did the policy help?

> [!check]- Answer & Why  
> Owners now face a cost of 10. Catch per boat falls by 20 with each boat, so the 10th catches 20 and goes, while the 11th would catch 0 and stays.
>
> - Fishers gain $10 \times (20 - 10) = 100$, only 20 more than before.
> - The public spends $10 \times 40 = 400$.
> - Counting the true cost, the bay yields $200 - 500 = -300$, compared with $+80$ before.
>
> **Why:** the cheaper trip draws more boats, which competes away most of the help and depletes the stock further. The first-order effect is lower costs. The second-order effect is more fishing.

> [!question] 4. Spiral link  
> For the 6th boat, find the private gain, the external cost, and the social gain. Then say how this differs from the generator next door.

> [!check]- Answer & Why  
> Private gain: $100 - 50 = +50$. External cost: $5 \times 20 = 100$. Social gain: $50 - 100 = -50$. The owner goes because, at the margin, only the private figure is compared.  
> **Difference:** the generator's harm runs from one user to a bystander. In the bay, every user imposes harm on every other user and receives it too, through the shared stock.

### Retention Anchors

**Primitives**

- **Common resource:** hard to keep people out, and what one takes is gone for others.
- **Tragedy of the commons:** overuse because users count their own gain but not the harm to others.
- **Access rules and quotas:** limits on who, when, how, or how much.

**Causal edges**

- Own catch covers own cost → one more boat → smaller stock → lower catch for all.
- Cheaper trips or poorer outside jobs → more boats → more depletion.
- A shared total limit alone → protects the stock but can still waste the gain on extra boats.
- Enforced individual shares that can be traded → no race, and fewer boats can do the fishing.

**Refuted**

- "People naturally conserve what they depend on." Restraint alone mostly benefits other users.
- "Any limit solves it." The level, the thing limited, and enforcement all matter.
- "Shared resources are always ruined." Well-designed, monitored rules can sustain them.

**Next:** this unit showed people taking too much of something shared. The next looks at shared benefits that tend to get too little support.

## Public Goods and Free Riding

## Public Goods and Free Riding

### Advance Organizer

In this chapter, the generator next door showed that a choice can push costs onto bystanders. The crowded fishing bay showed that a shared stock can be overused. This unit explains **which kind of trouble to expect from which kind of good**.

You need only two questions:

1. **Rivalry:** Does one person's use leave less for others?
2. **Excludability:** Can non-payers be kept from using it at a reasonable cost?

The answers tell you whether to watch for too little being provided, too much being used, or neither of these problems.

**Refresher:** in the Crowded Fishing Bay, each boat kept the value of its own catch but did not bear the full cost its fishing put on other boats, so the bay was overfished.

---

> [!question] Entry Prediction  
> Five boat owners share that bay. They want a storm-warning siren built from separate horns. Each horn costs $60 and makes every owner safer by an amount each values at $20.
>
> Each owner privately decides whether to pay for one horn, and each cares only about their own gain. How many horns get bought? Is that the best number for the group? Commit before opening.

> [!check]- Answer & Why  
> **Zero horns**, although the group would do best with all five.
>
> A buyer pays $60 and personally gets $20 back, so buying loses $40. The other $80 of benefit goes to neighbors. Yet each horn creates $5 \times \$20 = \$100$ of value for $60 of cost, so every horn is worth having.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

The same bay now holds two very different things.

- **Fish:** a fish landed in your boat cannot be landed in mine.
- **Siren:** your hearing the warning takes nothing away from my hearing it.

Neither can easily be fenced off. Any boat on the water can cast a net, and any boat on the water hears the siren.

<!-- tapestry-visual:start id=ch03.it05.v1 -->
![Left panel: one boat nets a fish that the other boats can no longer catch. Right panel: a siren on shore sends sound rings that reach all boats equally.](Attachments/ch03_it05_v1.jpg)
*Same bay, two goods: a fish can be used up, a warning cannot.*
<!-- tapestry-visual:end id=ch03.it05.v1 -->

In the picture, **Rival: fish** is used up by whoever takes it. **Non-rival: siren** reaches one more boat without reducing what the others get.

#### Step 2: Worked example with the siren

Count money for one owner. Your payoff is $20 for every horn bought by anyone, minus $60 if you bought one.

| Other owners who buy | You skip | You buy | Better for you |
| --- | --- | --- | --- |
| 0 | $0 | −$40 | Skip |
| 2 | $40 | $0 | Skip |
| 4 | $80 | $40 | Skip |

Work through it in order:

1. **Fix what others do.** Pick any row. You cannot control their choices.
2. **Compare your two options.** Buying changes your payoff by $\$20 - \$60 = -\$40$ in every row.
3. **Conclude for you.** Skipping is better whatever the others do.
4. **Apply the same logic to everyone.** All five skip, and each gets $0.
5. **Compare with everyone buying.** Each would get $5 \times \$20 - \$60 = \$40$, for a group gain of $200.

This is **free riding**: enjoying a benefit that others pay for, while withholding your own payment. When everyone tries to ride free, there may be nothing to ride on.

#### Step 3: The abstract rule

A non-rival unit serves everyone at once, so **add up** what each person gains from it. Let $MB_i$ be the marginal benefit (the gain from one more unit) to person $i$, and $MC$ the marginal cost of that unit.

$$
\text{Group should provide the unit if: } MB_1 + MB_2 + \dots + MB_n \ge MC
$$

$$
\text{Person } i \text{ buys it alone only if: } MB_i \ge MC
$$

The trouble lies in the gap between these tests:

$$
\underbrace{\$20}_{\text{one owner}} < \underbrace{\$60}_{\text{cost}} < \underbrace{\$100}_{\text{all owners}}
$$

The first horn, and each horn after it, is worth buying for the group but not for any one buyer.

#### Step 4: Faded example

> [!question] Your turn: streetlights  
> Ten households share a lane. Each lamp costs $50. Each household values the lamps as follows.
>
| Lamp | Value to one household | Value to all ten | Cost |
| --- | --- | --- | --- |
| 1st | $15 | $150 | $50 |
| 2nd | $10 | ? | $50 |
| 3rd | $6 | ? | $50 |
| 4th | $3 | ? | $50 |
>
> (a) Fill in the blanks. (b) How many lamps are best for the lane? (c) How many does a household buy on its own?

> [!check]- Answer & Why  
> (a) $100, $60, $30.
>
> (b) **Three.** Keep adding lamps while the combined benefit covers the cost. The third passes ($60 ≥ $50) and the fourth fails ($30 < $50). Three lamps give $\$310 - \$150 = \$160$ of net gain.
>
> (c) **None.** Even the first lamp is worth only $15 to one household, below its $50 cost. Each household ignores the value its lamp would give the other nine.

---

### First-Principles Mechanism & Misconceptions

#### Why the two questions produce different failures

A **public good** is non-rival *and* non-excludable. A **club good** is non-rival but excludable, such as a film on a subscription service.

The two failures mirror each other:

- **Public good:** paying creates an *external benefit*. The private margin is below the social margin, so there is too little.
- **Common resource:** taking creates an *external cost*. The private cost is below the social cost, so there is too much.

A club good carries its own trade-off. A fee helps pay for the good, but it also turns away people who value it a little and would cost almost nothing to serve. Those lost gains are deadweight loss.

#### Boundary conditions

- **The category can change with conditions.** An empty road is nearly non-rival; a jammed one is rival. Adding toll gates makes it excludable.
- **"Free" is not the same as non-excludable.** A museum with free entry can still shut its door. It has chosen not to charge.
- **Free riding does not always mean zero.** If one owner valued a horn at $70, that owner would buy it. The group might still get fewer horns than is best. People also give because of duty, reputation, or repeated dealings with neighbors.
- **Bargaining can stall.** Coase bargaining gets harder with many users, and each has a reason to understate their value so that others pay more.
- **Compulsory payment is one remedy, not a perfect one.** Taxes or association dues stop free riding, but officials must still estimate benefits. They can buy too little or too much. Other remedies include donors, or tying the benefit to something that can be withheld from non-payers.

#### Misconception: "If government provides it, it is a public good"

> [!question] Predict  
> A government clinic hands out free antibiotic courses. Is each course a public good?

> [!check]- Answer & Why  
> **No.**
>
> **Refute:** a course swallowed by one patient is gone, so it is rival. The clinic can turn a person away, so it is excludable. Both answers point to a *private good*.
>
> **Repair:** "who provides it" and "what kind of good it is" are separate questions. Classify using rivalry and excludability only. Government may have good reasons to provide a private good, such as helping poor patients or limiting the spread of infection (an external benefit). Those reasons do not turn the pill into a public good.

The reverse also holds. A privately funded fireworks show visible across town is close to a public good, although no government is involved.

---

### Contrasting Cases

| Case | Rival? | Excludable? | Type | What to expect |
| --- | --- | --- | --- | --- |
| Cup of coffee | Yes | Yes | Private good | Price can ration it |
| Indoor laser show, spare seats | No | Yes | Club good | A ticket shuts out some who would cost little to serve |
| Fish in the open bay | Yes | No | Common resource | Overuse |
| Outdoor fireworks seen citywide | No | Largely no | Public good | Underprovision |
| **Non-example:** free government rice ration | Yes | Yes | Private good | Limited supply must be rationed |

Compare the laser show with the fireworks. Both are light displays that one more viewer does not use up. **Walls** make one excludable, and that changes whether tickets can fund it.

> [!question] Faded classification  
> A city park lawn is open to all. On a weekday morning it is nearly empty. On a holiday it is packed. Classify it at each time.

> [!check]- Answer & Why  
> **Weekday:** close to a public good, because one more visitor takes almost nothing from others and keeping people out is assumed impractical.
>
> **Holiday:** behaves like a common resource, because each new group now takes space from others. The fence has not changed; rivalry has. The concern shifts from funding the lawn to crowding it.
>
> If the city could cheaply gate the lawn, both answers on excludability would change.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why people may fail to fund something that would leave all of them better off.

> [!check]- Answer & Why  
> Each person pays the full cost of their own contribution but receives only part of the benefit it creates. Because non-payers cannot be shut out, skipping still lets them enjoy what others fund. If each person's share of the benefit is below the cost, each holds back, even when the combined benefit is above the cost.

> [!question] 2. Discrimination  
> Classify each: (a) a seat in a full public university class; (b) national defense; (c) an uncrowded, password-protected Wi-Fi network.

> [!check]- Answer & Why  
> (a) **Private good.** The seat is rival and admission can be refused. Public funding does not matter to the classification.
>
> (b) **Public good.** Protecting one more resident takes essentially nothing from others, and residents inside the country cannot practically be left unprotected.
>
> (c) **Club good.** The password allows exclusion, and light use leaves speed for others.

> [!question] 3. Novel transfer  
> A drivers' association on a ride app campaigns for a rule making the app show each trip's destination before a driver accepts. If won, it applies to all drivers. Membership dues are voluntary. Diagnose the problem and propose one fix, including a possible side effect.

> [!check]- Answer & Why  
> For drivers, the rule works like a public good. One driver using the information does not reduce another's access, and non-members cannot be excluded. Expect free riding on dues and too little campaigning.
>
> **One fix:** offer members something excludable, such as legal help or group insurance, bundled with dues. **Side effect:** some drivers may join only if that extra is worth the price, and running it uses money and effort that could have gone to the campaign. Compulsory dues are another route, but they can force payment from drivers who do not want the rule.
>
> **Second-order effect to watch:** drivers may start declining short or remote trips, so riders on those routes could wait longer.

> [!question] 4. Spiral link  
> Compare the generator next door, the fishing bay, and the siren. For each, is the activity too much or too little, and why would a catch quota not solve the siren problem?

> [!check]- Answer & Why  
> **Generator:** too much running, because the owner ignores noise or fume costs to neighbors.
>
> **Fishing bay:** too much fishing, because each boat ignores the cost its catch imposes on others.
>
> **Siren:** too little buying, because each buyer is not rewarded for the benefit given to others.
>
> A quota **limits** an activity. The siren needs **more** of one, so it calls for shared funding, a subsidy, or another way to reward or require contributions.

---

### Retention Anchors

**Primitives**

- **Rivalry:** one person's use leaves less for others.
- **Excludability:** non-payers can be kept out at reasonable cost.
- **Free riding:** enjoying what others pay for while holding back your own share.
- **Public good:** non-rival and non-excludable.

**Causal edges**

- Non-excludable → people can benefit without paying.
- Non-rival and non-excludable → benefit spills to others → free riding → underprovision.
- Rival and non-excludable → cost spills to others → overuse.
- Non-rival → add everyone's marginal benefit before comparing with marginal cost.

**Refuted misconceptions**

- "Government provides it, so it is a public good." Classify by the two questions, not by the provider.
- "It is free, so it cannot be excludable." Not charging differs from being unable to.
- "If everyone would gain, people will fund it voluntarily." Group gain does not ensure individual gain from paying.

## Chapter 3 Synthesis: Spillovers and Shared Resources

[Inference] This entire sheet is my synthesis of your unit anchors and introductory economics. The scenarios and numbers are invented for practice, and the causal links are simplified models that depend on their assumptions.

### Cross-Unit Mental Model Map

**Check these words first**, because the whole map depends on them:

- **Marginal:** the next one unit (one more hour, ton or boat).
- **Spillover:** an effect on someone who isn't making the decision.
- **Rival:** my use leaves less for you.
- **Excludable:** non-payers can be kept out at reasonable cost.

**Start concrete:** a neighbor runs a noisy generator. They count their fuel and their comfort, but may leave out your lost sleep. The map extends that one idea.

```mermaid
flowchart TD
    A["Decider weighs own benefit and own cost"] --> B{"Does part of the effect land on others?"}
    B -->|No| C["Private and social margins match, if nothing else is wrong"]
    B -->|Harm| D["External cost: tends to be over-done"]
    B -->|Benefit| E["External benefit: tends to be under-done"]
    D --> F["Rival and non-excludable resource: overuse"]
    E --> G["Non-rival and non-excludable good: free riding"]
    D --> H{"Clear rights, and gain bigger than deal cost?"}
    E --> H
    F --> H
    G --> H
    H -->|Yes| I["Bargaining can move toward the efficient level"]
    H -->|No| J["Consider shared rules"]
    J -->|Harmful releases| K["Per-unit charge or tradable cap"]
    J -->|Overused resource| L["Access rules, quotas, tradable shares"]
    J -->|Shared benefit| M["Collective funding"]
    K --> N["Needs measurement and enforcement"]
    L --> N
```

**The principle:** look for what the decider leaves out, then ask which tool gets it counted. The goal is the right amount, which is not always zero.

### Side-by-Side Discrimination Table

| A vs B | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **External cost vs external benefit** | A bystander is harmed | A bystander gains | Assuming every spillover means "too much" |
| **Private vs social margin** | Predicting what someone will do | Judging whether it should be done | Expecting people to act on costs they don't bear |
| **Common resource vs public good** | Use is rival and hard to exclude | Use is non-rival and hard to exclude | Calling anything government-provided a public good |
| **Per-unit charge vs tradable cap** | You want to fix the price of releasing | You want to fix the total released | A charge set wrong, or a cap too loose or tight |
| **Uniform rule vs common price** | Each site must meet its own limit | Cutting costs differ and location matters little | Uniform rules can cost more; trading can concentrate harm |
| **Bargaining vs charge or cap** | Rights are clear and dealing is cheap | Many parties make dealing costly | Assuming the starting right never matters |
| **Total quota vs tradable individual shares** | Protecting the stock is the main aim | You also want to avoid a race and extra boats | Unenforced limits of either kind |

### Interleaved Practice Set

Answer each one in your own words before opening it. If you can't explain *why*, go back to the unit named at the end of the answer.

> [!question] 1. The well and the streetlight (warm-up)  
> A village has an open well that is running low. It also needs a streetlight costing $200 a month. Each of 20 households values the light at $15 a month.  
> (a) Classify each. (b) What goes wrong with each? (c) Is the light worth providing?

> [!check]- Answer & Why  
> **(a)** The well is a **common resource** (rival, non-excludable). The light is a **public good** (non-rival, non-excludable).
>
> **(b)** The well tends to be overused, since each household's draw leaves less for others. The light tends to be underfunded, since each household can enjoy it without paying.
>
> **(c)** Yes. Total value is 20 × $15 = $300, which exceeds $200. No household would buy it alone, because $15 is less than $200.
>
> **Backtrack to:** *Public Goods and Free Riding* if you mixed up the two types.

> [!question] 2. Drums next to the tutor  
> A drum studio practices beside a tutor's room.
>
| Evening hour | Studio's benefit | Tutor's harm |
| --- | --- | --- |
| 1st | $60 | $25 |
| 2nd | $40 | $35 |
| 3rd | $20 | $45 |
>
> (a) What is the efficient number of hours?  
> (b) Making any deal costs $30 in total. What happens if the studio holds the right to play? What if the tutor holds the right to quiet?  
> (c) If no deal is possible, what charge per hour gives the efficient level?

> [!check]- Answer & Why  
> **(a) Two hours.** The first two have benefit above harm. The third does not ($20 against $45).
>
> **(b) Studio's right:** the starting point is 3 hours. Cutting the third gains $45 − $20 = $25, less than the $30 deal cost, so it stays at **3 hours**.
>
> **Tutor's right:** the starting point is 0 hours. Allowing two hours gains ($60 − $25) + ($40 − $35) = $40, more than $30, so a deal gives **2 hours**.
>
> Here the assignment changes the level because dealing is costly.
>
> **(c)** Any charge above $20 and below $40. For example, $35 matches the harm of the second hour. The studio plays two hours and skips the third.
>
> **Backtrack to:** *The Generator Next Door* for (a), *Bargaining over Spillovers* for (b).

> [!question] 3. Two smoky workshops  
> Workshops A and B each release 4 tons of smoke. Each ton of harm costs neighbors $45. The costs of cutting successive tons are:
>
> - A: $10, $20, $30, $40
> - B: $50, $60, $70, $80
>
> (a) Compare "each cuts 2 tons" with a tradable cap of 4 permits (one permit per ton).  
> (b) New equipment lowers B's costs to $5, $15, $25, $35. What happens under a $45 charge, and under the 4-permit cap?

> [!check]- Answer & Why  
> **(a)** Uniform cuts cost ($10 + $20) + ($50 + $60) = **$140**. With trading, A makes all four cuts for **$100**, and B buys permits. Total cutting is the same, and $40 is saved. The permit price falls between $40 and $50.
>
> **(b) Charge:** every cut now costs less than $45, so both cut all 4 tons, for 8 tons in total.
>
> **Cap:** total cutting stays at 4 tons. The cheapest cuts are $5, $10, $15 and $20, so each cuts 2. The permit price falls to between $20 and $25.
>
> Since harm is $45 per ton, the old cap is now **too loose**. Cutting everything is right here only because every cut costs less than the harm it prevents.
>
> **Backtrack to:** *Pricing or Capping the Harm*.

> [!question] 4. The bay and the guard  
> Each boat trip costs $50, including the wage given up elsewhere. Treat this as a single season.
>
| Boats | Catch value per boat | Total catch value |
| --- | --- | --- |
| 1 | $100 | $100 |
| 2 | $90 | $180 |
| 3 | $70 | $210 |
| 4 | $55 | $220 |
| 5 | $40 | $200 |
>
> (a) How many boats go under open access, and how many would be best?  
> (b) What happens with a total quota worth $180 and open entry?  
> (c) Two owners instead get enforced shares of $90 each. Enforcement needs a $50 guard. Without the guard, open access returns. Will either owner pay for the guard alone?

> [!check]- Answer & Why  
> **(a)** **4 boats** go, because the 4th still earns $55 against a $50 cost. A 5th would not. Net gain is $220 − $200 = **$20**. The best is **2 boats**, with net gain $180 − $100 = **$80**. A 3rd boat adds only $30 of catch for $50 of cost.
>
> **(b)** Three boats share $180, getting $60 each. A 4th would get $45, so it stays out. Net gain is only **$30**: the stock limit holds, but an extra boat wastes much of the gain.
>
> **(c)** Each owner gets $40 net with enforcement and $5 without, a gain of $35. That is less than $50, so neither pays alone. Together they gain $70, so sharing the cost helps both. Each may still hope the other pays, which is **free riding on enforcement**.
>
> **Backtrack to:** *The Crowded Fishing Bay* for (a) and (b), *Public Goods* for (c).

### Novel Transfer Challenge

> [!question] The crowded orbit  
> Imagine many companies from many countries launching satellites into one band of orbit. Each launch raises collision risk for everyone there. Collisions create debris that adds more risk. Risk is assumed to climb sharply beyond a certain number of satellites. A cleanup craft could remove old debris, making the band safer for all users.
>
> 1. Classify the safe orbital space and the cleanup.
> 2. Would private bargaining be enough?
> 3. Design a policy, and say whether you would use a charge or a cap.
> 4. Name two ways your design could fail.

> [!check]- Answer & Why  
> **1.** Safe orbital space acts as a **common resource**: it is hard to keep users out, and crowding by one reduces safety for others. Cleanup acts as a **public good** for users of that band. Added collision risk is an **external cost**.
>
> **2.** Probably not. Many parties and unclear rights mean high deal costs, and some may free ride on any cleanup agreement.
>
> **3.** One reasonable design combines:
>
> - A **tradable cap** on satellites in the band, because staying below the risky number matters.
> - **Permit sales or a launch fee** to fund cleanup, since the cap alone does not remove old debris.
> - **Monitoring and enforcement** agreed among the countries.
>
> A charge is also defensible, especially if the danger rose gradually. But with uncertain launch costs, a charge could let the number pass the risky point.
>
> **4.** Possible failures include:
>
> - Some countries stay outside the system.
> - The cap is set too loose.
> - Satellites or debris cannot be tracked and attributed.
> - Permits trade across bands with different risks, concentrating harm. Separate caps per band would address this.
>
> **Mastery check:** you have this chapter if you can explain why limiting new launches and cleaning old debris solve **different** problems.


# Market Power and Industrial Organization

## The Only Pharmacy in Town

## The Only Pharmacy in Town

A pharmacy sells a box for $14. Did selling that box add $14 to the day's takings? For a seller who had to cut the price to sell it, the answer is no.

### Advance Organizer

**Where this sits.** Chapter 4 turns to sellers who have some control over their own price. This unit answers one question: **what does one more sale really bring in?**

**Two refreshers:**

- **One More Trip: Deciding at the Margin:** judge a step by what that step *adds*, not by the total or the average.
- **Does a Price Rise Pay?:** revenue is price × quantity, and a price change pushes it one way through the price and the other way through the number sold.

**The problem solved.** You will be able to work out how much extra money a seller gets from an extra sale when the price must drop to make it.

> [!question] Entry Prediction  
> The town's only pharmacy sells 3 boxes of allergy tablets a day at $16 each. To sell a 4th box, the owner must lower the shelf price to $14, and all four buyers pay $14.
>
> By how much does her daily revenue rise?
>
> A. $14 B. $8 C. $2 D. It falls

> [!check]- Answer & Why  
> **B, $8.** Before, she collected 3 × $16 = $48. After, she collects 4 × $14 = $56.
>
> - **$14** counts the new buyer but forgets that three others now pay less.
> - **$2** is the size of the price cut, not the change in revenue.
> - **It falls** can happen with a price cut, but not at this step.

### Concrete-to-Abstract Model

#### The concrete case

The next pharmacy is a 90-minute bus ride away. If the owner raises her price a little, some customers stop buying, but many stay, because the substitute is so inconvenient.

That is **market power**: a seller's ability to raise its price without losing all its customers. The other side of it is that, to sell *more*, she has to lower her price.

Compare one vegetable stall among fifty identical ones. If it charges above the going price, buyers walk to the next stall. It can also sell another bunch without lowering its price. It has essentially no market power.

#### The picture

The pharmacist posts **one price** on the shelf, and everyone pays it. Moving from $16 to $14 does two things at once.

**Figure 1: Where the revenue change comes from (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 310" width="100%" role="img" aria-label="Revenue rectangles. Cutting price from 16 to 14 gives up a strip worth 6 on the first three boxes and gains a column worth 14 from the fourth box.">  
<title>Revenue rectangles before and after a price cut (svg_diagram)</title>  
<rect x="70" y="64" width="240" height="196" fill="`#4a90d9`" fill-opacity="0.25" stroke="currentColor" />  
<rect x="70" y="36" width="240" height="28" fill="`#d9534f`" fill-opacity="0.45" stroke="currentColor" />  
<rect x="310" y="64" width="80" height="196" fill="`#4caf50`" fill-opacity="0.45" stroke="currentColor" />  
<line x1="70" y1="260" x2="430" y2="260" stroke="currentColor" stroke-width="2" />  
<line x1="70" y1="260" x2="70" y2="20" stroke="currentColor" stroke-width="2" />  
<text x="62" y="40" text-anchor="end" font-size="13" fill="currentColor">16</text>  
<text x="62" y="69" text-anchor="end" font-size="13" fill="currentColor">14</text>  
<text x="62" y="264" text-anchor="end" font-size="13" fill="currentColor">0</text>  
<text x="310" y="278" text-anchor="middle" font-size="13" fill="currentColor">3</text>  
<text x="390" y="278" text-anchor="middle" font-size="13" fill="currentColor">4</text>  
<text x="230" y="300" text-anchor="middle" font-size="13" fill="currentColor">boxes sold per day</text>  
<text x="24" y="150" text-anchor="middle" font-size="13" fill="currentColor" transform="rotate(-90 24 150)">price (dollars)</text>  
<text x="190" y="55" text-anchor="middle" font-size="13" fill="currentColor">given up: 3 × 2 = 6</text>  
<text x="190" y="167" text-anchor="middle" font-size="13" fill="currentColor">kept either way: 3 × 14 = 42</text>  
<text x="350" y="155" text-anchor="middle" font-size="13" fill="currentColor">gained</text>  
<text x="350" y="175" text-anchor="middle" font-size="13" fill="currentColor">1 × 14</text>  
</svg>

- The **green column** is the new sale: +$14.
- The **red strip** is the **price cut on earlier units**. The first 3 boxes, which would have sold at $16, now bring in $2 less each: −$6.
- The net change is $14 − $6 = **$8**.

That net change is **marginal revenue (MR)**: the change in total revenue from selling one more unit.

#### The whole schedule

| Price | Boxes per day | Total revenue | Marginal revenue of the last box | Demand over that step |
| --- | --- | --- | --- | --- |
| $20 | 1 | $20 | $20 | (first box) |
| $18 | 2 | $36 | $16 | elastic |
| $16 | 3 | $48 | $12 | elastic |
| $14 | 4 | $56 | $8 | elastic |
| $12 | 5 | $60 | $4 | elastic |
| $10 | 6 | $60 | $0 | unit elastic (ratio exactly 1) |
| $8 | 7 | $56 | −$4 | inelastic |

After the first box, marginal revenue is **below the price every time**. The elasticity column (midpoint method) matches your earlier revenue rule: a price cut raises revenue when demand is elastic and lowers it when demand is inelastic.

#### The causal structure

```mermaid
flowchart TD
    A["Seller wants one more sale"] --> B["The one posted price must fall"]
    B --> C["New sale brings in the new price"]
    B --> D["Earlier sales each lose the price drop"]
    C --> E["Marginal revenue = gain minus loss"]
    D --> E
```

#### The invariant

Let $Q$ be the old quantity, $P_{old}$ the old price and $P_{new}$ the lower price needed to sell one more.

$$
MR = (Q+1)\times P_{new} \;-\; Q\times P_{old}
$$

Rearranging the same expression gives:

$$
MR = \underbrace{P_{new}}_{\text{new sale}} \;-\; \underbrace{Q\times(P_{old}-P_{new})}_{\text{price cut on earlier units}}
$$

If there were earlier sales ($Q>0$) and the price had to fall ($P_{old}>P_{new}$), something is subtracted. So **$MR < P_{new}$**.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the only cinema in town

A cinema sells 50 tickets at $10. To sell 51, it must charge everyone $9.90. What is the marginal revenue of the 51st ticket?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Old revenue | 50 × $10 = $500 | This is the starting point the change is measured from. |
| 2. New revenue | 51 × $9.90 = $504.90 | The new price applies to all 51 tickets. |
| 3. Difference | $504.90 − $500 = **$4.90** | Marginal revenue is what the extra sale *adds*. |
| 4. Check: gain | +$9.90 | The 51st customer pays the new price. |
| 5. Check: loss | 50 × $0.10 = −$5.00 | Each earlier ticket now earns 10 cents less. |
| 6. Net | $9.90 − $5.00 = **$4.90** | Both routes agree. |

A 10-cent cut looks tiny, but spread over 50 tickets it wipes out about half of what the new customer pays.

#### Faded practice: your turn

> [!question] The only bike repair shop  
> The shop does 20 tune-ups a week at $30. To do a 21st, it must lower the posted price to $29 for everyone.
>
> 1. Gain from the new sale = ______
> 2. Price cut on earlier units = ______ × ______ = ______
> 3. Marginal revenue = ______
> 4. Check using new total revenue minus old total revenue.

> [!check]- Answer & Why
>
> 1. **$29**, because the 21st customer pays the new price, not the old one.
> 2. **20 × $1 = $20**, because only the 20 earlier tune-ups suffer the cut. The 21st was never going to bring in $30.
> 3. **$29 − $20 = $9**
> 4. 21 × $29 − 20 × $30 = $609 − $600 = **$9**
>
> The most common slip is multiplying the $1 drop by 21. That counts the new customer as losing money the shop never had from them.

#### Misconception repair

> **Claim:** "A seller with market power earns the full price on each extra sale."

**Why it feels right.** The 4th customer really does hand over $14 at the counter. You can see that money.

**What it misses.** You cannot see the $6 that *did not* arrive from the other three customers. The receipt shows the price; marginal revenue compares two whole days.

**The sharpest counterexample.** Going from 6 boxes to 7, the new customer pays $8, yet daily revenue **falls** from $60 to $56. She serves more people and collects less.

**A second trap: "Market power means she can charge any price and sell any amount."** She can choose the price, but customers then choose how many to buy. A high price *and* high sales are not both available just because she wants them.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words: why is marginal revenue below price for the only pharmacy, but equal to price for one small vegetable stall among fifty?

> [!check]- Answer & Why  
> The pharmacy must lower its posted price to sell another box, and the lower price also applies to boxes it could have sold for more. That loss is subtracted from the new customer's payment.
>
> The stall can sell another bunch at the going price. Its price drop is zero, so the subtracted term is zero and $MR = P$.
>
> A complete answer names the **cause** (the price must fall for everyone), not only the result (MR is lower). Being small or selling vegetables is not the point. What matters is whether selling more forces the price down.

> [!question] 2. New case: the ferry  
> The town's only ferry carries 200 riders a day at a $5.00 fare. Cutting the fare to $4.80 for everyone would bring 205 riders.
>
> The manager says: "Five more riders at $4.80 is $24 more per day."
>
> (a) Find the actual change in daily revenue.  
> (b) Find the average marginal revenue per added rider.  
> (c) Name the manager's error, and say what this tells you about elasticity here.

> [!check]- Answer & Why  
> **(a)** Gain: 5 × $4.80 = $24. Loss: 200 × $0.20 = $40. Change: $24 − $40 = **−$16**.  
> Check: 205 × $4.80 − 200 × $5.00 = $984 − $1,000 = −$16.
>
> **(b)** −$16 ÷ 5 = **−$3.20 per added rider**. When several units are added at once, divide the revenue change by the number of added units.
>
> **(c)** The manager counted the gain and left out the **price cut on earlier units**. Revenue falls when the fare falls, so demand is **inelastic** over this range. The midpoint ratio is about 2.5% ÷ 4.1% ≈ 0.6.

### Retention Anchors

**Core primitives**

- **Market power:** can raise price without losing every customer.
- **Marginal revenue:** change in total revenue from one more unit sold.
- **Price cut on earlier units:** old quantity × price drop.

**Causal edges**

- To sell more → price must fall → earlier sales earn less → MR falls short of the new price.
- Elastic step → MR positive. Inelastic step → MR negative.

**Boundary conditions**

- The subtraction requires that the lower price reach the **earlier units** too.
- With no earlier units (the first sale), MR equals the price.
- If more can be sold without cutting the price, MR equals the price.
- MR can be zero or negative even while the price is positive.
- MR measures **revenue, not profit**. No costs have been counted yet.

**One line to keep:** *One more sale earns the new price, minus what you gave away to everyone ahead of it.*

**Next:** bring costs back in and ask how many boxes the pharmacist should actually sell.

## Monopoly Output and Markup

## Monopoly Output and Markup

### Advance Organizer

**Where you are:** Chapter 4, Market Power and Industrial Organization. A seller has *market power* when it can raise its price without losing every customer.

**What you already have:**

- **Straight-line rules:** A price-quantity rule is a line, and you find where two lines meet by setting them equal.
- **Winners-and-losers ledger:** To judge a change, list each group's gain or loss and then add them up.
- **The only pharmacy in town:** A single seller must cut its price to sell more, so *marginal revenue* (the extra revenue from one more sale) is below the price.

**The problem solved here:** How much will a single seller produce, what will it charge, and which worthwhile sales never happen?

> [!question] Entry Prediction  
> A town's only pharmacy pays $5 for each bottle of allergy medicine. The most any customer would pay is $18. It must post one price for everyone. Which price earns the most: **(a)** $18, **(b)** something between $5 and $18, or **(c)** $5? Why?

> [!check]- Answer & Why  
> **(b).** At $18, the margin on each bottle is large but very few people buy. At $5, many buy but the pharmacy earns nothing on each bottle. The best price balances **money per sale** against **number of sales**.

---

### Concrete-to-Abstract Model

#### The case: eight customers

Each customer wants at most one bottle per day. Their *willingness to pay* (the most each would pay) is:

| Ana | Ben | Cara | Dan | Eli | Fe | Gio | Hana |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $18 | $16 | $14 | $12 | $10 | $8 | $6 | $4 |

Assume a customer buys when the price is at or below this amount. *Marginal cost* (MC), the added cost of one more bottle, is $5.

| Bottles | Highest price that sells them | Revenue | Marginal revenue (MR) | MC | Profit* |
| --- | --- | --- | --- | --- | --- |
| 1 | $18 | $18 | $18 | $5 | $13 |
| 2 | $16 | $32 | $14 | $5 | $22 |
| 3 | $14 | $42 | $10 | $5 | $27 |
| **4** | **$12** | **$48** | **$6** | **$5** | **$28** |
| 5 | $10 | $50 | $2 | $5 | $25 |
| 6 | $8 | $48 | −$2 | $5 | $18 |
| 7 | $6 | $42 | −$6 | $5 | $7 |
| 8 | $4 | $32 | −$10 | $5 | −$8 |

*Revenue minus the $5 per bottle, before fixed bills such as rent.

#### Why it stops at four

- **Fourth bottle:** it adds $6 of revenue and $5 of cost, so profit rises by $1. Sell it.
- **Fifth bottle:** Eli pays $10, but the price for the first four customers falls by $2 each, a loss of $8. MR is $10 − $8 = $2, which is less than the $5 cost. Do not sell it.

This is the **marginal revenue equals marginal cost rule**: expand while MR is above MC, and stop where further units would bring in less than they cost. With whole units, MR may skip past MC without ever equaling it. Sell the last unit whose MR still covers MC.

The **markup** is the gap between price and marginal cost. Here it is $12 − $5 = **$7 per bottle**.

#### The structure

```mermaid
flowchart TD
    A["Consider one more sale"] --> B["Gain: price from the new buyer"]
    A --> C["Loss: price cut on earlier units"]
    B --> D["Marginal revenue = gain minus loss"]
    C --> D
    D --> E{"Does MR cover MC?"}
    E -- "Yes: sell it, check the next" --> A
    E -- "No" --> F["Stop before this unit"]
    F --> G["Read the price from demand"]
    G --> H["Markup = price minus MC"]
    G --> I["Some buyers who value it above cost are priced out"]
    I --> J["Monopoly deadweight loss"]
```

#### The trades that never happen

Eli, Fe and Gio each value a bottle above the $5 it costs to supply, yet none of them buys. Each blocked sale could have made someone better off without making anyone worse off, **if** that buyer could have been served at a suitable price while everyone else's deal stayed the same. The single posted price prevents this.

**Monopoly deadweight loss** is the total gain lost on those blocked sales:

$$
(10-5)+(8-5)+(6-5)=\$9
$$

Hana is not part of the loss. She values the bottle at $4, less than it costs.

Now use the ledger. *Surplus* is the gain from trading: for a buyer, willingness to pay minus price; for the seller here, price minus marginal cost. Compare a price equal to cost with the monopoly price.

| Group | Price $5 (7 sold) | Price $12 (4 sold) | Change |
| --- | --- | --- | --- |
| Buyers' surplus | $49 | $12 | −$37 |
| Pharmacy's surplus | $0 | $28 | +$28 |
| **Total surplus** | **$49** | **$40** | **−$9** |

Of the buyers' $37 loss, $28 is a **transfer** to the pharmacy. The other $9 is **destroyed value** that nobody receives.

#### From a table to a straight line

Write demand as $P = a - bQ$, where $P$ is price, $Q$ is quantity, $a$ is the price at which sales reach zero, and $b$ is how far price must fall to sell one more unit.

Start at quantity $Q$ and sell a small extra amount $h$:

| Effect | Amount |
| --- | --- |
| Revenue gained on the extra amount | $h \times (a - bQ - bh)$ |
| Revenue lost on earlier units | $Q \times bh$ |
| Net gain **per extra unit** (subtract, then divide by $h$) | $a - 2bQ - bh$ |

As $h$ becomes tiny, the last term $bh$ nearly vanishes:

$$
MR = a - 2bQ
$$

MR starts at the same height as demand and **falls twice as fast**. Use this for quantities that are large or finely divisible. For a few whole units, use the table.

**The invariant:**

1. Choose **quantity** where $MR = MC$.
2. Go up to **demand** to find the price.
3. Markup $= P - MC$.
4. Find the efficient quantity where demand price $= MC$.
5. Deadweight loss is the area between demand and MC, from the monopoly quantity to the efficient quantity.

The efficient benchmark here assumes that no one outside the trade is helped or harmed.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the only ferry to an island

Daily demand is $P = 30 - 0.1Q$. Each extra rider costs the owner $6, and the boat has spare seats.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find MR | $MR = 30 - 0.2Q$ | A lower fare also applies to earlier riders. |
| 2. Set MR = MC | $30 - 0.2Q = 6$, so $Q = 120$ | Past this point, a rider adds less revenue than cost. |
| 3. Price from **demand** | $P = 30 - 0.1(120) = \$18$ | Demand shows what riders will pay for 120 trips. |
| 4. Markup | $18 - 6 = \$12$ | This is the price above the cost of one more rider. |
| 5. Efficient quantity | $30 - 0.1Q = 6$, so $Q = 240$ | Every rider valuing the trip at $6 or more should travel. |
| 6. Deadweight loss | $\tfrac12 (12)(240-120) = \$720$ | This is the triangle of blocked gains. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 410" role="img" aria-label="Ferry market showing monopoly output, price, profit and deadweight loss (svg_diagram)" style="max-width:100%;height:auto">  
<title>Island ferry: monopoly price, markup and deadweight loss (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="410" fill="`#ffffff`" />  
<polygon points="70,50 70,170 262,170" fill="`#cfe2f7`" />  
<rect x="70" y="170" width="192" height="120" fill="`#d5efd5`" />  
<polygon points="262,170 454,290 262,290" fill="`#f8c9b8`" />  
<path d="M70 40 L70 350 L580 350" fill="none" stroke="`#222222`" stroke-width="2" />  
<line x1="70" y1="50" x2="550" y2="350" stroke="`#1f5fa8`" stroke-width="3" />  
<line x1="70" y1="50" x2="310" y2="350" stroke="`#7a3fa0`" stroke-width="3" />  
<line x1="70" y1="290" x2="550" y2="290" stroke="`#b03a2e`" stroke-width="3" />  
<line x1="262" y1="170" x2="262" y2="350" stroke="`#444444`" stroke-dasharray="5 4" />  
<line x1="454" y1="290" x2="454" y2="350" stroke="`#444444`" stroke-dasharray="5 4" />  
<circle cx="262" cy="170" r="5" fill="`#222222`" />  
<circle cx="262" cy="290" r="5" fill="`#222222`" />  
<circle cx="454" cy="290" r="5" fill="`#222222`" />  
<g font-family="sans-serif" font-size="13" fill="`#222222`">  
<text x="40" y="28">Price ($)</text>  
<text x="62" y="54" text-anchor="end">30</text>  
<text x="62" y="174" text-anchor="end">18</text>  
<text x="62" y="294" text-anchor="end">6</text>  
<text x="262" y="368" text-anchor="middle">120</text>  
<text x="454" y="368" text-anchor="middle">240</text>  
<text x="550" y="368" text-anchor="middle">300</text>  
<text x="320" y="394" text-anchor="middle">Riders per day</text>  
<text x="128" y="78">Demand</text>  
<text x="316" y="342">MR</text>  
<text x="556" y="294">MC</text>  
<text x="272" y="162">Monopoly: 120 riders, $18</text>  
<text x="464" y="280">Efficient: 240</text>  
<text x="180" y="308">MR = MC</text>  
<text x="76" y="160">CS $720</text>  
<text x="80" y="245">Profit* $1,440</text>  
<text x="272" y="275">Loss $720</text>  
</g>  
</svg>

*CS means consumer (buyers') surplus. Profit is before fixed bills.*

**Check the answer with nearby choices:** 110 riders at $19 earns $1,430. 130 riders at $17 also earns $1,430. At 120 riders and $18, the owner earns $1,440.

#### Misconception repair: "A monopolist charges the highest price it can name"

**The claim is false.** A monopolist can *name* any price, but it cannot force people to buy.

| Ferry fare | Riders | Profit before fixed bills |
| --- | --- | --- |
| $29 | 10 | $230 |
| **$18** | **120** | **$1,440** |
| $8 | 220 | $440 |

Above $18, the extra money from those who still ride is smaller than the profit lost from those who leave. Buyers' *substitutes* (other options, such as a fishing boat or staying home) limit the markup. When buyers respond more strongly to price, the seller generally has less room to charge above cost.

#### Faded practice: your turn

A village has one water-refill station. Demand is $P = 40 - 0.5Q$ jugs per day, and MC is $10.

> [!question] Complete steps 2 to 6
>
> 1. $MR = 40 - Q$ (given)
> 2. Monopoly quantity: $40 - Q = __$
> 3. Price: $\_\_$
> 4. Markup: $\_\_$
> 5. Efficient quantity: $\_\_$
> 6. Deadweight loss: $\_\_$

> [!check]- Answer & Why  
> 2. $40 - Q = 10$, so $Q = 30$. Choose output by comparing MR with MC.  
> 3. $P = 40 - 0.5(30) = \$25$. Read price from demand. MR at this quantity is only $10.  
> 4. $25 - 10 = \$15$.  
> 5. $40 - 0.5Q = 10$, so $Q = 60$.  
> 6. $\tfrac12(15)(60-30) = \$225$. These 30 unsold jugs were worth at least as much to buyers as they cost to supply.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A classmate says, "The pharmacy's deadweight loss is the extra money customers pay it." Correct the claim, and explain why the pharmacy does not simply serve Eli.

> [!check]- Answer & Why  
> Extra money paid to the pharmacy is a **transfer**: buyers lose it and the seller gains it. Deadweight loss is the $9 of gains that disappear because Eli, Fe and Gio do not buy.
>
> Serving Eli with one posted price requires cutting the price from $12 to $10 for everyone. The new sale brings $10, but the four earlier sales lose $8 in total. The extra revenue of $2 does not cover the $5 cost. Eli's trade creates value overall but lowers the pharmacy's profit.

> [!question] 2. A new regulation  
> A campus has one approved graduation-photo seller. Each photo package costs it $7 to make. Six students would pay at most $30, $26, $22, $18, $14 and $10, one package each. The school now charges the seller a new $8 fee per package and keeps the money. Assume nobody outside these trades is affected.
>
> Find the quantity and price before and after the fee. What happens to deadweight loss, and why?

> [!check]- Answer & Why
>
| Packages | Price | Revenue | MR |
| --- | --- | --- | --- |
| 1 | $30 | $30 | $30 |
| 2 | $26 | $52 | $22 |
| 3 | $22 | $66 | $14 |
| 4 | $18 | $72 | $6 |
| 5 | $14 | $70 | −$2 |
| 6 | $10 | $60 | −$10 |
>
> **Before:** MC is $7. The third package has MR of $14 and the fourth only $6, so the seller sells **3 at $22**.
>
> **After:** the seller's MC is $7 + $8 = $15. The third package's $14 no longer covers it, so the seller sells **2 at $26**.
>
> **Deadweight loss:** making a package still uses $7 of resources. The $8 fee moves money to the school and is not a production cost to society.
>
> - Before: $(18-7)+(14-7)+(10-7) = \$21$
> - After: $(22-7)+(18-7)+(14-7)+(10-7) = \$36$
>
| Group | Change in surplus |
| --- | --- |
| Students | −$8 |
| Photo seller | −$23 |
| School | +$16 |
| **Total** | **−$15** |
>
> The fee worsens a market that was already selling too little. The answer could differ if production harmed outsiders, because that harm would belong in the true social cost.

---

### Retention Anchors

**Core primitives**

- **MR = MC rule:** chooses the quantity.
- **Demand:** sets the price for that quantity.
- **Markup:** $P - MC$.
- **Monopoly deadweight loss:** gains from worthwhile trades that the monopoly price blocks.

**Causal chain**

One price for all → selling more cuts the price on earlier units → MR falls below price → output stops while some buyers still value the good above its cost → deadweight loss.

**Boundary conditions**

- These results assume **one price for every buyer**.
- $MR = a - 2bQ$ applies to **straight-line demand**.
- Monopoly quantity being half the efficient quantity also requires **constant MC**, as in these line examples.
- Profit figures exclude fixed bills. Such bills do not change the best quantity as long as operating remains worthwhile.
- Harm or benefit to outsiders changes the efficient benchmark.

**Carry forward:** What might change if the seller did not have to charge every buyer the same price?

## Same Product, Different Prices

## Same Product, Different Prices

### Advance Organizer

In the last unit, a monopoly (a seller with no close rival) picked **one price**. It chose output where marginal revenue equals marginal cost, then charged above marginal cost. That single price leaves two things on the table:

- Some buyers would have paid **more** than they were charged.
- Some would have paid more than the cost of serving them, but **less than the price**, so they got nothing.

A seller who can charge different prices can go after both. This unit shows how to predict **who pays more, who pays less, whether more gets sold, and whether total value rises**.

You also need **elasticity**: how strongly quantity responds to price, measured as percent change in quantity divided by percent change in price.

> [!question] Entry Prediction  
> A cinema with many empty seats charges everyone $7, and students rarely come. It starts selling $4 tickets to anyone with a student ID and keeps $7 for adults.
>
> Commit to three answers:
>
> 1. Do adults now pay more to fund the discount?
> 2. Does the number of seats sold rise, fall, or stay the same?
> 3. Does total value (buyers' gain plus seller's gain) rise, fall, or stay the same?

> [!check]- Answer & Why  
> In the cinema modeled below: **adults pay the same, seats sold rise, and total value rises.**
>
> Each extra student seat brings in more than it costs to provide, so the cinema has no need to raise the adult price. The student gains too. This result depends on students buying nothing at the single price. A later case changes that and flips the verdict.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the cinema

Serving one more viewer costs $2 (cleaning, ticketing). This is the marginal cost, and we assume it stays at $2. Seats are plentiful.

Demand follows two rules, with $P$ as the price and $Q$ as seats wanted (never below zero):

- Adults: $Q = 120 - 10P$
- Students: $Q = 60 - 10P$

**Producer surplus** here is $(P - 2) \times Q$: the gain on each seat times the seats sold.

#### Worked Example 1: one price, then two

**Step 1. Find the best single price.** We test prices, because one price must serve both groups at once.

| Price | Adult seats | Student seats | Adult surplus to cinema | Student surplus to cinema | One-price total |
| --- | --- | --- | --- | --- | --- |
| $4 | 80 | 20 | $160 | **$40** | $200 |
| $5 | 70 | 10 | $210 | $30 | $240 |
| $5.50 | 65 | 5 | $227.50 | $17.50 | $245 |
| $6 | 60 | 0 | $240 | $0 | $240 |
| $7 | 50 | 0 | **$250** | $0 | **$250** |
| $8 | 40 | 0 | $240 | $0 | $240 |

The best single price is **$7**. Cutting it enough to attract students would give up too much money on adults who were going to buy anyway.

**Step 2. Price each group separately.** Now read each group's column on its own. Adults are best at **$7**. Students are best at **$4**. Each group gets its own "marginal revenue equals marginal cost" decision, because a student discount no longer lowers what adults pay.

**Step 3. Count the gains.** A buyers' surplus is the triangle between willingness to pay and price. Adult willingness to pay tops out at $12 and student willingness to pay at $6.

|  | One price ($7) | Two prices ($7 adult, $4 student) |
| --- | --- | --- |
| Seats sold | 50 | **70** |
| Adult buyers' surplus | $\tfrac12 (12-7)(50) = 125$ | 125 |
| Student buyers' surplus | 0 | $\tfrac12 (6-4)(20) = 20$ |
| Producer surplus | 250 | $250 + 40 = 290$ |
| **Total value** | **375** | **435** |

Nobody lost. Twenty trades that did not happen before now happen.

This is **price discrimination**: charging different prices for the same product when the gap is not explained by a difference in cost.

#### Why students get the lower price

Compare the two groups **at the same prices**, using a move from $4 to $5 and midpoint percent changes.

| Group | Seats at $4 → $5 | Quantity change | Price change | Elasticity (size) |
| --- | --- | --- | --- | --- |
| Adults | 80 → 70 | 13.3% | 22.2% | **0.6** (inelastic) |
| Students | 20 → 10 | 66.7% | 22.2% | **3.0** (elastic) |

Students drop out quickly when the price rises, so a high price on them loses many sales. Adults mostly stay.

**Segmenting by elasticity** means splitting buyers into groups that respond differently to price, then pricing each group separately. The less elastic group pays more. The more elastic group pays less.

#### When the seller cannot tell who is who

A software firm cannot check whether you are a business or a home user. So it offers versions and watches which one you pick. A copy costs about $0 to supply.

| Buyer (one of each) | Value of Basic | Value of Pro |
| --- | --- | --- |
| Business | $40 | $100 |
| Home user | $30 | $45 |

**Worked Example 2**

1. **Benchmark: sell only Pro at one price.** At $100, only the business buys, earning $100. At $45, both buy, earning $90. The firm picks $100.
2. **Add Basic, priced for the home user:** $30.
3. **Check the business's temptation.** Buying Basic would leave it $40 - 30 = 10$ of surplus. Pro must leave it at least that much, so Pro can cost at most $100 - 10 = 90$.
4. **Check the home user.** Pro at $90 is worth only $45 to them, so they take Basic.
5. **Result.** Revenue rises from $100 to $120. Copies sold rise from 1 to 2. Total value rises from 100 to 130.

The business now pays **less** ($90 instead of $100). It has to be paid, through a lower price, not to switch to the cheap version.

A **self-selection menu** is a set of versions priced so each kind of buyer chooses the one intended for them. (Assume a buyer who is exactly indifferent takes the intended version.)

#### Faded Example: airline tickets

Flying one more passenger costs $40 with either ticket.

| Traveler (one of each) | Restricted ticket value | Flexible ticket value |
| --- | --- | --- |
| Business | $250 | $500 |
| Tourist | $200 | $220 |

The best single-product choice is a flexible ticket at $500, sold only to the business traveler, for a producer surplus of $460.

> [!question] Complete the menu  
> The restricted ticket is priced at $200.
>
> 1. What surplus would the business traveler get from buying restricted?
> 2. What is the most the airline can charge for flexible?
> 3. What is the menu's producer surplus, and what happens to the number of passengers?

> [!check]- Answer & Why
>
> 1. $250 - 200 = 50$.
> 2. $500 - 50 = 450$. Any higher and the business traveler switches to restricted.
> 3. $(450 - 40) + (200 - 40) = 570$, which beats $460. Passengers rise from 1 to 2.
>
> The restriction works because it removes $250 of value from the business traveler but only $20 from the tourist. A good restriction **hurts the high-value buyer much more than the low-value buyer**.

#### Abstract: the invariant rules

**Observable groups.** Set each group's price where that group's marginal revenue $MR$ equals marginal cost $MC$:

$$
MR_{\text{group 1}} = MR_{\text{group 2}} = MC
$$

**Hidden types.** The high-value buyer must do at least as well with the premium version as with the basic one. With $V$ for that buyer's value and $P$ for price:

$$
V_{\text{premium}} - P_{\text{premium}} \ge V_{\text{basic}} - P_{\text{basic}}
$$

---

### First-Principles Mechanism & Misconceptions

#### Three conditions for a price gap to survive

1. **Market power.** Without it, a rival offers the high-paying group a lower price and takes them.
2. **A way to sort buyers.** Either observe a trait (ID, location, purchase history) or offer a menu.
3. **Resale prevention.** Something must stop low-price buyers from passing the product to high-price buyers.

If students can buy at $4 and resell at $5.50, adults stop buying at the $7 window. Resellers capture the gap, and the cinema has reason to shrink or drop the discount.

<!-- tapestry-visual:start id=ch04.it03.v1 -->
![Two cinema ticket windows. A student passes a cheap ticket to an adult, and an ID check at the entrance stops the adult from using it.](Attachments/ch04_it03_v1.jpg)
*A two-price system holds only if the cheap ticket cannot travel to the expensive buyer.*
<!-- tapestry-visual:end id=ch04.it03.v1 -->

The **resale leak** is the path around the high-price window. The **ID check** closes it. Some products need no checker: a haircut cannot be handed to someone else after you receive it.

#### The limit case: a personal price for everyone

Five buyers each want one unit. Their willingness to pay is $10, $8, $6, $4 and $2. Each unit costs $3.

|  | Best single price ($8) | Perfect personal prices |
| --- | --- | --- |
| Units sold | 2 | 4 |
| Prices paid | 8, 8 | 10, 8, 6, 4 |
| Buyers' surplus | 2 | 0 |
| Producer surplus | 10 | 16 |
| Total value | 12 | **16** |

Output rises to every trade worth more than it costs. Total value is as large as it can be, yet buyers keep **none** of it. "Is the pie bigger?" and "Who gets the slices?" are separate questions.

Real sellers only estimate willingness to pay. A guess that is too high loses the sale.

**Follow the second-order effects.** The seller first quotes more to buyers who look eager. Buyers then try to look less eager: they compare devices, delay, or ask someone in a cheaper group to buy for them. The seller responds by spending on tracking and verification.

#### Misconception: "Price discrimination always destroys total value"

> [!question] Predict  
> In the cinema, suppose student demand is stronger: $Q = 100 - 10P$. Students **already buy** at the best single price of $6.50. With two prices, adults pay $7 and students pay $6. Does total value rise, fall, or stay the same?

> [!check]- Answer & Why  
> It **falls slightly**. Total seats stay at 90. Adult seats drop from 55 to 50, and student seats rise from 35 to 40.

**Refute.** "Always destroys" fails in Worked Example 1, where value rose by 60. The opposite slogan, "always helps", fails here.

|  | Students shut out at first | Students already buying |
| --- | --- | --- |
| Single price → two prices | $7 → $7 and $4 | $6.50 → $7 and $6 |
| Seats | 50 → 70 | 90 → 90 |
| Buyers' surplus | 125 → 145 | 212.50 → 205 |
| Producer surplus | 250 → 290 | 405 → 410 |
| Total value | **375 → 435** | **617.50 → 615** |

In the second case, five seats move from adults who valued them at $6.50 to $7 to students who value them at $6 to $6.50. The average loss is $0.50 per seat, or $2.50 in total.

**Repair.** Judge the policy with a ledger:

$$
\text{Change in value} = \text{gains from new trades} - \text{loss from worse allocation} - \text{sorting costs}
$$

- **Worse allocation** includes units going to people who value them less, and features removed from a basic version that its buyer would have valued.
- **Sorting costs** include time spent clipping coupons or waiting for a sale.
- With constant marginal cost, **total value cannot rise unless output rises**. Higher output is necessary but not enough on its own.

#### Diagnosis map

```mermaid
flowchart TD
    A["Buyers pay different prices"] --> B{"Is the gap fully explained by cost?"}
    B -- Yes --> N["Not price discrimination"]
    B -- No --> C{"Does the seller have market power?"}
    C -- No --> R["Rivals undercut the high price"]
    C -- Yes --> D{"Can the seller observe a useful trait?"}
    D -- Yes --> E["Group or personal prices"]
    D -- No --> F["Offer a menu of versions"]
    E --> G{"Is resale blocked?"}
    G -- No --> H["Price gap leaks away"]
    G -- Yes --> I["Price gap holds"]
    F --> J{"Do high-value buyers still choose premium?"}
    J -- No --> H
    J -- Yes --> I
    I --> K{"Does output rise?"}
    K -- No --> L["Total value does not rise"]
    K -- Yes --> M["Weigh new gains against losses and sorting costs"]
```

---

### Contrasting Cases

| Case | How buyers are sorted | What protects the gap | Verdict |
| --- | --- | --- | --- |
| Senior discount at a barber | Age is observed | A haircut cannot be resold | Price discrimination by group |
| Grocery coupon | Buyers willing to spend time use it | Purchase limits make large-scale resale harder | Self-selection: price-sensitive shoppers tend to pay less |
| Basic and Pro software | Buyers pick a version | Licenses and locked features | Self-selection menu |
| **Non-example:** higher delivery charge to a remote island | By address | Not needed to explain the gap | If the gap equals the extra shipping cost, it is not price discrimination |
| **Non-example:** one of thousands of wheat farmers asks city buyers for more | By location | Nothing stops buyers going elsewhere | No market power, so the higher price does not stick |

A shared surface feature, two different prices, does not settle the diagnosis. Check cost first. Note that if the island surcharge is **larger** than the extra cost, the excess can be price discrimination.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can one resale channel undo a student discount? And why can a menu force the seller to **lower** the premium price?

> [!check]- Answer & Why  
> Resale lets high-price buyers obtain the product through low-price buyers, so they no longer have to pay the high price. The gap moves to resellers or disappears.
>
> A menu cannot stop a high-value buyer from choosing the basic version. The premium version must give that buyer at least as much surplus as the basic one, which caps the premium price.

> [!question] 2. Discrimination  
> Which are price discrimination?
>
> - (a) A courier charges more for a 40 km delivery than for a 4 km delivery, in line with fuel and driver time.
> - (b) A museum charges local residents less than tourists for the same entry.
> - (c) A streaming service sells a cheap plan with lower picture quality and a costlier high-quality plan. The cost difference is tiny compared with the price gap.

> [!check]- Answer & Why
>
> - (a) **No.** The price gap follows a cost gap.
> - (b) **Yes.** The visit costs the same to provide, and residency sorts the groups. This is likely to work if locals are more price-sensitive and ID is checked.
> - (c) **Yes.** It is a self-selection menu. Quality, not an ID check, does the sorting.

> [!question] 3. Novel transfer: a one-price law  
> A patented medicine costs $2 per dose to make. A rich country has 1,000 patients willing to pay $50 each. A poor country has 3,000 patients willing to pay $8 each. Each wants one dose.
>
> The firm currently charges $50 and $8. A new law requires one price in both places. Predict the price, who gains, who loses, and the change in total value. What would have threatened the two prices even without the law?

> [!check]- Answer & Why
>
> - At $50, producer surplus is $1{,}000 \times 48 = 48{,}000$.
> - At $8, it is $4{,}000 \times 6 = 24{,}000$.
>
> The firm chooses **$50**. Poor-country patients lose access. Rich-country patients pay the same as before, so they gain nothing. Total value falls by $3{,}000 \times (8 - 2) = 18{,}000$. A rule meant to make pricing fairer can hurt the group it appears to protect.
>
> The verdict depends on the numbers. With enough poor-country patients, or a smaller gap in willingness to pay, the single price could be the low one, and rich-country patients would gain.
>
> The other threat is **resale** from the poor country to the rich one.

> [!question] 4. Spiral link: elasticity and gains from trade  
> A gym is considering a price rise from $30 to $40. Group X would fall from 200 members to 180. Group Y would fall from 100 to 50.
>
> 1. Which group should get the lower price?
> 2. If a discount brings in a new member who values membership above the price, and the price exceeds the cost of serving them, is the gym's gain the member's loss?

> [!check]- Answer & Why
>
> 1. The midpoint price change is $10/35 = 28.6\%$. Group X's quantity change is $20/190 = 10.5\%$, giving elasticity of about 0.37. Group Y's is $50/75 = 66.7\%$, giving about 2.33. **Group Y** is more elastic and should get the lower price, if the gym can sort members and stop passes being shared.
> 2. **No.** The member values the pass above what they pay, and the gym receives more than its cost. Both gain, so trade is not zero-sum. Price discrimination can still shift gains between buyers and seller in other trades.

---

### Retention Anchors

**Primitives**

- **Price discrimination:** price gaps that cost differences do not explain.
- **Segmenting by elasticity:** less elastic groups pay more.
- **Resale prevention:** keeps cheap units away from high-price buyers.
- **Self-selection menu:** buyers reveal their type through the version they choose.

**Causal edges**

- Market power + sorting + blocked resale → a price gap can last.
- Previously excluded buyers get served → output and total value can rise.
- Same output, shifted toward lower-value buyers → total value falls.
- Basic version becomes more attractive to high-value buyers → premium price must fall.
- More precise personal prices → the seller can capture more of the buyers' surplus.

**Refuted**

- "Price discrimination always destroys total value." It can raise or lower it.
- "It always raises value if it raises profit." Profit can rise while total value falls.
- "A one-price rule helps every buyer." It can push some buyers out of the market.

## Why Rivals Do or Don't Show Up

## Why Rivals Do or Don't Show Up

### Advance Organizer

A firm with **market power** (some ability to hold price above marginal cost) is earning a large profit. **Does that profit last?** The answer depends on whether another firm can profitably join.

- **From ch04.it02:** a single seller picks the quantity where marginal revenue equals marginal cost, then charges the highest price buyers will pay for that quantity.
- **From ch02.it06:** supply responds more over time, because capacity can be built and new producers can arrive.

Terms used throughout:

- **Incumbent:** a firm already in the market.
- **Entrant:** a firm considering joining.
- **Profit:** revenue minus *all* costs, including the owner's opportunity cost. Zero profit therefore means the owner does exactly as well as in the next-best option, not that the owner earns nothing.

> [!question] Entry Prediction  
> A town has one water company, with pipes under every street. It earns a very large profit. No law stops a second company from laying its own pipes.
>
> Will a second company show up? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **Probably not.** The newcomer must pay for a whole second set of pipes, then share the same homes, likely at a lower price than the incumbent charges today. What matters is the profit available *after* entry, not the profit visible before it. A legal right to enter does not make entry pay.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One stall and its average cost

A milk tea stall pays **$1,200 per month** for rent, equipment, and the owner's forgone wage, whether it sells one cup or a thousand. This is a **fixed cost**. Each cup also uses $2 of ingredients, its marginal cost. One counter can make at most 1,200 cups per month.

**Average cost** is total cost divided by the number of units. With fixed cost $F$, constant marginal cost $c$, and quantity $Q$:

$$
AC = \frac{F + cQ}{Q} = \frac{F}{Q} + c
$$

| Cups per month | Fixed cost per cup | Marginal cost | Average cost |
| --- | --- | --- | --- |
| 100 | $12 | $2 | **$14** |
| 300 | $4 | $2 | **$6** |
| 600 | $2 | $2 | **$4** |
| 1,200 | $1 | $2 | **$3** |

Average cost falls because the same $1,200 is spread over more cups. A firm makes a profit only if price exceeds **average** cost, not merely marginal cost.

#### Step 2: Worked example of entry eroding profit

Town demand is $Q = 3000 - 300P$ cups per month. A lone stall charges $6 and sells 1,200 cups. Assume that as identical stalls arrive, price moves as shown and customers split evenly. These later prices are given, not derived.

$$
\text{Profit per stall} = (P - 2)\times q - 1200
$$

Here $q$ is one stall's sales.

| Stalls | Price | Cups per stall $q$ | Average cost | Profit per stall |
| --- | --- | --- | --- | --- |
| 1 | $6.00 | 1,200 | $3.00 | **$3,600** |
| 2 | $5.00 | 750 | $3.60 | **$1,050** |
| 3 | $4.00 | 600 | $4.00 | **$0** |
| 4 | $3.60 | 480 | $4.50 | **−$432** |

1. **One stall earns $3,600.** This signals that customers value the tea well above the cost of providing it.
2. **A second stall enters.** It expects $1,050, better than its next-best option. Price falls and the first stall loses customers.
3. **A third enters or is indifferent.** It expects to cover every cost exactly. Assume it enters.
4. **A fourth stays out.** It would lose $432.

This is **entry and profit erosion**: newcomers lower the price and shrink each firm's sales, squeezing profit from both sides until another entry no longer pays.

#### Faded example

> [!question] Complete the reasoning  
> Demand, prices, and sales per stall are unchanged, but fixed cost is now **$2,400**. One stall earns $(6-2)\times1200 - 2400 = \$2{,}400$.
>
> 1. What would each stall earn with two stalls?
> 2. How many stalls will there be?
> 3. No law protects the first stall. Why can its profit persist?

> [!check]- Answer & Why
>
> 1. $(5-2)\times750 - 2400 = -\$150$.
> 2. **One.** The second firm can see it would lose money.
> 3. The market is too small to cover two fixed costs at the price that two stalls would bring. The incumbent's $2,400 profit survives because the *next* firm's profit is negative, even though the current firm's is high.

#### Step 3: When one network is cheapest

A town has 10,000 homes. Assume every home buys water service at the prices considered. A water network requires a one-time outlay equivalent to **$200,000 per month**, and serving each home costs another $5. One network has room for every home.

| Arrangement | Fixed cost | Serving cost | Total cost | Average cost per home |
| --- | --- | --- | --- | --- |
| One network | $200,000 | $50,000 | $250,000 | **$25** |
| Two networks | $400,000 | $50,000 | $450,000 | **$45** |

The same homes are served, but $200,000 more is spent each month.

<!-- tapestry-visual:start id=ch04.it04.v1 -->
![Cutaway street with two parallel water mains under one row of houses. Each house connects to only one main, while the other runs past unused at that doorstep.](Attachments/ch04_it04_v1.jpg)
*Two networks, one set of homes: each firm builds past every door but serves only half.*
<!-- tapestry-visual:end id=ch04.it04.v1 -->

In the picture, **Firm A water main** and **Firm B water main** each pass the **same households**. Wherever one **passes a home and serves nothing**, part of the **fixed cost paid twice** is doing no work.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Average cost falls as one water network serves more homes (svg_diagram)</title>  
<line x1="70" y1="300" x2="610" y2="300" stroke="currentColor" />  
<line x1="70" y1="300" x2="70" y2="28" stroke="currentColor" />  
<text x="20" y="18" fill="currentColor">Dollars per home per month</text>  
<text x="340" y="346" text-anchor="middle" fill="currentColor">Homes served by one network</text>  
<line x1="70" y1="287.7" x2="600" y2="287.7" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="600" y="281" text-anchor="end" fill="currentColor">marginal cost = 5</text>  
<polyline fill="none" stroke="`#2a78d6`" stroke-width="3" points="158.3,42.3 180.4,91.4 202.5,124.1 246.7,165 290.8,189.5 335,205.9 423.3,226.4 511.7,238.6 600,246.8" />  
<text x="190" y="72" fill="currentColor">average cost</text>  
<line x1="290.8" y1="189.5" x2="290.8" y2="300" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="511.7" y1="238.6" x2="511.7" y2="300" stroke="currentColor" stroke-dasharray="3 3" />  
<circle cx="290.8" cy="189.5" r="5" fill="`#2a78d6`" />  
<circle cx="511.7" cy="238.6" r="5" fill="`#2a78d6`" />  
<text x="300" y="180" fill="currentColor">Each of two networks: 45</text>  
<text x="505" y="265" text-anchor="end" fill="currentColor">One network: 25</text>  
<text x="290.8" y="318" text-anchor="middle" fill="currentColor">5,000</text>  
<text x="511.7" y="318" text-anchor="middle" fill="currentColor">10,000</text>  
<text x="62" y="194" text-anchor="end" fill="currentColor">45</text>  
<text x="62" y="243" text-anchor="end" fill="currentColor">25</text>  
<text x="62" y="292" text-anchor="end" fill="currentColor">5</text>  
<line x1="70" y1="189.5" x2="290.8" y2="189.5" stroke="currentColor" stroke-opacity="0.3" />  
<line x1="70" y1="238.6" x2="511.7" y2="238.6" stroke="currentColor" stroke-opacity="0.3" />  
</svg>

A **natural monopoly** is a market in which one firm can supply the whole quantity demanded at lower total cost than two or more firms. Here that happens because average cost keeps falling all the way to the size of the market.

The milk tea market is different: at $4 buyers want 1,800 cups, more than one counter's 1,200. A second counter is needed.

#### Abstract rule

A **barrier to entry** is anything that keeps a would-be entrant out while incumbents are profitable. It may be:

- **Scale:** fixed cost is so large relative to the market that another firm could not cover it.
- **Legal:** a licence cap, an exclusive franchise, or a patent (a temporary legal right to exclude others from an invention).
- **Control of an essential input:** for example, the only usable water spring belongs to the incumbent.

An entrant joins only if entry is possible **and** it expects

$$
(P_{\text{after}} - c)\times q_{\text{after}} > F
$$

At exact equality it is indifferent.

```mermaid
flowchart TD
    A["Incumbent earns profit"] --> B{"Entry legal and<br/>essential inputs available?"}
    B -- "No" --> P["Profit can persist:<br/>legal or input barrier"]
    B -- "Yes" --> C{"Would the next firm cover all costs<br/>at post-entry price and sales?"}
    C -- "No" --> S["Entry stops:<br/>remaining profit can persist"]
    C -- "Yes" --> D["Firm enters"]
    D --> E["Price falls and/or<br/>sales per firm shrink"]
    E --> F["Profit per firm erodes"]
    F --> C
```

### First-Principles Mechanism & Misconceptions

#### Why the entrant looks forward

Before entering, the entrant's fixed cost is **avoidable**: staying out saves all of it. After the pipes are laid, that cost is **sunk**. A firm then keeps serving as long as price covers the $5 it can still avoid per home, even if it never recovers the pipes. Two installed networks may therefore cut prices far below the $45 average cost. An entrant that foresees this stays out.

#### Misconception 1: "Rivals always appear where profits are high"

> [!question] Predict  
> The lone water company charges $60 and earns $(60-5)\times10{,}000 - 200{,}000 = \$350{,}000$ per month. A rival expects that entry would push price to $35 and split the homes equally. Does it enter?

> [!check]- Answer & Why  
> **No.** It would earn $(35-5)\times5{,}000 - 200{,}000 = -\$50{,}000$.
>
> **Refutation:** today's $350,000 is not on offer to the rival.
>
> **Repair:** high current profit creates *interest* in entry. Positive expected post-entry profit, plus permission and access to inputs, creates entry.

**Boundary:** if price would somehow stay at $60 after entry, the rival would earn $75,000 and enter. Natural monopoly describes costs; it does not guarantee that no one will ever duplicate the network.

#### Misconception 2: "More firms always means lower cost and price"

> [!question] Predict  
> The council invites a second water company in to reduce bills. Both build. Can this arrangement lower the cost of supplying water? Can both stay in business charging $30?

> [!check]- Answer & Why  
> **No to both.** Total cost rises from $250,000 to $450,000. At $30, each earns $(30-5)\times5{,}000 - 200{,}000 = -\$75{,}000$. To replace their pipes and stay in business, both eventually need at least $45 per home.
>
> **Refutation:** another firm can add more cost than competition removes.
>
> **Repair:** assess price and cost separately. Rivalry can cut price, temporarily or lastingly. It can still raise average cost by repeating fixed costs. A lone seller charging $60 has a higher price than two firms surviving at $45, despite its lower cost.

The stalls show the same split. Moving from two to three cuts price from $5 to $4. Yet two counters could make those 1,800 cups for $6,000, while three spend $7,200.

#### What can change the answer

| Change | Likely effect on entry |
| --- | --- |
| Demand grows | More sales per entrant may cover another fixed cost |
| Cheaper equipment lowers $F$ | Smaller sales can support a firm |
| Licence cap is removed | Entry can begin if it also pays |
| Entry takes time | Profit may be high now but erode later |
| Next firm would lose money | Incumbents may keep positive profit; it need not fall exactly to zero |

### Contrasting Cases

| Case | What you observe | What protects profit? | Prediction |
| --- | --- | --- | --- |
| **Milk tea, $F=\$1{,}200$** | Small setup cost relative to demand | No lasting barrier at one or two stalls | Entry erodes profit |
| **Town water network** | One network can serve all homes; duplication is costly | Scale | Profit can persist |
| **City allows only 20 food carts** | Others could cover operating costs but cannot get permits | Law | Profit can persist |
| **Non-example: $500,000-per-month bottling plant** | One plant makes at most 1 million bottles; market wants 10 million | Large $F$ alone does not show a barrier or natural monopoly | Several plants may fit, depending on price and marginal cost |

For the capped carts, suppose permits can be resold. Buyers will bid for the right to collect future profit, raising the permit's price. A late buyer may earn little after counting that purchase. The gain goes to whoever held the permit when its value rose, while the cap still keeps the number of carts at 20.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain the chain from incumbent profit to profit erosion. Then state why an entrant cannot decide using the incumbent's current profit.

> [!check]- Answer & Why  
> Profit attracts a firm **if** entry is possible and expected to pay. Entry lowers price and/or divides sales, reducing profit per firm. Fewer sales also raise average cost when there is a fixed cost. The entrant must use post-entry price and sales because its own arrival changes both.

> [!question] 2. Discrimination  
> Identify what protects profit, if anything:
>
> - (a) A drug is covered by a valid patent and has no close substitute.
> - (b) A remote village can just support one costly internet cable.
> - (c) A new dessert shop earns a lot in its first month. Others can copy it cheaply but need two months to open.

> [!check]- Answer & Why
>
> - (a) **Legal barrier.** The patent blocks copying of the protected invention. Its strength depends on the lack of close substitutes.
> - (b) **Scale barrier.** A second cable would repeat a fixed cost that the village cannot cover.
> - (c) **Only a time lag.** High profit today is not evidence of a lasting barrier.

> [!question] 3. Novel transfer  
> A town cinema has $F=\$9{,}000$ per month, marginal cost of $2 per ticket, and capacity of 4,000 tickets. Alone, it charges $8 and sells 2,000. With two cinemas, price would be $6 and each would sell 1,250.
>
> - (a) Does a second cinema enter?
> - (b) The population doubles, so each of two cinemas would sell 2,500 at $6. Does it now enter?
> - (c) Return to the original population. The council uses taxes to pay half of the **entrant's** fixed cost. Diagnose entry, the incumbent's response, and the gains and losses.

> [!check]- Answer & Why  
> **(a) No.** The entrant earns $(6-2)\times1250 - 9000 = -\$4{,}000$. The incumbent keeps $(8-2)\times2000 - 9000 = \$3{,}000$.
>
> **(b) Yes.** It earns $(6-2)\times2500 - 9000 = \$1{,}000$. A larger market weakens the scale barrier.
>
> **(c) Entry now pays privately:** $5000 - 4500 = \$500$.
>
> - Moviegoers gain $4,500: $2 on each of 2,000 existing tickets, plus a triangle of $\frac12\times500\times2=\$500$ from new buyers.
> - Taxpayers pay $4,500.
> - The incumbent goes from earning $3,000 to losing $4,000. If its fixed cost is already sunk, it stays open for now because $6 exceeds $2. When that cost must be paid again, it may exit.
> - The entrant gains $500.
> - Combined change: $4500 - 4500 - 7000 + 500 = -\$6{,}500$ per month while both operate.
>
> Lower prices are a real benefit, but here the duplicated fixed cost outweighs the value added by more tickets. The competition may also be temporary.

> [!question] 4. Spiral link: time and supply  
> Demand for bicycle repair jumps. Compare the next week with the next two years. What changes if the city freezes the number of repair licences?

> [!check]- Answer & Why  
> In a week, shops and mechanics are nearly fixed, so supply responds little and price or waiting times rise sharply. Over two years, shops can expand and entrants can open, making supply more responsive and eroding profit. A licence freeze blocks new firms. Existing shops may still expand if allowed, but the entry part of the long-run response is gone, so prices and profit are likely to remain higher.

### Retention Anchors

**Primitives**

- **Average cost:** $AC = F/Q + c$ when marginal cost is constant.
- **Entry and profit erosion:** newcomers lower price and/or divide sales until another entry does not pay.
- **Barrier to entry:** law, scale, or input control keeps rivals out despite incumbent profit.
- **Natural monopoly:** one firm serves the market's quantity at lower total cost than several.

**Causal edges**

- Higher output → fixed cost spread more widely → lower average cost.
- Profit + profitable entry → more firms → lower price and/or sales per firm → less profit.
- Large fixed cost relative to demand → entry would lose money → profit can persist.
- Market growth or lower fixed cost → more room for entrants.

**Refuted misconceptions**

- "High profit guarantees rivals." Check **post-entry** profit and barriers.
- "More firms always lowers cost and price." Check **price** and **duplicated cost** separately.

**Diagnostic question:** *Can the next firm legally enter, obtain what it needs, and cover all its costs after its arrival changes the market?*

## Platforms and Network Effects

## Platforms and Network Effects

### Advance Organizer

In the last unit, rivals stayed out because something blocked them, such as a large fixed cost. This unit adds a barrier that **the users themselves create**.

It applies to **platforms**, which are businesses that connect people who want to reach each other, such as a food delivery app or a weekend craft market. You will learn to answer two questions:

1. Why would a business charge some users nothing, even though serving them costs money?
2. Why can an early leader stay ahead of a better newcomer?

Next comes the question of what rules might do about market power.

> [!question] Entry Prediction  
> A delivery app has **no rival** in town. Serving each diner costs it $2 a month.
>
> Can charging diners $0 ever earn the app *more* than charging them $5? Commit to yes or no, with one sentence of reasoning.

> [!check]- Answer & Why  
> **Yes, it can, though not always.** Diners are also something the app offers to restaurants. More diners can make restaurants more willing to join and pay. The loss on diners is worth taking only if the gain from restaurants is larger.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two groups, one app

An invented app, PlateRun, connects diners with restaurants.

- Diners join for the choice of restaurants.
- Restaurants join to reach diners.

Each group cares how many of the *other* group show up.

A **network effect** exists when one more user changes how valuable the product is to other users. It can work in two directions:

- **Same-side:** users affect others like themselves. One more friend on a chat app gives you one more person to message.
- **Cross-side:** users affect the other group. One more diner makes the app more useful to restaurants.

Network effects can also be negative. One more restaurant may take orders away from the restaurants already there.

A **two-sided market** is one where a platform serves two distinct groups, sets terms for each, and each group's participation affects what the platform is worth to the other.

#### Worked example: should diners pay?

PlateRun compares two plans. The figures are monthly and show where numbers settle after both groups react. The restaurant fee stays at $100. Serving a restaurant costs $10.

|  | Plan A | Plan B |
| --- | --- | --- |
| Diner fee | $5 | $0 |
| Diners | 1,000 | 5,000 |
| Restaurants | 40 | 200 |

**Step 1. Find the profit on each side.** Use (fee − cost per user) × users. The two groups are separate sources of money, so count each one.

| Side | Plan A | Plan B |
| --- | --- | --- |
| Diners | (5 − 2) × 1,000 = $3,000 | (0 − 2) × 5,000 = −$10,000 |
| Restaurants | (100 − 10) × 40 = $3,600 | (100 − 10) × 200 = $18,000 |
| **Total** | **$6,600** | **$8,000** |

**Step 2. Compare totals, not sides.** The diner side alone looks terrible in Plan B. The business as a whole earns $1,400 more.

**Step 3. Trace why.** The diner side gives up $13,000 (from +$3,000 to −$10,000). The restaurant side gains $14,400. The gain is bigger.

Fixed costs are left out because they are the same in both plans, so they do not change which plan wins.

This is a **cross-side subsidy**: charging one side below what it costs to serve them, because their presence raises what the platform can earn from the other side.

#### Representational: the loop and the test

```mermaid
flowchart LR
    F["Diner fee cut from 5 to 0"] --> D["More diners"]
    D -->|"app worth more to restaurants"| R["More restaurants"]
    R -->|"app worth more to diners"| D
    R --> G["Gain on restaurant side"]
    F --> L["Loss on diner side"]
    G --> T{"Gain bigger than loss?"}
    L --> T
    T -->|"Yes"| Y["Subsidy pays"]
    T -->|"No"| N["Subsidy loses money"]
```

The first-order effect is more diners. The second-order effect is more restaurants, which then attracts still more diners.

#### Faded example: you finish the test

A craft market connects shoppers and stall sellers. Serving a shopper costs $1 (cleaning, security). Serving a stall costs $20. The stall fee stays at $50.

|  | Paid entry | Free entry |
| --- | --- | --- |
| Entry fee | $3 | $0 |
| Shoppers | 400 | 1,000 |
| Stalls | 20 | 50 |

> [!question] Complete the steps  
> Find total profit under each option. Should entry be free?

> [!check]- Answer & Why  
> **Paid entry:** (3 − 1) × 400 + (50 − 20) × 20 = 800 + 600 = **$1,400**.
>
> **Free entry:** (0 − 1) × 1,000 + (50 − 20) × 50 = −1,000 + 1,500 = **$500**.
>
> **Keep charging.** Free entry brings more shoppers and more stalls, but the shopper side gives up $1,800 while the stall side gains only $900. A cross-side effect makes a subsidy *possible*. It does not make it *profitable*.

#### Abstract invariant

$$
\text{Subsidize side A if: extra profit from side B} > \text{profit given up on side A}
$$

The side that gets the low price tends to be the one that:

- **is price sensitive** (elastic demand), so a lower fee brings many more of them; and
- **is highly valued by the other side**, so each arrival raises what the platform can earn there.

Weigh both together, along with the cost of serving each group.

### First-Principles Mechanism & Misconceptions

#### The causal "why": a margin with two parts

The platform keeps adding diners while the benefit of doing so covers the cost. The benefit of an extra diner has two parts:

1. what that diner pays, plus
2. what the platform earns because that diner attracts restaurants.

In PlateRun, the 4,000 extra diners brought 160 extra restaurants. At $90 margin each, that is $14,400, or **$3.60 per extra diner**. Each costs $2 to serve, so each adds $1.60 even while paying nothing.

The fee cut also gives up $5 on each of the 1,000 diners who would have paid. This is the familiar price cut on earlier units:

$$
4{,}000 \times 1.60 - 1{,}000 \times 5 = 1{,}400
$$

#### Misconception: "below cost means foolish, or out to destroy rivals"

> [!question] Predict  
> A friend says: "PlateRun loses $2 on every diner. Either the managers can't add, or they're trying to kill the competition." Using Plans A and B, what do you say?

> [!check]- Answer & Why  
> **Refute:** PlateRun has no rival in this example, yet Plan B still earns $1,400 more. Neither foolishness nor a rival is needed to explain the price.
>
> **Repair:** Judge a platform's prices **across both sides together**. A loss on one side can be the cost of creating what the other side pays for.
>
> **Boundary:** This does not show that every low price is harmless. A price can be a bad bet, as in the craft market. A firm can also price low to push rivals out. "Below cost" alone cannot tell you which case you are looking at.

One second-order effect to watch: "free" for diners may not mean free overall. Restaurants may raise menu prices to recover part of their fee, so diners can pay indirectly. How much depends on the market.

#### Why an early leader can stay ahead

A **switching cost** is what you must give up or spend to move to a rival: saved history, earned ratings, setup time, or learning a new system.

**Worked example.** A chat app is worth $0.50 a month to you for each friend on it. All 20 friends use OldChat, and each friend uses only one app. NewChat has a nicer design, worth an extra $3 a month to you. Moving costs you the equivalent of $2 a month in lost history and setup.

| Situation | Value of NewChat after switching cost | Value of OldChat | You choose |
| --- | --- | --- | --- |
| You move alone | 0 + 3 − 2 = $1 | 20 × 0.50 = $10 | Stay |
| All 20 friends move too | 10 + 3 − 2 = $11 | $0 | Move |

Moving together would leave you better off ($11 instead of $10). Yet nobody wants to go first. If everyone faces your numbers, the whole group can stay on the app with the weaker design.

This is a possible **market failure**: competition does not necessarily move people to the better product.

> [!question] Faded step: how many must go first?  
> Let $n$ be the number of friends already on NewChat, with $20 - n$ still on OldChat. Above what value of $n$ do you switch?

> [!check]- Answer & Why  
> Set the two values equal:
>
> $$
> 0.5n + 3 - 2 = 0.5(20 - n)
> $$
>
> This gives $n + 1 = 10$, so $n = 9$. At 9 you are indifferent, and with **10 or more** you switch.
>
> Every friend who moves raises NewChat's value *and* lowers OldChat's. That is why movement, once large enough, can speed up.

```mermaid
flowchart TD
    A["Early lead in users"] --> B["Leader worth more to each user"]
    B --> C["New users pick the leader"]
    C --> A
    B --> E["Leaving alone costs more"]
    S["Switching cost"] --> E
    E --> H["Current users stay"]
    H --> A
```

#### When the lead is fragile

A lead is not permanent. It tends to weaken when:

- users can cheaply use two apps at once, so trying a newcomer means giving up little;
- switching costs are low, for example if ratings and history can be moved;
- the network effect is local, so a newcomer only needs to win one town or club;
- crowding turns extra users into a nuisance;
- different groups want quite different features.

### Contrasting Cases

| Case | Who affects whose value? | Diagnosis |
| --- | --- | --- |
| Chat app gains users | Users help other users | Same-side network effect |
| Delivery app gains diners | Diners help restaurants | Cross-side effect in a two-sided market |
| **Non-example:** a rice cooker becomes a bestseller | Your cooker works no better because others own one | Popularity, not a network effect |
| **Non-example:** a factory's average cost falls as output rises | Fixed cost is spread over more units | A cost advantage, not extra value from other users |
| **Non-example:** a grocer sells eggs below cost so shoppers buy other items | The same shopper pays elsewhere | Below-cost pricing, not a cross-side subsidy |

**Link to "Same Product, Different Prices".** There, a seller charged groups different prices for the same thing, mainly using differences in elasticity. A platform also uses elasticity, but it has an extra reason: one group's price changes how much the *other group* wants to join.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain, without the tables, why a platform may charge one side nothing and still gain.

> [!check]- Answer & Why  
> A free price draws more users on that side. Their presence makes the platform more valuable to the other side, which joins in greater numbers or pays more. It pays off only if that extra profit exceeds what is given up on the free side. Naming the feedback without comparing gain and loss is an incomplete answer.

> [!question] 2. Discrimination  
> Classify each as a switching cost, a sunk cost, or neither:  
> (a) a seller would lose 300 good ratings by moving to another marketplace;  
> (b) a non-refundable joining fee already paid, which has no effect on what you can get or must pay from now on;  
> (c) the monthly fee you would stop paying if you left.

> [!check]- Answer & Why  
> (a) **Switching cost.** Moving causes a future loss, so it should affect the decision.
>
> (b) **Sunk cost.** It is gone whether you stay or leave, so it should not affect the decision.
>
> (c) **Neither.** It is money you *save* by leaving. It counts in the comparison but is not a cost of moving.

> [!question] 3. Novel transfer: a regulation  
> A city requires delivery apps to charge diners at least the $2 a month it costs to serve them. A supporter says, "This only affects diners, and only by $2." Starting from Plan B, trace the likely effects.

> [!check]- Answer & Why
>
| Link in the chain | Likely effect |
| --- | --- |
| First-order | The diner fee rises from $0 to $2, so some diners leave. |
| Cross-side | The app is worth less to restaurants, so some leave or will pay less. |
| Feedback | Less restaurant choice drives away more diners. |
| Platform response | It may change the restaurant fee or its service. |
>
> The supporter looked at one side only. The size of each effect depends on how strongly each group responds. These facts alone do not tell you whether people are better or worse off overall. Restaurant fees, menu prices and rival apps could all change.

> [!question] 4. Novel transfer: a challenger  
> A new second-hand marketplace can sign up either 2,000 people scattered across a country or 2,000 students on one campus who trade with each other in person. Which is the stronger start, and why?

> [!check]- Answer & Why  
> **The campus.** What matters is how many *useful* trading partners each user finds, not the total sign-ups. A dense local group gives buyers and sellers more matches, which can start the feedback loop. Scattered users may find nobody nearby. This assumes campus users are willing to try it; high switching costs could still hold them back.

> [!question] 5. Spiral link: externalities  
> In "The Generator Next Door", some effects on others were left out of the decision maker's private choice. How does joining a platform resemble this, and what can the platform's subsidy do about it?

> [!check]- Answer & Why  
> A diner who joins creates an **external benefit** for restaurants but decides using only private benefit and cost. So too few diners may join at a price equal to cost. By collecting money from restaurants and lowering the diner fee, the platform takes some of that benefit into account, much like a corrective subsidy.
>
> It need not reach the most efficient result. The platform counts what it can *earn*, which can differ from the full benefit to everyone, and it may use market power to charge a high markup on the paying side.

### Retention Anchors

**Primitives**

- **Network effect:** another user changes the product's value to others.
- **Two-sided market:** a platform serves two groups whose participation affects each other.
- **Cross-side subsidy:** price one side below cost to earn more through the other.
- **Switching cost:** what moving to a rival makes you give up or spend.

**Causal edges**

- Lower fee on A → more A users → more value to B → more B users or higher willingness to pay.
- Subsidy pays only if gain on B > profit given up on A.
- Early lead + network effect + switching cost → users hesitate to leave alone.

**Refuted misconceptions**

- "Below cost is always irrational or aimed at rivals." It can raise total profit with no rival at all.
- "Free always pays on a platform." The craft market lost profit by going free.
- "The better product always wins." Users may stay because nobody wants to move first.

## Regulating Market Power

## Regulating Market Power

### Advance Organizer

**Where you are:** Chapter 4, Market Power and Industrial Organization. You have seen how a seller with market power sets price. This unit asks what happens when a public authority tries to change that choice.

**What you need from earlier units:**

- **The rent cap:** a cap below the market-clearing price on rental flats creates a shortage, so something other than price decides who gets a flat.
- **Monopoly output and markup:** a single seller produces up to where **marginal revenue** (extra money from one more sale) no longer covers **marginal cost** (extra cost of that sale), then charges what buyers will pay for that quantity.
- **Why rivals do or don't show up:** profit attracts new sellers unless a barrier to entry keeps them out.

**The problem:** a town can cap a monopolist's price, pay it its costs plus a margin, or act against the way it keeps rivals out. Each rule changes what the firm gains by selling more and by spending less.

A **regulator** here means the public body that sets rules for a firm.

> [!question] Entry Prediction  
> The only ferry to an island charges $14 and carries 4 riders a day. The town makes it illegal to charge more than $10. Will the ferry carry **fewer, the same, or more** riders? Will some riders be turned away? Commit to an answer and a reason.

> [!check]- Answer & Why  
> With the costs shown below, it carries **more** (6 instead of 4), and nobody willing to pay $10 is turned away. The cap removes the firm's reason to hold back sales to keep its price high.

### Concrete-to-Abstract Model

#### The ferry without a rule

Eight people might ride once a day. **Willingness to pay** is the most each would pay. The marginal cost column is the extra cost of carrying that additional rider.

| Riders carried | That rider's willingness to pay | Marginal cost | Total revenue at one price | Marginal revenue |
| --- | --- | --- | --- | --- |
| 1 | $20 | $3 | $20 | $20 |
| 2 | $18 | $4 | $36 | $16 |
| 3 | $16 | $5 | $48 | $12 |
| 4 | $14 | $6 | $56 | $8 |
| 5 | $12 | $8 | $60 | $4 |
| 6 | $10 | $9 | $60 | $0 |
| 7 | $8 | $11 | $56 | −$4 |
| 8 | $6 | $13 | $48 | −$8 |

The firm stops at **4 riders and $14**. A fifth rider would add only $4 of revenue but $8 of cost, because winning that rider means cutting the price for the first four.

Riders 5 and 6 value the trip at more than it costs to carry them, yet they stay home. That lost gain is the monopoly's **deadweight loss**.

#### Concept 1: Price cap on a monopoly

A **price cap on a monopoly** is a legal maximum on what the only seller may charge.

With a $10 cap, six people are willing to buy at $10. The firm cannot charge the first few riders more than that anyway, so reaching rider 6 requires no new price cut. Marginal revenue becomes:

| Rider | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Marginal revenue under cap | $10 | $10 | $10 | $10 | $10 | $10 | −$4 |
| Marginal cost | $3 | $4 | $5 | $6 | $8 | $9 | $11 |

The firm now carries **6 riders**.

The picture below is a smoothed version of the table, so its no-cap quantity is about 3.8 where the table has 4. The thick flat segment is the new marginal revenue.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 260" width="100%" role="img">  
<title>Price cap on a monopoly (svg_diagram)</title>  
<line x1="50" y1="220" x2="385" y2="220" stroke="currentColor" />  
<line x1="50" y1="220" x2="50" y2="10" stroke="currentColor" />  
<line x1="50" y1="22" x2="370" y2="202" stroke="currentColor" stroke-width="2" />  
<line x1="50" y1="22" x2="226" y2="220" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 4" />  
<line x1="50" y1="193" x2="370" y2="103" stroke="currentColor" stroke-width="2" />  
<line x1="50" y1="130" x2="242" y2="130" stroke="`#d9480f`" stroke-width="4" />  
<line x1="242" y1="130" x2="242" y2="238" stroke="`#d9480f`" stroke-width="2" stroke-dasharray="3 3" />  
<line x1="171.6" y1="90.4" x2="171.6" y2="220" stroke="currentColor" stroke-dasharray="2 3" />  
<circle cx="171.6" cy="90.4" r="4" fill="currentColor" />  
<circle cx="242" cy="130" r="4" fill="`#d9480f`" />  
<g fill="currentColor" font-size="12">  
<text x="8" y="16">Price</text>  
<text x="348" y="236">Riders</text>  
<text x="330" y="175">Demand</text>  
<text x="372" y="103">MC</text>  
<text x="188" y="212">old MR</text>  
<text x="252" y="127">cap = 10</text>  
<text x="180" y="84">no cap</text>  
<text x="139" y="236">no cap</text>  
<text x="247" y="250">capped</text>  
</g>  
</svg>

#### How low can the cap go?

| Cap | Riders who want a trip | Riders carried | Shortage |
| --- | --- | --- | --- |
| None (charges $14) | 4 | 4 | 0 |
| $12 | 5 | 5 | 0 |
| $10 | 6 | **6** | 0 |
| $8 | 7 | 5 | 2 |
| $6 | 8 | 4 | 4 |
| $5 | 8 | 3 | 5 |

Output first rises, then falls.

```mermaid
flowchart TD
    A["Where is the cap?"] --> B["14 or higher: at or above monopoly price"]
    A --> C["9 up to below 14: buyers still cover marginal cost"]
    A --> D["6 up to below 9"]
    A --> E["Below 6: under marginal cost at old output"]
    B --> B1["Cap does nothing"]
    C --> C1["Price falls, output rises, no shortage"]
    D --> D1["Shortage, but output not below no-cap level"]
    E --> E1["Shortage and output below no-cap level"]
```

**Invariant:** to predict a firm's response, ask what one more sale now brings it, then compare that with what the sale costs.

**Boundary:** this assumes the firm stays open. With large fixed costs, as in a **natural monopoly** (one firm can serve the market more cheaply than two), a low cap can leave revenue below total cost and eventually drive the firm out.

#### Concept 2: Cost-plus regulation

**Cost-plus regulation** sets the price so that the firm recovers its recorded costs plus an allowed margin.

Take a water company with daily costs of $1,000 and a 10\% margin. Assume customers buy the same amount throughout. Managers could cut costs by $200, but doing so takes effort and disruption worth $50 to them, which they cannot bill.

| Rule | Revenue before → after | Gain before | Gain after | Change from saving |
| --- | --- | --- | --- | --- |
| Cost-plus, 10% | $1,100 → $880 | $100 | $80 − $50 = $30 | **−$70** |
| Cap holds revenue at $1,100 | $1,100 → $1,100 | $100 | $300 − $50 = $250 | **+$150** |

Under cost-plus, the saving goes to customers and also shrinks the firm's margin. Under a fixed cap, the firm keeps each dollar saved.

**The second-order effect:** caps are reviewed. If the regulator lowers the cap to match each newly achieved cost, the firm keeps a saving only until that review. Frequent resets make a cap behave more like cost-plus.

A fixed cap also rewards cuts that damage **quality**. Fewer safety checks save money, and the buyer pays through a worse service at the same posted price.

#### Concept 3: Antitrust remedy

An **antitrust remedy** is a fix ordered after a firm is found to have broken competition law. Being the only seller is not by itself proof of that.

Suppose our ferry stays alone because it pays the only dock to refuse all other boats, and a court rules this illegal.

| Remedy type | Ferry example | Intended change | Possible failure |
| --- | --- | --- | --- |
| Conduct: change behavior | End the exclusive dock deal | Let another boat enter | No rival arrives because other barriers remain |
| Structural: change ownership or divide the firm | Sell some boats and dock rights to a separate company | Create a second seller | Duplicated costs, or both sellers still keep prices high |

If rivals really compete, a firm that cuts cost can lower its price, win riders and earn more. Opening a door does not guarantee that anyone walks through it.

A split can also backfire. If each ferry company needs $60 a day in fixed costs, one company carrying 6 riders bears $10 per rider. Two companies carrying 3 each bear $20 per rider.

### Worked → Faded Practice + Misconception Repair

#### Worked example: who wins from the $10 cap?

1. **Find output.** Six riders want a trip, and each of the first six brings $10, which covers marginal cost. Output is 6.
2. **Find rider gains** (consumer surplus: willingness to pay minus price). $10+8+6+4+2+0=30$.
3. **Find seller gains** (producer surplus: price minus marginal cost, before fixed costs). $60-35=25$.
4. **Compare with no cap,** because a level alone does not show who gained.

| Ledger | No cap | $10 cap | Change |
| --- | --- | --- | --- |
| Rider gains | $12 | $30 | +$18 |
| Seller gains | $38 | $25 | −$13 |
| Total surplus | $50 | $55 | **+$5** |

Of the riders' $18 gain, $16 is a transfer from the seller on the original four trips. The two new trips create $5 of new gains: $2 to riders and $3 to the seller. Trade is not zero-sum.

#### Faded example: lower the cap to $8

> [!question] Complete the steps
>
> 1. How many people want a trip?
> 2. How many will the firm carry?
> 3. What is the shortage?
> 4. Find total surplus if riders 1–5 get the seats. Then find it if riders 3–7 get them.

> [!check]- Answer & Why
>
> 1. **7** people have willingness to pay of at least $8.
> 2. **5.** The fifth costs $8, which $8 just covers. The sixth costs $9.
> 3. $7-5=$ **2 riders**.
> 4. Total cost is $26. Riders 1–5 value the trips at $80, so total surplus is $80-26=$ **$54**. Riders 3–7 value them at $60, so it is $60-26=$ **$34**.
>
> The second case is **misallocation**: seats go to people who value them less while others who value them more miss out. It leaves less total surplus than having no cap ($50). Any waiting in line would reduce gains further.

#### Faded example: does saving pay?

> [!question] Compare two rules  
> A firm has costs of $500. It can save $100 with unbillable effort worth $30. Find its change in gain under (a) cost-plus with a 20\% margin and (b) a cap holding revenue at $600. Quantity is unchanged.

> [!check]- Answer & Why  
> **(a) −$50.** The margin falls from $100 to $80, and effort takes another $30.
>
> **(b) +$70.** Revenue stays at $600, so the firm keeps the $100 saving and pays $30 in effort.
>
> The difference comes from who keeps the saved dollar.

#### Misconception repair

**"Every price ceiling creates a shortage."** A ceiling above the current price does nothing. On a monopoly, a ceiling somewhat below the current price can raise output without a shortage. In a competitive market, a ceiling below the market-clearing price reduces what sellers offer while raising what buyers want.

**"A lower cap helps all the buyers it targets."** At $8, some get a cheaper trip, but two who want one get none.

**"Cost-plus gives the firm a reason to save, since costs matter to it."** Its price covers those costs. A percentage margin can even reward waste: an extra $100 of approved cost at 20\% adds $20 of gain, if quantity is unchanged. A regulator may reject spending it can identify as wasteful, but it has a harder time spotting savings the firm never tried to find. A fixed-dollar margin removes the reward for inflating cost but still gives little reason to save.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can a price cap raise a monopolist's output, when a rent cap in a competitive market causes a shortage?

> [!check]- Answer & Why  
> The monopolist was holding output below what buyers and costs would support, to avoid cutting the price on other sales. A moderate cap removes that penalty up to the quantity demanded at the cap.
>
> Sellers in the competitive rental market were not holding back for that reason. A lower rent just makes fewer units worth offering while more people want them.

> [!question] 2. New cap problem  
> A town's only cooking-gas seller faces six buyers, one tank each. Their willingness to pay is $50, 45, 40, 35, 30 and 25. Marginal costs of tanks 1–6 are $10, 12, 15, 18, 22 and 28. Without a rule it sells 4 tanks at $35. Predict output and shortage under a $30 cap and a $16 cap.

> [!check]- Answer & Why  
> **$30 cap:** 5 tanks and no shortage. Five buyers want one, and $30 covers the fifth tank's $22 cost. A sixth sale would require a price of $25, below its $28 cost.
>
> **$16 cap:** 3 tanks and a shortage of 3. All six want one, but the fourth costs $18. Output falls below the no-cap level.

> [!question] 3. New cost rule  
> A trash hauler's price each year is set at last year's cost plus 8%. Route software would cut its annual cost permanently. What must be true for adoption to pay?

> [!check]- Answer & Why  
> In the first year, the price still reflects the old cost, so the firm keeps the saving. Afterward, the price falls and the firm's 8% margin is smaller than before.
>
> Ignoring any preference for money now over later, the first-year saving must exceed the effort cost **plus** all the later margin it expects to lose. The longer it expects to operate under this rule, the weaker the case for adopting.

> [!question] 4. New competition problem  
> A food delivery app is found to have illegally banned restaurants from listing on rival apps. Choose a remedy and name one second-order risk.

> [!check]- Answer & Why  
> A fitting first remedy is a **conduct remedy** that ends the ban. Restaurants can join rivals, which gives rivals a way to attract diners (a **two-sided market**, where each side values the presence of the other). It targets the barrier without necessarily splitting the network.
>
> One risk is that the app replaces the ban with loyalty rewards that have much the same effect. Another is that switching costs still keep restaurants and diners in place. Other remedies can be defended if they address the actual barrier.

### Retention Anchors

**Core primitives**

| Rule | What it changes | Reason to cut cost | Main failure mode |
| --- | --- | --- | --- |
| Price cap | Highest price allowed | Strong while the cap stays fixed | Shortage, exit or lower quality |
| Cost-plus | Links price to recorded cost | Weak or negative | Waste is rewarded or goes undetected |
| Antitrust remedy | Removes or repairs a source of illegal market power | Depends on real competition | Entry fails, costs duplicate or network value falls |

**Causal edges**

- Moderate cap → no price cut needed on earlier sales up to the capped demand → more output.
- Cap too low → extra sales stop covering extra cost → shortage.
- Price follows cost → savings pass to customers → less reason to seek them.
- Barrier removed → rivals *may* enter → pressure to cut price and cost.

**Boundary conditions**

- "Higher output" requires market power and a suitably placed cap.
- A cap's saving incentive weakens when resets follow the firm's own cost closely.
- More sellers are not automatically better when fixed costs or network effects are large.

**Next Steps:** ch05.it01, *Why Hire One More Worker?*, applies the question "what does one more bring, and what does it cost?" to hiring.

## Chapter 4 Synthesis: Market Power and Industrial Organization

### Cross-Unit Mental Model Map

The chapter asks three questions in turn: **how does a powerful seller price, can that power last, and what can a rule change?**

```mermaid
flowchart TD
    A["Market power: raise price without losing every buyer"]
    A --> B["One price: selling more cuts price on earlier units"]
    B --> C["Marginal revenue falls below price"]
    C --> D["Choose quantity where MR = MC"]
    D --> E["Read price from demand: markup P - MC"]
    D --> F["Worthwhile trades blocked: deadweight loss"]

    A --> G["Sort buyers and block resale"]
    G --> H["Different prices for different buyers"]
    H --> I["Total value rises or falls, depending on who gets served"]

    E --> J{"Can the next firm enter and cover all costs?"}
    J -->|Yes| K["Entry lowers price and/or sales per firm"]
    K --> L["Profit and market power shrink"]
    J -->|No| M["Barrier: law, scale or input control"]
    M --> A

    N["Cross-side subsidy"] --> O["Network effects grow"]
    O --> P["With switching costs, users hesitate to leave alone"]
    P --> M

    Q["Price cap"] -->|"if placed suitably"| D
    R["Cost-plus"] -->|"weakens"| S["Reason to cut cost"]
    T["Antitrust remedy"] -->|"removes or repairs"| M
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you swap them |
| --- | --- | --- | --- |
| **A:** Price **B:** Marginal revenue | You ask what one buyer pays | You ask what total revenue gains from one more sale | You forget the money given up on earlier units |
| **A:** MR = MC **B:** Demand curve | Choosing **quantity** | Finding the **price** for that quantity | You report MC or MR as the price charged |
| **A:** Revenue **B:** Profit | Counting money taken in | Subtracting variable and fixed costs | You call a high-sales firm profitable while it loses money |
| **A:** Higher price paid **B:** Deadweight loss | Money moves from buyer to seller | A worthwhile trade never happens | You count the whole markup as lost value |
| **A:** Group pricing by elasticity **B:** Self-selection menu | The seller can identify the group | Buyers must reveal themselves by choosing | A too-attractive basic version pulls premium buyers down |
| **A:** Price discrimination **B:** Cost-based price gap | Costs do not explain the gap | It costs more to serve one buyer | You call every price difference discrimination |
| **A:** Falling average cost **B:** Network effect | More output spreads a fixed cost | Another user changes value for others | You treat a cost advantage as a benefit to users |
| **A:** Network effect **B:** Switching cost | The value comes from who else is there | Leaving costs you time, money or data | You assume removing one removes the other |
| **A:** Cross-side subsidy **B:** Below-cost pricing to remove a rival | It pays through gains on the other side | It pays only if the rival leaves and prices can later rise | You treat every below-cost price as an attack |

### Interleaved Practice Set

Write your numbers and your reason before opening each answer.

> [!question] 1. The water taxi  
> A town's only water taxi faces demand $P = 20 - Q$ seats per day. Each seat costs $4 to serve, and the fixed bill is $40 per day.
>
> a. Find the monopoly quantity, price, profit and deadweight loss.  
> b. A cap of $8 is imposed. What changes?  
> c. Would a cap of $6 be even better?  
> d. Before any cap, a second identical taxi considers entering. It expects the price to fall to $10 and the two boats to split the riders equally. Does it enter?

> [!check]- Answer & Why  
> **a.** $MR = 20 - 2Q = 4$, so $Q = 8$ and $P = 12$. Profit is $(12-4) \times 8 - 40 = 24$. The efficient quantity is 16, so deadweight loss is $\tfrac12 \times 8 \times 8 = 32$.
>
> **b.** Up to 12 seats, each extra sale brings in $8 and needs no price cut on earlier seats. Output rises to 12, profit falls to $4 \times 12 - 40 = 8$, and deadweight loss falls to $\tfrac12 \times 4 \times 4 = 8$.
>
> **c.** Not for long. At 14 seats, profit is $2 \times 14 - 40 = -12$. Each extra seat covers its $4 cost, but the price is below average cost (about $6.86), so the operator eventually exits.
>
> **d.** No. At $10, riders buy 10 seats, or 5 per boat. The entrant earns $6 \times 5 - 40 = -10$. The incumbent's current profit of $24 is not what the entrant will get.

> [!question] 2. The cinema  
> Each seat costs $2. Adult demand is $P = 18 - Q$, and student demand is $P = 10 - Q$.
>
> a. With separate prices, find each price and quantity.  
> b. With one price, the cinema charges $8 and sells 10 adult and 2 student seats. Which system creates more total value?  
> c. Now suppose student demand is only $P = 8 - Q$. Does a one-price rule help students?

> [!check]- Answer & Why  
> **a.** Adults: $18 - 2Q = 2$, so 8 seats at $10. Students: $10 - 2Q = 2$, so 4 seats at $6. Profit is $64 + 16 = 80$.
>
> **b.** One price does. Both systems sell 12 seats, but separate pricing moves 2 seats from adults who value them more to students who value them less. Total value falls from 124 to 120, while profit rises from 72 to 80.
>
> **c.** No. Serving both groups at one price earns at most 60.5 (at $7.50). Serving adults alone at $10 earns 64, so students are priced out. With separate prices they would buy 3 seats at $5, and adults would still pay $10.
>
> **Why it matters:** the same kind of rule can raise or lower total value. Check who gets served.

> [!question] 3. The delivery app  
> An app has 1,000 diners paying $2 a month, each costing $1 to serve. It has 100 restaurants paying $50, each costing $10. Making the app free for diners would give it 2,000 diners and 180 restaurants.
>
> a. Should it go free?  
> b. A regulator then caps the restaurant fee at $30. Assume, to keep it simple, that restaurant numbers stay at 100 or 180 as above. What happens to the diner fee?  
> c. The app also bans restaurants from listing with rivals. Which remedy addresses that directly, and does it guarantee competition?

> [!check]- Answer & Why  
> **a.** Yes. Profit before is $1{,}000 + 4{,}000 = 5{,}000$. Profit when free is $-2{,}000 + 7{,}200 = 5{,}200$. The $3,200 gain from restaurants beats the $3,000 given up on diners.
>
> **b.** The $2 fee returns. With the cap, charging diners earns $1{,}000 + 2{,}000 = 3{,}000$, while going free earns $-2{,}000 + 3{,}600 = 1{,}600$. A rule on one side can move the price on the other.
>
> **c.** An antitrust remedy removing the exclusive clause, if the clause is found unlawful. It does not guarantee competition. A rival still needs both diners and restaurants, and users may hesitate to move first.

> [!question] 4. Name the mechanism  
> Identify each case and the tempting wrong reading.
>
> a. A courier charges more for a fifth-floor delivery because it takes extra labor.  
> b. An editing program offers a free watermarked version and a paid clean version.  
> c. People dislike a chat app but stay because their friends are there.  
> d. A milk tea stall earns a large profit, and anyone can cheaply open beside it.

> [!check]- Answer & Why  
> **a.** A cost-based price gap. It is not price discrimination if the extra cost explains the difference.
>
> **b.** A self-selection menu. Improving the free version is not harmless to revenue, because it can force the premium price down.
>
> **c.** A network effect plus the difficulty of moving together. Staying does not show that the app is the best one.
>
> **d.** Likely entry. Today's profit should not be expected to last if a newcomer can still cover its costs after prices or sales fall.

### Novel Transfer Challenge

> [!question] The charger on the mountain pass  
> A firm may build the only fast charger on a remote pass. It costs $480 per day in fixed costs, plus $10 of power per charge. Tourist demand is $P = 50 - Q$, and local demand is $P = 30 - Q$. Assume no effects on outsiders.
>
> a. Will the firm build if it must charge one price?  
> b. Will it build if it can charge the two groups separately? Is the station worth having?  
> c. Judge three proposals: (i) require one price, (ii) cap every charge at $20, (iii) require a second identical station for competition.  
> d. What must the firm be able to do for two prices to last?

> [!check]- Answer & Why  
> **a. No.** Tourists alone pay $30 for 20 charges, giving $400 before fixed costs. Serving both at the best single price of $25 sells 30 charges and gives $450. Neither covers $480.
>
> **b. Yes.** Tourists pay $30 for 20 charges ($400), and locals pay $20 for 10 ($100). Profit is $500 - 480 = 20$. Buyers gain 250 above what they pay, so total value is **270**. Without the station it is zero.
>
> **c.**
>
> - **(i)** The station is not built, so the rule protects no buyer.
> - **(ii)** At $20 it sells $30 + 10 = 40$ charges and earns $400 before fixed costs. That is an $80 loss, so again no station.
> - **(iii)** Two stations need $960 in fixed costs covered, and competition would push down the $500 that one two-price seller can earn. Duplication makes entry unprofitable. This is a natural monopoly.
>
> **d.** It needs market power, a way to sort buyers (such as vehicle registration) and a way to stop cheap access reaching tourists (such as accounts tied to one car).
>
> **The synthesis:** a monopoly can charge a markup and still be unable to cover its costs with one price. Price discrimination is what makes this worthwhile station possible. A regulator who wants lower prices must also say how the fixed bill will be paid.


# Work, Wages, and Platform Labor

## Why Hire One More Worker?

## Why Hire One More Worker?

### Advance Organizer

You are in **Work, Wages, and Platform Labor**. This unit asks how many people a business will hire when the pay per hour is already set.

You need two earlier ideas:

- **Deciding at the margin:** keep going while the benefit of *one more* covers its cost.
- **Ranked willingness to pay:** buyers can be lined up from the highest value to the lowest.

Here the "buyer" is an employer, and what it values is **one more hour of someone's work**. The next unit turns to the worker's side.

---

> [!question] Entry Prediction  
> A kitchen packs meal boxes for a delivery app. It keeps $5 per box after paying for food and packaging, and packers earn $25 an hour.
>
> Four packers produce 36 boxes an hour, an average of 9 each. A fifth, **equally skilled and hardworking**, would raise the total to 40.
>
> Should the owner hire the fifth? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No.** The fifth hire adds only 4 boxes (40 − 36), worth 4 × $5 = $20, and costs $25. Hiring would lose $5 every hour.
>
> The tempting answer uses the average: 9 boxes × $5 = $45, well above $25. But the owner is not buying an average worker's output. The decision changes only what gets **added**.

---

### Concrete-to-Abstract Model

#### Step 1: The kitchen (concrete)

The kitchen has one counter and two sealing machines. For now, these **stay fixed**. Only the number of packers changes. (All numbers are invented for illustration and are per hour.)

With few packers, each has room to work. With more, they can still help by folding and labeling, but they also wait for turns at the machines.

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![Side-by-side kitchens with identical equipment; two packers work freely on the left, five crowd and wait on the right.](Attachments/ch05_it01_v1.jpg)
*More packers, same equipment: each newcomer has less to work with.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

The picture shows the **same two machines** shared by more people. The newcomers are not worse workers. They join a more crowded kitchen.

#### Step 2: The table (representational)

**Marginal product** is the extra output from adding one more worker.

| Packers | Total boxes | Marginal product (extra boxes) |
| --- | --- | --- |
| 0 | 0 | — |
| 1 | 12 | 12 |
| 2 | 22 | 10 |
| 3 | 30 | 8 |
| 4 | 36 | 6 |
| 5 | 40 | 4 |
| 6 | 42 | 2 |

Total output keeps rising, but each step up is smaller. This is **diminishing marginal product**: when other things such as space and machines are held fixed, adding workers eventually adds less and less output per new worker.

"Eventually" matters. In some workplaces the second or third worker adds *more* than the first, through teamwork, before the decline starts.

#### Step 3: Turn boxes into money (abstract)

The owner pays in dollars, so boxes must be converted into dollars. The **marginal revenue product** (MRP) is the extra money the firm takes in from one more worker.

This kitchen is a **price taker**: it is too small to change the price of a box or the going wage. Every extra box brings in the same $5, so:

$$
MRP = \text{marginal product} \times \text{price per box}
$$

Here "price per box" means the $5 the kitchen keeps after food and packaging.

```mermaid
flowchart TD
    A["Space and machines stay fixed"] --> B["Each added worker adds fewer units"]
    B --> C["Multiply extra units by price per unit"]
    C --> D["MRP falls as workers are added"]
    D --> E{"Is the next worker's MRP at least the wage?"}
    W["Going wage"] --> E
    E -->|Yes| F["Hire, then check the next one"]
    E -->|No| G["Stop hiring"]
    F --> E
```

**The invariant (what always holds in this model): the hiring rule.**

> Hire the next worker while their MRP is at least the wage. Stop before the first worker whose MRP is below it.

When MRP exactly equals the wage, the firm gains and loses nothing on that hire. This course counts that worker as hired.

This is the "one more trip" rule again: MRP is the marginal benefit, and the wage is the marginal cost.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the meal-box kitchen at a $25 wage

**1. Find each marginal product.** Subtract the previous total from the new total. *Why:* the decision is about what one more person changes.

**2. Multiply by $5.** *Why:* boxes and wages cannot be compared until both are in dollars.

**3. Compare each MRP with $25.** *Why:* a hire is worthwhile only if it brings in at least what it costs.

| Worker | Marginal product | MRP | Wage | Hourly gain from this hire | Hire? |
| --- | --- | --- | --- | --- | --- |
| 1st | 12 | $60 | $25 | +$35 | Yes |
| 2nd | 10 | $50 | $25 | +$25 | Yes |
| 3rd | 8 | $40 | $25 | +$15 | Yes |
| 4th | 6 | $30 | $25 | +$5 | Yes |
| 5th | 4 | $20 | $25 | −$5 | **No** |
| 6th | 2 | $10 | $25 | −$15 | No |

**4. Answer: hire 4.**

**5. Check.** Adding the gains for the first four gives $80. Directly: 36 boxes × $5 = $180, minus 4 × $25 = $100, leaves $80. Stopping at three gives $75, and going to five also gives $75.

The rent and the machines are not in this comparison. They are the same whether the kitchen hires four or five, so they do not change the choice of how many to hire in this hour.

#### Faded example: your turn

> [!question] Finish the table  
> A parcel-sorting station keeps $3 per parcel and can hire sorters at $20 an hour. Its equipment is fixed.
>
| Sorters | Total parcels | Marginal product | MRP |
| --- | --- | --- | --- |
| 1 | 14 | 14 | $42 |
| 2 | 26 | 12 | $36 |
| 3 | 36 | 10 | $30 |
| 4 | 44 | ? | ? |
| 5 | 50 | ? | ? |
| 6 | 54 | ? | ? |
>
> How many sorters does the station hire? Why not one more?

> [!check]- Answer & Why
>
| Sorters | Marginal product | MRP | Compared with $20 |
| --- | --- | --- | --- |
| 4 | 8 | $24 | Hire |
| 5 | 6 | $18 | Do not hire |
| 6 | 4 | $12 | Do not hire |
>
> **Hire 4.** The fifth sorter adds $18 and costs $20, a loss of $2 an hour.
>
> If you chose 5 or 6, check whether you used the average. With five sorters the average is 10 parcels, or $30, which looks profitable but hides the $18 addition. "Output is still rising" is also not enough: the added output must cover the wage.

#### Misconception repair: "Important or hard jobs must be worth more pay"

The claim sounds fair: a job that is difficult and essential should be worth a lot to the employer. **As a rule for what an employer will pay for one more worker, this is wrong.**

Suppose cleaning the sealing machines is hot, hard work, and essential. The kitchen has four packers.

| Cleaner | Effect on boxes per hour | MRP at $5 |
| --- | --- | --- |
| 1st | Output goes from 20 to 36 | $80 |
| 2nd | Output goes from 36 to 37 | $5 |

Both cleaners do the same job, with the same difficulty and importance. Yet the second is worth far less to the kitchen, because the machines are already being kept running. At a $25 wage it hires exactly one.

So separate two questions:

- **How much does this kind of work matter in total?** Possibly enormously.
- **What does one more worker add, given how many are already there?** This is what drives the hiring decision.

Difficulty can affect how much pay a person is willing to accept. That is the worker's side, and it does not by itself raise what one more worker brings in. This unit also takes the wage as given; it does not explain where the wage comes from.

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In two or three sentences, explain why a kitchen might refuse to hire a packer who is just as good as those it already has, even though that packer would increase total output.

> [!check]- Answer & Why  
> A strong answer links these steps: **fixed space and machines** mean the newcomer adds fewer boxes than earlier hires did; those extra boxes, times the money kept per box, give the newcomer's **MRP**; if that MRP is **below the wage**, hiring lowers the kitchen's gain.
>
> The reason is the position being filled, not the person's quality. With identical packers, any one of them could be "the fifth."

> [!question] Transfer: a new city charge  
> The city adds a $1 charge on every meal box. The kitchen pays it and, as a price taker, cannot raise its price. Use the original meal-box table.
>
> 1. At a $25 wage, how many packers does it hire now, and how many boxes does it pack?
> 2. What would happen to hiring if the wage were $22 instead?
> 3. Why would "4 boxes short of nothing changes" be the wrong lesson to draw from either case? State what the charge changes first, and what may change next.

> [!check]- Answer & Why  
> The kitchen now keeps $4 per box, so the MRPs are **$48, $40, $32, $24, $16, $8**.
>
> **1. At $25: hire 3 and pack 30 boxes.** The fourth packer now adds $24, just under the wage. The first-order effect is that each box earns $1 less. The second-order effect is that hiring and output fall. A forecast assuming 36 boxes would expect $36 an hour from the charge, but only $30 is collected.
>
> **2. At $22: still hire 4.** Before the charge, the fourth packer's $30 covered the wage and the fifth's $20 did not. After it, $24 still covers the wage. The kitchen earns $36 less per hour, but hiring does not move.
>
> **3.** A lower amount kept per box always lowers MRP. Whether the number hired changes depends on whether some worker's MRP **crosses below the wage**. Recompute the margin before concluding either "jobs will fall" or "nothing will happen."

---

### Retention Anchors

**Core primitives**

- **Marginal product:** extra output from one more worker.
- **Diminishing marginal product:** with other things fixed, that extra output eventually shrinks.
- **Marginal revenue product:** extra money taken in from one more worker. For a price taker, it is marginal product × price per unit.
- **Hiring rule:** hire while MRP is at least the wage.

**Causal edges**

- Fixed equipment → later workers eventually add less → MRP falls.
- Higher wage → fewer workers pass the test, or the number stays the same.
- Lower money kept per unit → every MRP falls → hiring may fall.

**Boundary conditions**

- **Averages mislead.** Compare the *next* worker's MRP with the wage.
- **Rising stretch:** if marginal product rises before it falls, do not stop at an early low value. Compare the total gain at each staffing level, including hiring nobody.
- **Market power:** if selling more requires cutting the price, use marginal revenue, not price, to value the extra units.
- **Fixed equipment:** buying another sealing machine would change the whole table, so it must be recalculated.

## Supplying Hours: The Surge-Pay Response

## Supplying Hours: The Surge-Pay Response

> **[Inference] This label covers the whole unit.** The riders and numbers are invented teaching examples, and predictions about them are reasoning from a simplified economic model. They are not observed facts. Research findings are cited separately.

### Advance Organizer

So far you have used prices to predict how buyers and sellers respond. This chapter turns to a price that people receive for their own time: **pay for work**.

The problem to solve: **a delivery app raises pay at busy times. Will it get more hours of work?**

Two words first:

- **Rider:** here, a person who drives a motorcycle for the app. The person ordering is the *customer*.
- **Surge pay:** a temporary raise in pay when orders are unusually high.

You also need two earlier tools:

- **Opportunity cost** (*What One More Shift Really Costs*): the cost of an hour of work is the value of the best thing you give up to work it.
- **Deciding at the margin** (*One More Trip*): take one more hour only while its benefit covers its cost.

We need these first because every choice below is one of them applied to an hour of a rider's evening.

> [!question] Entry Prediction  
> Surge lifts take-home pay from $10 to $15 per hour. Ten riders are already working and had each planned 4 hours. Will every one of them now work at least 4 hours?

> [!check]- Answer & Why  
> **Not necessarily.** Higher pay makes each hour more rewarding, but it also lets a rider collect the same money sooner. Some may work longer and others may stop earlier. The rest of the unit shows what decides it.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Two different questions

**Whether to work** asks: *do I log in at all tonight?*

**How many hours** asks: *I am working, so when do I stop?*

Start with the first. Ana is at home. The smallest hourly pay that would get her out tonight (her **willingness to accept**) is $12.

| Take-home pay per hour | Is it at least $12? | Ana's choice |
| --- | --- | --- |
| $10 (normal) | No | Stays home |
| $15 (surge) | Yes | Logs in |

Ana earned nothing from the app at the normal rate, so the surge does not make her any richer while she stays home. It only makes going out more attractive. In this model, a raise can draw a non-worker in, but it cannot push her further out.

> [!question] Checkpoint 1  
> Cara's minimum is $18 and Dev's is $11. Pay goes from $10 to $15. Who newly logs in?

> [!check]- Answer & Why  
> **Only Dev.** $15 covers his $11 but not Cara's $18. A surge changes the choice of people whose minimum lies between the old pay and the new pay.

#### Step 2: How many hours, one force at a time

Ben is already working. For each hour of the evening he has a **minimum acceptable pay**. This is his marginal cost of that hour: what the free time is worth to him. It rises as he gets tired and less of the evening is left.

| Hour of the shift | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Ben's minimum for that hour | $5 | $6 | $7 | $9 | $11 | $14 |

At $10 he works hours 1 to 4 and stops, because hour 5 needs $11. He earns $40.

Now raise pay to $15 and **pretend his minimums stay the same**. All six hours pass the test, so he works 6.

This force is the **substitution effect**. Skipping an hour of work used to cost him $10 and now costs $15. Free time has become more expensive, so he takes less of it and works more.

#### Step 3: The second force

The pretence in Step 2 leaves something out. Ben is now **better off**: the hours he had already planned pay $60 instead of $40.

When people have more money, an extra dollar often matters less to them, and they may want more free time. Ben's minimums go **up**.

This force is the **income effect**: the change in hours that comes from being better off. Here we assume that having more money never makes free time *less* appealing.

Suppose Ben needs $45 tonight for a bill. Once that is within reach, extra money matters much less to him.

| Hour of the shift | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Old minimum | $5 | $6 | $7 | $9 | $11 | $14 |
| Minimum once he is better off | $6 | $8 | $12 | $17 | $22 | $28 |

At $15 he now works **3 hours**, earns $45, and logs off. Pay rose and his hours fell from 4 to 3.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 300" role="img" aria-label="Ben's minimum pay per hour compared with normal and surge pay (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>Ben's stopping points (svg_diagram)</title>  
<path d="M60 20 V250 H420" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M60 170 H420" fill="none" stroke="currentColor" stroke-dasharray="3 3" />  
<path d="M60 130 H420" fill="none" stroke="currentColor" stroke-dasharray="8 4" />  
<path d="M60 210 H120 V202 H180 V194 H240 V178 H300 V162 H360 V138 H420" fill="none" stroke="`#2b7bba`" stroke-width="3" />  
<path d="M60 202 H120 V186 H180 V154 H240 V114 H300 V74 H360 V26 H420" fill="none" stroke="`#d9772b`" stroke-width="3" />  
<g fill="currentColor">  
<text x="428" y="174">normal pay 10</text>  
<text x="428" y="134">surge pay 15</text>  
<text x="428" y="142" dy="12">old minimum (blue)</text>  
<text x="428" y="30">better-off minimum</text>  
<text x="428" y="45">(orange)</text>  
<text x="85" y="266">1</text><text x="145" y="266">2</text><text x="205" y="266">3</text><text x="265" y="266">4</text><text x="325" y="266">5</text><text x="385" y="266">6</text>  
<text x="190" y="288">Hour of the shift</text>  
<text x="8" y="14">Dollars per hour</text>  
<text x="38" y="174">10</text><text x="38" y="134">15</text>  
</g>  
</svg>

Read it left to right. Ben keeps working while his solid "minimum" step is **below** the dashed pay line.

> [!question] Checkpoint 2  
> Carla has Ben's old minimums. She is saving for something large, so extra money still matters to her. With surge her minimums become $5, $7, $9, $11, $13, $16. How many hours does she work at $15, and which force is stronger for her?

> [!check]- Answer & Why  
> **5 hours.** Hour 5 needs $13, which $15 covers. Hour 6 needs $16, which it does not. Compared with her 4 hours at $10, hours rose, so her **substitution effect is stronger** than her income effect. Both forces are present: without the income effect she would have worked 6.

#### Step 4: The general rule

```mermaid
flowchart TD
    S["Surge: pay per hour rises"] --> Q{"Working at the old pay?"}
    Q -->|No| A["New pay may clear the person's minimum"]
    A --> J["Some new riders join"]
    Q -->|Yes| SUB["Substitution effect: an hour off costs more"]
    Q -->|Yes| INC["Income effect: planned hours now pay more"]
    SUB --> UP["Push toward MORE hours"]
    INC --> DOWN["Push toward FEWER hours"]
    UP --> N{"Which push is stronger?"}
    DOWN --> N
    N --> R["Rider works longer, the same, or logs off earlier"]
```

The invariant, meaning the part that holds across these cases:

- **Joining:** higher pay draws some people in.
- **Hours of those already working:** substitution pushes up, income pushes down, and the **net** result can go either way.

You observe only the net change in hours. The two forces are a way to explain it.

### First-Principles Mechanism & Misconceptions

#### Why one price pushes two ways

For a shopper, pay for work is income. For the rider choosing hours, it is also the **price of free time**. Raising it makes free time costlier *and* gives the rider more money with which to afford it.

#### Misconception: "A higher wage always makes each worker supply more hours"

**Predict:** if that were true, Ben would work at least 4 hours at $15.

**Refute:** he works 3. He has $45 instead of $40, plus an extra hour free. Stopping earlier is a sensible choice given what he values.

**Repair:** "Higher pay raises the reward for the next hour, but also makes the worker better off. Hours rise only if the first force outweighs the second."

The opposite slogan, "surge makes riders quit early," is also wrong. Carla works longer.

#### The second-order effect: total hours

Count **rider-hours** (riders multiplied by hours each). Normally, 10 riders × 4 hours = 40.

| Response to surge | Change | Rider-hours |
| --- | --- | --- |
| Starting point |  | 40 |
| 5 new riders join for 3 hours each | +15 | 55 |
| 4 riders like Ben drop from 4 to 3 | −4 | 51 |
| 6 riders like Carla rise from 4 to 5 | +6 | **57** |

The first-order effect you might notice is new riders arriving. The ledger also tracks what current riders do.

> [!question] Faded Example  
> No new riders are available. Of the 10, 8 behave like Ben and 2 like Carla. Find total rider-hours. Then find how many new 3-hour riders would be needed just to get back to 40.

> [!check]- Answer & Why  
> $40 - 8 + 2 = 34$ rider-hours. The gap is 6, so **2 new riders** are needed. In this case surge pay *reduces* hours unless enough newcomers join. The total depends on who is on the road and who is waiting at home.

#### Boundary conditions and real evidence

Standard theory expects the income effect to be **weak** when a raise is brief and small compared with a person's overall money. It can matter more when someone is focused on covering a specific need today, as Ben was.

Real studies do not all agree:

- Using Uber data, Chen and Sheldon report that drivers lengthened their sessions when surge raised earnings, and did not behave as though they were stopping at an earnings goal. [anderson.ucla.edu](https://www.anderson.ucla.edu/faculty/keith.chen/papers/SurgeAndFlexibleWork_WorkingPaper.pdf)
- Their paper contrasts this with earlier taxi research suggesting drivers cut back on unexpectedly good days. [anderson.ucla.edu](https://www.anderson.ucla.edu/faculty/keith.chen/papers/SurgeAndFlexibleWork_WorkingPaper.pdf)
- Farber has argued that such goal-based findings mostly reflect a statistical problem in how hours and pay were measured. [nber](https://www.nber.org/system/files/working_papers/w30883/w30883.pdf)
- Another ride-hailing study reports both longer hours at higher pay and signs of earnings goals. [wharton.upenn.edu](https://mackinstitute.wharton.upenn.edu/wp-content/uploads/2020/11/FP0438_WP_2019Oct.pdf)

So treat early log-off as a **possibility to check**, not a sure result of surge pay.

### Contrasting Cases

Ben normally works 4 hours at $10. Compare these changes.

| Change | Reward for hour 5 | Richer at 4 hours? | Forces | Predicted hours |
| --- | --- | --- | --- | --- |
| **A.** $15 for every hour | Up | Yes | Both | Up, same, or down |
| **B.** $15 only for hours after the 4th | Up | No | No income effect on the first 4 hours | 4 or more |
| **C.** $20 cash gift, still $10 per hour | Unchanged | Yes | Income only | 4 or fewer |
| **Non-example:** a friend's party tonight | Unchanged | No | Neither: pay did not change | Likely fewer |

In B, Ben's choice of 4 hours earns the same as before, and only the extra hours became more attractive. With his original minimums, hour 5 ($11) and hour 6 ($14) are both worth $15. Once he passes hour 4, the extra earnings can raise his later minimums, which may limit how far he goes.

In the party case, Ben's **minimums** rise for a reason unrelated to pay. Fewer hours alone does not show that an income effect happened.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain, without numbers, why a raise can lead a current rider to work fewer hours.

> [!check]- Answer & Why  
> The raise makes each hour off more expensive (substitution effect, toward more work). It also makes the rider better off on hours already planned, which can raise the value placed on free time relative to extra money (income effect, toward less work). Hours fall if the second force is stronger.

> [!question] 2. Discrimination  
> Which force does each statement describe? (i) "Stopping now would mean giving up more than usual." (ii) "I have enough for today, so I'd rather rest."

> [!check]- Answer & Why  
> (i) is the **substitution effect**: it is about what the *next* hour pays, its opportunity cost. (ii) is the **income effect**: it is about how well off the rider already is.

> [!question] 3. Novel transfer  
> A city adds a $2 fee for every hour a rider works, so take-home pay falls from $10 to $8. Predict both the joining and the hours responses.

> [!check]- Answer & Why  
> **Whether to work:** riders whose minimum for working at all is between $8 and $10 may stop logging in, and the lower pay draws nobody new.  
> **Hours for those who stay:** substitution pushes hours **down**, because an hour off now costs only $8. The income effect pushes hours **up**, because the rider is poorer and money may matter more. The net change in each stayer's hours can go either way. Both forces reverse direction compared with a raise.

> [!question] 4. Spiral link: opportunity cost and the margin  
> Eli can tutor tonight for $14 per hour. Otherwise he would rest, and resting is worth less to him than tutoring. The app pays $10, then surges to $15. Both jobs take the same hour and are otherwise equally pleasant. What does he do for that hour, and what is his gain from the switch?

> [!check]- Answer & Why  
> At $10 he tutors. At $15 he rides, because the best thing given up is $14 of tutoring. His gain over tutoring is **$1**, not $15. Marginal reasoning compares the next hour's benefit with its opportunity cost.

### Retention Anchors

**Primitives**

- **Whether to work:** join if pay clears your minimum.
- **How many hours:** continue while pay covers the minimum for the next hour.
- **Substitution effect:** an hour off costs more after a raise, which pushes hours up.
- **Income effect:** being better off can increase the wish for free time, which pushes hours down.

**Causal edges**

- Surge → some non-workers join.
- Surge → current riders face both forces → longer, unchanged, or shorter shifts.
- Total rider-hours = the effect of joiners **plus** the changes by current riders.

**Refuted**

- ✗ "Higher pay always means more hours from each worker."
- ✗ "Surge always sends riders home early."
- ✓ Ask who is deciding *whether*, who is deciding *how long*, and which force is stronger.

## Labor Shifts and Wage Gaps

## Labor Shifts and Wage Gaps

### Advance Organizer

A **labor market** is the market for one kind of work in one area, such as cooks in one town. The "good" being traded is work, and its price is the **wage** (here, pay per hour).

You already have the three pieces needed:

- **Market-clearing price:** the price settles where the quantity wanted equals the quantity offered.
- **Why hire one more worker:** an employer keeps hiring while the extra revenue a worker brings in (marginal revenue product) covers the wage.
- **Supplying hours:** higher pay changes how much people choose to work, through the substitution and income effects.

This unit puts employers and workers in one picture. It answers questions like these: *If newcomers arrive, a machine appears, or a job becomes more dangerous, what happens to pay and to the number of people working?*

> [!question] Entry Prediction  
> A town has 800 cooks earning $20 an hour. Then 250 newcomers arrive who want to cook. How many of the original 800 will stop working as cooks?
>
> (a) 250, one for each newcomer  
> (b) Some number between 0 and 250  
> (c) None  
> (d) It could be any of these, or the original cooks could even increase
>
> Choose one and write down your reason.

> [!check]- Answer & Why  
> **(d).** The result depends on how strongly employers' hiring responds to the wage and on how much *new demand* for cooks the newcomers create. Answer (a) is correct only in one special case, which you will find below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete town

In Bayside, restaurants want fewer cooks when the wage is higher. More people are willing to cook when the wage is higher.

| Hourly wage | Cooks employers want | Original cooks willing | Willing, including newcomers |
| --- | --- | --- | --- |
| $17.50 | 900 | 650 | **900** |
| $19.00 | 840 | 740 | 990 |
| $20.00 | **800** | **800** | 1,050 |

Before the newcomers arrive, the market clears at $20 with 800 cooks.

After they arrive, 1,050 people want to cook at $20, but employers want only 800. That surplus of willing workers pushes the wage down. At $17.50 the two sides match again, at 900 cooks.

Count who is cooking now:

- Total cooks rose from 800 to **900**, so employment grew.
- All 250 newcomers cook.
- Original cooks fell from 800 to 650, so **150** left cooking, not 250. They chose other work, or no work, at the lower wage.

#### Step 2: The newcomers also buy things

Newcomers eat meals. More meal orders make an extra cook worth more to a restaurant, so employers want more cooks **at every wage**. Suppose they want 150 more. The market now clears at $19 with 990 cooks.

**Bayside cook market (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 360" role="img" aria-label="Labor market for cooks. Supply shifts right and lowers the wage from 20 to 17.50 dollars, then demand shifts right and raises it to 19 dollars.">  
<title>Bayside cook market (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none"><path d="M70 25 L70 300 L520 300" /></g>  
<g stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" opacity="0.5" fill="none"><path d="M70 120 L258.6 120 L258.6 300" /><path d="M70 195 L321.4 195 L321.4 300" /><path d="M70 150 L378 150 L378 300" /></g>  
<g stroke-width="2.5" fill="none"><path d="M208.3 60 L384.3 270" stroke="`#d9534f`" /><path d="M302.6 60 L478.6 270" stroke="`#d9534f`" stroke-dasharray="8 5" /><path d="M107.7 240 L334 60" stroke="`#2b7bbb`" /><path d="M227.1 270 L453.4 90" stroke="`#2b7bbb`" stroke-dasharray="8 5" /></g>  
<g fill="currentColor"><circle cx="258.6" cy="120" r="5" /><circle cx="321.4" cy="195" r="5" /><circle cx="378" cy="150" r="5" /></g>  
<g fill="currentColor" font-size="13" font-family="sans-serif"><text x="190" y="50">D0</text><text x="290" y="50">D1</text><text x="338" y="56">S0</text><text x="458" y="90">S1</text><text x="253" y="108">A</text><text x="316" y="216">B</text><text x="387" y="154">C</text><text x="42" y="124">20</text><text x="42" y="154">19</text><text x="30" y="199">17.50</text><text x="247" y="317">800</text><text x="310" y="317">900</text><text x="367" y="317">990</text><text x="240" y="342">Cooks employed</text><text x="18" y="18">Hourly wage (dollars)</text></g>  
</svg>

*Wage is on the vertical axis, and the axes do not start at zero. D is employers' demand and S is workers' supply. Solid lines are "before" and dashed lines are "after". The market moves from A (start) to B (more workers) to C (more workers and more spending).*

#### Step 3: The general rule

Write $L^D(w)$ for the number of workers employers want at wage $w$, and $L^S(w)$ for the number willing to work at that wage. The **equilibrium wage** $w^*$ is the wage at which they match:

$$
L^D(w^*) = L^S(w^*)
$$

Bayside started with $L^D = 1600 - 40w$ and $L^S = 60w - 400$. Setting them equal gives $w^* = 20$ and 800 cooks.

A **labor supply or demand shift** means the number willing to work, or wanted, changes *at every wage*. A change in the wage alone only moves you *along* a line.

| Shift | Typical causes | Wage | Employment |
| --- | --- | --- | --- |
| Supply right (more willing) | Migration, job becomes safer, other jobs pay less | Down | Up |
| Supply left | Workers leave town, job becomes riskier, other jobs pay more | Up | Down |
| Demand right (more wanted) | Product sells for more, tools make workers more valuable | Up | Up |
| Demand left | Product sells for less, machines take over tasks | Down | Down |

When supply and demand both shift right, employment rises, but the wage can go **either way**. The bigger shift decides.

---

### First-Principles Mechanism & Misconceptions

#### Why the wage moves

```mermaid
flowchart TD
    A[Change in the world] --> B{What changes at the old wage?}
    B -->|Who is willing to work| C[Supply shifts]
    B -->|Who employers want| D[Demand shifts]
    C --> E[Shortage or surplus of workers]
    D --> E
    E --> F[Wage moves until the two sides match]
    F --> G[Second-order effects: spending, business openings, job switching]
    G --> B
```

The loop matters. The first shift is rarely the whole story, so always ask: **"Who now buys more, invests more, or switches jobs?"**

#### Misconception: "There is a fixed number of jobs"

> [!question] Predict  
> Someone says, "Bayside has 800 cooking jobs. If 250 newcomers get hired, 250 locals must lose out." What would have to be true for this to be right?

> [!check]- Answer & Why  
> Employers would have to want exactly 800 cooks **at every wage**, and the newcomers' arrival would have to create no new demand for cooks.

**Refute.** The number of jobs is a *result* of the wage and of demand, not a fixed stock. Here is the same 250-person supply shift with three different employer responses, all starting from 800 cooks at $20:

| Employers' response to a lower wage (no new spending) | New wage | Total cooks | Original cooks who leave |
| --- | --- | --- | --- |
| None: always want 800 | about $15.83 | 800 | 250 |
| Moderate (Bayside) | $17.50 | 900 | 150 |
| Strong (very elastic demand) | $19.00 | 990 | 60 |

**Repair.** One-for-one replacement is the extreme case of completely unresponsive (perfectly inelastic) demand. The more elastic the demand, the more the adjustment shows up as **extra jobs** and the less as **lower pay**. New spending then shifts demand right and offsets more of the loss.

Using Bayside's moderate demand:

| Extra cooks wanted because of new spending and businesses | Wage | Original cooks still cooking |
| --- | --- | --- |
| 0 | $17.50 | 650 |
| 150 | $19.00 | 740 |
| 250 | $20.00 | 800 |
| 400 | $21.50 | 890 |

#### Who gains and who loses

"Jobs are not fixed" does **not** mean "nobody loses." Workers who can easily replace one another are **substitutes**, and newcomers add competition for them. Workers whose work goes *together* with the newcomers' work are **complements**. For example, more cooks can raise the demand for restaurant managers.

Real evidence fits this pattern. A 2017 US National Academies review found that immigration's long-term effect on native-born workers' overall wages and employment is very small. Where losses appear, they fall mostly on earlier immigrants and native-born workers without a high school diploma, who are often the closest substitutes. This is evidence from one country, and researchers still debate the size of effects for particular groups and time spans. [nationalacademies](https://www.nationalacademies.org/our-work/economic-and-fiscal-impact-of-immigration)[nationalacademies](https://www.nationalacademies.org/news/new-report-assesses-the-economic-and-fiscal-consequences-of-immigration)

#### Boundaries of the model

This model assumes that many employers compete for workers, the wage is free to move, and workers can switch jobs. It compares the market **before and after**. It does not show the path between, where a displaced worker may face real search and waiting costs. The next unit, on a one-employer town, removes the first assumption.

---

### Automation: A Worked Example

A chopping machine arrives in Bayside's kitchens. Start again from $L^D = 1600 - 40w$ and $L^S = 60w - 400$.

**Step 1: Find the task effect.** The machine now does some chopping, so restaurants need 300 fewer cooks at each wage. *Why:* for that task, the machine is a substitute for a cook.

**Step 2: Find the new-demand effect.** Meals become cheaper to make. Their price falls, customers buy more, and kitchens need 100 more cooks at each wage. *Why:* more meals still need cooking, plating, and checking.

**Step 3: Add the two shifts.** $-300 + 100 = -200$, so $L^D = 1400 - 40w$.

**Step 4: Clear the market.**

$$
1400 - 40w = 60w - 400 \;\Rightarrow\; w = 18
$$

Employment is $1400 - 40(18) = 680$.

**Step 5: Read the result.** The wage falls by $2 and employment falls by 120. Demand fell by 200, but employment fell by less, because the cheaper wage led employers to keep or hire some cooks.

> [!question] Faded Example: you finish it  
> Now customers respond very strongly to cheaper meals, so the new-demand effect is **+400** instead of +100. The task effect is still -300. Find the new demand rule, wage, and employment. Why does the direction change?

> [!check]- Answer & Why  
> The net shift is $+100$, so $L^D = 1700 - 40w$. Setting $1700 - 40w = 60w - 400$ gives $w = 21$ and 860 cooks. **Both rise.** The machine still removed tasks, but meal sales grew so much that the need for the remaining tasks outweighed the loss. This is more likely when demand for the product is elastic.

So "automation destroys jobs" and "automation creates jobs" are both incomplete. You need the **size of each channel**.

---

### Wage Gaps: Which Ones Close and Which Ones Last?

#### Gaps that draw workers across

Suppose newcomers push cooks' pay below the pay in a similar job, such as hotel cleaning. Some cooks switch. Cooking supply shifts left, which raises cooks' pay. Cleaning supply shifts right, which lowers cleaners' pay. The gap **shrinks**, and part of the effect of migration spreads into a second market.

#### Gaps that can persist

Now take two cleaning jobs that need the same skills: ground-floor windows and high-tower windows. Five workers need different amounts of **extra** hourly pay before they will take the tower job. This is their willingness to accept the risk.

| Worker | Ana | Ben | Caro | Dev | Eli |
| --- | --- | --- | --- | --- | --- |
| Minimum extra pay per hour | $1 | $2 | $3 | $5 | $9 |

Employers want 3 tower cleaners if the extra pay is $3. Ana, Ben, and Caro accept, so the market clears at **$3 extra**.

A **compensating differential** is the extra pay that makes a less pleasant or riskier job just as attractive as a comparison job **to the marginal worker**. Here the marginal worker is Caro. Ana needed only $1 but gets $3, so she gains a $2 surplus.

#### When the risk changes

> [!question] Predict before reading on  
> Tower work becomes riskier, and every worker now needs $2 more than before. Employers would want only 2 tower cleaners at $4 extra. Does the differential rise by the full $2?

> [!check]- Answer & Why  
> **No, it rises by $1, to $4.** The new minimums are $3, $4, $5, $7, and $11. At $4, Ana and Ben accept, which matches the 2 wanted. Supply shifted left, so pay rose and employment fell from 3 to 2. Employers cut back, and the marginal worker is now Ben instead of Caro.

A compensating differential applies when you compare **similar workers**, who know about the risk and can choose the other job. It does not say that every dangerous job pays well. Workers with poor alternatives have a low opportunity cost and may accept risk for little pay.

---

### Contrasting Cases

| Case | What shifts first | Wage | Employment | Second-order question |
| --- | --- | --- | --- | --- |
| Many working-age cooks arrive | Cook supply right | Down | Up | How much new meal demand do they bring? |
| Many retirees arrive and dine out | Cook demand right | Up | Up | Do higher wages draw workers from other jobs? |
| Machine replaces a task, few extra sales | Cook demand left | Down | Down | Where do displaced cooks move? |
| Tool lets each cook serve more, many extra sales | Cook demand right | Up | Up | Do new restaurants open? |
| Kitchen becomes riskier | Cook supply left | Up | Down | How large is the differential? |
| **Non-example:** wage rises and more people apply | **No shift** | Already changed | Movement along supply | What caused the wage to rise? |

**Second non-example:** a famous chef earns more because customers pay more to eat her food. That gap reflects a higher marginal revenue product, not payment for unpleasant or risky work.

---

### Exit Check (Unassisted Production)

Answer each one from memory before opening it.

> [!question] 1. Mechanism recall  
> Give three reasons why 250 newcomers need not push 250 original workers out of their jobs.

> [!check]- Answer & Why
>
> 1. The lower wage makes employers hire more, which is a movement along demand.
> 2. Newcomers spend money, which shifts labor demand right in the markets where they buy.
> 3. Complementary work and new businesses can raise demand further.
>
> Each one breaks the idea that the job count is fixed. Some original workers can still lose pay or switch jobs, especially close substitutes.

> [!question] 2. Discrimination  
> A new guard makes industrial ovens much safer for bakers. Is this a shift in supply or demand? What happens to bakers' pay, employment, and any compensating differential? Assume the guard does not change how much a baker produces.

> [!check]- Answer & Why  
> **Supply shifts right**, because more people are willing to bake at each wage. Pay falls, employment rises, and the differential shrinks because there is less unpleasantness to make up for. Demand does not shift, since a baker's output is unchanged. Lower pay does not show that bakers are worse off: the job itself is now better.

> [!question] 3. Novel transfer: calculate  
> For bus drivers, $L^D = 500 - 10w$ and $L^S = 30w - 300$. Attacks on drivers increase, and 80 fewer people are willing to drive at every wage. Find the wage and employment before and after.

> [!check]- Answer & Why  
> **Before:** $500 - 10w = 30w - 300$, so $w = 20$ with 300 drivers.
>
> **After:** $L^S = 30w - 380$. Then $500 - 10w = 30w - 380$, so $w = 22$ with 280 drivers.
>
> Risk shifts supply left. The higher pay is a compensating differential, and employers respond by hiring fewer drivers.

> [!question] 4. Novel transfer: two markets  
> Many software engineers move to a city. Most have young children. Forecast pay and employment for childcare workers and for the city's existing engineers. State what you cannot determine.

> [!check]- Answer & Why  
> **Childcare:** the engineers mainly add demand, so pay and employment should both rise. Higher pay may then draw workers from other jobs, which moderates the rise.
>
> **Engineers:** supply shifts right. Their spending, new firms, and teamwork with existing engineers may also shift demand right. Employment should rise, but the wage could go either way, depending on which shift is larger. Existing engineers who do very similar work face the most downward pressure.

> [!question] 5. Spiral link: trade and market clearing  
> Hiring a newcomer is a voluntary trade that benefits both the employer and the worker. Why does that not guarantee that everyone in town gains?

> [!check]- Answer & Why  
> Both sides of *that trade* gain compared with not making it. Other people are affected through the **market-clearing wage**: a close substitute may now be paid less, while employers, customers, and complementary workers may benefit. Gains from trade do not mean the economy is a fixed pie, and they also do not mean every person gets a larger slice.

---

### Retention Anchors

**Primitives**

- **Equilibrium wage:** the wage where workers wanted equals workers willing.
- **Shift:** the quantity changes at every wage. A wage change alone is a movement along a line.
- **Compensating differential:** extra pay that makes the marginal worker willing to take the less attractive job.

**Causal edges**

- More workers → wage down and employment up, *before* new demand is counted.
- Newcomers' spending → labor demand right → offsets some, all, or more than all of the wage drop.
- Automation → task loss (demand left) plus cheaper output (demand right) → compare the sizes.
- Higher job risk → supply left → wage up, employment down.

**Refuted**

- "There is a fixed number of jobs." The count depends on supply, demand, and the wage.
- "So nobody can lose." Close substitutes can lose even when total employment rises.

**Forecasting routine:** Which side shifts? Which way? How responsive is the other side? What new demand or job switching follows?

## The One-Employer Town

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

## Minimum Wage: Diagnose Before You Predict

## Minimum Wage: Diagnose Before You Predict

### Advance Organizer

You already have two tools. This unit joins them.

- **Price floor (ch02.it07):** a legal minimum price set above the market price leaves sellers with units they can't sell.
- **One-employer town (ch05.it04):** an employer who must raise everyone's pay to attract one more worker hires fewer people and pays them less than they bring in.

A **minimum wage** is a price floor on labor. Workers are the sellers, employers are the buyers, and the wage is the price. A floor is **binding** when it is above the wage that would otherwise be paid.

The problem this solves is that the same law can raise, lower or leave unchanged the number of jobs. You need to diagnose the market before you predict.

> [!question] Entry Prediction  
> Two towns pass the same law raising the lowest legal wage. Will both lose jobs? Write down **yes**, **no** or **it depends**, and name what you think it depends on.

> [!check]- Answer & Why  
> It depends mainly on two things: **whether employers have power to set wages**, and **how high the floor is** compared with what workers bring in. Even with the job count settled, you still don't know who gains, because employers can change things other than the number of workers.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one cleaning market

People differ in the lowest hourly pay they will accept. The first will work for $7, the second for $8, and so on. Each extra cleaner also adds less revenue than the one before.

- **Extra revenue from a worker** is what the business gains by hiring that one person. Its formal name is *marginal revenue product*.
- **Extra cost of hiring** is how much the total wage bill rises when you add that person.

Assume everyone doing this job gets the same hourly wage.

| Workers | Wage needed to attract them | Total hourly wage bill | Extra cost of the last hire | Extra revenue from the last hire |
| --- | --- | --- | --- | --- |
| 1 | $7 | $7 | $7 | $17 |
| 2 | $8 | $16 | $9 | $16 |
| 3 | $9 | $27 | $11 | $15 |
| 4 | $10 | $40 | $13 | $14 |
| 5 | $11 | $55 | $15 | $13 |
| 6 | $12 | $72 | $17 | $12 |
| 7 | $13 | $91 | $19 | $11 |
| 8 | $14 | $112 | $21 | $10 |

**Town Many** has lots of rival employers. Each takes the going wage as given. The market settles where the wage needed equals the extra revenue: **6 workers at $12**.

**Town One** has a single employer. This is **monopsony**: a buyer of labor with power over its price. It hires while extra revenue covers extra cost, so it stops at **4 workers and pays $10**. A fifth would bring in $13 but cost $15.

#### Why a floor can raise hiring

Without a floor, the fifth worker costs $15: $11 for the new person, plus a $1 raise for each of the four already there.

With an $11 floor, the four already get $11. The fifth now costs just **$11** and brings in $13, so the employer hires. The floor removes the extra raise bill that was holding hiring back.

This is the **monopsony employment effect**.

#### Representational: jobs at each floor height

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 300" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="12">  
<title>Jobs at each wage floor in two towns (svg_diagram)</title>  
<text x="60" y="18" fill="currentColor" font-weight="bold">Jobs at each wage floor (svg_diagram)</text>  
<line x1="60" y1="250" x2="530" y2="250" stroke="currentColor" />  
<line x1="60" y1="250" x2="60" y2="40" stroke="currentColor" />  
<g fill="currentColor" text-anchor="middle">  
<text x="60" y="268">9</text><text x="130" y="268">10</text><text x="200" y="268">11</text><text x="270" y="268">12</text><text x="340" y="268">13</text><text x="410" y="268">14</text><text x="480" y="268">15</text>  
<text x="290" y="290">Legal minimum wage (dollars per hour)</text>  
<text x="44" y="164">3</text><text x="44" y="134">4</text><text x="44" y="104">5</text><text x="44" y="74">6</text>  
<text x="22" y="54">Jobs</text>  
</g>  
<polyline points="60,130 130,130 200,100 270,70 340,100 410,130 480,160" fill="none" stroke="`#2f80ed`" stroke-width="5" />  
<polyline points="60,70 130,70 200,70 270,70 340,100 410,130 480,160" fill="none" stroke="`#e07b24`" stroke-width="2.5" stroke-dasharray="7 5" />  
<text x="90" y="60" fill="`#e07b24`">Town Many (dashed)</text>  
<text x="90" y="150" fill="`#2f80ed`">Town One (solid)</text>  
<text x="270" y="55" fill="currentColor" text-anchor="middle">peak</text>  
<line x1="410" y1="130" x2="410" y2="250" stroke="currentColor" stroke-dasharray="3 4" />  
<text x="418" y="190" fill="currentColor">above 14: fewer</text>  
<text x="418" y="206" fill="currentColor">jobs than before</text>  
</svg>

In Town One, jobs rise, peak, then fall. A floor between $10 and $14 raises employment. At $14 it matches the old level, and above $14 it cuts jobs.

#### Abstract: the invariant rule

For a floor $m$ at or above the wage currently paid:

$$
\text{jobs} = \text{the smaller of } (\text{people willing to work at } m) \text{ and } (\text{people worth hiring at } m)
$$

Here, willing $= m - 6$ and worth hiring $= 18 - m$.

A floor **below** the current wage is non-binding, so in this model it changes nothing.

### First-Principles Mechanism & Misconceptions

#### Worked Example: a $13 floor in Town One

| Step | Result | Why this step |
| --- | --- | --- |
| 1. Does the employer set pay? | Yes, it is the only one | Decides which starting wage and job count apply |
| 2. Does the floor bind? | $13 > $10, yes | A non-binding floor would end the analysis |
| 3. Who is willing? | $13 - 6 = 7$ | Jobs need people who want them |
| 4. Who is worth hiring? | $18 - 13 = 5$ | Each job must cover its wage |
| 5. Jobs | Smaller of 7 and 5 = **5** | Nobody can be forced to hire or to work |
| 6. Compare | Up from 4, but below the peak of 6 | Higher than before is not the same as best |
| 7. Who is left out? | 2 want work and can't get it | A job gain and a surplus of applicants can coexist |

#### Misconception 1: "A minimum wage always destroys jobs"

**Predict:** an $11 floor lifts Town One's wage from $10. What happens to jobs?

**Refute:** jobs rise from 4 to 5.

**Repair:** "Higher price, smaller quantity bought" assumes the buyer takes the price as given. A monopsonist doesn't, so first ask who sets the wage.

#### Misconception 2: "A minimum wage helps every low-wage worker"

**Predict:** Town Many sets a $14 floor. Are workers better off?

**Refute:** jobs fall from 6 to 4. Two people get nothing from the higher wage because they no longer have the job.

The ledger (ch02.it08) shows the split. Worker gain means pay minus the lowest pay each would accept. Employer gain means revenue minus wages. The table assumes the four most eager workers keep the jobs.

| Per hour | Town Many, $14 floor | Town One, $12 floor |
| --- | --- | --- |
| Jobs | 6 → 4 | 4 → 6 |
| Total wages paid | $72 → $56 | $40 → $72 |
| Worker gain | $15 → $22 | $6 → $15 |
| Employer gain | $15 → $6 | $22 → $15 |
| Total gain | $30 → $28 | $28 → $30 |

**Repair:** in Town Many, workers *as a group* gain $7 while some *individuals* lose their jobs. If less eager workers get the four jobs instead, the group gain is smaller.

Total wages also fall there. From $12 to $14, the wage rises about 15% while jobs fall 40% (midpoint base), so demand for these workers is elastic over this range.

#### Non-wage adjustment margins

A **margin** is anything else the employer can change when the wage is fixed by law. Think of several dials, with headcount as only one.

```mermaid
flowchart TD
    A["Binding wage floor raises cost per hour"] --> B["Headcount"]
    A --> C["Hours and schedules"]
    A --> D["Benefits and perks"]
    A --> E["Prices to customers"]
    A --> F["Hiring standards"]
    A --> G["Work pace"]
    A --> H["Employer profit"]
    C --> I["Worker's total job value"]
    D --> I
    G --> I
    F --> J["Who gets hired"]
    B --> J
    E --> K["Customers pay part of the cost"]
```

**Worked Example.** A café has 10 workers, each doing 30 hours a week. A floor raises pay from $10 to $12.

1. **Added cost:** $10 \times 30 \times 2 = \$600$ a week. This is the gap to cover.
2. **Perk:** ending free meals worth $0.50 per hour worked saves $300 \times 0.50 = \$150$.
3. **Price:** adding $0.10 to each of 3,000 drinks brings in $300, *if sales hold*. If customers have good substitutes, sales fall and this dial works poorly.
4. **Profit:** the employer absorbs the other $600 - 150 - 300 = \$150$.

No one was fired, yet workers lost a perk and customers paid more. A steady headcount does not mean nothing changed.

Studies have looked for these dials:

- At one retail chain, a study found overall employment unchanged, but scheduling shifted so that fewer workers qualified for benefits. [pubsonline.informs.org](https://pubsonline.informs.org/stoken/default+domain/IAC-INNOVATION-IN-RETAIL/full/10.1287/msom.2023.1212)
- Research on online job ads found that high school diploma requirements became more common after minimum wage increases. [econweb.ucsd.edu](https://econweb.ucsd.edu/~j1clemens/pdfs/Clemens_Kahn_Meer_Dropouts)

#### Boundary conditions

- **Time:** over a longer run, an employer can buy ordering kiosks or redesign jobs. Demand for labor is then usually more elastic than in the first few months.
- **Employer power:** it can exist with more than one employer, for example when switching jobs is costly.
- **Model limits:** the towns are simplifications. Real markets fall between them, and nobody can read the exact peak off a chart in advance.

### Contrasting Cases

| Case | Diagnosis | Expected direction |
| --- | --- | --- |
| Remote town, one large packing plant, modest binding floor | Employer power, floor likely below extra revenue | Jobs may rise or hold; profit falls |
| City with hundreds of similar eateries, very high floor | Little employer power, floor far above the going wage | Pressure on jobs, hours, perks and prices; more applicants than openings |
| **Non-example:** floor of $9 where everyone earns at least $12 | Non-binding | No direct effect in this model |
| **Non-example:** a famous giant firm whose workers can easily move next door | Large, but not much power over wages | Do not assume monopsony from size |

#### Real data: diagnosis still needs evidence

One study of US retail found that minimum wage increases reduced employment where few firms dominated hiring least, and could even raise it where they dominated most. This fits the two-town logic. [nber](https://www.nber.org/papers/w26101)

California's $20 floor for large fast-food chains is still disputed:

- A Berkeley team estimated that weekly pay for covered workers rose about 11% with no loss of employment, while prices rose about 1.5%. [irle.berkeley.edu](https://irle.berkeley.edu/wp-content/uploads/2025/09/Effects-of-a-20-Minimum-Wage-Evidence-from-Granular-Data-on-Wages-Employment-and-Prices-April-1-2026.pdf)
- Clemens, Edwards and Meer instead estimated a 3.2% fall in employment. The Berkeley authors argue that the gap comes from choices about dates, data and comparison controls. [irle.berkeley.edu](https://irle.berkeley.edu/wp-content/uploads/2025/09/Effects-of-a-20-Minimum-Wage-Evidence-from-Granular-Data-on-Wages-Employment-and-Prices-April-1-2026.pdf)

The lesson is to state your prediction with its conditions. One policy in one industry does not settle what another floor will do elsewhere.

#### Faded Example: you finish it

Town One now sets a **$14** floor. Steps 1 and 2 are done: the employer sets pay, and $14 binds.

> [!question] Complete steps 3 to 6  
> 3. How many are willing to work?  
> 4. How many are worth hiring?  
> 5. How many jobs exist, and what are total hourly wages?  
> 6. Name one non-headcount margin that the queue of applicants makes easier to use.

> [!check]- Answer & Why  
> 3. $14 - 6 = 8$ are willing.  
> 4. $18 - 14 = 4$ are worth hiring.  
> 5. There are **4 jobs**, the same as with no floor, and total wages rise from $40 to $56. The floor moves income to the employed without adding jobs.  
> 6. **Hiring standards.** With 8 applicants for 4 places, the employer can require more experience or schooling. A beginner who used to get hired may now be passed over, even though the job count is unchanged.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a floor can make a monopsonist hire *more* people. Where does that effect stop?

> [!check]- Answer & Why  
> Without a floor, one more hire costs that worker's wage **plus raises for everyone already employed**. With a binding floor, everyone already receives the floor wage, so another willing worker costs just that wage. The extra cost of hiring falls even though the wage rose. Jobs stay above the old level only while the floor is below the extra revenue of the last worker hired before the law. Further up, the higher wage itself makes workers not worth hiring.

> [!question] 2. Discrimination  
> After a binding floor, City A has the same number of employees, but shifts are shorter. City B has fewer employees, and those remaining keep the same hours. A reporter says, "Only City B's workers were hurt." Is that justified?

> [!check]- Answer & Why  
> No. In City A the cut came through **hours** instead of headcount. A worker going from 30 hours at $10 ($300) to 24 hours at $12 ($288) earns less per week despite a 20% raise. They also gain 6 free hours, so whether they are worse off depends on what that time is worth to them. In both cities you need the wage, hours, benefits and who holds the jobs.

> [!question] 3. Novel transfer  
> A single dairy processor buys milk from many small farms. To get $L$ truckloads, it must pay every truckload a price of $8 + L$. The extra revenue from the $L$th truckload is $22 - L$. With no rule, it buys 5 truckloads at a price of 13. Predict purchases under a minimum price of **16**, then **18**. Name one non-price term it might change.

> [!check]- Answer & Why  
> This is monopsony with milk in place of labor.
>
> - **At 16:** farms offer $16 - 8 = 8$, and the processor wants $22 - 16 = 6$. It buys **6**, up from 5, because 16 is below the extra revenue of the old last truckload, $22 - 5 = 17$.
> - **At 18:** farms offer 10, and the processor wants 4. It buys **4**, fewer than before.
> - **Non-price terms:** stricter quality standards, inconvenient pickup times or charging farms for collection. Each takes back some value without breaking the minimum price.

> [!question] 4. Spiral link  
> In ch04.it06, a price cap could make a monopoly seller produce more. How is a minimum wage on a monopsonist the mirror image?

> [!check]- Answer & Why  
> A monopolist holds output down because selling one more unit means cutting the price on earlier units. A monopsonist holds hiring down because hiring one more worker means raising pay for earlier workers. A well-placed **cap** removes the first effect over a range of output, and a well-placed **floor** removes the second over a range of hiring. In both, a rule that is too tight reduces quantity again.

### Retention Anchors

**Primitives**

- Minimum wage: a price floor on labor.
- Monopsony: the extra cost of hiring exceeds the wage.
- Margins: headcount, hours, schedules, benefits, pace, prices, hiring standards, profit.

**Causal edges**

- Floor below current wage → no direct effect.
- Binding floor + no employer wage power → fewer jobs wanted by employers, more people seeking them.
- Modest binding floor + monopsony → extra hiring cost falls → jobs can rise.
- Very high floor → fewer workers worth hiring → jobs fall.
- Higher hourly cost → pressure on every dial, not just headcount.

**Refuted**

- ~~Minimum wages always destroy jobs.~~ Diagnose employer power and floor height.
- ~~Minimum wages help every low-wage worker.~~ Trace who keeps a job, at what hours, with what benefits.

**Diagnosis in one line:** Who sets the wage? How high is the floor? Which dials move? Who wins and who loses?

## Paying for Performance

## Paying for Performance

### Advance Organizer

In *Why Hire One More Worker?*, a firm kept hiring while the extra worker brought in at least as much revenue as the wage. That tells the firm **how many** people to hire. It does not tell us **what those people will do** once hired.

That depends partly on the **pay rule**, meaning the formula that turns what a worker does into money.

| Question | Where it sits |
| --- | --- |
| How many workers should the firm hire? | Earlier in this chapter |
| What will each worker do more of, and less of? | **This unit** |
| How does this play out for platform riders? | Next unit |

From *One More Trip*, you already have the key tool: a person continues an activity while its extra benefit **to them** covers its extra cost **to them**.

> [!question] Entry Prediction  
> A shop stops paying its delivery riders $12 per hour and pays $3 per delivery instead. Riders now complete more deliveries each hour.
>
> Has performance improved? Choose **yes**, **no**, or **cannot tell**, and name one thing you would check.

> [!check]- Answer & Why  
> **Cannot tell.** The delivery count rose, but the shop also cares about food arriving intact and riders not crashing. The new rule pays for the count and pays nothing extra for care. Whether the gain in deliveries outweighs the loss in care depends on the numbers.

---

### Intuition to Formalism

#### Concrete: the rider's hour

A rider can work at one of three speeds. All numbers here are invented for illustration.

<!-- tapestry-visual:start id=ch05.it06.v1 -->
![A rider on a motorbike with a tally counter linked to a delivered parcel, while the food box, a pedestrian and the helmet are marked as uncounted.](Attachments/ch05_it06_v1.jpg)
*The pay counter clicks for a delivery. It does not click for how the delivery was made.*
<!-- tapestry-visual:end id=ch05.it06.v1 -->

In the picture, the pay counter registers only the finished delivery. The other labelled things matter, but they do not move the counter.

#### Representational: one table, three pay rules

Each delivery creates $5 of value for the shop and customers, before subtracting any harm.

| Per hour | Careful | Brisk | Rushing |
| --- | --- | --- | --- |
| Deliveries | 4 | 5 | 6 |
| Value of deliveries | $20 | $25 | $30 |
| Rider's own cost (effort, own danger) | $2 | $4 | $6.50 |
| Harm to others (spoiled food, danger to bystanders) | $1 | $3 | $9 |
| **Total net value** (value minus both costs) | $17 | **$18** | $14.50 |

Pay does not appear in the total. It moves money from the shop to the rider without creating or destroying value.

**Worked Example 1: predict the speed**

*Step 1. Hourly pay of $12.* Speeding up earns $0 extra but costs the rider more. The rider stays **Careful**. Total net value is $17.

*Step 2. Piece rate of $3 per delivery.* Compare each step up:

| Step | Extra pay | Extra own cost | Take it? |
| --- | --- | --- | --- |
| Careful → Brisk | $3 | $2 | Yes |
| Brisk → Rushing | $3 | $2.50 | Yes |

The rider goes to **Rushing**. Deliveries rise by 50%, yet total net value falls to $14.50.

*Step 3. Find the cause.* The last step adds $5 of delivery value, $2.50 of rider cost and $6 of harm to others: $5 - 2.50 - 6 = -3.50$. The rider takes it because the $6 is not part of the rider's comparison.

*Step 4. Try a weaker piece rate of $2.20.* The first step pays $2.20 against a cost of $2, so the rider takes it. The second pays $2.20 against a cost of $2.50, so the rider stops. The result is **Brisk**, the best of the three.

The rider must still be willing to take the job. The shop can add a flat **base pay** per hour, say $4. This raises take-home pay without changing the extra pay for one more delivery.

#### Naming the pieces

- **Principal:** the person who wants a job done and pays for it (the shop).
- **Agent:** the person who does the job and makes the moment-to-moment choices (the rider).
- **Principal–agent problem:** the agent's best choice for themselves differs from what the principal wants, because the pay rule does not make the agent feel all the consequences.
- **Hourly pay:** payment for time. One more unit of output adds no pay right away.
- **Piece rate:** payment for each unit of output. One more counted unit adds pay.

#### Abstract: the invariant rule

The agent continues while:

$$
\text{extra benefit to the agent} \ge \text{extra cost to the agent}
$$

Total net value rises only while:

$$
\text{extra value to everyone} \ge \text{extra cost to everyone}
$$

When these two tests give different answers, expect the agent to **over-do** or **under-do** something.

```mermaid
flowchart LR
    P["Principal wants valuable, safe delivery"] --> R["Pay rule counts deliveries"]
    R --> A["Agent weighs own extra pay against own extra cost"]
    A --> O["Over-done: speed"]
    A --> U["Under-done: care and safety"]
    O --> H["Harm lands partly on other people"]
    U --> H
    H --> V["Count rises while total value can fall"]
```

---

### First-Principles Mechanism & Misconceptions

#### When one job has several tasks

Most jobs are bundles of tasks that compete for the same time and attention. Time spent on one has an **opportunity cost**: whatever else could have been done with it.

A **multitasking distortion** happens when pay rewards some tasks more than others, and effort drains from the weakly rewarded tasks toward the strongly rewarded ones, even though both matter.

**Worked Example 2: the phone repairer**

A technician works 8 hours (480 minutes) and earns $10 per phone. A repair takes 40 minutes, and testing it takes 20 more. Each working repair is worth $30, and each failure costs the shop and customer $150. The technician does not pay for failures.

| Step | Test every phone | Skip testing |
| --- | --- | --- |
| 1. Phones per shift | $480/60 = 8$ | $480/40 = 12$ |
| 2. Technician's pay | $80 | $120 |
| 3. Long-run failure rate | 2 in 100 | 10 in 100 |
| 4. Average failures per shift | 0.16 | 1.2 |
| 5. Average failure cost | $24 | $180 |
| 6. Value minus failure cost | $240 - 24 = \$216$ | $360 - 180 = \$180$ |

**Why:** under the piece rate, each test has a price the technician can feel, which is the pay from the next phone. Its benefit goes mostly to other people. So testing is **under-done**, even by a technician who is not careless by nature.

#### Faded Example: the call centre

> [!question] Complete the analysis  
> An agent works 480 minutes and earns $1 per call. Each call handled is worth $3. Each callback costs the firm and customer $4.
>
|  | Quick | Thorough |
| --- | --- | --- |
| Minutes per call | 4 | 6 |
| Share needing a callback | 30% | 5% |
>
> 1. Which style pays the agent more?
> 2. Which style creates more net value (ignore pay)?
> 3. Now each callback returns to the same agent, takes 12 unpaid minutes, and comes out of the same shift. Which style pays more?

> [!check]- Answer & Why
>
> 1. **Quick:** 120 calls pay $120, against 80 calls and $80.
> 2. **Thorough:** $80 \times 3 - 4 \times 4 = \$224$. Quick gives $120 \times 3 - 36 \times 4 = \$216$.
> 3. **Thorough.** On average, a quick call now uses $4 + 0.30 \times 12 = 7.6$ minutes, giving about 63 paid calls. A thorough call uses $6 + 0.05 \times 12 = 6.6$ minutes, giving about 73.
>
> **Why it flips:** the agent now bears a cost of poor work, in lost paying time. The penalty has to be large enough to change the comparison.

#### Misconception: "Stronger incentives always improve performance"

**Predict.** In the rider example, is $3 per delivery better for total value than $2.20, since it motivates more?

**Refute.** No. At $2.20 the rider chooses Brisk ($18 of net value). At $3 the rider chooses Rushing ($14.50). The stronger incentive produces more deliveries and less value.

**Repair.** A stronger incentive produces a stronger response **toward whatever it counts**. That helps when the count matches what you value, and can hurt when it leaves something important out.

#### Boundary conditions: when piece rates work well

The opposite claim, "piece rates always backfire," is also wrong. Economist Edward Lazear studied Safelite, a US windshield installer that moved from hourly pay to piece rates. Output per worker rose by roughly 44%, partly from greater effort and partly from changes in who worked there. Installations were easy to count, and installers had to redo their own faulty work.

A piece rate is more likely to work when:

- the counted output captures most of what matters;
- poor quality can be traced to the worker, who bears some of its cost;
- going faster takes little away from other valuable tasks.

It also has a cost for workers: pay swings with slow days, weather and broken equipment they may not control.

Hourly pay is no cure. It weakens the reward for rushing, but also the direct reward for producing more. Workers may still work hard out of pride or to keep the job.

#### A four-question diagnosis

1. **Count:** what exactly raises pay?
2. **Care:** what else does the principal value?
3. **Compete:** which of those things uses the same time or effort?
4. **Cost:** who bears the damage if they slip?

The **first-order effect** is usually more of the counted thing. The **second-order effect** is what gets squeezed to produce it.

---

### Contrasting Cases

| Case | Pay or target rewards | Likely over-done | Likely under-done | Diagnosis |
| --- | --- | --- | --- | --- |
| Windshield installer who redoes own faults | Each installation | Little, if faults are traced | Little, if faults are traced | Piece rate fits reasonably well |
| Bank staff with account-opening targets | Accounts opened | Sales pressure, unwanted accounts | Honest advice | Severe distortion |
| Teacher bonus based on one test | Test scores | Test drilling | Untested skills | Multitasking distortion |
| **Non-example:** picker of oranges for juice, paid per kilo, where bruising does no harm | Kilos picked | Not evident | Not evident | Faster picking sacrifices nothing the buyer values here |

The bank case has a real counterpart: in 2016, Wells Fargo paid $185 million in penalties after staff under heavy sales targets opened accounts customers had not authorised.

The non-example matters. Paying per unit is **not automatically** a distortion. You need a valued thing that the rule neglects or pushes aside.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a worker paid per unit may neglect quality even if the employer clearly wants it.

> [!check]- Answer & Why  
> Extra units raise the worker's pay, while extra care uses time that could have produced more units. If the worker bears little of the cost of poor quality, the comparison at the margin favours speed. Wanting quality does not change the comparison unless something in the worker's benefits or costs changes.

> [!question] 2. Discrimination  
> Which case shows a principal–agent problem with a multitasking distortion?
>
> - **A.** A baker who owns her shop bakes faster and accepts some burnt loaves, bearing all the lost sales herself.
> - **B.** A hired baker paid per loaf skips cleaning the equipment, which the owner values.
> - **C.** A hired baker makes fewer loaves because the oven is broken.

> [!check]- Answer & Why  
> **B.** One person chooses, another bears much of the consequence, and unpaid cleaning competes with paid baking.
>
> **A** is a trade-off, but the chooser bears the result herself, so there is no principal–agent gap. **C** is a limit on what can be produced, not a response to the pay rule.

> [!question] 3. Novel transfer  
> A hotel changes housekeepers from hourly pay to pay per room cleaned. Predict what is over-done and under-done, give one second-order effect, and propose one change to the rule.

> [!check]- Answer & Why  
> **Over-done:** speed and rooms completed. **Under-done:** hidden corners, restocking, careful handling, and helping guests.
>
> **Second-order effect:** more complaints or re-cleaning, or more injuries from rushing.
>
> **Possible change:** have the same housekeeper redo failed rooms, or combine base pay with a smaller per-room rate. The first makes poor work costly to the agent. The second weakens the pull toward speed. Either has costs: checking rooms takes effort, and a low per-room rate may slow work too much.

> [!question] 4. Spiral link: one more delivery  
> The rider earns $4 base plus $2.20 per delivery. The base rises to $6. In this model, with the rider's costs unchanged, does the chosen speed change?

> [!check]- Answer & Why  
> **No.** The rider still gets $2.20 for one more delivery and faces the same extra costs, so Brisk remains the choice. The base changes total income and may affect whether the rider takes the job. Outside this simple model, higher income could also change how hard someone wants to work (the income effect).

> [!question] 5. Spiral link: a surprising market rule  
> A binding rent cap leaves a landlord with a queue of willing tenants. How is weaker maintenance similar to the rider's weaker care?

> [!check]- Answer & Why  
> In both cases, a valued quality earns the chooser little extra. The landlord can fill the apartment without repairing as much, and the rider earns nothing extra for gentle handling. A rule aimed at one number can shift behaviour along another. As in the surprising markets that opened the course, trace who responds after the first effect. A lower posted rent can come with lower quality.

---

### Retention Anchors

**Primitives**

- **Principal–agent problem:** the one choosing does not feel all that the one paying cares about.
- **Hourly pay** rewards time. **Piece rate** rewards counted output.
- **Multitasking distortion:** rewarded tasks crowd out valuable, weakly rewarded ones.

**Causal edges**

- Pay per unit → higher gain from one more unit → more counted output.
- Shared time or effort → more counted output can mean less care.
- Agent bears the cost of poor work → stronger reason to take care.
- Base pay changes take-home pay; the per-unit rate changes the reward for one more unit.

**Refuted misconceptions**

- "Stronger incentives always improve performance." They strengthen the pull toward what is counted.
- "More output proves the pay rule worked." Also count what was lost.
- "Piece rates always backfire." They can work well when output is measurable and quality is protected.

**One line to keep:** ask what the pay counts, then ask what gets sacrificed to raise that count.

## Platform Pay and Rider Flooding

## Platform Pay and Rider Flooding

### Advance Organizer

**Where you are:** Chapter 5, Work, Wages, and Platform Labor (unit 38 of 57).

**What you already have:**

- A **platform** (an app that connects two groups, here customers and riders) gains value for each side as the other side grows.
- Higher surge pay can change both *whether* someone works and *how many* hours they work.
- A town with one employer can hold wages below what workers add in value.
- Paying per task (**piece rate**) changes behavior differently from paying per hour.

**The problem this unit solves:** A platform or regulator raises pay per trip. After everyone has had time to react, who is actually better off?

As in *Four Markets That Surprise Us*, the first effect you see may not be where the market ends up.

> [!question] Entry Prediction  
> A delivery app raises pay per trip by $1. Anyone can sign up as a rider. Two months later, will riders' earnings per hour, after costs, be **(a)** up about as much as on day one, **(b)** close to where they started, or **(c)** lower than where they started? Write one sentence saying why.

> [!check]- Answer & Why  
> **(b)** is the baseline answer when joining is easy and riders have similar alternatives. The raise makes riding more attractive than other work, so more riders arrive. They share the orders, and each rider gets fewer trips. Arrivals stop when riding is no longer better than the alternative. Answer (a) describes day one only.

### Concrete-to-Abstract Model

#### A restaurant strip

A row of restaurants sends out **120 orders per hour**. There are **60 riders online** (logged in and ready), so each gets 2 trips per hour. Each trip takes 20 minutes.

| Item | Amount |
| --- | --- |
| Pay per trip | $4.50 |
| Fuel and wear per trip | $0.50 |
| Phone data and bike rental per hour online | $1.00 |
| Trips per rider per hour | 2 |
| **Net earnings per hour** (after costs) | $(4.50 - 0.50) \times 2 - 1 = \$7$ |

Each rider's next best option, such as a shop job, is also worth $7 an hour. That is the **opportunity cost** of riding.

#### Three new ideas

**1. Utilization and idle time.** *Utilization* is the share of online time spent on a paid trip. *Idle time* is the rest: online, waiting, and unpaid. Here each rider is busy 40 of 60 minutes, so utilization is about 67% and idle time is 20 minutes.

**2. Contractor status and shifted costs.** A *contractor* is treated as self-employed rather than as an employee. Under this arrangement the rider typically pays for fuel, data and repairs, and earns nothing while waiting. Legal rules differ by place.

| If one more rider waits at the curb... | Who bears the cost of the waiting? |
| --- | --- |
| Employee paid by the hour | Mostly the firm, so it has a reason to limit hiring |
| Contractor paid per trip | Mostly the rider, so the platform has much less reason to limit sign-ups |

**3. Free entry dilutes earnings.** *Free entry* means new riders can join easily. To *dilute* is to spread the same thing more thinly. Riders keep joining while riding pays more than their next best option, and each arrival leaves fewer orders for everyone else.

#### The strip before and after a $1 raise

Pay rises to $5.50 per trip. Suppose orders stay at 120. In the picture, each figure stands for 5 riders. Count the figures **delivering**, then those **waiting at the curb**.

<!-- tapestry-visual:start id=ch05.it07.v1 -->
![The same restaurant strip before and after a pay raise. Before, 8 rider figures deliver and 4 wait at the curb. After, 8 still deliver but 7 wait. Each figure represents 5 riders.](Attachments/ch05_it07_v1.jpg)
*Same orders, so the same 8 figures are delivering. The extra riders all show up in the waiting line, which grows from 4 figures to 7.*
<!-- tapestry-visual:end id=ch05.it07.v1 -->

The number of riders busy at any moment depends on orders and trip length: 120 orders × one third of an hour = **40 busy riders**. With orders and trip length unchanged, extra riders add to the waiting line.

#### The causal chain

#### The general rule

Let $p$ be pay per trip, $c$ cost per trip, $Q$ orders per hour, $N$ riders online, and $F$ cost per hour online. If orders are shared evenly:

$$
\text{Net per hour} = (p-c)\times\frac{Q}{N} - F
$$

Riders stop arriving when net per hour equals the next best option, $W$. Rearranging gives the resting number of riders:

$$
N = \frac{(p-c)\times Q}{W+F}
$$

**The invariant** (the thing that stays put): with free entry and similar riders, net hourly earnings drift back to $W$. The number of riders and their idle time do the adjusting.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the $1 raise

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Check the start | $4 \times 2 - 1 = 7 = W$ | No one has a reason to join or leave. |
| 2. First-order effect | $5 \times \frac{120}{60} - 1 = \$9$ | New riders take time to arrive, so hold $N$ at 60. |
| 3. Second-order pressure | $\$9 > \$7$ | Riding now beats the alternative, so riders flow in. |
| 4. New resting point | $N = \frac{5 \times 120}{7+1} = 75$ | Inflow stops when net is back to $7. |
| 5. Trace idle time | $\frac{120}{75} = 1.6$ trips, or 32 busy minutes | Utilization falls from 67% to about 53%. Idle time rises from 20 to 28 minutes. |

**Follow the money.** With 120 orders, the raise adds $120 per hour in total rider pay.

- **$105** is net earnings for the 15 newcomers (15 × $7). They gave up $7-an-hour work to get it, so they are no better off.
- **$15** covers the newcomers' hourly costs.
- The original 60 riders end with the same $7 each as before.

Customers likely get faster pickup, because more riders are waiting nearby. That is a real benefit, paid for partly with riders' waiting time.

Timing matters, as in *The Slow Burn*. Supply responds little in the first days and much more after sign-ups catch up. It also adds to what you saw in the surge-pay unit: individual riders' extra hours and newcomers' entry both put more riders on the road.

#### Faded example: you finish it

Pay rises from $4.50 to **$6.50**. The app also adds a customer fee, and orders fall from 120 to **100** per hour. Costs and $W = \$7$ are unchanged.

> [!question] Complete steps 2 and 3
>
> 1. **Day-one net, with 60 riders:** $(6.50-0.50)\times\frac{100}{60}-1 = \$9$
> 2. **Resting number of riders:** $N = \_\_\_$
> 3. **Trips per rider, utilization, and net per hour at rest:** $\_\_\_$

> [!check]- Answer & Why  
> **Step 2:** $N = \frac{6 \times 100}{8} = 75$. Riders arrive until net falls to $7.
>
> **Step 3:** Each gets $100/75 \approx 1.33$ trips, or about 27 busy minutes. Utilization is about **44%**, and net is **$7**.
>
> **Why:** The raise was twice as large as before, yet net still returns to $7. Orders are now divided more thinly for two reasons: more riders and fewer orders.

#### Misconception repair

**"A higher per-trip rate permanently raises riders' hourly earnings."**

It sounds right because it is true on day one: the same trips each pay more. The mistake is treating trips per hour as fixed. Entry changes it.

There is real evidence for this. A study of US Uber drivers, who drive cars rather than deliver food, found that fare increases at first raised hourly earnings, but lower utilization brought them back to about the earlier rate in roughly two months. Riders there got shorter waits as partial compensation for higher prices. Note that two of the three authors worked for Uber and held shares in it. [nber](https://www.nber.org/papers/w30883)[nber](https://www.nber.org/system/files/working_papers/w30883/w30883.pdf)

#### When the result changes

| Condition | What happens to riders' net hourly earnings |
| --- | --- |
| Free entry, similar riders | Return to about $W$ |
| Platform or city caps who can ride | Gain can last for insiders; outsiders are shut out (rationing the right to sell) |
| Few extra people are willing to ride | Part of the gain can last |
| Next best option $W$ improves | Riders leave until net rises to match |

The same logic handles other policy levers:

| Lever | Day one | After riders adjust, with free entry |
| --- | --- | --- |
| Platform takes a bigger fee from each trip | Net falls | Some riders leave; net recovers toward $W$; customers likely wait longer |
| Guaranteed hourly pay above $W$, paid for all online time | Net rises | Riders keep arriving even as trips thin out; the platform's top-up bill grows, so it has a strong reason to cap log-ons |

A related real case: New York City set a driver pay standard in 2019 that took utilization into account. In response, Uber and Lyft stopped signing up new drivers and later began restricting drivers' access. When you analyze a pay rule, always ask how the platform can limit **how many** people work under it. [escholarship](https://escholarship.org/content/qt3xb4152j/qt3xb4152j.pdf?t=rcss5d)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the chain  
> A friend says, "The app paid $1 more per trip, so riders must be richer." In three or four sentences, explain what could make this false. Name the condition your argument depends on.

> [!check]- Answer & Why  
> A strong answer links these steps: higher pay per trip raises net earnings at first, riding then beats other work, more riders or hours arrive, the same orders are split more ways, and idle time rises until the advantage is gone.
>
> **The condition:** entry is easy and there are plenty of riders with similar alternatives. Without it, some or all of the gain can last. "Pay per trip" and "earnings per hour" differ because trips per hour can change.

> [!question] 2. New case: motorcycle taxis  
> A city cuts the app's commission (its share of each fare) from 30% to 15%. Fares are $10, and the number of rides stays at 200 per hour. Each ride takes 15 minutes and costs the driver $1. Being online costs $3 per hour. There are 100 drivers, each earning $9 net per hour, equal to their next best option.
>
> **(a)** With free entry, what are the new resting number of drivers and utilization?  
> **(b)** What changes if the city instead limits permits to the existing 100 drivers?

> [!check]- Answer & Why  
> **(a)** The driver's take after ride cost rises from $6 to $7.50. Day-one net is $7.50 \times 2 - 3 = \$12$. At rest, $N = \frac{7.50 \times 200}{9+3} = 125$. Each driver gets 1.6 rides, or 24 busy minutes, so utilization falls from 50\% to **40\%**. Net returns to **$9**. Passengers likely wait less.
>
> **(b)** Entry is blocked, so the 100 drivers keep **$12** and utilization stays at 50\%. People outside who would ride for $9 cannot. If permits can be rented out, the rent could rise toward the extra $3 per hour, moving the gain from the person driving to the permit owner.
>
> **Why:** A commission cut works like a per-trip raise. Whether it lasts depends on whether drivers can enter.

### Retention Anchors

**Core primitives**

- **Utilization:** paid trip time ÷ online time.
- **Free entry dilutes earnings:** newcomers share the same pool of orders.
- **Contractor status:** costs and unpaid waiting tend to fall on the rider.
- **Net per hour:** $(p-c)\times Q/N - F$.

**Causal edges**

- Pay up → net up briefly → entry up → trips per rider down → net back toward $W$.
- More idle riders → likely shorter customer waits.
- Higher customer fee → fewer orders → even thinner trips for each rider.

**Boundary conditions**

- "Back to $W$" assumes easy entry and similar riders.
- Caps can preserve gains for insiders by excluding others.
- Short-run and long-run answers differ, so always say which one you mean.

**One question to carry forward:** *After this rule changes, who can still show up?*

## Chapter 5 Synthesis: Work, Wages, and Platform Labor

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Marginal product of the next worker"] --> C["Marginal revenue product"]
    B["Money kept per unit sold"] --> C
    C --> D["Labor demand: how many workers are worth hiring"]

    E["Whether to work"] --> G["Labor supply: total hours offered"]
    F["How long to work: substitution vs income effect"] --> G
    H["Job risk and unpleasantness"] --> G

    D --> I["Wage and employment"]
    G --> I
    J["Shifts: newcomers, automation, output demand"] --> D
    J --> G
    H --> K["Compensating differential"]
    K --> I

    L{"Does the employer have wage power?"} -->|"No"| I
    L -->|"Yes"| M["Hiring cost above wage, so wage below MRP"]
    M --> I
    N["Minimum wage: how high is the floor?"] --> L
    N --> O["Adjustment dials: jobs, hours, benefits, pace, prices"]

    P["What the pay rule counts"] --> Q["Effort on counted tasks"]
    Q --> R["Quality, safety and other uncounted tasks"]

    I --> S["Platform pay and costs"]
    S --> T["Free entry or capped entry"]
    T --> U["Trips per rider and net hourly earnings"]
    U --> E
```

**The chapter in one line:** find who is deciding, what changes for their *next* choice, and who else can respond.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| **Marginal product vs marginal revenue product** | You are counting extra *output* | You are valuing that output in money | Comparing units of output directly with a wage |
| **Wage vs marginal cost of hiring** | The employer can hire more without noticeably raising pay | Attracting one more means raising pay for others too | Applying "MRP at least the wage" to a monopsony and overstating hiring |
| **Movement along a curve vs shift** | Only the wage changes | Quantity changes at every wage (newcomers, risk, technology) | Saying a higher wage "shifts supply" |
| **Whether to work vs how many hours** | Someone is deciding to join at all | Someone already working is choosing shift length | Assuming surge pay makes every current rider work longer |
| **Substitution vs income effect** | Time off now costs more, pushing hours up | Feeling better off raises the wish for free time, pushing hours down | Treating one force as if it always wins |
| **Compensating differential vs monopsony gap** | Pay differs because the *job* is more or less attractive | Pay is below MRP because the *employer* has wage power | Calling every low or high wage exploitation or generosity |
| **Competitive floor vs monopsony floor** | Many employers compete | One or a few employers set wages | Predicting job effects without checking market power and floor height |
| **Hourly pay vs piece rate** | Output is hard to count or quality matters greatly | Output is measurable and quality can be protected | Rewarding the count and losing what was not counted |
| **Short run vs long run on a platform** | The number of riders has not yet changed | Riders have had time to join or leave | Treating a temporary pay gain as permanent |

### Interleaved Practice Set

> [!question] 1. The only packing shed  
> A packing shed is the only employer in a remote village. It sells each basket for ₱20, and its output does not affect that price. Everyone hired gets the same daily wage.
>
| Workers | Daily wage needed | Total baskets per day |
| --- | --- | --- |
| 1 | ₱300 | 40 |
| 2 | ₱350 | 75 |
| 3 | ₱400 | 103 |
| 4 | ₱450 | 127 |
| 5 | ₱500 | 142 |
>
> (a) How many workers does the shed hire, and at what wage? (b) What happens with a ₱450 minimum wage? (c) With a ₱600 minimum wage?

> [!check]- Answer & Why
>
| Worker | MRP | Extra cost with no minimum |
| --- | --- | --- |
| 1st | ₱800 | ₱300 |
| 2nd | ₱700 | ₱400 |
| 3rd | ₱560 | ₱500 |
| 4th | ₱480 | ₱600 |
| 5th | ₱300 | ₱700 |
>
> **(a)** It hires **3 workers at ₱400**. The 4th brings in ₱480 but adds ₱600 to the wage bill, because the first three also get a raise.
>
> **(b)** It hires **4 workers at ₱450**. Each of the first four now costs exactly ₱450 extra, and the 4th is worth ₱480. The floor raises both pay and jobs.
>
> **(c)** It hires **2 workers at ₱600**. The 3rd is worth only ₱560. Five people want the job, so three who are willing go without it.
>
> **Why:** the same policy tool can raise or cut employment, depending on the floor's height.

> [!question] 2. The generous new trip rate  
> A delivery app has 600 orders per hour and 200 riders. Riders get ₱60 per trip, spend ₱10 per trip, and have ₱30 of other costs per online hour. Their next-best work also nets ₱120 per hour. The app raises trip pay to ₱70. Orders stay at 600, riders are similar, and anyone can join.
>
> (a) Find net hourly pay before and just after the raise. (b) How many riders are online in the long run? (c) Will each existing rider work longer in the short run?

> [!check]- Answer & Why  
> **(a)** Before: (60 − 10) × 600/200 − 30 = **₱120**. Just after: (70 − 10) × 600/200 − 30 = **₱150**.
>
> **(b)** Entry continues until net pay returns to ₱120: 60 × 600/N − 30 = 120, so **N = 240**. Trips per rider fall from 3 to 2.5.
>
> **(c)** **It cannot be determined.** The substitution effect pushes toward longer shifts and the income effect toward shorter ones. Newcomers joining tells you about *whether* to work, not *how long* each current rider works.
>
> **Who gains:** customers likely wait less because more riders are idle. Riders' early gain fades as entry dilutes it.

> [!question] 3. Safer, but more automated  
> Many fish processors compete for workers. They install guards that make cutting work much safer. They also buy machines that take over some cutting tasks. Buyers barely purchase more fish when it gets slightly cheaper. What happens to the wage and employment? Does a lower wage show that processors gained wage power?

> [!check]- Answer & Why
>
> - **Safety:** more people are willing to do the job, so supply shifts right. This lowers the wage and raises employment.
> - **Automation:** task loss is large compared with the small rise in output sales, so demand likely shifts left. This lowers both.
>
> **The wage falls.** **Employment is uncertain**, because the two shifts push it in opposite directions.
>
> A lower wage does **not** by itself show monopsony. Part of the drop is a smaller compensating differential, and part is lower demand. Workers can still be better off from less risk, but the combined effect on them is not settled by the wage alone.

> [!question] 4. More boxes, better business?  
> A bakery switches a packer from ₱100 per hour to ₱3 per box. Hourly output rises from 30 boxes (1 damaged) to 40 boxes (8 damaged). Each intact box brings in ₱10. Each damaged box costs the bakery ₱15. Did the change help? Suggest one fix.

> [!check]- Answer & Why
>
|  | Hourly pay | Piece rate |
| --- | --- | --- |
| Value of intact boxes | 29 × 10 = ₱290 | 32 × 10 = ₱320 |
| Damage cost | ₱15 | ₱120 |
| Pay | ₱100 | ₱120 |
| Left for the bakery, before other costs | **₱175** | **₱80** |
>
> The count rose, but the bakery did worse. The pay rule rewarded boxes, not intact boxes.
>
> **Fix:** pay only for **intact** boxes, so the packer bears some cost of rushing. Then test it, because inspection costs money and care may still not return to its old level.

### Novel Transfer Challenge

> [!question] The guaranteed hour  
> An online image-labeling service has 12,000 tasks per hour and pays ₱10 per task. There are 1,200 similar labelers logged in, each able to finish up to 20 tasks per hour. Their next-best work pays ₱100 per hour, and they have no extra costs.
>
> A new rule requires at least **₱150 per logged-in hour**, with the service paying any shortfall. The number of tasks and the price per task stay the same.
>
> 1. What would the service pay in top-ups if all 1,200 stayed logged in?
> 2. How could it avoid top-ups without cutting the number of tasks done?
> 3. Who wins and who loses?
> 4. If it pays top-ups instead, what new work incentive problem appears?
> 5. A commentator says, "Minimum wages can raise employment, so this one will bring more labelers into paid work." Evaluate the claim.

> [!check]- Answer & Why  
> **1.** Each labeler gets 10 tasks, or ₱100, so the shortfall is ₱50. The total is **₱60,000 per hour**. More people would also want to log in, which would enlarge the shortfall.
>
> **2.** It can **cap logins at 800**. Each then gets 15 tasks and earns ₱150. This is within the 20-task limit, and the task bill stays at ₱120,000.
>
> **3.** The **800 insiders** gain ₱50 per hour. The **400 removed** lose access, though they can still earn ₱100 elsewhere, so their loss in this simple model is small. Real workers differ, and someone with poor outside options would lose more. Others who now want to join are also shut out.
>
> **4.** For anyone receiving a top-up, finishing one more task no longer raises total pay until earnings pass ₱150. The guarantee acts like **hourly pay**, so effort may fall. The service might respond with speed targets or removals, which could in turn reduce accuracy.
>
> **5.** The claim does not follow. Job gains from a minimum wage rely on an employer with wage power, where a floor lowers the *extra cost* of hiring one more. Here the pool of tasks is fixed and labelers can freely join at first. Nothing in the scenario creates more paid work. A cap is the likely response if the service is allowed to use one.
>
> **Carry forward:** ask who can still show up, what each person is now rewarded for, and which dial the firm can turn.


# Hidden Information

## The Used Motorbike Nobody Trusts

## The Used Motorbike Nobody Trusts

### Advance Organizer

So far, markets have traded goods that both sides could judge. A price moved, buyers and sellers chose how much to trade, and mutually useful deals happened.

This unit asks what changes when **the seller knows how good the item is and the buyer does not**. The problem appears with used vehicles, second-hand phones and job applicants.

Three tools you already have will do the work:

- **Chance-weighted average:** multiply each possible value by its chance, then add the results.
- **Gains from trade:** a sale helps both sides when the buyer values the item above the seller's minimum.
- **Market-clearing price:** this is the price where the amount buyers want matches the amount sellers offer.

> [!question] Entry Prediction  
> A lot has four used motorbikes, one in each condition. They look identical to buyers. Each owner knows their own engine.
>
| Condition | Owner's minimum price | Worth to a buyer who knew |
| --- | --- | --- |
| Excellent | $900 | $1,080 |
| Good | $700 | $840 |
| Fair | $500 | $600 |
| Poor | $300 | $360 |
>
> Every bike is worth more to a buyer than to its owner. There are many buyers. **Which bikes sell, and at about what price?** Write down your guess before going on.

> [!check]- Answer & Why  
> Only the Poor bike sells, at $360. All four sales *could* benefit both sides, but buyers cannot offer a different price for a bike they cannot identify. A single average offer is too low for the best owner, who leaves. That lowers the average, and the process repeats.

### Intuition to Formalism (Concreteness Fading)

#### The concrete scene

You are a buyer. The four bikes have the same paint, age and mileage. One has an excellent engine and one has a poor engine (slang for a badly flawed item is a **lemon**). You cannot tell which is which.

The owners can. When one side of a deal knows something important that the other side cannot see, this is **asymmetric information**.

Assume three things:

- Each bike is equally likely to be the one you get, a chance of 1 in 4.
- Buyers will pay up to the average value, without demanding extra for the risk.
- Buyers compete, so the offer gets bid up to that average.

In the picture below, compare what the **buyer sees** with what the **seller knows**. As the **offer drops**, the **best owner leaves**, until **only the worst remains**.

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![Four rounds of a motorbike lot. Buyers see identical bikes while sellers see engines of differing condition. The best remaining bike is wheeled away after each round until only the broken one is left.](Attachments/ch06_it01_v1.jpg)
*Same bikes, two views: each lower offer drives away the best bike still for sale.*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

#### Worked example: round by round

**Round 1.** All four bikes are offered. What is a mystery bike worth on average?

$$
\frac{1080 + 840 + 600 + 360}{4} = 720
$$

Buyers offer $720. The Excellent owner wants at least $900, so **that bike leaves**. *Why it matters:* buyers can no longer get an Excellent bike, so $720 is now too much to pay.

**Round 2.** Three bikes remain.

$$
\frac{840 + 600 + 360}{3} = 600
$$

Buyers offer $600. The Good owner wants $700 and **leaves**. *Why:* this owner accepted $720, but the departure of the Excellent bike pulled the offer below their minimum.

**Round 3.** Two bikes remain.

$$
\frac{600 + 360}{2} = 480
$$

The Fair owner wants $500 and **leaves**.

**Round 4.** Only the Poor bike remains, worth $360 to a buyer. Its owner wants $300, so it sells. Nobody else can leave, and the process stops.

#### The representational view

| Round | Bikes offered at the start | Offer (average value) | Who then leaves |
| --- | --- | --- | --- |
| 1 | Excellent, Good, Fair, Poor | $720 | Excellent |
| 2 | Good, Fair, Poor | $600 | Good |
| 3 | Fair, Poor | $480 | Fair |
| 4 | Poor | $360 | Nobody |

```mermaid
flowchart TD
    A["Buyers cannot tell bikes apart"] --> B["One offer covers every bike"]
    B --> C["Offer equals average value of bikes still for sale"]
    C --> D{"Is any owner's minimum above the offer?"}
    D -->|Yes| E["That owner withdraws a better bike"]
    E --> F["Average condition of the rest falls"]
    F --> C
    D -->|No| G["Resting point: nobody else leaves"]
```

Two names describe what you watched:

- **Adverse selection:** the terms on offer attract a mix tilted toward the worse items. Here, a low price keeps the lemon and drives away the good bikes.
- **Market unraveling:** adverse selection feeding on itself. Better items leave, the average falls, the offer falls, and more items leave.

The rounds are a thinking tool. Real buyers may reason this far ahead and offer a low price from the start.

#### Faded example: you finish it

> [!question] Buyers now value the bikes more  
> Owners' minimums stay at $900, $700, $500 and $300. Buyer values rise to $1,215, $945, $675 and $405.
>
> Round 1 is done for you: the average is $810, so the Excellent bike leaves.
>
> **Carry on until nobody else leaves. What is the final price, and which bikes sell?**

> [!check]- Answer & Why  
> **Round 2:** $(945 + 675 + 405)/3 = 675$. The Good owner wants $700 and leaves.
>
> **Round 3:** $(675 + 405)/2 = 540$. The Fair owner wants $500 and **stays**. The Poor owner stays too.
>
> **Result:** Fair and Poor sell at $540. Unraveling can stop partway. It stops as soon as the average value of the remaining bikes is high enough to keep all of their owners.

#### The abstract rule

For each kind of item, let $s$ be the seller's minimum and $v$ the buyer's value. At price $p$, only owners with $s \le p$ offer their items. Call the average $v$ of those items $V(p)$. Then:

$$
p_{\text{next}} = V(p_{\text{now}})
$$

The market rests at a price $p^*$ where:

$$
p^* = V(p^*)
$$

In words: **the price must match the average value of exactly the items that this price brings to market.**

### First-Principles Mechanism & Misconceptions

#### The causal core

In an ordinary market, a lower price changes **how many** units sellers offer. Here it also changes **which** units they offer.

Each departing owner imposes a cost on those who stay: the average falls, so the offer for the remaining bikes falls. The departing owner has no reason to take that into account.

#### When does it happen?

All of these need to hold for the process above:

1. Items differ in a way that matters to buyers.
2. Sellers know the difference and buyers cannot see it, so one price covers all.
3. Owners of better items have higher minimums.
4. At some stage, the average buyer value falls below an owner's minimum.

The **mix** also matters. If the lot held five Excellent bikes and one of each other kind, the average value would be exactly $900. All eight owners would accept.

Unraveling can even empty a market. George Akerlof's 1970 paper *The Market for "Lemons"* gave an example where quality runs smoothly down to worthless and no price produces any trade.

#### Misconception 1: "Pay the average and everyone keeps trading"

> [!question] Predict  
> A buyer says, "The average bike is worth $720 to me. I will always offer $720, so I will come out even." What goes wrong?

> [!check]- Answer & Why  
> **Refute:** $720 is the average over all four bikes, but the Excellent owner will not sell at that price. Only Good, Fair and Poor are offered, with an average value of $600. The buyer loses $120 on average.
>
> **Repair:** average over the bikes that are *actually offered at your price*, not every bike that exists.

#### Misconception 2: "Competition will fix it"

> [!question] Predict  
> A rival buyer tries to win back good bikes by outbidding everyone. Will competition restore the market?

> [!check]- Answer & Why  
> **Refute:** check what the rival gets at each higher offer.
>
| Offer | Bikes attracted | Average value | Rival's average result |
| --- | --- | --- | --- |
| $500 | Fair, Poor | $480 | loses $20 |
| $700 | Good, Fair, Poor | $600 | loses $100 |
| $900 | All four | $720 | loses $180 |
>
> **Repair:** competition pushes buyers to pay what items are worth to them on average. It does not let them see the engine. With these numbers, every offer high enough to attract a better bike loses money.

### Contrasting Cases

The owners' minimums are the same in every motorbike case.

| Case | Who knows the condition? | Buyer values (best to worst) | Outcome |
| --- | --- | --- | --- |
| **A. Small gains, hidden** | Sellers only | $1,080 / $840 / $600 / $360 | Unravels: 1 bike sells at $360 |
| **B. Large gains, hidden** | Sellers only | $1,440 / $1,120 / $800 / $480 | All 4 sell at $960 |
| **C. Everyone can see** | Both sides | Same as A | All 4 sell, each at its own price |
| **D. Nobody can see** *(non-example)* | Neither side | Same as A | All 4 sell at $720 |

**A against B:** information is hidden in both. In B, the average of $960 exceeds even the best owner's $900, so nobody leaves. **Hidden information makes unraveling possible, not certain.**

**A against C:** once buyers can see, each bike gets its own price and every useful trade can happen.

**A against D:** in D, owners face the same mystery as buyers. A random bike is worth an average of $600 to its owner, so $720 is acceptable to all. **Shared uncertainty is not asymmetric information.**

**Another non-example:** the price of identical, inspectable sacks of rice falls, and farmers sell fewer. The quantity changes, but the quality of each sack does not. That is ordinary movement along a supply curve.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain in your own words why one owner leaving can cause another to leave.

> [!check]- Answer & Why  
> The first to leave owns one of the better items. Without it, the average value of what remains is lower, so buyers offer less. The lower offer may fall below the next owner's minimum. The key link is that **price affects quality, and quality affects price**.

> [!question] 2. Discrimination  
> Which situation shows adverse selection?
>
> 1. A storm destroys crops and vegetable prices rise.
> 2. A shop pays one price for any used phone without testing the battery, and mostly gets weak batteries.
> 3. Two people trade a sealed box, and neither knows what is inside.

> [!check]- Answer & Why  
> **Only 2.** Owners know their battery life and the shop does not. The single price is most attractive to owners of weak phones. Situation 1 is a fall in supply. Situation 3 has uncertainty, but neither side knows more than the other.

> [!question] 3. Transfer: hiring  
> Firms compete for freelancers but cannot judge skill before hiring. There are equal numbers of three kinds.
>
| Skill | Value of an hour's work to a firm | Freelancer's minimum wage |
| --- | --- | --- |
| High | $30 | $24 |
| Middle | $22 | $16 |
| Low | $14 | $10 |
>
> Where does the wage come to rest? One firm then cuts its offer to $15 to save money. What happens to that firm?

> [!check]- Answer & Why  
> The average of all three is $22, so High leaves. The average of Middle and Low is $18, which keeps both. **The wage rests at $18.**
>
> At $15, Middle leaves, because their minimum is $16. The firm attracts only Low, worth $14, and **loses $1 per hour**. The pay cut changed who applied, not just what the firm paid.

> [!question] 4. Transfer: a price cap  
> Start with Case B, where all four bikes sell at $960. A law now caps the price at $650 to help buyers. Find the new outcome. Are buyers better off on average?

> [!check]- Answer & Why  
> Excellent ($900) and Good ($700) leave. Fair and Poor average $640 to buyers, so **both sell at $640**, even below the cap.
>
> Buyers paid the average value before and still do, so their average gain is zero both times. Half the trades have disappeared, and two would-be purchases of better bikes can no longer happen. The first-order goal was a lower price. The second-order effect was lower quality.

> [!question] 5. Spiral link: gains from trade and market price  
> In Case A, how much in gains from trade is lost compared with Case C? Why doesn't raising the price from $360 to $500 recover some of it?

> [!check]- Answer & Why  
> In Case C, the gains are $180 + 140 + 100 + 60 = 480$ dollars. In Case A, only the Poor bike trades, for a gain of $60. **The lost $420 is deadweight loss**: value that nobody receives.
>
> At $500, the Fair owner would return, but the average value of Fair and Poor is only $480. Buyers would overpay by $20 on average. A higher price does attract more bikes, but here it does not raise their average value enough to justify itself.

### Retention Anchors

**Primitives**

- **Asymmetric information:** one side knows something important that the other cannot see.
- **Adverse selection:** the terms offered attract a worse-than-average mix.
- **Market unraveling:** better items leave in successive waves as the average and the price fall.

**Causal edges**

- Hidden quality → one offer for different items
- One average offer → best owners may leave
- Best owners leave → average value falls → offer falls
- Useful trades disappear → deadweight loss

**Refuted beliefs**

- "Buyers can pay the all-item average." Average only over what that price attracts.
- "Competition fixes it." Competing bids do not reveal hidden quality.
- "Hidden information always destroys a market." Large enough gains or a good enough mix can keep everyone trading.
- "A price cap must help buyers." It can drive away the better items.

**One test to carry forward:** *At this price, who actually shows up, and what are they worth on average?*

## The Insurance Spiral

## The Insurance Spiral

### Advance Organizer

**Where you are:** Chapter 6 of 9, *Hidden Information*. Last time, a seller knew more about a used motorbike than the buyer did. Now the **buyer** knows more than the seller.

**Two refreshers:**

- *Does a Price Rise Pay?* A higher price brings in more money only if buyers fall by a smaller percentage than the price rises.
- *The Used Motorbike Nobody Trusts:* when one side can't see quality, a price based on the average can drive the better-than-average side out.

**Problem solved:** You will be able to work out why an insurance price can climb while membership shrinks, and what a rule change would do about it.

**Four everyday terms:**

- **Insurance:** you pay a fixed amount now so that someone else pays a large bill if bad luck hits.
- **Insurer:** the organisation that sells this promise.
- **Premium:** the price of the insurance, here paid once a year.
- **Claim:** a bill the insurer has to pay.

> [!question] Entry Prediction  
> An insurer covers hospital bills for delivery riders. It sets the price equal to the average yearly bill of **all** riders. Buying is voluntary, and each rider knows their own health and riding risk better than the insurer does.
>
> At year's end, will the insurer most likely (a) break even, (b) make a profit, or (c) lose money? Why?

> [!check]- Answer & Why  
> **(c) Lose money**, if some low-risk riders decide the price is too high for them. The average was calculated over *everyone*, but the bills come only from *those who bought*. If cheaper-than-average riders stay out, the buyers cost more than the price assumed.

---

### Concrete-to-Abstract Model

#### Concrete: 300 riders

A serious crash means a $10,000 hospital bill. There are three kinds of rider. Each rider knows which kind they are, but the insurer cannot tell them apart.

| Group | Riders | Chance of a crash per year | Chance-weighted bill | Most they will pay (willingness to pay) |
| --- | --- | --- | --- | --- |
| Low risk | 100 | 2% | $200 | $500 |
| Medium risk | 100 | 10% | $1,000 | $1,500 |
| High risk | 100 | 30% | $3,000 | $4,000 |

The fourth column is the chance-weighted average you already know. For low risk:

$$
0.02 \times \$10{,}000 + 0.98 \times \$0 = \$200
$$

Why would anyone pay **more** than their average bill? A sudden $10,000 bill can wreck a household, so many people will pay extra to remove that surprise. That gap is a gain from trade: a low-risk rider values the cover at $500, and on average it costs $200 to provide.

#### Representational: the pool

A **risk pool** is the set of people whose premiums go into one pot that pays their claims. With many members, the total bill becomes fairly predictable, even though nobody knows *who* will crash.

The **break-even premium** is the price at which money in equals expected money out. Ignoring office costs:

$$
\text{break-even premium} = \frac{\text{total chance-weighted bills of members}}{\text{number of members}}
$$

The word **members** matters most. It means the people actually in the pool, not the people who could be.

```mermaid
flowchart TD
    A[Insurer sets premium from the current pool average] --> B{Does any group value cover below the premium?}
    B -- No --> S[Pool is stable]
    B -- Yes --> C[That group leaves]
    C --> D[Lower-cost members are gone, so average bill rises]
    D --> E[Old premium now loses money]
    E --> A
```

#### Abstract: the invariant

A premium is **stable** only if it covers the average bill of exactly the people willing to pay it. To test any price:

1. Ask who buys at this price.
2. Average the bills of those buyers.
3. Compare that average with the price.

A **premium spiral** is the loop above: the price rises, lower-risk members quit, average cost rises, and the price has to rise again. It is the market unraveling you have met, driven by adverse selection (the people who most want the deal are the costliest to serve).

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: run the spiral

**Round 1. Price for everyone.**

$$
\frac{\$200 + \$1{,}000 + \$3{,}000}{3} = \$1{,}400
$$

A simple average works here because the groups are the same size. Now check who buys. Low-risk riders value cover at only $500, so they leave. This is the first-order effect of the price.

- Money in: $200 \times \$1{,}400 = \$280{,}000$
- Expected claims: $100 \times \$1{,}000 + 100 \times \$3{,}000 = \$400{,}000$
- Result: **$120,000 loss**

**Round 2. Reprice for who is left.**

$$
\frac{\$1{,}000 + \$3{,}000}{2} = \$2{,}000
$$

No rider became less healthy. The average rose because the cheapest members left. But $2,000 is above the medium group's $1,500, so they leave too.

- Money in: $100 \times \$2{,}000 = \$200{,}000$
- Expected claims: $100 \times \$3{,}000 = \$300{,}000$
- Result: **$100,000 loss**

**Round 3. Reprice again.** Only high-risk riders remain, so the premium is $3,000. They value cover at $4,000, so they stay. Money in equals expected claims, and the spiral stops.

| Round | Premium | Who buys | Members | Result |
| --- | --- | --- | --- | --- |
| 1 | $1,400 | Medium, High | 200 | Loses $120,000 |
| 2 | $2,000 | High | 100 | Loses $100,000 |
| 3 | $3,000 | High | 100 | Breaks even |

**What was destroyed:** low and medium riders wanted cover at prices above what it cost to provide, but did not get it.

$$
100 \times (\$500 - \$200) + 100 \times (\$1{,}500 - \$1{,}000) = \$80{,}000
$$

That $80,000 is deadweight loss: value nobody receives.

#### Misconception repair: "Raising the premium will always cover rising costs"

This treats the buyers as fixed. A price rise changes **who** is buying, so it changes the cost as well as the money coming in.

Look at Round 1 to Round 2. Using the midpoint base:

- Premium change: $600 / 1{,}700 \approx 35\%$ up
- Buyer change: $100 / 150 \approx 67\%$ down

Buyers fell by a larger percentage than the price rose, so demand was elastic here and money in **fell**, from $280,000 to $200,000.

It can be worse. Suppose high-risk riders would pay at most $2,800. Then every price fails: any price low enough to attract someone is below the average bill of those it attracts. **No break-even premium has any buyers, and the market vanishes.**

Competition does not repair this. A rival offering $1,400 faces the same hidden risks and the same exits.

The careful version is this: a price rise covers higher costs **if enough members, including lower-cost ones, still find cover worth buying.**

#### Faded example: your turn

> [!question] Finish the spiral  
> A bicycle-theft insurer pays $1,000 per stolen bike.
>
| Group | Owners | Chance of theft | Most they will pay |
| --- | --- | --- | --- |
| A | 200 | 5% | $80 |
| B | 100 | 20% | $380 |
| C | 100 | 50% | $600 |
>
> **Given:** the chance-weighted bills are $50, $200 and $500. Because group sizes differ, weight by members:
>
> $$
> \frac{200(\$50) + 100(\$200) + 100(\$500)}{400} = \$200
> $$
>
> Group A leaves.
>
> **Your steps:** (1) Find the next break-even premium. (2) Decide who stays. (3) Does the spiral continue? (4) Find the deadweight loss.

> [!check]- Answer & Why
>
> 1. Only B and C remain: $(100 \times \$200 + 100 \times \$500) / 200 = \$350$.
> 2. B will pay up to $380 and C up to $600, so **both stay**.
> 3. **It stops.** The premium covers the average bill of the people willing to pay it.
> 4. Only A is shut out: $200 \times (\$80 - \$50) = \$6{,}000$.
>
> A spiral need not wipe out the whole pool. It ends at the first stable price.

#### Change the rules

**Pooling rules** govern who is in the pool, when they can join or leave, and whether prices may differ between members. A **mandate** is a pooling rule that requires people to join, usually backed by a penalty.

Back to the riders. If all 300 must join, the premium stays at $1,400:

| Group | Gain under the spiral | Gain under an enforced mandate |
| --- | --- | --- |
| Low | $0 (uninsured) | $100 \times (\$500 - \$1{,}400) = -\$90{,}000$ |
| Medium | $0 (uninsured) | $100 \times (\$1{,}500 - \$1{,}400) = \$10{,}000$ |
| High | $100 \times (\$4{,}000 - \$3{,}000) = \$100{,}000$ | $100 \times (\$4{,}000 - \$1{,}400) = \$260{,}000$ |
| **Total** | **$100,000** | **$180,000** |

The mandate recovers the $80,000, but low-risk riders are **worse off**: they pay $1,400 for something they value at $500. A higher total does not mean everyone gains.

| Rule | Likely effect | Catch |
| --- | --- | --- |
| Mandate with a penalty of at least $900 | Low-risk riders join, because paying the penalty is no better than buying | Must be enforced |
| Mandate with a $300 penalty | Low-risk riders pay it and stay out (losing $300 beats losing $900) | The spiral continues |
| Group enrolment (everyone at a workplace is in by default, with no reward for leaving) | Membership depends on the job, not on each person's risk | Weakens if opting out pays |
| Limited sign-up period or waiting period | Harder to join only once trouble is expected | Does not force low-risk people in |
| Premium cap of $1,400, voluntary joining | Low-risk riders still leave, so the insurer loses money and may stop selling | A cheap price helps nobody who cannot get the product |

**How far to trust the model:** spirals have been observed. In a well-known study of Harvard's employee health plans, Cutler and Reber found that the most generous plan lost healthier members and was dropped within a few years. They do not appear in every insurance market. If cautious, low-risk people value cover highly, they may stay.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences: why can the break-even premium rise even though no individual's risk has changed?

> [!check]- Answer & Why  
> The break-even premium is the average expected bill of **current members**. When a higher price pushes out members whose bills are below average, the average of those who remain is higher. The mix of people changed, not any person's risk.

> [!question] 2. A workplace changes its rule  
> A warehouse requires all 200 workers to buy its health plan through pay deductions.
>
| Workers | Chance-weighted bill | Most they will pay |
| --- | --- | --- |
| 120 | $500 | $700 |
| 80 | $2,000 | $2,500 |
>
> Management now lets anyone opt out and keep the premium in their pay.
>
> (a) Find the premium before and after. (b) Who gains and who loses, and what is the net effect? (c) A manager says, "Set it at $2,600 to build a safety cushion." What happens?

> [!check]- Answer & Why  
> **(a)** Before: $(120 \times \$500 + 80 \times \$2{,}000) / 200 = \$1{,}100$. After opting out is allowed, the 120 leave because $1,100 is above $700. The remaining 80 need a premium of **$2,000**, and they stay because they will pay up to $2,500.
>
> **(b)** The 120 go from a gain of $\$700 - \$1{,}100 = -\$400$ each to $0, so together they gain **$48,000**. The 80 pay $900 more each, so they lose **$72,000**. The net effect is **−$24,000**. This equals the lost gains from trade: $120 \times (\$700 - \$500)$.
>
> So the new freedom helps one group, costs the other more, and shrinks the total.
>
> **(c)** $2,600 is above the $2,500 limit, so the remaining 80 leave too. There are no members, no premiums and no cushion.

---

### Retention Anchors

**Core primitives**

- **Risk pool:** the members whose premiums pay one another's claims.
- **Break-even premium:** the average expected bill of actual members, plus any running cost per member.
- **Premium spiral:** higher price → lower-risk members leave → higher average cost → higher price.
- **Pooling rules and mandates:** rules that control entry, exit and pricing within the pool.

**Causal edges**

- Hidden risk → one price for different people → the lowest-risk are the first to find it too expensive.
- Members leave → the *cost mix* changes, not just sales.
- Enforced joining → larger pool and lower premium → some members subsidise others.

**Boundary conditions**

- No spiral starts if every group will pay at least the pool average.
- A spiral stops at a price the remaining members will pay that covers their bills.
- If no such price exists, the market disappears.
- A weak penalty leaves the spiral in place.

**One question to ask about any policy:** *Who joins or leaves because of this, and what does that do to the average cost of those who remain?*

## Moral Hazard: Behavior After the Deal

## Moral Hazard: Behavior After the Deal

### Advance Organizer

**Where this fits:** Chapter 6 is about deals where one side knows something the other does not. This unit moves the missing information from *before* the deal to *after* it.

**The problem it solves:** A contract changes who pays when something goes wrong. That can change how carefully people act, even though the people themselves stay the same.

Two refreshers:

- **Paying for Performance (ch05.it06):** when a boss cannot watch effort directly, the pay rule determines how much of the result the worker gains or loses, and so what the worker does.
- **The Used Motorbike Nobody Trusts (ch06.it01):** when a seller knows a hidden fact about quality, wary buyers lower their offers, good sellers leave, and the market can unravel.

**Working assumptions:** All numbers are invented for teaching. Each insurance contract lasts one year, and its **premium** (the price paid for insurance) exactly covers the insurer's expected payouts, with no office costs or profit.

> [!question] Entry Prediction  
> Rina owns a motorbike worth $1,000. Chaining it properly costs her $30 a year in money and hassle. The yearly chance of theft is 10% without the chain and 4% with it.
>
> An insurer offers to pay the **full** $1,000 if the bike is stolen, and cannot check whether she chains it.
>
> Predict: (1) Will Rina still use the chain? (2) What happens to the premium? (3) Is she cheating anyone?

> [!check]- Answer & Why
>
> 1. **No**, if she weighs only her own costs and benefits. The chain still costs her $30, but now protects her from no money loss.
> 2. It must be **$100** (10\% of $1,000), not $40 (4\% of $1,000), because the insurer has to price the behavior the contract produces.
> 3. **No.** She has told no lie and broken no rule. The contract moved the benefit of her care to someone else.

### Intuition to Formalism

#### Step 1: Rina without insurance

Use marginal reasoning: compare what the chain **adds** in benefit with what it **adds** in cost.

1. The chain lowers the theft chance from 10% to 4%, a drop of 6 percentage points.
2. Rina bears the whole $1,000 loss, so the drop is worth $0.06 \times 1000 = 60$ to her, on average.
3. The chain costs $30.
4. Since $60 exceeds $30, **she chains the bike**.

#### Step 2: Rina with full insurance

1. The theft chance still falls by 6 points if she uses the chain.
2. Her own money loss from theft is now zero, so the benefit to her is $0.06 \times 0 = 0$.
3. The chain still costs $30.
4. Since zero is less than $30, **she skips the chain**.

The bike can still be stolen. The loss has only moved to the insurer, who recovers it through the premium.

#### Step 3: Count what is destroyed

Treat a stolen bike as value lost (stripped and wrecked). Compare the yearly cost on average:

| Situation | Expected theft loss | Cost of care | Total |
| --- | --- | --- | --- |
| Rina chains the bike | $40 | $30 | **$70** |
| Rina does not | $100 | $0 | **$100** |

Full insurance wastes $30 a year on average. A precaution that prevents $60 of loss for $30 of effort goes undone.

#### Step 4: Name what happened

- **Hidden action:** something one side does that affects the other side's costs or gains, and that the other side cannot see or prove. Here, whether Rina chains the bike.
- **Moral hazard:** the change in behavior that happens when a deal shields someone from the results of a hidden action. Here, she stops chaining because the insurer now bears the loss.

The name sounds like an accusation, but the idea is about incentives.

#### Step 5: The general rule

Let $\Delta p$ be how much care lowers the chance of the bad event, $c$ the cost of care, $L$ the full loss, and $L_{own}$ the part of the loss the actor pays.

The actor takes care when:

$$
\Delta p \times L_{own} \geq c
$$

Care is worth taking for everyone combined when:

$$
\Delta p \times L \geq c
$$

Moral hazard causes waste when the second is true but the first is false:

$$
\Delta p \times L_{own} < c \leq \Delta p \times L
$$

This is the gap between the private and social margin again. Part of the benefit of Rina's care now lands on someone else.

```mermaid
flowchart TD
    A["Contract covers more of the loss"] --> B["Actor pays less of it"]
    B --> C["Care is worth less to the actor"]
    C --> D["Care stops if its benefit falls below its cost"]
    D --> E["Bad events become more likely"]
    E --> F["Payouts rise"]
    F --> G["Premium rises for buyers"]
```

### First-Principles Mechanism & Misconceptions

#### Why it happens

Three conditions work together:

1. **The action matters.** It changes the chance or size of a loss.
2. **The action is hidden.** The contract cannot depend on it.
3. **The actor is shielded.** Someone else bears at least part of the result.

The outcome alone does not reveal the action. A chained bike is still stolen 4% of the time, so a theft does not prove that Rina was careless.

#### The market failure

Both sides would gain from this deal: "full coverage for $40, and Rina chains the bike." She would pay $70 in total instead of $100 and face no sudden loss.

But after paying $40, she still does better by skipping the chain. The insurer cannot check, so it cannot safely offer that price. A useful trade is lost.

#### Boundary conditions

- **Care can survive insurance.** If theft also costs Rina weeks without transport, she still bears part of the loss. She may keep chaining if avoiding that trouble is worth enough.
- **Some events cannot be influenced.** If nothing the insured person does changes the chance or size of the loss, there is no moral hazard.
- **More risky behavior needs a response to the contract.** Someone who was never going to take care, with or without insurance, has not changed behavior because of it.

**Evidence:** In the RAND Health Insurance Experiment, run in the United States from the 1970s into the 1980s, people who paid most of their medical bills up to a yearly limit spent roughly 30% less than people with free care. Using more care when it is free is also called moral hazard, even when every visit is honest. Some of that extra care can be valuable, so more use is not automatically waste.

#### Misconception 1: "Moral hazard just means dishonesty"

> [!question] Predict  
> Suppose Rina tells the truth on every form and never files a false claim. Can moral hazard still occur?

> [!check]- Answer & Why  
> **Refute:** Yes. She skips the chain because its money benefit to her has vanished. No lie is needed.
>
> **Repair:** Ask "Who pays for the consequences of this choice, and can they see it?" Faking a theft is fraud, a different act. Moral hazard can happen among entirely honest people.

#### Misconception 2: "Adverse selection and moral hazard are the same"

```mermaid
flowchart LR
    T["Hidden trait<br/>true before the deal"] -->|"affects who buys"| C["Contract signed"]
    C -->|"affects what they do"| H["Hidden action<br/>chosen after the deal"]
    T -.- S["Problem: adverse selection"]
    H -.- M["Problem: moral hazard"]
```

> [!question] Predict  
> A law requires every rider to buy full theft insurance. Which problem does this reduce: careless or high-risk riders being overrepresented among buyers, or riders skipping the chain?

> [!check]- Answer & Why  
> **Refute:** It reduces only the first. With everyone required to buy, low-risk riders cannot leave the risk pool. It does nothing to make chaining worthwhile, and newly covered riders may now stop.
>
> **Repair:** Adverse selection is about **who enters** the deal. Moral hazard is about **what they do once covered**. A fix for one can leave the other untouched or worsen it.

#### Would competition solve it?

> [!question] Predict  
> Ten insurers compete for Rina. None can see the chain. Will one profitably offer full coverage for $40?

> [!check]- Answer & Why  
> No. Its full-coverage buyers would have no money reason to chain, so it would pay $100 on average while collecting $40. Competition can squeeze profit, but it does not reveal hidden actions.

### Deductibles and Monitoring

The insurer has two basic tools: make Rina bear part of the loss, or observe what she does.

#### Worked example: deductibles

A **deductible** is the part of a loss that the insured person pays before insurance pays the rest. With a $600 deductible, a $1,000 theft costs Rina $600 and the insurer $400.

1. Her benefit from chaining becomes $0.06 \times 600 = 36$.
2. Since $36 exceeds the $30 cost, she chains.
3. The theft chance is therefore 4%.
4. The premium is $0.04 \times 400 = 16$.

The smallest deductible that keeps her careful solves $0.06 \times D = 30$, so $D = 500$. At exactly $500 she is indifferent, and we assume she chains.

| Deductible | Chains? | Premium | Her expected theft cost | Chain cost | Expected total |
| --- | --- | --- | --- | --- | --- |
| $0 | No | $100 | $0 | $0 | $100 |
| $300 | No | $70 | $30 | $0 | $100 |
| $600 | Yes | $16 | $24 | $30 | $70 |
| $1,000 (no coverage) | Yes | $0 | $40 | $30 | $70 |

A $300 deductible only shifts money around, because it is too small to change the choice.

Why buy the $600 plan when no insurance has the same average cost? Many people will accept a predictable payment to avoid a large sudden loss. The plan limits Rina's loss after theft to $600, plus what she already paid. The trade-off is **more protection versus a stronger reason to take care**.

#### Worked example: monitoring

**Monitoring** means gathering information about the action so the contract can depend on it.

Suppose a sensor costs $10 a year and reliably records whether the bike was chained. The insurer pays in full only if it was.

1. Without the chain, Rina bears an expected loss of $0.10 \times 1000 = 100$.
2. With the chain, she bears no theft loss and pays $30 for care.
3. She therefore chains.
4. Her total is a $40 premium, plus $10 for the sensor, plus $30 of care: **$80**.

This costs $10 more on average than the $600 deductible, but removes the $600 exposure for a rider who chains. A sensor costing more than $30 would make this plan more expensive than unmonitored full coverage on average, although it would still prevent some thefts.

Real monitoring can be inaccurate, expensive or intrusive. Those costs belong in the comparison.

#### Faded example

> [!question] Your turn  
> A phone screen repair costs $200. Careful handling costs the owner $12 a year in hassle. It lowers the yearly chance of one break from 20% to 10%.
>
> 1. Care prevents an expected loss of $0.10 \times 200 = 20$, so it is worth its $12 cost. (Done for you.)
> 2. Does the owner take care with a $50 deductible?
> 3. What is the smallest deductible that produces care?
> 4. With a $150 deductible, what is the premium?

> [!check]- Answer & Why  
> 2. **No.** The private benefit is $0.10 \times 50 = 5$, below 12.  
> 3. **$120**, from $0.10 \times D = 12$. Below this, the owner keeps too little of the loss to justify the effort.  
> 4. **$5.** The owner takes care, so the break-chance is 10\%, and the insurer pays $200 - 150 = 50$. Thus $0.10 \times 50 = 5$.

### Contrasting Cases

| Case | What is hidden? | When is it determined? | Diagnosis |
| --- | --- | --- | --- |
| An hourly delivery rider uses a company motorbike and hits potholes faster because the firm pays repairs | How carefully they ride | After hiring | **Moral hazard** |
| A borrower receives a loan for a food stall, then puts it into a much riskier venture that the lender cannot observe | Use of the money | After lending | **Moral hazard:** the borrower gets the upside, while the lender shares the downside |
| People who already know they often drop phones are more likely to buy screen insurance | Their existing habit | Before buying | **Adverse selection** |
| A traveller insures against a storm delaying a flight | Nothing they do changes the storm | Not applicable | **Non-example:** no action affecting this risk |
| A landlord under rent control visibly stops repainting | Nothing: the tenant can see the paint | After the cap | **Non-example:** an incentive to cut quality, but no hidden action |

The phone habit shows why timing needs care. A habit that already exists and drives the purchase is selection. A person becoming rougher **because** they are now covered is moral hazard. One market can have both.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why full coverage can reduce care. Give the three required conditions and the actor's decision rule.

> [!check]- Answer & Why  
> The action must affect the loss, be hidden from the other side, and have consequences that the actor is partly shielded from. The actor takes care if $\Delta p \times L_{own} \geq c$. Coverage lowers $L_{own}$, so care can stop being worth its cost to the actor even when it remains worthwhile overall.

> [!question] 2. Discrimination  
> Classify each: (a) a person who already knows their roof leaks buys repair coverage that the insurer cannot inspect for; (b) a covered renter starts leaving windows open during rain, unseen by the insurer; (c) a driver deliberately stages a crash to claim money.

> [!check]- Answer & Why
>
> - **(a) Adverse selection:** the hidden condition existed before the deal and motivated the purchase.
> - **(b) Moral hazard:** coverage weakens the reason to prevent damage through a hidden action.
> - **(c) Fraud:** the driver creates a false claim of an accident. It involves hidden action, but it is deliberate deception, and moral hazard does not require that.

> [!question] 3. Novel transfer: a new pricing policy  
> A scooter rental firm charges renters for damage. A damaging incident costs $200. Careful riding costs $6 per rental in extra time and lowers the chance of damage from 5% to 1%.
>
> The firm introduces an optional "pay nothing for damage" add-on. It cannot observe riding.
>
> Diagnose the riding response, the break-even add-on price, the likely buyers, and a deductible that would restore care.

> [!check]- Answer & Why
>
> - **Before:** care is worth $0.04 \times 200 = 8$ to the renter, above its $6 cost, so they ride carefully.
> - **With the add-on:** the money benefit of care to the renter is zero, so they ride faster. This is moral hazard.
> - **Price:** it must cover at least $0.05 \times 200 = 10$, not the careful rider's 2.
> - **Buyers:** riders who already know they are rough have extra reason to buy. That is adverse selection, and it could push the needed price above $10.
> - **Deductible:** $0.04 \times D \geq 6$, so at least $150, assuming the same numbers apply to the buyers.
> - **Second-order effect:** a higher add-on price can drive away lower-risk renters, raising the average risk of those left and starting a premium spiral.

> [!question] 4. Spiral link: Paying for Performance  
> A delivery firm switches from hourly pay, with all repairs covered, to pay per delivery, with riders paying part of each repair. Which incentive improves, and which new problem could appear?

> [!check]- Answer & Why  
> Paying part of repairs works like a deductible: the rider now gains more from protecting the bike. But pay per delivery also rewards speed, which can work against that incentive and worsen safety. This is **multitasking distortion**: the measured task, deliveries, gets attention at the expense of harder-to-measure care. The net effect on damage depends on which incentive is stronger. The rider also carries more risk and may require higher expected pay to accept the job.

### Retention Anchors

**Primitives**

- **Hidden action:** a consequential choice the other side cannot see or prove.
- **Moral hazard:** protection from consequences changes that hidden behavior.
- **Deductible:** the insured person keeps part of the loss.
- **Monitoring:** the contract gains information about the action.

**Causal edges**

- More coverage → smaller private benefit from care → possibly less care.
- Less care → more expected loss → higher break-even premium.
- Larger deductible → stronger reason for care, but less protection.
- Better monitoring → terms can depend on action, at some cost.

**Refuted**

- "It requires dishonesty." Honest people respond to incentives too.
- "It is adverse selection." Selection concerns who joins; moral hazard concerns what they do afterward.
- "Competition will fix it." Competitors face the same information gap.

**Diagnostic question:** *After the deal, who chooses, who pays, and who can see?*

**Next:** ch06.it04 asks how people can reveal or draw out information that the other side lacks.

## Signals and Screens

## Signals and Screens

### Advance Organizer

In **The Used Motorbike Nobody Trusts**, sellers knew each bike's condition and buyers did not. Buyers offered an average price, owners of good bikes refused it, and the market could unravel. That gap in knowledge is **asymmetric information**.

This unit asks: **can anything someone *does* reveal what they know?** We call the hidden fact a person's **type**, such as owning a sound bike or a faulty one, or being a careful or a risky rider.

| Who moves to reveal the type? | Tool | Example |
| --- | --- | --- |
| The side that **knows** | **Signal** | A seller offers a repair warranty |
| The side that **doesn't know** | **Screen** | An insurer offers a choice of plans |

> [!question] Entry Prediction  
> Buyers will pay $1,000 for a bike they believe is sound and $600 for one they believe is faulty.
>
> - **Seller A** writes: "Excellent condition, I promise!"
> - **Seller B** offers to pay all repairs for 6 months. The average repair bill for this promise is $50 on a sound bike and $300 on a faulty one.
>
> Suppose buyers trust each of these and pay $1,000. Would the owner of a **faulty** bike copy A? Would they copy B? Write down both answers.

> [!check]- Answer & Why  
> **They would copy both.** Copying A costs $0 and gains $400. Copying B costs $300 on average and still gains $400, leaving them $100 ahead.
>
> B's warranty *is* cheaper for sound bikes, but not by enough to keep faulty ones out. Once both kinds offer it, seeing it tells the buyer nothing.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete market

|  | Sound bike | Faulty bike |
| --- | --- | --- |
| Buyer's willingness to pay | $1,000 | $600 |
| Seller's willingness to accept | $850 | $400 |

Half the bikes are sound. A buyer who can't tell them apart pays at most the chance-weighted average:

$$
0.5 \times 1000 + 0.5 \times 600 = 800
$$

Sound-bike owners want $850, so they leave. Only faulty bikes remain, and the price falls toward $600. Trades that would have benefited both sides never happen.

#### Step 2: Worked example, a 12-month warranty

Now a seller can promise to pay repairs for 12 months. The average bill is $100 on a sound bike and $450 on a faulty one.

To isolate the sellers' choice, we hold the two prices fixed: $1,000 with a warranty and $600 without. Assume these already include what the cover is worth to buyers.

**1. Find the reward for sending the signal.**

$$
R = 1000 - 600 = 400
$$

*Why:* a seller compares what the warranty *adds* to the price with what it costs them.

**2. Ask whether the faulty-bike owner would copy.**  
With warranty: $1000 - 450 = 550$. Without: $600$. They **don't** offer it.

*Why:* this is the key test. A signal that the wrong type wants to copy reveals nothing.

**3. Ask whether the sound-bike owner would send it.**  
With warranty: $1000 - 100 = 900$. Without: $600$. They **do** offer it, and 900 beats their $850 minimum, so they sell.

*Why:* a signal nobody is willing to send also reveals nothing.

**4. Check that the buyers' beliefs come true.**  
Warranted bikes are all sound and unwarranted bikes are all faulty. Buyers have no reason to change their minds.

**Result:** both kinds of bike sell. The faulty-bike owner gets $600, above their $400 minimum.

#### Step 3: The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 290" role="img" aria-label="Three warranty lengths compared with a 400 dollar reward. Only the 12-month warranty has the sound-bike cost below the reward and the faulty-bike cost above it.">  
 <title>Warranty cost versus reward (svg_diagram)</title>  
 <rect width="760" height="290" fill="`#ffffff`" />  
 <text x="20" y="24" font-size="15" font-weight="bold" fill="`#111111`">Warranty cost versus reward (svg_diagram)</text>  
 <line x1="430" y1="45" x2="430" y2="245" stroke="`#c0392b`" stroke-width="3" stroke-dasharray="7 5" />  
 <text x="430" y="265" font-size="13" text-anchor="middle" fill="`#c0392b`">Reward = $400</text>  
 <text x="20" y="80" font-size="13" fill="`#111111`">6 months</text>  
 <line x1="185" y1="75" x2="360" y2="75" stroke="`#777777`" stroke-width="2" />  
 <circle cx="185" cy="75" r="7" fill="`#1f6fb2`" />  
 <rect x="353" y="68" width="14" height="14" fill="`#ffffff`" stroke="`#d35400`" stroke-width="3" />  
 <text x="185" y="99" font-size="12" text-anchor="middle" fill="`#111111`">$50</text>  
 <text x="360" y="99" font-size="12" text-anchor="middle" fill="`#111111`">$300</text>  
 <text x="560" y="80" font-size="13" fill="`#111111`">Both send: pooling</text>  
 <text x="20" y="145" font-size="13" font-weight="bold" fill="`#111111`">12 months</text>  
 <line x1="220" y1="140" x2="465" y2="140" stroke="`#777777`" stroke-width="2" />  
 <circle cx="220" cy="140" r="7" fill="`#1f6fb2`" />  
 <rect x="458" y="133" width="14" height="14" fill="`#ffffff`" stroke="`#d35400`" stroke-width="3" />  
 <text x="220" y="164" font-size="12" text-anchor="middle" fill="`#111111`">$100</text>  
 <text x="465" y="164" font-size="12" text-anchor="middle" fill="`#111111`">$450</text>  
 <text x="560" y="145" font-size="13" font-weight="bold" fill="`#111111`">One sends: separating</text>  
 <text x="20" y="210" font-size="13" fill="`#111111`">24 months</text>  
 <line x1="465" y1="205" x2="710" y2="205" stroke="`#777777`" stroke-width="2" />  
 <circle cx="465" cy="205" r="7" fill="`#1f6fb2`" />  
 <rect x="703" y="198" width="14" height="14" fill="`#ffffff`" stroke="`#d35400`" stroke-width="3" />  
 <text x="465" y="229" font-size="12" text-anchor="middle" fill="`#111111`">$450</text>  
 <text x="710" y="229" font-size="12" text-anchor="middle" fill="`#111111`">$800</text>  
 <text x="560" y="182" font-size="13" fill="`#111111`">Neither sends: pooling</text>  
 <circle cx="28" cy="265" r="7" fill="`#1f6fb2`" />  
 <text x="42" y="270" font-size="12" fill="`#111111`">Sound-bike cost</text>  
 <rect x="161" y="258" width="14" height="14" fill="`#ffffff`" stroke="`#d35400`" stroke-width="3" />  
 <text x="182" y="270" font-size="12" fill="`#111111`">Faulty-bike cost</text>  
</svg>

#### Step 4: The abstract rule

A **costly signal** is a visible action whose cost depends on the sender's hidden type.

- A **separating** outcome means different types choose differently, so the choice reveals the type.
- A **pooling** outcome means all types choose the same thing (including nothing), so the choice reveals nothing.

When both types earn the same reward $R$, a signal separates them if:

$$
c_{\text{good}} < R < c_{\text{bad}}
$$

Being cheaper for the good type is **necessary but not sufficient**. The reward must fall *between* the two costs. The good type must also still prefer trading to walking away.

---

### First-Principles Mechanism & Misconceptions

#### Why cost does the work

A buyer cannot see inside the seller's head, but can reason: "Only someone expecting small repair bills would make this promise." The warranty informs because lying with it loses money.

```mermaid
flowchart TD
    A[Visible action or menu option] --> B{Would the bad type gain by copying?}
    B -- Yes --> P[Pooling: action reveals nothing]
    B -- No --> C{Would the good type gain by choosing it?}
    C -- No --> Q[Pooling: nobody uses it]
    C -- Yes --> S[Separating: choice reveals type]
    P --> U[Adverse selection can return]
    Q --> U
```

#### Misconception: "Any claim of quality tells buyers something"

> [!question] Predict  
> Every listing now says "Runs perfectly. 100% honest seller." Should a buyer raise their offer, even slightly?

> [!check]- Answer & Why  
> **Refute:** No. The sentence costs the same, nothing, for sound and faulty bikes, so both post it. A bike with the claim is no more likely to be sound than any bike.
>
> **Repair:** don't ask "Does this *sound* reassuring?" Ask "**What would it cost a bad type to say or do this, compared with what they gain?**"

A second trap is "expensive means believable." A $150 "Trusted Seller" badge sold to anyone costs both types the same. If it raises the price by $400, both buy it. If it raises the price by $100, neither does. With equal costs and equal rewards, both types face the same choice.

#### Boundary conditions

- **The promise must be enforceable.** A warranty from a seller who will vanish tomorrow costs nothing to offer.
- **The reward can change.** If the price gap rose to $500, the faulty-bike owner would copy the 12-month warranty, because $500 exceeds $450.
- **Fixing one problem can open another.** A covered buyer may ride carelessly. That is **moral hazard**, a hidden action taken after the deal, so warranties often exclude misuse.
- **Signal costs differ in kind.** A repair payment moves money from seller to buyer (a transfer). Effort spent only to prove something, with no other use, is value destroyed.

---

### Screening: When the Uninformed Side Moves

In **Same Product, Different Prices**, a seller offered a **self-selection menu** so buyers would reveal how much they were willing to pay. A **screening menu** uses the same move to reveal a hidden type. Here the type also changes *what it costs to serve the customer*.

#### Worked example: insurance for delivery riders

A rider may face a $1,000 repair loss. A risky rider has a 0.4 chance of it and a careful rider 0.1. A single insurer cannot tell them apart.

One full-cover plan priced for an even mix would need about $250. Careful riders value full cover at only $150, so they leave. The premium must then rise to at least $400: a **premium spiral**.

So the insurer offers two plans:

|  | Full cover ($420) | Small cover ($25) |
| --- | --- | --- |
| Pays out after a loss | $1,000 | $200 |
| Risky rider values it at | $500 | $100 |
| **Risky rider's surplus** | **$80** ✔ | $75 |
| Careful rider values it at | $150 | $30 |
| **Careful rider's surplus** | −$270 | **$5** ✔ |
| Insurer's average profit from the chooser | $420 - 400 = 20$ | $25 - 20 = 5$ |

Surplus here is willingness to pay minus premium. Each rider picks the larger one.

1. **Risky riders take full cover**, because $80 beats $75.
2. **Careful riders take small cover**, because $5 beats a loss.
3. **The choice reveals the type**, so the menu separates.

**The hidden price of sorting:** full cover is worth $150 to a careful rider and costs $100 on average to provide, a $50 gain from trade. Small cover creates only $30 - 20 = 10$. The other $40 is lost. The careful rider gets a weaker product so that the risky rider won't want it.

> [!question] Faded example: you finish it  
> To attract customers, the insurer cuts the small plan to $10.
>
> 1. What is each rider's surplus from the small plan?
> 2. Which plan does each choose?
> 3. Is the outcome separating or pooling, and what happens to profit?

> [!check]- Answer & Why
>
> 1. Risky: $100 - 10 = 90$. Careful: $30 - 10 = 20$.
> 2. Both choose small cover, since the risky rider's $90 now beats $80 from full cover.
> 3. **Pooling.** The insurer loses $80 - 10 = 70$ per risky rider and $20 - 10 = 10$ per careful rider.
>
> The bargain plan became attractive to the type it was meant to repel. Here the price must be above $20 to keep risky riders out and no more than $30 to keep careful riders in.

---

### Contrasting Cases

| Case | Who moves | What differs by type | Outcome |
| --- | --- | --- | --- |
| 12-month warranty | Seller (knows) | Expected repair bill | Separates |
| Hard training course | Job applicant (knows) | Time and effort to pass | Can separate |
| Insurance menu | Insurer (doesn't know) | Value of extra cover | Separates |
| "I'm a hard worker" | Job applicant | Nothing | **Non-example:** pools |
| Open-to-all paid badge | Seller | Nothing, with equal rewards | **Non-example:** pools |

**The course in numbers:** passing raises total pay by $3,000. It costs a quick learner $1,000 in time and effort and a struggling learner $5,000. Since $1000 < 3000 < 5000$, only quick learners take it.

This works *even if the course teaches nothing useful for the job*. Then it sorts people without making them more productive. Real education can both build skills and signal, and how much it does of each is debated.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why can a warranty reveal quality when a promise in words cannot? State the full condition for separation.

> [!check]- Answer & Why  
> A warranty costs more to offer on a faulty bike, while empty words cost nothing on any bike. Separation needs $c_{\text{good}} < R < c_{\text{bad}}$, with the good type still willing to trade. A cost difference alone is not enough if both costs lie below, or both above, the reward.

> [!question] 2. Discrimination  
> Being believed sound raises a price by $400. Which of these separate?
>
> - (a) A free message saying "battery like new"
> - (b) A money-back promise costing $40 on average for sound items and $520 for faulty ones
> - (c) A $150 listing fee that every seller can pay
> - (d) A one-year guarantee from a seller leaving the country tomorrow

> [!check]- Answer & Why  
> **Only (b)**, because $40 < 400 < 520$.
>
> - (a) is free for both types.
> - (c) costs money but the same for both, and both gain by paying.
> - (d) looks like (b), but a promise that will never be honored costs nothing to make.

> [!question] 3. Novel transfer: platform labor  
> A delivery platform offers riders a choice:
>
> - **A:** $500 a month, flat
> - **B:** $450 plus $150 if there are no late deliveries
>
> Reliable riders earn the bonus with chance 0.8 and unreliable riders with chance 0.2. Each picks the higher average pay.
>
> (i) Does the menu separate them?  
> (ii) The platform changes routing so lateness depends only on traffic, giving everyone a 0.5 chance. What happens?

> [!check]- Answer & Why  
> (i) **Yes.** B averages $450 + 0.8 \times 150 = 570$ for reliable riders, who choose it. It averages $450 + 0.2 \times 150 = 480$ for unreliable riders, who choose A.
>
> (ii) B now averages $525 for everyone, so **all choose B: pooling**. The bonus no longer depends on the hidden type, so choosing it reveals nothing.
>
> A second-order effect to watch: an on-time bonus can also encourage unsafe riding, especially when riders can speed to protect it.

> [!question] 4. Novel transfer: regulation  
> A law forces **every** bike seller to give the 12-month warranty (cost $100 sound, $450 faulty). Buyers pay $900 for a warranted bike that could equally be either type. Sellers' minimums are still $850 and $400. What happens?

> [!check]- Answer & Why  
> The warranty stops being a signal, because no one can choose whether to offer it.
>
> Sound-bike owners net $900 - 100 = 800 < 850$ and **leave**. Faulty-bike owners net $900 - 450 = 450 > 400$ and stay. Buyers who notice will lower their offers.
>
> The rule gives buyers repair cover but removes their way of telling bikes apart. **Adverse selection** returns, and competition among sellers does not repair it by itself.

> [!question] 5. Spiral link  
> A student discount and the rider insurance plans both let customers sort themselves. What is the main difference in what gets revealed, and why does it matter to the seller?

> [!check]- Answer & Why  
> A student discount sorts mainly by **price sensitivity or willingness to pay**. The cost of serving a student is usually about the same as for anyone else.
>
> The insurance menu sorts by **risk**, which changes the insurer's cost. A wrong choice by a risky rider doesn't just lose some markup. It can turn a sale into a loss, as in the Used Motorbike unit's adverse selection.

---

### Retention Anchors

**Primitives**

- **Costly signal:** the informed side acts, and the cost depends on its type.
- **Screening menu:** the uninformed side designs options so types choose differently.
- **Separating / pooling:** choices reveal type / choices reveal nothing.

**Causal edges**

- Bad type gains by copying → pooling → adverse selection can return.
- Reward between the two costs → separating → good-type trades can resume.
- Screening works by making one option unattractive to one type → the other type may get a worse product.
- Changing prices or rules → changes who wants to copy → can destroy separation.

**Refuted**

- ✘ "Any quality claim informs." A claim that is free to fake does not.
- ✘ "If it's expensive, it's credible." The cost or reward must differ by type.
- ✘ "Cheaper for good types is enough." The reward must deter bad types and still attract good ones.
- ✘ "Competition will sort out hidden information." It can unravel unless some workable remedy reveals or offsets what is hidden.

**One test to carry forward:** *Who knows, who moves, what does copying cost, and what does copying gain?*

## Ratings, Reputation, and Certification

## Ratings, Reputation, and Certification

### Advance Organizer

**Where you are:** this is the last unit on hidden information, where one side of a deal knows something important that the other side cannot see.

**What you already have:**

- **The insurance spiral:** when buyers know their own risk and the insurer does not, a higher premium can drive out low-risk buyers and push the premium higher still.
- **Moral hazard:** once a deal is made, people may take less care if the other side cannot see what they do.
- **Signals and screens:** the informed side can send a costly signal, or the uninformed side can offer choices that lead people to reveal their type.

**The problem this unit solves:** the used-motorbike buyer could not tell a good bike from a lemon (a bike with hidden faults). Sellers, buyers, and outsiders invent fixes. You need to choose the fix that fits the gap, then predict how someone will exploit it.

> [!question] Entry Prediction  
> Two stalls sell refurbished phone batteries. One serves tourists who never return. The other serves neighbors who come back and talk to each other.
>
> 1. Which stall is more likely to sell a weak battery as a good one, and why?
> 2. If an app adds star ratings for both stalls, does the problem disappear?
>
> Write down your answers before opening the next block.

> [!check]- Answer & Why
>
> 1. **The tourist stall**, other things equal. Cheating a neighbor risks many later sales. Cheating a tourist risks almost none.
> 2. **No.** Ratings help tourists learn from strangers, which raises the cost of cheating. But a battery that fails after six months may never show up in a rating written on day one, and ratings can be faked.

---

### Concrete-to-Abstract Model

#### Fix 1: Reputation from repeat dealing

A dealer has a lemon. She can describe it honestly, or pass it off as good and pocket an extra $400.

If she cheats and is found out, she loses future customers. **Reputation** is what people expect from you based on how you dealt before. It disciplines a seller when bad behavior today costs sales tomorrow.

Four quantities decide it:

| Symbol | Meaning |
| --- | --- |
| $G$ | one-time gain from cheating |
| $p$ | chance the cheating is discovered and passed on |
| $m$ | profit on each future honest sale |
| $n$ | number of future sales lost if word gets out |

Honesty pays when the chance-weighted loss exceeds the gain:

$$
p \times m \times n > G
$$

This simple version treats a dollar earned later like a dollar today. If later money matters less to the seller, reputation is weaker than the formula suggests.

Reputation therefore fails when discovery is unlikely (low $p$), margins are thin (low $m$), the seller is leaving (low $n$), or she can cheaply reopen under a new name and recover the "lost" sales.

**Online ratings** are reputation carried between strangers. They can raise $p$, but only if raters notice the problem and report it truthfully.

#### Fix 2: Third-party certification

A private owner selling her only bike has no future sales to protect. **Third-party certification** means someone other than buyer or seller checks the product and vouches for a stated standard, for example a mechanic's inspection sticker.

A certificate is narrower than it looks. In the picture below, the engine and brakes were checked. The frame and battery were not. The result describes inspection day only, and says nothing about later care.

<!-- tapestry-visual:start id=ch06.it05.v1 -->
![A used motorbike with engine and brakes marked as checked, frame and battery marked as unchecked, a single inspection date, and later use marked as unseen.](Attachments/ch06_it05_v1.jpg)
*A certificate informs buyers only about what was tested, when it was tested.*
<!-- tapestry-visual:end id=ch06.it05.v1 -->

#### Fix 3 is really a warning: gaming the fix

**Gaming the fix** means improving the *mark* of quality without improving the quality the mark is supposed to reveal. Buying fake reviews and polishing only the parts an inspector looks at are examples.

```mermaid
flowchart TD
    A["Buyer cannot see something that matters"] --> B{"Will buyers find out later and tell others?"}
    B -->|"Yes"| C{"Does the seller need future business?"}
    B -->|"No"| D["Direct check: certification or audit"]
    C -->|"Yes"| E["Reputation and ratings"]
    C -->|"No"| D
    E --> F["Attack: fake, filter, or reset the record"]
    D --> G["Attack: target the test or sway the checker"]
    F --> H{"Does the mark still track the truth?"}
    G --> H
    H -->|"No"| I["Redesign or add a second safeguard"]
    I --> A
```

The diagram is a first pass, not a law. Real markets often combine fixes, such as a certificate plus a refund warranty.

**The invariant:** a mark of quality stays informative only while getting the mark *without* the quality is harder or costlier than it is worth. This is the logic of costly signals from the previous unit.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the motorbike market

**Setup (assumed numbers).** Half the bikes are good and half are lemons. Buyers value a good bike at $1,000 and a lemon at $600. Good-bike owners will not sell below $850. Competing buyers pay the average value of whatever mix they expect.

**Step 1. Name the gap.** Quality already exists and the buyer cannot see it. Without a fix, buyers offer the chance-weighted average:

$$
0.5 \times 1000 + 0.5 \times 600 = 800
$$

Since $800 is below $850, good-bike owners leave. *Why it matters:* this is the unraveling you saw in the used-motorbike unit.

**Step 2. Test reputation for a dealer.** Let $G = 400$, $p = 0.5$, $m = 80$, $n = 20$:

$$
0.5 \times 80 \times 20 = 800 > 400
$$

She stays honest. If she plans to close soon and $n = 4$, the expected loss is only $160, so she cheats. *Why:* the same person behaves differently because the future at stake has changed.

**Step 3. Match a fix to the one-time seller.** Her $n$ is zero, so use an inspection costing $50. Suppose first that it is accurate. A certified good bike sells for $1,000, and the owner keeps $950. That beats $850, so good bikes return. Lemons would fail, so their owners do not pay.

**Step 4. Predict the attack.** Sellers choose the inspector, and one inspector passes anything for $50. Follow the chain:

| Stage | What happens | Why |
| --- | --- | --- |
| 1 | Lemon owners buy passes | A certified price beats $600 by more than the fee |
| 2 | Certified price falls to $800 once buyers learn the mix | The sticker now covers both types |
| 3 | Good owners leave | They net $800 - 50 = 750$, below $850 |
| 4 | Certified price falls to $600 | Only lemons remain |
| 5 | Buying the sticker stops | Netting $550 is worse than selling uncertified for $600 |

**Step 5. Repair, and price the repair.** Options include random re-inspections, refunds paid by the inspector for false passes, or letting the buyer choose the inspector. Each can raise costs. In this example, a good owner stays only if $1000 - \text{fee} \geq 850$, so the fee cannot exceed $150. A perfectly accurate test costing $200 would still fail to bring good bikes back.

#### Faded practice: the delivery rider

A delivery app sends fewer orders to riders with low ratings. Rushing saves a rider $2 of time on an order but may spill the food. A bad rating costs the rider $15 in lost future earnings. A rushed order draws a bad rating with probability 0.1.

- **Step 1, the gap (done):** care is a hidden action taken after the order is accepted. This is moral hazard.
- **Step 2, the fix (done):** ratings tie today's care to tomorrow's orders.

> [!question] Complete Steps 3 to 5  
> 3. Does the rider rush? What chance of a bad rating would make careful delivery just as good as rushing?  
> 4. Give one way riders could protect their rating without delivering more carefully.  
> 5. The app raises the rating cutoff sharply. Name one likely second-order effect.

> [!check]- Answer & Why  
> 3. **Yes, the rider rushes** if she cares only about the average money result. The expected loss is $0.1 \times 15 = 1.50$, less than the $2 gain. Break-even is $p \times 15 = 2$, so $p = 2/15$, about 0.13.  
> 4. Pressing customers for five stars, swapping favorable ratings with friends, or avoiding customers or areas known to rate harshly. Each raises the score without protecting the food.  
> 5. Riders may refuse hard orders (stairs, rain, spill-prone food) because one bad score now threatens their income. Ratings also punish riders for faults they did not cause, such as a restaurant packing badly. The score then measures luck as well as care.

#### Misconception repair: "Online ratings eliminate information asymmetry"

**Asymmetric information** remains whenever one side still knows more. Ratings can shrink the gap, but they leave holes.

Consider fake reviews. A shop has 40 genuine reviews averaging 3.5 stars and adds 60 fake five-star reviews:

$$
\frac{40 \times 3.5 + 60 \times 5}{100} = 4.4
$$

The buyer sees 4.4, although every genuine experience averaged 3.5.

| Hole in the rating | Example |
| --- | --- |
| Buyers cannot judge, even afterward | Was that replaced motorbike part really broken? |
| Harm arrives after the review | A battery fails months later |
| Only some customers post | Mostly delighted or angry ones |
| Raters hold back | They fear an awkward reply or a bad rating in return |
| No history exists | A new honest seller looks risky |
| History can be discarded | A bad seller opens a new account |

Adding more sellers does not close these holes by itself. Competition helps buyers who can tell offers apart. If they cannot, a careful seller may lose to a cheaper one who only looks careful.

**What research has found:**

- Posted restaurant hygiene grades in Los Angeles were followed by better inspection scores and fewer hospitalizations for food-borne illness (Jin and Leslie, 2003). Disclosure can work.
- Comparisons of hotel review sites found patterns consistent with fake reviewing where anyone could post (Mayzlin, Dover, and Chevalier, 2014).
- Published report cards for heart surgery led providers to favor healthier patients, with worse results for sicker ones (Dranove and coauthors, 2003). A measure can change *whom* a seller serves, not just how well.

---

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> A repair shop has behaved honestly for years. The owner announces privately to her family that she will close next month. Customers cannot easily tell whether replacement parts are new. Why might her behavior change even though her rating is still excellent? What fix would fit now?

> [!check]- Answer & Why  
> Her rating records the **past**, but honesty was supported by the **future** sales she could lose. With closure near, $n$ is small, so $p \times m \times n$ may fall below the gain from cheating. Customers who do not know she is leaving still trust the old record.
>
> A fit: check the parts directly, such as sealed parts with verifiable serial numbers or an independent inspection. A shop warranty is weak here unless someone will still honor it after she closes. Possible attacks include copied seals or swapping parts after inspection.

> [!question] B. Transfer to a new policy  
> A government pays job-training centers a bonus and grants a "certified quality" label if at least 80% of graduates find work within three months.
>
> 1. What information gap is the label meant to close?
> 2. Predict two ways a center could earn it without teaching better.
> 3. Propose one repair and identify its cost or weakness.

> [!check]- Answer & Why
>
> 1. Applicants and the government cannot easily see **how much a center improves a person's job prospects**.
> 2. A center could admit only applicants who would likely find work anyway, push graduates into very short jobs that count at the three-month check, or discourage weak students from finishing so they are not counted. These raise the measured rate without raising skill.
> 3. One repair is to compare each graduate's outcome with outcomes for similar applicants, count everyone who enrolled, and check employment again later. This costs more, takes longer, and "similar" applicants may still differ in motivation or other traits nobody recorded. Centers may then target whatever the new formula misses.
>
> **Why this matters:** an 80% employment rate is not the same as the training's effect. Some graduates would have found jobs without it.

---

### Retention Anchors

**Core ideas**

- **Reputation from repeat dealing:** future business at risk can discourage cheating today.
- **Third-party certification:** an outsider vouches for a specific standard at a specific time.
- **Gaming the fix:** the mark improves while the hidden quality does not.

**Causal chains**

- More likely discovery, fatter future margins, or more future sales → stronger reputation pressure.
- Cheap-to-fake mark → low-quality sellers obtain it → buyers trust it less → good sellers may leave.

**Boundaries to check**

- Is the seller staying, and can she shed a bad record?
- Can buyers ever discover the fault?
- Who chooses and pays the checker?
- What is left unmeasured, and who gets turned away to protect the score?
- Does the fix cost more than the trade it rescues?

**Five-step diagnosis:** name the gap → match the fix → check the incentive → predict the attack → price the repair.

## Chapter 6 Synthesis: Hidden Information

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    H["Hidden information:<br/>one side cannot see something that matters"]
    H --> T["Hidden TYPE<br/>quality or risk already there"]
    H --> A["Hidden ACTION<br/>choice made after the deal"]

    T --> P["One price or premium<br/>for different types"]
    P --> S["Adverse selection:<br/>good items or low-risk people leave"]
    S --> W["Average worsens,<br/>price moves against those left"]
    W -->|"may repeat"| S
    W --> D["Useful trades can disappear<br/>(deadweight loss)"]

    A --> M["Moral hazard:<br/>protection weakens care"]
    M --> L["More expected loss,<br/>higher break-even premium"]
    L -.->|"can push low-risk out"| S

    SG["Signal: informed side acts"] -.->|"can reveal"| T
    SC["Screen: uninformed side<br/>offers a menu"] -.->|"can reveal"| T
    CE["Certification:<br/>outsider checks"] -.->|"can reveal"| T
    RE["Reputation:<br/>future business at risk"] -.->|"informs buyers"| T
    RE -.->|"disciplines"| A
    MA["Mandate or pooling rule"] -.->|"limits exit"| S
    DM["Deductible or monitoring"] -.->|"restores care"| M

    SG --> X["Test every fix:<br/>can it be faked, who is shut out,<br/>what does it cost?"]
    SC --> X
    CE --> X
    RE --> X
    MA --> X
    DM --> X
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode to watch |
| --- | --- | --- | --- |
| **A: Adverse selection** vs **B: Moral hazard** | The question is *who joins or stays* | The question is *what they do after the deal* | A costly pool can show both, so a higher average bill alone does not tell you which |
| **A: Market unraveling** vs **B: Premium spiral** | Sellers know quality, so the price buyers offer falls and better items leave | Buyers of insurance know their risk, so the premium rises and lower-risk members leave | Assuming either must run to total collapse. It can stop at a price that still works |
| **A: Signal** vs **B: Screen** | The side that *knows* takes a costly action | The side that *does not know* designs choices | A signal fails if copying pays. A screen may give one type a worse deal |
| **A: Separating** vs **B: Pooling** | Different types choose differently, so choice reveals type | Different types choose the same, so choice reveals nothing | Calling something a signal just because it is expensive |
| **A: Reputation** vs **B: Certification** | Repeat business and discoverable faults give the seller something to lose | Buyers need assurance before they can learn from experience | Sellers reset bad records, or the checker wants to please whoever pays |
| **A: Mandate** vs **B: Deductible** | The problem is low-risk people leaving | The problem is insured people taking less care | A mandate does not create care. A deductible can also serve as a screen, so ask what job it is doing |

### Interleaved Practice Set

> [!question] 1. The phone-cover plan  
> An insurer sells one phone repair plan. There are 100 careful owners (expected yearly repair bill $20, will pay at most $30) and 100 clumsy owners (expected bill $100, will pay at most $120). There are no running costs.
>
> a) The insurer charges the average bill of everyone. What happens?
>
> b) Once insured, clumsy owners stop using phone cases, and their expected bill rises to $130. Their maximum payment stays $120. What happens now?
>
> c) With a $40 deductible, they keep using cases. The insurer's expected bill is $80 per member, and they will pay at most $90 for this thinner plan. Does the market work?

> [!check]- Answer & Why  
> a) The average is (20 + 100) / 2 = **$60**. Careful owners leave because $60 is more than $30. The premium rises to **$100**, which clumsy owners will pay. The spiral stops there. This is **adverse selection**. Careful owners' trades were worth making ($30 value against $20 cost), so $10 × 100 = **$1,000** of gains is lost.
>
> b) The break-even premium becomes $130, above the $120 maximum. **The market disappears.** The new problem is **moral hazard**: the same members behave differently after buying.
>
> c) Yes. A premium from $80 to $90 covers costs and attracts buyers. Members give up some protection, but keeping part of the loss restores a reason to take care.

> [!question] 2. The warranty that stopped talking  
> Buyers pay $80 more for a used laptop with a warranty. Offering it costs a seller of good laptops $30 and a seller of bad laptops $120.
>
> a) Does the warranty reveal quality?
>
> b) Sellers discover they can close their accounts, reopen under new names and dodge most claims. The bad seller's cost falls to $40. What changes?

> [!check]- Answer & Why  
> a) Yes. The $80 reward is above the good seller's $30 cost and below the bad seller's $120 cost. Good sellers offer it and bad sellers do not: **separating**.
>
> b) Bad sellers now gain $80 − $40 = $40 by copying. Both types offer the warranty: **pooling**. Buyers who learn this will discount it, and good sellers may leave. A signal that depends on future penalties fails when the seller can walk away from them.

> [!question] 3. Name the gap, then the tool  
> For each case, say what is hidden and what tool is at work or needed.
>
> a) A courier on a flat day rate may or may not handle parcels carefully.
>
> b) A lender offers a low rate if you pledge your motorbike, or a higher rate with nothing pledged.
>
> c) A welder spends months of evenings preparing for a hard trade exam to show employers her skill.
>
> d) A health plan attracts many people who already expect large bills.

> [!check]- Answer & Why  
> a) **Hidden action**, so moral hazard. Use some monitoring, or make pay depend partly on damage. Charging for damage also puts bad-luck risk on the courier.
>
> b) **Hidden type** (repayment risk), tackled by a **screen**. The lender designs the menu. It works only if safer and riskier borrowers choose differently, and safe borrowers with nothing to pledge may get worse terms.
>
> c) **Hidden type**, tackled by a **signal** carried by a **certificate**. She takes the costly action and an outsider vouches for the result. It separates only if copying costs less-skilled welders more than it gains them.
>
> d) **Hidden type** (risk), so adverse selection. The key fact is who joins, not a change in behaviour afterwards.

> [!question] 4. The 95% pass rate  
> A tutoring centre advertises that 95% of its students pass. It turns away weak applicants and drills only past exam questions. What does the number tell parents, and how would you improve it?

> [!check]- Answer & Why  
> It tells them that *admitted* students often pass. It does not show how much the centre helped. Two ways to game it are visible: **choosing students** likely to pass anyway, and **narrowing teaching** to what is measured.
>
> A better report shows improvement from a starting test, together with the number of applicants refused and students who dropped out. It costs more to collect and can still be gamed, for example by encouraging low scores on the starting test. An independent tester would reduce that risk, at a further cost.

### Novel Transfer Challenge

> [!question] The rooftop solar puzzle  
> Homeowners cannot tell careful solar installers from sloppy ones, and faults take years to appear.
>
|  | Careful firm | Sloppy firm |
| --- | --- | --- |
| Cost of doing a job | $5,000 | $3,000 |
| Value of the job to a homeowner | $6,000 | $3,500 |
>
> Half the firms are of each kind.
>
> a) With no information, buyers will pay at most the average value. Who stays?
>
> b) A platform proposes star ratings collected one week after installation. Would this help?
>
> c) Suppose warranted jobs sell for $5,500 and unwarranted jobs for $3,300. A warranty is expected to cost careful firms $200 and sloppy firms $2,000. Does it separate them?
>
> d) A stronger warranty, backed by a deposit held by a third party, costs careful firms $300 and sloppy firms $2,600, including all costs of the deposit. Does this work, and is it worth it?

> [!check]- Answer & Why  
> a) The average value is (6,000 + 3,500) / 2 = **$4,750**, below the careful firm's $5,000 cost. Careful firms leave. Buyers then expect sloppy work and pay at most $3,500. Each careful job that does not happen loses $1,000 of possible gain.
>
> b) Very little. The faults are not yet visible, so the rating may reward politeness and tidy panels. Reputation needs faults to be discovered and a seller who still has future business to lose.
>
> c) **No.** A sloppy firm earns 5,500 − 3,000 − 2,000 = **$500** by copying, compared with 3,300 − 3,000 = $300 without the warranty. The extra revenue of $2,200 exceeds its $2,000 warranty cost.
>
> d) **Yes, under these numbers.** A sloppy firm would earn 5,500 − 3,000 − 2,600 = **−$100** by copying, so it stays unwarranted and earns $300. A careful firm earns 5,500 − 5,000 − 300 = **$200**, so it returns. The $300 warranty cost is less than the $1,000 gain rescued per careful job. The deposit matters because closing the firm no longer erases the promise.
>
> Two checks remain. Who decides whether a fault is covered? Can small careful firms afford the deposit? Also, if care is a choice rather than a fixed type, a warranty can reduce **moral hazard** too, because cutting corners now costs the installer.


# Strategic Choice: Games and Auctions

## Two Stalls, One Street

## Two Stalls, One Street

### Advance Organizer

You have studied decisions where you could treat your surroundings as given. This chapter drops that comfort.

| Setting | What your decision has to track |
| --- | --- |
| One stall among hundreds | The going market price, which you barely affect |
| The only stall in town | Your customers' willingness to pay |
| **Two stalls side by side** | **Your customers and what the other stall does, while it watches you** |

The problem to solve: you cannot work out whether a price cut pays until you know what your rival charges, and your cut may change what your rival wants to charge.

**Refresher:** In *One More Trip: Deciding at the Margin*, you compared what a change brings in with what it costs. Here you will make that comparison using a table, read by row and column.

> [!question] Entry Prediction  
> Ana and Ben run neighbouring juice stalls. Both charge $6 a cup, and each sells 50 cups a day. A cup costs $2 to make, so each keeps $4 per cup, or $200 a day.
>
> Ana is thinking of charging $4. **If Ben stays at $6**, she would sell 110 cups.
>
> What will Ana earn per day after cutting?  
> (a) $220 (b) More than $220 (c) We cannot tell yet
>
> Commit to an answer before reading on.

> [!check]- Answer & Why  
> **(c).** The $220 figure (110 cups × $2 kept) is true only if Ben does nothing. Ben loses most of his customers when Ana cuts, so he has a reason to act. You need to know what is best for *him* before you can say what Ana ends up with. If you chose (a), you held your rival still. This unit shows how to check that.

### Intuition to Formalism

#### The concrete story

Ana and Ben each choose one of two prices, $6 or $4. Assume each cares only about today's profit, meaning the amount kept per cup times the cups sold.

Ana has loyal regulars. Ben has fewer, so he suffers badly if he is the expensive stall.

| Ana charges | Ben charges | Ana: cups, profit | Ben: cups, profit |
| --- | --- | --- | --- |
| $6 | $6 | 50 cups, $200 | 50 cups, $200 |
| $6 | $4 | 35 cups, $140 | 80 cups, $160 |
| $4 | $6 | 110 cups, $220 | 15 cups, $60 |
| $4 | $4 | 60 cups, $120 | 70 cups, $140 |

Notice that knowing Ana's price alone does not tell you her profit. At $6 she might earn $200 or $140. Ben is in the same position.

This is **strategic interdependence**: each side's result depends on its own choice *and* the other's choice, and each knows this.

#### The picture: a payoff table

A **payoff** is what a decision-maker ends up with, here daily profit. A **payoff table** puts one side's choices in the rows, the other's in the columns, and both payoffs in each cell.

In every cell, the **first number is Ana's** (rows) and the **second is Ben's** (columns).

|  | Ben: $6 | Ben: $4 |
| --- | --- | --- |
| **Ana: $6** | 200, 200 | 140, 160 |
| **Ana: $4** | 220, 60 | 120, 140 |

#### Worked example: marking the best replies

A **best response** (or *best reply*) is the choice that gives you the highest payoff **for one particular choice by your rival**. Mark each with ★.

**Step 1. Suppose Ben charges $6.** Look only at the left column, because Ana is asking what to do in that situation. Compare her numbers: 200 for $6 and 220 for $4. Her best reply is **$4**.

**Step 2. Suppose Ben charges $4.** Look only at the right column. Ana gets 140 for $6 and 120 for $4. Her best reply is **$6**.

**Step 3. Suppose Ana charges $6.** Now Ben is the one choosing, so look only along the top row and compare *second* numbers: 200 and 160. His best reply is **$6**.

**Step 4. Suppose Ana charges $4.** Along the bottom row, Ben gets 60 or 140. His best reply is **$4**.

|  | Ben: $6 | Ben: $4 |
| --- | --- | --- |
| **Ana: $6** | 200, 200★ | 140★, 160 |
| **Ana: $4** | 220★, 60 | 120, 140★ |

**Step 5. Say each star as an "if… then" sentence.** For example: "If Ben charges $4, Ana does best at $6." A star describes a reply to a situation. By itself it does not say that the situation will happen.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 265" role="img" aria-label="Best reply arrows (svg_diagram): Ana compares up and down within a column, Ben compares left and right within a row" style="max-width:100%;height:auto">  
 <title>Best-reply arrows (svg_diagram)</title>  
 <g fill="none" stroke="currentColor" stroke-width="1">  
 <rect x="110" y="55" width="280" height="160" />  
 <line x1="250" y1="55" x2="250" y2="215" />  
 <line x1="110" y1="135" x2="390" y2="135" />  
 </g>  
 <g fill="currentColor" font-size="14" text-anchor="middle">  
 <text x="210" y="18">Best-reply arrows (svg_diagram)</text>  
 <text x="180" y="45">Ben $6</text>  
 <text x="320" y="45">Ben $4</text>  
 <text x="60" y="100">Ana $6</text>  
 <text x="60" y="180">Ana $4</text>  
 <text x="145" y="100">200</text>  
 <text x="215" y="100">200</text>  
 <text x="285" y="100">140</text>  
 <text x="355" y="100">160</text>  
 <text x="145" y="180">220</text>  
 <text x="215" y="180">60</text>  
 <text x="285" y="180">120</text>  
 <text x="355" y="180">140</text>  
 <text x="210" y="235" font-size="12">Solid: Ana compares within a column</text>  
 <text x="210" y="255" font-size="12">Dashed: Ben compares within a row</text>  
 </g>  
 <g stroke="currentColor" stroke-width="2" fill="none">  
 <line x1="145" y1="108" x2="145" y2="163" marker-end="url(#brhead)" />  
 <line x1="285" y1="163" x2="285" y2="108" marker-end="url(#brhead)" />  
 <line x1="340" y1="74" x2="230" y2="74" stroke-dasharray="6 4" marker-end="url(#brhead)" />  
 <line x1="230" y1="201" x2="340" y2="201" stroke-dasharray="6 4" marker-end="url(#brhead)" />  
 </g>  
</svg>

Each arrow points toward the better payoff for the side doing the choosing.

#### The invariant rule

> **To find your best reply, hold one rival choice fixed, compare only your own payoffs, and pick the largest. Then repeat for every other rival choice.**

Holding the rival fixed is a **temporary step in the calculation**. It is not a claim that the rival will stay there.

### First-Principles Mechanism & Misconceptions

#### Why Ana's best reply changes

Cutting a price has two effects you already know: you sell more cups, but you keep less on the cups you would have sold anyway. Ben's price changes the size of both.

| Ana cuts $6 → $4 when Ben charges | Gain from extra cups | Loss on earlier cups | Net |
| --- | --- | --- | --- |
| $6 | 60 × $2 = $120 | 50 × $2 = $100 | **+$20** |
| $4 | 25 × $2 = $50 | 35 × $2 = $70 | **−$20** |

When Ben is expensive, a cut draws a large crowd away from him. When Ben is already cheap, there are fewer customers to win, and Ana mostly ends up discounting her regulars.

#### Misconception: "My rival's choice stays fixed whatever I do"

**Predict.** Ana and Ben are both at $6. Ana reasons: "Cutting takes me from $200 to $220. I gain $20."

**Refute.** After her cut, Ben compares $60 (stay at $6) with $140 (move to $4). He moves. Ana then earns **$120**, which is $80 *less* than where she started.

```mermaid
flowchart TD
    A["Both charge 6<br/>Ana earns 200"] -->|"Ana cuts to 4"| B["First-order effect<br/>Ben held still: Ana earns 220"]
    B -->|"Ben compares 60 with 140"| C["Ben's best reply: cut to 4"]
    C -->|"Second-order effect"| D["Ana earns 120"]
```

**Repair.** Before judging your own move:

1. Name the move you are considering.
2. Find your rival's best reply to it, using *their* payoffs.
3. Read your payoff in the cell where that lands.

Ana can respond again. Against Ben at $4, her best reply is $6. A best reply is always tied to what the other side is currently assumed to be doing.

#### Where the method applies, and where it stops

- **The rival must be able to respond.** If Ben has signed a contract fixing his price this month, holding it fixed is correct for this month.
- **The payoffs must capture what each side cares about.** A seller who also values keeping staff busy may reply differently from what profit alone suggests.
- **The numbers are usually estimates.** A real seller rarely knows a rival's costs exactly, so a predicted reply can be wrong.
- **Ties are possible.** If two choices pay equally, both are best replies.
- **One side's gain need not equal the other's loss.** The cell totals here range from $260 to $400.

### Contrasting Cases

| Case | Does a particular other party choose a reply that matters? | How to treat it |
| --- | --- | --- |
| Two juice stalls set prices | Yes, each wins or loses the other's customers | Payoff table |
| Two delivery apps set pay per trip | Yes, couriers can drift to the better-paying app | Payoff table, with pay as the choice |
| **Non-example:** one of thousands of rice farmers chooses how much to sell | No, one farm's choice barely affects any other | Treat the market price as given |
| **Non-example:** a vendor decides whether to stock umbrellas | No, the weather does not react to the vendor | Weigh outcomes by their chances |

Both non-examples involve something uncertain or outside your control. That alone does not make a situation strategic.

#### Faded example: two food trucks

Cora and Dev each park for lunch at the Park or the Station. Payoffs are daily profit in dollars, listed as (Cora, Dev).

|  | Dev: Park | Dev: Station |
| --- | --- | --- |
| **Cora: Park** | 90, 80 | 150, 200 |
| **Cora: Station** | 220, 140 | 130, 110 |

The first reply is done for you: if Dev is at the Park, Cora compares 90 with 220, so she goes to the **Station**.

> [!question] Finish the marking  
> Find (1) Cora's best reply if Dev is at the Station, (2) Dev's best reply if Cora is at the Park, and (3) Dev's best reply if Cora is at the Station.

> [!check]- Answer & Why
>
> 1. **Park**, since 150 > 130. Read down the Station column using Cora's first numbers.
> 2. **Station**, since 200 > 80. Read across the Park row using Dev's second numbers.
> 3. **Park**, since 140 > 110. Read across the Station row.
>
> Here each truck does best by going where the other is not. "The Station is busier, so always go there" fails because the value of a spot depends on who else is in it.

### Exit Check (Unassisted Production)

Answer each one without looking back.

> [!question] 1. Mechanism recall  
> How do you find the *column* player's best replies? Why can the answer differ from one row to another?

> [!check]- Answer & Why  
> Take one row at a time, which fixes the other side's choice. Compare only the column player's (second) numbers along that row and mark the largest. Repeat for each row. The answer can differ because the other side's choice changes what each of your options brings in, such as how many customers a price cut can win.

> [!question] 2. Discrimination  
> Which situation shows strategic interdependence?  
> (a) A café stocks soup based on the chance of cold weather.  
> (b) One of thousands of tomato growers picks how many crates to bring.  
> (c) The only two cinemas in a town set their Tuesday ticket prices.  
> (d) A shop with no nearby rival picks its price.

> [!check]- Answer & Why  
> **(c).** Each cinema's sales depend on the other's price, and each can react. In (a) the weather does not choose a reply. In (b) no particular rival responds to one grower. In (d) the shop still faces customers who react, but there is no rival whose choice it must anticipate.

> [!question] 3. Novel transfer  
> Two delivery apps, Swift and Dash, choose courier pay of $5 or $4 per trip. Payoffs are daily profit in hundreds of dollars, listed as (Swift, Dash).
>
|  | Dash: $5 | Dash: $4 |
| --- | --- | --- |
| **Swift: $5** | 30, 30 | 18, 35 |
| **Swift: $4** | 24, 28 | 20, 26 |
>
> Both pay $5. A Dash manager says, "Cut to $4 and our profit rises from 30 to 35."  
> (a) Test the claim.  
> (b) Would your advice change if Swift had promised its couriers $5 for the whole year?  
> (c) What happens to the table if a city rule requires at least $5 per trip?

> [!check]- Answer & Why  
> (a) The 35 assumes Swift stays put. If Dash pays $4, Swift compares 18 (stay at $5) with 20 (move to $4), so it cuts. Dash then earns **26**, below the original 30. Swift's reply turns an apparent gain into a loss.
>
> (b) **Yes.** Swift cannot respond this year, so holding it at $5 is now correct, and cutting raises Dash's profit from 30 to 35. The mistake is *assuming* a rival is fixed without a reason.
>
> (c) Both $4 options disappear, leaving only the (30, 30) cell. The rule removes the chance to undercut on pay. It does not show that couriers are better off in every way: the apps could still adjust the number of shifts or other terms, which this table leaves out.

> [!question] 4. Spiral link  
> (a) Ana has already paid this month's stall rent, with no refund. It works out to $50 a day. Does that change any of her best replies?  
> (b) In her move from $6 to $4, which is the first-order effect and which is the second-order effect?

> [!check]- Answer & Why  
> (a) **No.** The rent is a sunk cost (*One More Trip*). Subtracting 50 from every one of Ana's payoffs lowers them all equally, so whichever number was larger in a column stays larger.
>
> (b) The first-order effect is the direct gain from more cups with Ben unchanged: $200 to $220. The second-order effect is Ben's reaction, which drops her to $120. As in *Four Markets That Surprise Us*, stopping at the direct effect can get even the direction of the result wrong.

### Retention Anchors

**Primitives**

- **Strategic interdependence:** my payoff depends on your choice, yours depends on mine, and we both know it.
- **Payoff table:** rows are one side's choices, columns are the other's, and each cell holds (row payoff, column payoff).
- **Best response:** my highest-paying choice for one given rival choice.

**Causal edges**

- Rival's choice → changes what each of my options pays → can change my best reply.
- My move → changes my rival's payoffs → may change their choice → changes my result.

**Refuted misconception**

- "My rival stays put." Check the rival's best reply before counting your gain.

**Next:** In *Dominance and Nash Equilibrium*, you will use these stars to ask which choices make sense and where two rivals might settle.

## Dominance and Nash Equilibrium

## Dominance and Nash Equilibrium

### Advance Organizer

**Where you are:** In *Two Stalls, One Street*, you used a payoff table to find a stall's **best response**, the choice that earns it the most against one particular choice by its rival.

**The new problem:** Rosa's best price depends on what Ben does, and Ben's depends on what Rosa does. This unit shows how to find a combination of choices where neither has a reason to move.

**Route:** one stall fight → an arrow diagram → a general test → rider bonuses, rent-capped flats and warehouse hiring.

> [!question] Entry Prediction  
> Rosa runs a large juice stall and Ben a small one next door. Each must choose today's price, **Regular** or **Discount**, without seeing the other's choice. Both know the table below, and they cannot make an enforceable deal.
>
> Each cell shows daily profit in dollars: **Rosa first, Ben second**.
>
| Rosa ↓ / Ben → | Regular | Discount |
| --- | --- | --- |
| **Regular** | 90, 70 | 60, 80 |
| **Discount** | 110, 30 | 80, 20 |
>
> Which cell do you expect them to end up in? Write down your reason before opening the answer.

> [!check]- Answer & Why  
> **Rosa Discount, Ben Regular: (110, 30).**
>
> Rosa earns more by discounting if Ben stays Regular (110 rather than 90), and also if Ben discounts (80 rather than 60). Ben can work this out. With Rosa discounting, he earns 30 at Regular and 20 at Discount, so he stays Regular.
>
> If you chose Regular/Regular because 90 + 70 = 160 is the biggest total, notice that Rosa can gain 20 there by changing only her own price.

### Concrete-to-Abstract Model

#### Step 1: Is there a choice that wins either way?

Here a **strategy** simply means one of the choices a player can make, such as Discount.

A **dominant strategy** is a choice that pays *you* strictly more (more, not merely the same) than each of your other choices, **whatever the others do**.

| Player | If the rival picks Regular | If the rival picks Discount | Dominant strategy? |
| --- | --- | --- | --- |
| Rosa | Discount (110 > 90) | Discount (80 > 60) | **Yes: Discount** |
| Ben | Discount (80 > 70) | Regular (30 > 20) | **No** |

Ben has no all-purpose choice. His best response changes with Rosa's price. Because Rosa's does not change, he can predict her first and then answer.

#### Step 2: Who wants to switch?

Now test each cell. Hold one stall's price fixed and ask whether the *other* stall earns more by changing. Each arrow below is a profitable solo switch.

```mermaid
flowchart TD
    A["Rosa Regular, Ben Regular<br/>90, 70 (total 160)"]
    B["Rosa Regular, Ben Discount<br/>60, 80 (total 140)"]
    C["Rosa Discount, Ben Regular<br/>110, 30 (total 140)<br/>STABLE: no arrow leaves"]
    D["Rosa Discount, Ben Discount<br/>80, 20 (total 100)"]
    A -->|"Rosa switches: +20"| C
    A -->|"Ben switches: +10"| B
    B -->|"Rosa switches: +20"| D
    D -->|"Ben switches: +10"| C
```

Every cell except one has a way out. The cell with no outgoing arrow is where the incentives to move stop.

#### Step 3: The general rule

- The **unilateral deviation test**: *unilateral* means one player acting alone, and *deviation* means switching away from the current choice. Freeze everyone else, let one player switch, and compare only that player's payoffs. Repeat for each player.
- A **Nash equilibrium** (named after the mathematician John Nash) is a combination of choices, one per player, where **no player can gain by switching alone**.

In symbols, the starred choices form a Nash equilibrium when, for every player $i$ and every other choice $s_i$ open to that player:

$$
u_i(s_i^*, s_{-i}^*) \ge u_i(s_i, s_{-i}^*)
$$

Here $u_i$ is player $i$'s payoff, $s_i^*$ is that player's choice in the cell being tested, and $s_{-i}^*$ means everyone else's choices, held frozen. With three firms, you freeze two and test the third, then rotate.

**Link between the two ideas:** if every player has a dominant strategy, the cell where they all play it is a Nash equilibrium. A Nash equilibrium does **not** require anyone to have one.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a rider-bonus fight

Two delivery apps each choose a weekly bonus for riders: None, Modest or Big. A bigger bonus pulls riders from the other app but costs money. Payoffs are weekly profit in thousands of dollars, App A first.

**Step 1: Mark App A's best response in each column** with ★. *Why columns?* A column freezes App B's choice, so only A is moving.

**Step 2: Mark App B's best response in each row** with ◆. *Why rows?* A row freezes App A's choice.

| A ↓ / B → | None | Modest | Big |
| --- | --- | --- | --- |
| **None** | 42, 42 | 35, 65◆ | 25★, 55 |
| **Modest** | 65★, 35 | **45★, 45◆** | 20, 30 |
| **Big** | 55, 25◆ | 30, 20 | 10, 10 |

**Step 3: Look for dominance.** A's best response is Modest against None or Modest, but None against Big. So A has no dominant strategy. The payoffs mirror each other, so neither does B.

**Step 4: Find cells with both marks.** Only Modest/Modest has ★ and ◆. *Why both?* One mark means one app is content while the other still wants to move.

**Step 5: Verify.** At (45, 45), with B held at Modest, A would get 35 from None or 30 from Big. Both are lower than 45. The same holds for B. **Modest/Modest is the Nash equilibrium.**

#### Faded example: repairs under a rent cap

A rent cap that holds rent below the market-clearing level leaves a waiting line of tenants. Two landlords, Kim and Lee, choose whether to **Repair** their flats or **Defer** repairs. Repairs cost money but can attract more careful tenants from the line.

| Kim ↓ / Lee → | Repair | Defer |
| --- | --- | --- |
| **Repair** | 40, 30 | 35, 38 |
| **Defer** | 52, 22 | 44, 16 |

> [!question] Complete steps 2 to 4
>
> 1. **Kim (done for you):** Defer beats Repair against Repair (52 > 40) and against Defer (44 > 35). Defer is dominant.
> 2. **Lee:** What is his best response to each of Kim's choices? Is either choice dominant?
> 3. **Prediction:** Which cell is the Nash equilibrium?
> 4. **Verification:** Run the unilateral deviation test on both landlords.

> [!check]- Answer & Why  
> 2. If Kim repairs, Lee defers (38 > 30). If Kim defers, Lee repairs (22 > 16). His best response changes, so he has **no dominant strategy**.  
> 3. Kim will defer, so Lee repairs: **(Defer, Repair) = (52, 22)**.  
> 4. Kim switching alone to Repair falls from 52 to 40. Lee switching alone to Defer falls from 22 to 16. Neither gains.
>
> This cell also has the largest total (74). That is a feature of these numbers, not part of the test. You found it without adding anything across players.

#### Misconception repair: "Equilibrium is the outcome with the largest total"

**This is false.** In the juice-stall table, Regular/Regular has the largest total, 160, but it is not stable. Rosa gains 20 by discounting. The fact that Ben loses 40 does not enter *her* comparison, because his profit is not part of her payoff.

| Question | What you compare |
| --- | --- |
| Which cell has the largest total? | Sum of all payoffs in each cell |
| Is this cell a Nash equilibrium? | Each player's own payoff before and after a solo switch |

Two related traps:

- **"Equilibrium means everyone is happy."** Ben earns 30 in equilibrium and would prefer the 70 at Regular/Regular. He cannot get there by changing only his own price.
- **"Dominant means beating the rival."** It compares your choices with *your other choices*, not your profit with your rival's.

### Exit Check (Production & Transfer)

> [!question] Warehouse hiring  
> Workers have become scarce. Warehouse North chooses a wage. Warehouse South chooses a shift schedule. They choose separately, both know the table, and North's payoff is listed first.
>
| North ↓ / South → | Day shifts | Flexible shifts |
| --- | --- | --- |
| **Low wage** | 45, 70 | 30, 55 |
| **Middle wage** | 62, 45 | 48, 52 |
| **High wage** | 55, 40 | 40, 44 |
>
> 1. Does either warehouse have a dominant strategy?
> 2. Find every Nash equilibrium and verify it.
> 3. A consultant predicts Low wage/Day shifts "because it creates the most total profit." Explain causally why that prediction fails, including how South responds to North's move.

> [!check]- Answer & Why
>
> 1. **North: yes, Middle wage.** Against Day shifts, 62 beats 45 and 55. Against Flexible shifts, 48 beats 30 and 40. **South: no.** It prefers Day shifts when North pays Low (70 > 55), but Flexible shifts when North pays Middle (52 > 45) or High (44 > 40).
> 2. **Middle wage/Flexible shifts (48, 52)** is the only one. North would fall to 30 or 40 by switching alone. South would fall to 45 by switching alone. Every other cell uses a wage other than Middle, where North gains by moving to Middle, or is Middle/Day, where South gains by moving to Flexible.
> 3. Low/Day totals 115, compared with 100 at equilibrium, but North can raise its own profit from 45 to 62 by moving to Middle. That is the first move. Once North pays Middle, South earns 52 from Flexible shifts and 45 from Day shifts, so it changes too. This second-order response leads to (48, 52). The total never enters either warehouse's solo comparison.

### Retention Anchors

**Core primitives**

- **Dominant strategy:** strictly your best choice against everything the others might do.
- **Unilateral deviation test:** freeze the others, move one player, compare that player's own payoffs.
- **Nash equilibrium:** no player passes that test with a gain.

**Causal edges**

- A profitable solo switch exists → that cell is not stable.
- One player has a dominant strategy → predict it first → find the other's best response.
- Every player has a dominant strategy → playing them together is a Nash equilibrium.

**Boundary conditions**

- These examples are one-time choices, made without seeing the other's move and without enforceable deals.
- The test finds stable cells. It does not show that they are fair or have the largest total, or explain how players learn to reach them.
- Lacking a dominant strategy does not mean lacking a best response.
- Check the whole table. Do not stop just because one choice or total looks attractive.

## The Prisoner's Dilemma in Markets

## The Prisoner's Dilemma in Markets

### Advance Organizer

**Where you are.** You can already read a payoff table, find a best response, spot a dominant strategy and test for a Nash equilibrium. This unit applies those tools to a troubling pattern: **each player chooses sensibly, and both end up worse off**.

**What problem it solves.** It explains why rivals may cut prices they would both like to keep high, pour money into ads that mostly cancel out, or overfish water they all depend on. It also shows what a rule must do to change that.

**Quick refreshers**

- **The crowded fishing bay:** each extra catch paid the boat that took it, while part of the cost (fewer fish later) landed on everyone else.
- **Dominance and Nash equilibrium:** a *dominant strategy* is your best choice whatever the other player does, and a *Nash equilibrium* is a set of choices where nobody gains by switching alone.

### A price war in one week

North Slice and South Slice are neighbouring pizza shops. Each pizza costs $4 to make. This week each owner picks a **High** price ($14) or a **Low** price ($10). They choose separately, at the same time, for this one week, with no enforceable deal.

Profit here means (price − cost per pizza) × pizzas sold.

| Situation | North's profit | South's profit |
| --- | --- | --- |
| Both High, each sells 100 | 10 × 100 = **1000** | **1000** |
| Only North Low: North sells 225, South sells 20 | 6 × 225 = **1350** | 10 × 20 = **200** |
| Only South Low | **200** | **1350** |
| Both Low, each sells 125 | 6 × 125 = **750** | **750** |

> [!question] Entry Prediction  
> Both owners are sensible, care only about this week's profit, and can see the whole table. Both Low pays each of them less than Both High. What happens?
>
> A. Both price High, since both benefit.  
> B. Both price Low.  
> C. One prices High and the other Low.
>
> Pick one and say why before opening the answer.

> [!check]- Answer & Why  
> **B.** Whatever South does, North earns more by pricing Low (1350 beats 1000, and 750 beats 200). South faces the same numbers. Both therefore price Low and earn 750 each, although 1000 each was available. The rest of the unit shows why "both benefit from High" is not enough.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Think as North

North cannot choose what South does, so North asks two separate questions.

- **"If South stays High?"** High gives 1000 and Low gives 1350. Cut.
- **"If South goes Low?"** High gives 200 and Low gives 750. Cut.

Low is North's dominant strategy. The same is true for South.

#### Step 2: See every profitable switch

In the standard payoff table, each cell reads (North, South).

|  | **South High** | **South Low** |
| --- | --- | --- |
| **North High** | 1000, 1000 | 200, 1350 |
| **North Low** | 1350, 200 | **750, 750** |

Each arrow below is one owner gaining by switching alone.

```mermaid
flowchart TD
    HH["Both High<br/>North 1000, South 1000"]
    LH["North Low, South High<br/>North 1350, South 200"]
    HL["North High, South Low<br/>North 200, South 1350"]
    LL["Both Low<br/>North 750, South 750"]
    HH -->|"North cuts: gains 350"| LH
    HH -->|"South cuts: gains 350"| HL
    LH -->|"South cuts: gains 550"| LL
    HL -->|"North cuts: gains 550"| LL
```

All paths lead to Both Low, and no arrow leads out of it. It is the Nash equilibrium.

#### Step 3: Private versus joint interest

**Private interest** is what a choice does to your own payoff. **Joint interest** is what it does to the players' payoffs added together.

Start at Both High and let North cut:

| Who | Change |
| --- | --- |
| North | +350 |
| South | −800 |
| **The two together** | **−450** |

North compares only the first row with zero. The loss to South is real, but it does not enter North's profit. This resembles an external cost: a choice pushes a cost onto someone who had no say in it.

Notice also that this is not a fixed pie. The two shops earn 2000 together at Both High, 1550 with one cut and 1500 at Both Low.

#### Step 4: The general rule

Call the restrained choice **Hold back** and the other one **Grab**. (You will often see these called *cooperate* and *defect*.) From your own point of view there are four payoffs:

| You | Other | Your payoff | Pizza value |
| --- | --- | --- | --- |
| Grab | Holds back | $T$ (temptation) | 1350 |
| Hold back | Holds back | $R$ (reward) | 1000 |
| Grab | Grabs | $P$ (punishment) | 750 |
| Hold back | Grabs | $S$ (sucker) | 200 |

A two-player game with the same payoffs for each side is a **prisoner's dilemma** when

$$
T > R > P > S
$$

Read it as three tests:

1. $T > R$: grabbing pays if the other holds back.
2. $P > S$: grabbing pays if the other grabs.
3. $R > P$: yet both do better if both hold back than if both grab.

Tests 1 and 2 make grabbing dominant. Test 3 makes that a problem for the players. The name comes from a story about two suspects questioned separately, but the structure is what matters.

### First-Principles Mechanism & Misconceptions

#### Why it happens

Each player controls **one row or one column, never a single box**. North cannot select "Both High." North can only select High, and then South's choice decides which box occurs. In each comparison, South's choice is held fixed, and cutting wins both times.

#### Misconception: "Rational players cooperate whenever both would benefit"

> [!question] Predict  
> The owners meet, agree that Both High is better, and shake hands. Nothing enforces the deal, and they care only about this week's profit. Does the handshake change what North should do?

> [!check]- Answer & Why  
> **No.** **Refute:** the handshake changes none of the four numbers. If South keeps the promise, North earns 1350 by breaking it instead of 1000. If South breaks it, North earns 750 by breaking it instead of 200.
>
> **Repair:** *rational* means choosing your best response given your own payoffs. It does not mean choosing whatever would be best if everyone chose it together. An agreement helps only if it changes what each side gets from breaking it.

**Boundary conditions.** Real people sometimes do hold back. That can happen when the money table leaves something out:

- An owner may care about keeping their word, so breaking it lowers that owner's real payoff.
- If the same sellers meet week after week, reputation and later sales become part of what today's cut is worth. A one-week table may no longer describe the choice.

Write the table in terms of what players actually care about, then apply the three tests.

#### Changing payoffs

To escape a dilemma, **change what each player gets**, so that holding back becomes the best response. Suppose an enforced charge $F$ applies to anyone who grabs. For holding back to be best whatever the other does:

$$
F > T - R \quad\text{and}\quad F > P - S
$$

So the charge must exceed the **larger** of the two gains from grabbing. A smaller charge leaves at least one situation where grabbing still pays, so it does not guarantee the fix.

#### Worked example: advertising

Two phone-plan firms split 100 million in profit before ad costs. An ad campaign costs 15 million. Ads only move customers from one firm to the other. A firm advertising alone takes 80 of the 100.

**1. Fill the table.** *Why:* the story must become numbers before you can compare choices. Figures are in millions.

|  | **B: no ads** | **B: ads** |
| --- | --- | --- |
| **A: no ads** | 50, 50 | 20, 65 |
| **A: ads** | 65, 20 | 35, 35 |

**2. Test each of the other firm's choices.** *Why:* this checks for dominance. If B has no ads, A compares 65 with 50 and advertises. If B advertises, A compares 35 with 20 and advertises.

**3. Compare the two matching boxes.** *Why:* dominance alone does not make a dilemma. Both advertising gives 35 each, less than 50 each. It is a dilemma.

**4. Size the fix.** *Why:* both gains from grabbing must be erased. They are $65-50=15$ and $35-20=15$, so a charge on advertising must exceed 15.

**5. Test it with a charge of 20.** *Why:* a rule should be checked against both best responses. Against no ads: $65-20=45<50$. Against ads: $35-20=15<20$. Neither firm advertises.

**6. Look for second-order effects.** *Why:* players and bystanders respond to the new rule. Money may move into sponsorships or sales agents (gaming the fix). A newcomer may find it harder to become known (a barrier to entry). Buyers lose out if the ads carried useful information.

A legal ban works on the same logic if the penalty and enforcement are strong enough.

#### Your turn (faded): overfishing

Two boats share a fishing ground. Season income is shown as (Boat 1, Boat 2).

|  | **2: Limit** | **2: Overfish** |
| --- | --- | --- |
| **1: Limit** | 60, 60 | 30, 80 |
| **1: Overfish** | 80, 30 | 45, 45 |

> [!question] Fill in the missing steps
>
> 1. Boat 1's best response if Boat 2 limits is ___.
> 2. Boat 1's best response if Boat 2 overfishes is ___.
> 3. Is this a prisoner's dilemma? ___, because ___.
> 4. A charge for overfishing guarantees restraint if it exceeds ___.
> 5. A fine of 40 is collected only when an overfisher is caught. Each boat judges by the chance-weighted average. Does a catch chance of 0.25 work? Does 0.6?

> [!check]- Answer & Why
>
> 1. **Overfish**, since 80 > 60.
> 2. **Overfish**, since 45 > 30.
> 3. **Yes.** Overfishing is dominant, yet 45 each is worse than 60 each.
> 4. **20.** The gains are 80 − 60 = 20 and 45 − 30 = 15, and the charge must beat the larger.
> 5. At 0.25 the average fine is 10, below both gains, so **both still overfish**. At 0.6 it is 24, above both gains, so **limiting becomes dominant**. A large fine on paper does little if detection is rare.

With many boats the same logic can apply. If each boat gains by overfishing whatever the others do, but all would gain from shared restraint, the tragedy of the commons is a many-player prisoner's dilemma. An enforced quota is one way to change the payoffs.

### Contrasting Cases

|  | Price cuts | Advertising | Overfishing | **Non-example:** card payments |
| --- | --- | --- | --- | --- |
| "Grab" choice | Price Low | Run ads | Overfish | Accept cards |
| Is it dominant? | Yes | Yes | Yes | Yes |
| Does both choosing it hurt both players? | Yes | Yes | Yes | **No** |
| Prisoner's dilemma? | Yes | Yes | Yes | **No** |
| Effect on others | Buyers gain from lower prices | Depends on whether ads inform | Future fish users lose | Buyers gain convenience |

**The non-example.** Two food stalls each decide whether to accept cards. Accepting earns a stall 12 and refusing earns 9, whatever the other stall does. Accepting is dominant, and both accepting (12 each) beats both refusing (9 each). Private interest and joint interest point the same way, so there is nothing to repair.

**"Bad for the players" is not "bad for society."** *Joint* here counts only the players. The pizza shops' dilemma helps their customers. A rule that stops discounting would rescue the sellers at the buyers' expense. In many countries, rivals who agree to fix prices are breaking competition (antitrust) law. Before designing a fix, ask who else is in the story.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why both pizza shops price Low although both would earn more at High.

> [!check]- Answer & Why  
> Each shop controls only its own price. Low earns more whether the rival prices High or Low, so it is dominant. Each cut also reduces the rival's profit, which the cutter does not count. When both follow their private interest, both land in a box that is worse for each than Both High.

> [!question] 2. Discrimination  
> Two symmetric markets each choose whether to advertise. Which is a prisoner's dilemma?
>
| Your profit when | Market A | Market B |
| --- | --- | --- |
| Neither advertises | 20 | 40 |
| Only you advertise | 30 | 55 |
| Only the rival advertises | 14 | 25 |
| Both advertise | 24 | 32 |

> [!check]- Answer & Why  
> **Only B.** In both markets advertising is dominant. In A, both advertising (24) beats neither advertising (20), so dominance leads to a better result for both. In B, both advertising (32) is worse than neither (40). The ordering 55 > 40 > 32 > 25 matches $T>R>P>S$.

> [!question] 3. Novel transfer: platform work  
> Two couriers share a delivery bonus. Each chooses normal or long hours. Payoffs already subtract the effort of working.
>
|  | **B: normal** | **B: long** |
| --- | --- | --- |
| **A: normal** | 70, 70 | 50, 85 |
| **A: long** | 85, 50 | 60, 60 |
>
> A rule bans long hours. A violator is caught with chance 0.5 and fined 16. Couriers judge by the chance-weighted average. Does the rule work? If not, what fine would?

> [!check]- Answer & Why  
> **It does not work.** The average fine is 0.5 × 16 = 8. Long hours still pay if the other works normal hours (85 − 8 = 77 > 70) and if the other works long (60 − 8 = 52 > 50). The gains to erase are 15 and 10, so the average fine must exceed 15. At a catch chance of 0.5, the fine must be **more than 30**.

> [!question] 4. Novel transfer: a pricing policy  
> A city bans the two pizza shops from charging less than $14, and enforces it. Who gains, who loses, and what might happen next?

> [!check]- Answer & Why  
> The shops move from 750 each to 1000 each, so they gain. Buyers pay $14 instead of $10, and some buy less: total sales fall from 250 pizzas to 200. The shops may then compete in other ways, such as free drinks, bigger toppings or faster delivery. This uses up some of the extra profit, although some buyers may value those extras. The rule solves the sellers' dilemma, not a problem for buyers.

> [!question] 5. Spiral link  
> (a) Apply the unilateral deviation test to Both High and Both Low in the pizza game. (b) What does price cutting share with the crowded fishing bay?

> [!check]- Answer & Why  
> (a) **Both High fails:** either shop gains 350 by cutting alone. **Both Low passes:** a shop that raises its price alone falls from 750 to 200, so Both Low is a Nash equilibrium.
>
> (b) In both, the chooser receives the gain while some of the cost falls on others and is left out of the choice. In the bay, the cost is a smaller fish stock. In the pizza market, it is the rival's lost profit.

### Retention Anchors

**Primitives**

- **Prisoner's dilemma:** $T>R>P>S$. Grabbing is dominant, but both grabbing is worse for each than both holding back.
- **Private versus joint interest:** what I gain by switching can differ from what the players gain together.
- **Changing payoffs:** make the expected penalty exceed both $T-R$ and $P-S$.

**Causal chain**

Own gain counted, rival's loss ignored → grabbing is dominant → both grab → both earn less → an enforced change in payoffs can change both best responses.

**Refuted**

- "Rational players cooperate whenever both would benefit." They choose best responses to their own payoffs.
- "A promise solves it." Not unless something changes the payoff from breaking it.
- "Escaping the dilemma is always good." It may help sellers while hurting buyers.

## Coordination and Standoffs

## Coordination and Standoffs

### Advance Organizer

You already know two tools:

- **Dominance:** a choice that is best for you whatever the other side does.
- **Nash equilibrium:** an outcome where nobody can gain by changing only their own choice.

You also met **network effects**: a product becomes more useful to each user as more people use it.

This unit covers the situation those tools leave open. **What if a game has two or more equilibria?** The payoff table then shows which outcomes can *last*, but not which one will *happen*. You need this to reason about technical standards, new platforms, rival firms fighting over a small market, and regulations that pick a winner.

> [!question] Entry Prediction  
> Stall owners and office workers near a market need to use the same payment app to trade. Everyone already uses **OldPay**. A new app, **SwiftPay**, has lower fees, and both groups would earn more if both used it. Each group knows this.
>
> Will the market move to SwiftPay by itself? Lock in **yes**, **no**, or **not necessarily**, with one reason.

> [!check]- Answer & Why  
> **Not necessarily.** A group that switches *alone* cannot trade with the other group. Each may prefer SwiftPay and still stay on OldPay, because OldPay is the best choice while the other side is on it.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

Treat all stall owners as one player and all workers as another. This is a simplification, but it keeps the logic visible.

A **payoff** is what a player gets from an outcome, here the weekly gain. In each cell, the **first number belongs to the sellers** and the **second to the buyers**.

| Sellers ↓ / Buyers → | SwiftPay | OldPay |
| --- | --- | --- |
| **SwiftPay** | 5, 5 | 0, 0 |
| **OldPay** | 0, 0 | 3, 3 |

#### Step 2: Worked example, testing every cell

Use the **unilateral deviation test**: move one player, hold the other still, and see whether the mover gains.

| Cell (sellers, buyers) | Test | Why it matters | Equilibrium? |
| --- | --- | --- | --- |
| Swift, Swift | Either side moving to OldPay drops from 5 to 0 | Leaving means losing your trading partner | **Yes** |
| Swift, Old | Sellers moving to OldPay rise from 0 to 3 | A mismatch gives someone a reason to move | No |
| Old, Swift | Sellers moving to SwiftPay rise from 0 to 5 | Same reason | No |
| Old, Old | Either side moving to SwiftPay drops from 3 to 0 | The better app is useless without the other side | **Yes** |

There are **two** equilibria. One is better for both players, and the worse one is just as stable against a lone mover.

This is a **coordination game**: each player does best by matching the other. Having more than one stable outcome is called **multiple equilibria**.

#### Step 3: What tips it?

Suppose sellers think there is only a 20% chance that buyers will use SwiftPay. Take the chance-weighted average of each choice:

- SwiftPay: $0.2 \times 5 = 1.0$
- OldPay: $0.8 \times 3 = 2.4$

Sellers stay with OldPay. Now suppose they think the chance is 80%:

- SwiftPay: $0.8 \times 5 = 4.0$
- OldPay: $0.2 \times 3 = 0.6$

Sellers switch. **The payoffs never changed. Only the expectation did.**

```mermaid
flowchart LR
    A["I expect others to pick option X"] --> B["My best response is X"]
    B --> C["Others see more people using X"]
    C --> A
```

This loop is why an expectation can make itself come true.

#### Step 4: The abstract rule

> When several outcomes each pass the deviation test, payoffs alone do not select one. Something that shapes **what each player expects the other to do** selects it.

| Selector | How it works | Example |
| --- | --- | --- |
| **History** | People expect what already happens | OldPay is already installed |
| **Rule or standard** | An authority tells everyone which one to expect | Sweden moved all traffic from the left side to the right in 1967 |
| **Focal point** | One option stands out, so people guess others will pick it | Two friends who lost contact both go to the main entrance |
| **Communication** | Players agree on one | Both groups announce a switch date |
| **An irreversible first move** | One side acts visibly and cannot undo it | A large buyer scraps its OldPay terminals |

A **focal point** is an outcome that players pick because it is obvious to *both of them*, even without talking. Obvious does not mean best. It depends on shared background, so strangers from different places may not see the same one.

### First-Principles Mechanism & Misconceptions

#### Why can a bad outcome hold?

Your best choice depends on what the other player does, and theirs depends on what you do. Improving from (3, 3) to (5, 5) requires **both** to move. The deviation test only asks whether **one** player gains by moving.

#### The second kind: the game of chicken

Two ride-hailing platforms enter the same city. Each either **Pushes** (pays costly driver bonuses to take over) or **Yields** (pays normal bonuses).

| Platform A ↓ / Platform B → | Push | Yield |
| --- | --- | --- |
| **Push** | −2, −2 | 5, 1 |
| **Yield** | 1, 5 | 3, 3 |

A **game of chicken** is a standoff where each side wants to be the one that pushes while the other yields, and both pushing is the worst result. The name comes from drivers heading toward each other, each hoping the other swerves.

> [!question] Faded Example  
> Two cells are done for you, one fully and one halfway. Finish the table.
>
| Cell (A, B) | Test | Equilibrium? |
| --- | --- | --- |
| Push, Push | A moving to Yield rises from −2 to 1 | No |
| Yield, Yield | A moving to Push goes from 3 to ___ | ___ |
| Push, Yield | ___ | ___ |
| Yield, Push | ___ | ___ |

> [!check]- Answer & Why
>
| Cell (A, B) | Test | Equilibrium? |
| --- | --- | --- |
| Yield, Yield | A rises from 3 to 5 | **No**: restraint by your rival makes pushing pay |
| Push, Yield | A moving to Yield drops from 5 to 3. B moving to Push drops from 1 to −2 | **Yes** |
| Yield, Push | A moving to Push drops from 1 to −2. B moving to Yield drops from 5 to 3 | **Yes** |
>
> Both equilibria are **lopsided**. The fair-looking outcome (3, 3) does not hold. You must test both players in a cell before calling it an equilibrium.

<!-- tapestry-visual:start id=ch07.it04.v1 -->
![A one-lane bridge with one truck crossing and another waiting in a side bay.](Attachments/ch07_it04_v1.jpg)
*One crosses and one waits, but the picture does not say which.*
<!-- tapestry-visual:end id=ch07.it04.v1 -->

In the picture, the **bridge** stands for a market with room for only one aggressive firm, the **trucks** are the firms, and the **waiting bay** is yielding. The analogy breaks in one way: drivers can see each other and adjust, while our platforms choose without seeing the other's choice.

**What selects in chicken?** The same kinds of forces, but now the players **disagree** about which equilibrium they want:

- An established platform may be expected to keep pushing (history).
- A regulator may license only one firm to run bonuses (rule).
- One firm may sign bonus contracts it cannot cancel, visibly removing its own option to yield (irreversible first move).

Merely *saying* "we will never back down" costs nothing and ties no one's hands. If both believe the other will give way, both push and land on (−2, −2). Equilibrium tells you what is stable, not what must happen.

#### Misconception 1: "Every game has exactly one equilibrium"

> [!question] Predict  
> A student finds that (SwiftPay, SwiftPay) passes the deviation test and stops there. What is the risk?

> [!check]- Answer & Why  
> **Refute:** (OldPay, OldPay) also passes. The student would miss the outcome the market is currently stuck in.
>
> **Repair:** Finding one equilibrium says nothing about the others. Test **every cell**. The number of equilibria is something you count, never assume.

#### Misconception 2: "Players will naturally land on the best equilibrium"

> [!question] Predict  
> Both groups are fully informed and know SwiftPay gives (5, 5). Is knowledge enough to get them there?

> [!check]- Answer & Why  
> **Refute:** No. Knowing that (5, 5) exists does not tell sellers that buyers will move. If they doubt it, OldPay is their sensible choice.
>
> **Repair:** Ask two separate questions. Which outcomes are stable? What would make each side *expect* the other to move? "Best for everyone" answers neither one on its own.

#### Boundary conditions and second-order effects

- **A mandate can end a mismatch and create a new problem.** First-order effect: everyone uses SwiftPay. Second-order effect: its owner now faces users with nowhere else to go and may raise fees.
- **A mandate can pick the worse option.** Network effects and switching costs then help keep it in place.
- **The payoffs cover only the players in the table.** An outcome that suits two firms may still harm buyers or drivers.

### Contrasting Cases

| Feature | Coordination | Chicken | **Non-example:** prisoner's dilemma |
| --- | --- | --- | --- |
| Scene | Choosing which side of the road to drive on | Two trucks, one-lane bridge | Two rival sellers deciding whether to run costly ads |
| If the other picks X, you want to | Pick the **same** | Do the **opposite** | Ignore X and use your dominant choice |
| Equilibria here | Two matching outcomes | Two lopsided outcomes | **One** |
| Main problem | Agreeing on which one | Deciding **who gives way** | Private interest defeats joint interest |
| Typical fix | A signal, rule or standard | A rule or an irreversible move that assigns roles | **Change the payoffs** |

The prisoner's dilemma can *feel* like a standoff because both sides end up fighting. But there is nothing to select: each player has a dominant strategy. Announcing "let's both cooperate" does not help, since each still gains by breaking the agreement.

**Quick diagnostic:** ask, "If the other side turns aggressive, do I do better by fighting or by giving way?" Giving way points to chicken. Fighting, when you would *also* fight a peaceful rival, points to a dominant strategy.

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain in two or three sentences why an outcome that everyone dislikes compared with another can still persist.

> [!check]- Answer & Why  
> In a coordination game, each player's best choice is to match the other. At the worse matching outcome, a player who switches alone creates a mismatch and loses. Reaching the better outcome needs both to expect the other to move.
>
> A complete answer mentions **lone switching** and **expectations**.

> [!question] 2. Discrimination  
> Classify each game and list its equilibria. Payoffs are (first player, second player).
>
| Game | Both choose first option | First only chooses first option | Second only chooses first option | Both choose second option |
| --- | --- | --- | --- | --- |
| **X:** Advertise / Don't | 2, 2 | 7, 1 | 1, 7 | 5, 5 |
| **Y:** Saturday / Sunday market | 6, 6 | 1, 1 | 1, 1 | 4, 4 |
| **Z:** Build big plant / Wait | −3, −3 | 9, 1 | 1, 9 | 4, 4 |

> [!check]- Answer & Why
>
> - **X is a prisoner's dilemma.** Advertising is dominant (2 beats 1, and 7 beats 5). The only equilibrium is (Advertise, Advertise).
> - **Y is a coordination game.** The equilibria are (Saturday, Saturday) and (Sunday, Sunday), because matching beats mismatching.
> - **Z is chicken.** The equilibria are (Build, Wait) and (Wait, Build). If the rival builds, waiting (1) beats building (−3). If the rival waits, building (9) beats waiting (4).

> [!question] 3. Novel transfer: regulation and rivalry  
> Two device makers choose a charging plug. A regulator is considering a single required plug.
>
| Maker A ↓ / Maker B → | Plug A | Plug B |
| --- | --- | --- |
| **Plug A** | 8, 5 | 3, 3 |
| **Plug B** | 0, 0 | 5, 8 |
>
> (a) Find the equilibria. (b) What conflict remains? (c) Predict the effect of requiring Plug A, including one second-order effect.

> [!check]- Answer & Why  
> **(a)** (A, A) and (B, B). In each, a lone switch lowers the switcher's payoff. In the other two cells, someone gains by switching to match.
>
> **(b)** Both want a shared plug, but each prefers **its own**. This is still a coordination game, with a fight over which equilibrium.
>
> **(c)** The rule selects (A, A), giving 8 and 5. Possible second-order effects: Maker A gains an advantage it may use to charge licensing fees, both firms may spend money lobbying over which plug is chosen, or a better future plug may be slower to arrive.

> [!question] 4. Spiral link: platforms  
> A new two-sided marketplace needs sellers and buyers.
>
| Sellers ↓ / Buyers → | Join | Stay out |
| --- | --- | --- |
| **Join** | 4, 4 | −2, 0 |
| **Stay out** | 0, −2 | 0, 0 |
>
> (a) Find the equilibria. (b) The platform pays sellers 3 whenever they join. What happens now, and why?

> [!check]- Answer & Why  
> **(a)** (Join, Join) and (Stay out, Stay out). The second is the "no one comes because no one is there" trap.
>
> **(b)** Sellers now get 7 if buyers join and 1 if they do not. Both beat 0, so joining is **dominant** for sellers. Buyers, expecting sellers, get 4 by joining instead of 0. Only (Join, Join) remains.
>
> This **cross-side subsidy** works by changing payoffs, which removes the bad equilibrium. The platform must recover the cost later, perhaps through fees once switching has become costly.

### Retention Anchors

**Primitives**

- **Multiple equilibria:** more than one outcome passes the deviation test.
- **Coordination game:** each side wants to match.
- **Focal point:** an option that stands out to both sides.
- **Game of chicken:** each side wants the other to give way, and both pushing is worst.

**Causal edges**

- Expectation → best response → observed behavior → stronger expectation.
- History, rules, focal points, communication and irreversible moves → expectations → which equilibrium occurs.
- Network effects and switching costs → a worse standard can last.

**Refuted**

- ✗ "A game has exactly one equilibrium." ✓ Test every cell and count.
- ✗ "Players will find the best one." ✓ Better is not the same as expected.
- ✗ "Every standoff is a prisoner's dilemma." ✓ Check whether you would yield to an aggressive rival.

## Inspectors and Rule-Breakers

## Inspectors and Rule-Breakers

### Advance Organizer

**Where you are:** You can already find a Nash equilibrium in a payoff table. This unit handles a table where your usual search finds nothing.

**Problem solved:** When one side wants to avoid being caught and the other wants to catch it, how often does each act?

**What you need first:**

- **Chance-weighted average:** multiply each result by its chance, then add.
- **Crossing point:** to find where two straight-line rules give the same value, set them equal and solve.
- **Nash equilibrium:** a pair of choices where neither side gains by switching alone. A *payoff* is what a side gains or loses in a given outcome.

> [!question] Readiness check  
> A choice gains $100 with chance 0.75 and loses $200 with chance 0.25. What is its chance-weighted average?

> [!check]- Answer & Why  
> $0.75(100) + 0.25(-200) = 25$, so $25. Each result counts in proportion to how often it happens. You will use this to compare risky choices.

### The case

A city caps rents, and the cap creates a shortage. Some landlords demand **key money**, an illegal extra payment to get the capped apartment. This is the side payment you met with black markets. A city housing office can inspect, at a cost.

All numbers here are invented for teaching. Each side chooses without seeing the other's choice.

- A landlord who obeys gets $0 extra.
- A landlord who cheats and is not inspected gains $300.
- A landlord who cheats and is inspected returns the key money and pays a $600 fine, ending $600 worse off than by obeying.
- An inspection costs the office $100.
- Catching a cheater is worth $500 to the office. The fine goes to the general city budget and is *not* part of this $500.

> [!question] Entry Prediction  
> The city doubles the fine. The office remains free to change how often it inspects. After both sides adjust, what happens to (a) the share of landlords who cheat and (b) the share of apartments inspected? Write down your answer and a reason.

> [!check]- Answer & Why  
> In this model, cheating stays the same and inspection falls. A bigger fine means fewer inspections are needed to make cheating unattractive. The share of cheaters is set by the office's costs and rewards, which have not changed. You will calculate both below.

### Concrete-to-Abstract Model

#### Step 1: Put the case in a table

Each cell lists **landlord, office**. The office's numbers are measured against skipping the inspection.

|  | Office inspects | Office skips |
| --- | --- | --- |
| **Landlord cheats** | −$600, +$400 | +$300, $0 |
| **Landlord obeys** | $0, −$100 | $0, $0 |

#### Step 2: Test every cell

```mermaid
flowchart LR
    A["Cheat + Inspect"] -->|"Landlord prefers to obey"| B["Obey + Inspect"]
    B -->|"Office prefers to skip"| C["Obey + Skip"]
    C -->|"Landlord prefers to cheat"| D["Cheat + Skip"]
    D -->|"Office prefers to inspect"| A
```

Every cell has someone who wants to switch. A **pure strategy** means picking one action for certain. Here there is **no pure-strategy equilibrium**: no pair of certain choices stays put.

Think of rock-paper-scissors: if you always play rock, the other player can exploit it. The comparison has a limit. In rock-paper-scissors one player's win is the other's loss, while here inspection costs and fines make the gains and losses unequal.

#### Step 3: Allow chances

A **mixed strategy** means choosing each action with a set chance.

- Let $p$ be the chance that a landlord cheats. With many identical landlords, read it as the share who cheat.
- Let $q$ be the chance that an apartment is inspected. Landlords cannot tell in advance which ones will be.

#### Step 4: Find what keeps a side willing to mix

If cheating paid more on average than obeying, every landlord would cheat. If it paid less, none would. A mix can last only when both actions give the same average. This is the **indifference condition**.

The key link: the **office's** inspection chance is what makes the **landlord** indifferent. The landlord's cheating chance is what makes the office indifferent.

> [!question] Checkpoint  
> Suppose cheating averages +$50 and obeying gives $0. Is a 50–50 mix a best response for the landlord?

> [!check]- Answer & Why  
> No. Always cheating averages $50, while a 50–50 mix averages only $25. A side is willing to mix only when the actions it mixes between pay equally.

### Worked → Faded Practice + Misconception Repair

#### Worked example: fine of $600

**1. Find the inspection chance using the landlord's payoffs.**

*Why the landlord's?* We need the value of $q$ that leaves the landlord with no reason to prefer either action.

$$
\underbrace{(1-q)(300) + q(-600)}_{\text{average from cheating}} = \underbrace{0}_{\text{obeying}}
$$

$$
300 - 900q = 0 \quad\Rightarrow\quad q = \tfrac{1}{3}
$$

**2. Find the cheating share using the office's payoffs.**

*Why the office's?* We need the value of $p$ that leaves the office equally willing to inspect or skip.

$$
\underbrace{p(400) + (1-p)(-100)}_{\text{average from inspecting}} = \underbrace{0}_{\text{skipping}}
$$

$$
500p - 100 = 0 \quad\Rightarrow\quad p = \tfrac{1}{5}
$$

**3. Check that the answer holds.**

| Inspection chance | Average from cheating | Landlord's response |
| --- | --- | --- |
| 20% | +$120 | Cheat |
| 33⅓% | $0 | Either, so mixing is allowed |
| 50% | −$150 | Obey |

**Result:** 20% of landlords cheat, and 33⅓% of apartments are inspected. At these rates neither side gains by switching alone, so this is a Nash equilibrium in mixed strategies.

The rent cap therefore does not help every renter as intended. Some still face demands for key money, and the shortage can leave others without a capped apartment.

#### Faded practice: double the fine

> [!question] Your turn  
> The fine rises to $1,200. Nothing else changes.
>
> 1. Landlord: $(1-q)(300) + q(\_\_\_) = 0$, so $q = \_\_\_$
> 2. Office: $p(\_\_\_) - \_\_\_ = 0$, so $p = \_\_\_$

> [!check]- Answer & Why
>
> 1. $(1-q)(300) + q(-1200) = 0$ gives $300 = 1500q$, so $q = 20\%$. The larger loss means a smaller chance of inspection is enough to balance the gain.
> 2. $p(500) - 100 = 0$ gives $p = 20\%$. The office's inspection cost and catch value did not change, so the cheating share that balances them did not change.

#### See the change

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 420" width="100%" role="img" aria-label="Average payoff from cheating against inspection chance (svg_diagram)">  
<title>Where cheating stops paying (svg_diagram)</title>  
<text x="320" y="24" text-anchor="middle" font-size="15" fill="currentColor">Where cheating stops paying (svg_diagram)</text>  
<line x1="90" y1="50" x2="90" y2="360" stroke="currentColor" />  
<line x1="90" y1="360" x2="590" y2="360" stroke="currentColor" />  
<line x1="90" y1="120" x2="590" y2="120" stroke="currentColor" stroke-width="1.5" />  
<line x1="90" y1="60" x2="590" y2="240" stroke="`#2f80ed`" stroke-width="3" />  
<line x1="90" y1="60" x2="590" y2="360" stroke="`#e8590c`" stroke-width="3" stroke-dasharray="8 5" />  
<line x1="256.7" y1="120" x2="256.7" y2="360" stroke="`#2f80ed`" stroke-dasharray="3 4" />  
<line x1="190" y1="120" x2="190" y2="360" stroke="`#e8590c`" stroke-dasharray="3 4" />  
<circle cx="256.7" cy="120" r="5" fill="`#2f80ed`" />  
<circle cx="190" cy="120" r="5" fill="`#e8590c`" />  
<g font-size="13" fill="currentColor">  
<text x="82" y="64" text-anchor="end">+$300</text>  
<text x="82" y="124" text-anchor="end">$0</text>  
<text x="82" y="244" text-anchor="end">−$600</text>  
<text x="82" y="364" text-anchor="end">−$1,200</text>  
<text x="590" y="110" text-anchor="end">Obeying pays $0</text>  
<text x="480" y="182">Fine $600</text>  
<text x="462" y="270">Fine $1,200</text>  
<text x="90" y="380" text-anchor="middle">0%</text>  
<text x="190" y="380" text-anchor="middle">20%</text>  
<text x="256.7" y="380" text-anchor="middle">33⅓%</text>  
<text x="590" y="380" text-anchor="middle">100%</text>  
<text x="340" y="406" text-anchor="middle">Chance of inspection (q)</text>  
</g>  
</svg>

The vertical axis is the landlord's average payoff from cheating. A bigger fine makes the line steeper, so it reaches $0 at a lower inspection chance.

#### Misconception repair: "The fine alone sets how often people break the rule"

The idea has a sound starting point. Suppose the office kept inspecting 33⅓% of apartments after the fine doubled. Cheating would average $300 - \tfrac{1}{3}(1500) = -200$ dollars, and every landlord would obey. But that is not where things rest:

| Response chain | What happens |
| --- | --- |
| First-order effect | The bigger fine makes cheating lose money, so cheating drops |
| Office responds | With no cheaters, each inspection loses $100, so inspections fall |
| Landlords respond | If inspection falls below 20%, cheating pays again |
| Equilibrium | Inspection is 20% and cheating is 20% |

This table traces the incentives. It is not a timetable for how real people adjust.

The bigger fine still does something useful here. Average inspection spending per apartment falls from about $33 to $20, with the same share of cheaters.

In general, let $G$ be the gain from uncaught cheating, $F$ the landlord's net loss if caught, $c$ the inspection cost and $B$ the value of a catch:

$$
q = \frac{G}{G+F} \qquad\qquad p = \frac{c}{B}
$$

These apply when $G$ and $F$ are positive and $B > c > 0$.

| Change, holding the rest fixed | Cheating share $p$ | Inspection chance $q$ |
| --- | --- | --- |
| Larger fine $F$ | Same | Falls |
| Larger cheating gain $G$ | Same | Rises |
| Cheaper inspection $c$ | Falls | Same |
| Larger catch value $B$ | Falls | Same |

For example, if a tighter rent cap raised the key money landlords could get, $G$ would rise. In this model the office would inspect more often, while the cheating share stayed the same.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why does a change in the landlord's fine move the office's inspection chance, even though the office's own payoffs are unchanged?

> [!check]- Answer & Why  
> The inspection chance has to make the *landlord* indifferent. A bigger fine makes each inspection more costly to a cheater, so the old chance would make everyone obey. Only a lower chance restores equal averages. The office is willing to use that lower chance because, at the equilibrium cheating share, inspecting and skipping pay it the same.

> [!question] 2. New setting: platform work  
> A delivery platform bans riders from renting their accounts to others. A rider gains $40 by doing it unnoticed and ends $160 worse off than by obeying if checked. A check costs the platform $2, and catching a violation is worth $20 to it. Neither value includes any fine paid to the platform. All numbers are invented.  
> (a) Find the check chance and the violation share.  
> (b) A new tool cuts the check cost to $1. What changes?

> [!check]- Answer & Why  
> (a) Rider: $40(1-q) - 160q = 0$, so $q = 20\%$. Platform: $20p - 2 = 0$, so $p = 10\%$.  
> (b) $p = 1/20 = 5\%$, while $q$ stays 20%. Cheaper checks mean fewer violations are enough to make checking worthwhile. The rider's gain and loss are unchanged, so the balancing check chance is too. The cheaper tool does not by itself raise the check chance in equilibrium.

> [!question] 3. Change the rules  
> Return to the rent case. Now the office keeps the fine, and the fine is its *only* value from a catch, so $B = F$. The inspection cost is $100.  
> (a) What happens to both rates when the fine goes from $600 to $1,200?  
> (b) Separately, suppose the inspection cost were $700 with a $600 fine. What is the equilibrium?

> [!check]- Answer & Why  
> (a) Cheating falls from $100/600 \approx 16.7\%$ to $100/1200 \approx 8.3\%$. Inspection falls from 33⅓% to 20%. The fine now affects both sides' payoffs, so both rates move. "Fines never change cheating" would also be wrong.  
> (b) Inspecting can gain at most $600 - 700 = -100$ dollars, so skipping is a dominant strategy. Landlords then cheat. The pure-strategy equilibrium is (Cheat, Skip). Check for dominant strategies before using the mixing formulas.

### Retention Anchors

**Core ideas**

- **No pure-strategy equilibrium:** every pair of certain choices gives someone a reason to switch.
- **Mixed strategy:** actions are chosen with set chances.
- **Indifference condition:** the actions being mixed must give that side the same average payoff.

**Causal links**

- The landlord's payoffs determine the office's inspection chance.
- The office's payoffs determine the landlord's cheating share.
- A bigger fine first discourages cheating, then allows inspection to fall.

**Limits of the result**

- "A bigger fine leaves cheating unchanged" requires that the office's payoffs do not depend on the fine and that it can adjust how often it inspects.
- If a binding rule fixes the inspection chance, a large enough fine can stop cheating.
- The model assumes both sides know the payoffs and compare average dollar amounts. It does not show that real landlords or offices behave exactly this way.

## Moving First: Threats and Commitment

## Moving First: Threats and Commitment

### Advance Organizer

**Where you are:** Chapter 7, Strategic Choice. You can already read a payoff table and test it for equilibrium. Now the players move **one after another**, and the later player can see what the earlier one did.

**Two refreshers:**

- **Why rivals show up:** profit attracts new firms, and barriers to entry keep them away.
- **Nash equilibrium:** a pair of plans where neither player gains by changing alone.

**The problem this unit solves:** a firm already in a market (the **incumbent**) warns a would-be newcomer (the **entrant**), "Come in and I'll start a price war." A **price war** means cutting prices sharply to hurt the rival, even though it also cuts your own profit. Should the newcomer believe it?

> [!question] Entry Prediction  
> Rosa owns the only bakery in town. Ben is thinking of opening a second. Rosa announces loudly, "If you open, I will slash prices until you regret it."
>
> Monthly profits, in thousands of dollars:
>
| What happens | Ben | Rosa |
| --- | --- | --- |
| Ben stays out | 0 | 10 |
| Ben opens, Rosa shares the market at normal prices | 3 | 4 |
| Ben opens, Rosa starts a price war | −2 | 1 |
>
> Does Ben open? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Ben opens.** Once his shop exists, Rosa chooses between 4 (share) and 1 (fight). She shares. Ben can work this out in advance, so he expects 3, which beats 0.
>
> If you said "he stays out because a war would cost him money," you checked what the war does to Ben but not whether Rosa would actually choose it.

### Concrete-to-Abstract Model

#### Draw the order of moves

A **game tree** is a branching diagram showing who chooses, in what order, and what each player ends up with. Each branching point is one decision.

```mermaid
flowchart TD
    B{"Ben chooses first"}
    B -->|Stay out| O["Ben 0 · Rosa 10"]
    B ==>|Open| R{"Rosa chooses second"}
    R -->|Price war| F["Ben −2 · Rosa 1"]
    R ==>|Share| S["Ben 3 · Rosa 4"]
```

*Thick arrows show the predicted path.*

**Backward induction** means solving the tree from the last decision to the first:

1. **Go to the last chooser.** Rosa compares 4 with 1 and picks Share.
2. **Cross out what she won't do.** The price-war branch is gone.
3. **Step back.** Ben now compares Open (3) with Stay out (0). He opens.

This is deciding at the margin again, as in "One More Trip." When Rosa's turn arrives, Ben's shop is already there. She compares only what she can still change. Her earlier announcement adds nothing to either option.

#### Why the Nash test is not enough

Write the same story as a table of plans made in advance:

|  | Rosa plans to fight if Ben opens | Rosa plans to share if Ben opens |
| --- | --- | --- |
| **Ben opens** | Ben −2, Rosa 1 | Ben 3, Rosa 4 |
| **Ben stays out** | Ben 0, Rosa 10 | Ben 0, Rosa 10 |

Two cells pass the Nash test: (Open, Share) and **(Stay out, Fight)**.

The second one passes because, if Ben stays out, Rosa's war plan is never used, so changing it gains her nothing. But it works only if Ben believes she would do something that hurts her when the moment came.

A **credible threat** is one the threatener would actually want to carry out when the time comes. Rosa's is not credible. Backward induction removes equilibria that rest on such threats.

> **Invariant:** to judge a threat, go to the moment it must be carried out and compare the threatener's payoffs **there**.

#### Changing what you will want later

Rosa cannot make her threat believable by repeating it. She can make it believable by changing her own payoffs before Ben chooses.

A **commitment** is an action taken in advance, hard to reverse, that limits or changes your own later choice. The aim is to change what the other player does.

Picture an army that lands and burns its own boats. The opposing side now knows these soldiers cannot retreat, so it must expect a hard fight and may choose to avoid one.

<!-- tapestry-visual:start id=ch07.it06.v1 -->
![Left, an army's boats burn on a beach as an opposing commander watches and holds back. Right, a baker stands by a permanent brick oven as a would-be rival looks in and walks away.](Attachments/ch07_it06_v1.jpg)
*Burned boats and a built-in oven: a visible step that cannot be undone changes the rival's forecast.*
<!-- tapestry-visual:end id=ch07.it06.v1 -->

**How the picture maps:** the army is Rosa, the burning boats are money sunk into an oven she cannot resell, and the watching opponent is Ben.

**Where it breaks:** burning boats removes the retreat option. Rosa's oven does **not** remove the option to share. It only helps if it makes fighting pay her more than sharing.

### Worked → Faded Practice + Misconception Repair

#### Worked example: Rosa's oven

Before Ben decides, Rosa may install a large built-in oven. It cannot be resold, and Ben can see it.

- It costs her 2 per month **whatever happens**.
- In a price war she sells far more bread, and the oven saves her 4 in baking costs.
- If she shares the market or has it to herself, the extra oven sits idle.

**Step 1. Recalculate Rosa's payoffs with the oven.** The cost applies to every outcome, and the saving applies only to a war.

| Outcome | Rosa without oven | Rosa with oven |
| --- | --- | --- |
| Ben stays out | 10 | 10 − 2 = **8** |
| Share | 4 | 4 − 2 = **2** |
| Price war | 1 | 1 − 2 + 4 = **3** |

**Step 2. Solve Rosa's last choice.** With the oven, war (3) beats sharing (2). The threat is now credible.

**Step 3. Step back to Ben.** Opening leads to a war and −2. Staying out gives 0. He stays out.

**Step 4. Step back to Rosa's first choice.** With the oven she ends with 8. Without it, Ben opens and she gets 4. She installs it.

**Why it worked:** the 2 is paid in every outcome, so once spent it is a sunk cost and cannot tip the later choice. The **4 saved only during a war** is what flips it.

#### Your turn: Nora's laundromat

Leo is thinking of opening a laundromat near Nora's. Without any investment:

| Outcome | Leo | Nora |
| --- | --- | --- |
| Leo stays out | 0 | 12 |
| Leo opens, Nora shares | 4 | 5 |
| Leo opens, price war | −3 | 2 |

Nora can first install extra built-in washers that cannot be resold and that Leo can see. They cost 3 per month in every outcome and save her 2 during a price war only.

> [!question] Faded Step  
> Step 1 is done for you: with washers, Nora gets **9** if Leo stays out, **2** if she shares, and 2 − 3 + 2 = **1** in a war.
>
> Finish it. What does Nora do if Leo opens? What does Leo do? Should Nora install the washers? How large would the war saving need to be to change the result?

> [!check]- Answer & Why
>
> - **Nora shares**, because 2 beats 1. The threat is still not credible.
> - **Leo opens**, because 4 beats 0.
> - **Nora should not install.** She would get 2 instead of 5. She pays for the washers and deters nobody.
> - **The saving must exceed 3.** War must beat sharing: 2 − 3 + saving > 5 − 3, so saving > 3.
>
> Spending a lot is not the same as committing. The spending must change which later choice is best.

#### Misconception repair: "A loud enough threat will scare them off"

**This is false when carrying out the threat would hurt the threatener and the rival knows it.** Volume changes no payoff. A Rosa who would fight and a Rosa who would not can both shout the same words at no cost, so the words do not separate them.

Talk could be backed by something real. Suppose Ben is unsure whether Rosa enjoys beating rivals so much that she would fight anyway. If he puts that chance at $p$, his chance-weighted profit from opening is:

$$
p(-2) + (1-p)(3) = 3 - 5p
$$

He stays out if $p > 0.6$. What deters him here is his **belief about what Rosa will want**, and it takes evidence to move that belief.

#### Who else is affected?

Rosa's commitment protects her profit by acting as a barrier to entry. Buyers may lose a second bakery and lower prices, and the oven uses resources mainly to keep a rival away. This is why competition authorities may care about some entry-blocking investments. An investment that also lowers everyday costs or improves the product is much harder to judge.

### Exit Check (Production & Transfer)

> [!question] Explain and Apply  
> A city council is voting on a new per-order fee for a delivery platform. The platform announces, "Pass it and we leave."
>
| Outcome | City's benefit score | Platform's profit (millions) |
| --- | --- | --- |
| No fee | 4 | 9 |
| Fee, platform stays | 8 | 5 |
| Fee, platform leaves | 1 | 0 |
>
> 1. Predict the vote and the platform's response. Explain causally why the announcement does or does not matter.
> 2. Before the vote, the platform signs a public, unbreakable contract: it must pay investors 7 million if it operates under any such fee. Solve again.
> 3. Name one change to that contract that would destroy its effect.

> [!check]- Answer & Why  
> **1. The council passes the fee and the platform stays.** After the fee passes, staying earns 5 and leaving earns 0, so the threat is not credible. The council compares 8 (fee, platform stays) with 4 (no fee). The announcement changes neither of the platform's later payoffs.
>
> **2. The council rejects the fee.** Staying now earns 5 − 7 = −2, so leaving (0) is better. The council compares 1 (fee, platform leaves) with 4 (no fee). The platform keeps 9 and never pays the penalty.
>
> Rosa paid for her oven in every outcome. This penalty is paid only if the platform backs down, so a commitment can work without costing anything on the predicted path.
>
> **3. Any one of these:** the platform can cancel it after the vote, the council never learns of it, or the penalty is below 5, which leaves staying better than leaving.

### Retention Anchors

**Core primitives**

- **Game tree:** who moves, in what order, with what payoffs.
- **Backward induction:** solve the last choice first, then step back.
- **Credible threat:** one the threatener will want to carry out when the time comes.
- **Commitment:** an earlier, hard-to-reverse action that changes or limits your later choice.

**Causal chain**

Visible, irreversible action → later payoffs change → later best choice changes → rival's forecast changes → rival's choice changes.

**Boundary conditions**

- A commitment must be **seen**, **hard to undo**, **strong enough** to flip the later choice, and **worth its cost**.
- The predictions here assume a one-time encounter where both players know the payoffs and care about what the numbers show.
- A firm facing many newcomers in turn may fight to build a reputation. One small tree does not capture that.
- If the later chooser gains exactly the same from both options, the tree alone does not settle the prediction.

**One question to carry forward:** "When the time comes, would they really want to do it?"

## Bidding in a Second-Price Auction

## Bidding in a Second-Price Auction

### Advance Organizer

**Where you are:** Chapter 7 of 9 (Strategic Choice: Games and Auctions), Unit 50 of 57.

**What you bring:**

- **Gains from trade** (ch01.it04): a voluntary sale can leave both buyer and seller better off.
- **Dominance and Nash equilibrium** (ch07.it02): a dominant choice serves you best whatever others do, and a Nash equilibrium is a set of choices where nobody gains by changing alone.

**The problem:** You want something, you must write down one bid, and you cannot see anyone else's. What number should you write? Usually that depends on guessing what others will do. Under one particular pricing rule, it does not.

**Three terms first:**

| Term | Plain meaning |
| --- | --- |
| **Private value** | The most the item is worth to *you*, in money. You know it, and hearing what others think would not change it. It is your willingness to pay. |
| **Second-price sealed bid** | Everyone submits one secret bid. The highest bid wins, but the winner pays the **second-highest** bid. |
| **Truthful bidding dominance** | Bidding exactly your private value is never worse than any other bid, and is sometimes better. |

If you win, your **gain** is your value minus the price. If you lose, you pay nothing and your gain is zero.

> [!question] Entry Prediction  
> Maya, a delivery rider, is bidding on a used scooter. It is worth $500 to her. A friend says: "Bid $700. You'll win more often, and you only pay the second price anyway."
>
> Compared with bidding $500, can bidding $700 make her better off? Can it make her worse off? Commit to an answer, and name one rival bid that supports it.

> [!check]- Answer & Why  
> It can never make her better off, and it can make her worse off.
>
> Suppose the best rival bid is $650. With $700 she wins and pays $650 for something worth $500, so she loses $150. With $500 she would have lost the auction and lost no money.
>
> The friend is right that she wins more often. The mistake is assuming that every extra win is a good one.

### Concrete-to-Abstract Model

#### One auction, several bids

The rivals bid $420 (Theo) and $350 (Lin). Hold those fixed and change only Maya's bid.

| Maya's bid | Does she win? | Price she pays | Her gain |
| --- | --- | --- | --- |
| $900 | Yes | $420 | $80 |
| $500 | Yes | $420 | $80 |
| $430 | Yes | $420 | $80 |
| $400 | No | nothing | $0 |

Three very different winning bids give the same price and the same gain. **Her bid decided whether she won. It did not decide what she paid.**

This also connects to gains from trade. Suppose the seller would have accepted as little as $200 and Maya bids $500. The seller gains $420 − $200 = $220, Maya gains $80, and total surplus is $300.

If Maya bids $400 instead, the scooter goes to Theo. If $420 is Theo's true value, total surplus falls to $220. The scooter has gone to someone who values it less, and $80 of possible gain is lost.

#### The structure

Only one rival number matters to you: the **highest rival bid**, called $R$. Your value is $V$ and your bid is $b$.

```mermaid
flowchart LR
    B["Your bid b"] --> C{"Is b above R?"}
    R["Highest rival bid R"] --> C
    C -- "No" --> L["Your gain is 0"]
    C -- "Yes" --> W["Your gain is V minus R"]
    R -- "sets your price" --> W
    V["Your private value V"] -- "sets the item's worth" --> W
```

Notice the missing arrow: nothing runs from your bid to your price.

#### The invariant

You would *like* to win whenever $R$ is below $V$, because $V - R$ is positive. You would like to lose whenever $R$ is above $V$, because winning would cost more than the item is worth.

Your bid is simply the **cutoff**: you win if $R$ falls below it. So put the cutoff where you want it, at $b = V$. You do not need to know $R$ to do this.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: is bidding high ever better?

Maya's value is $500. Compare a $600 bid with a truthful $500 bid.

**Step 1: Reduce all rivals to one number, $R$.** You win or lose only by comparison with the best of them, and that same bid sets your price.

**Step 2: Cut the possible values of $R$ at the two bids.** The two bids can produce different winners only when $R$ lies between them.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 170" width="100%" role="img" aria-label="Number line of the highest rival bid comparing a bid of 600 with a truthful bid of 500 (svg_diagram)">  
<title>Bidding 600 when your value is 500 (svg_diagram)</title>  
<text x="360" y="22" text-anchor="middle" font-size="15" font-weight="bold" fill="currentColor">Value 500: bid 600 versus bid 500 (svg_diagram)</text>  
<rect x="40" y="42" width="320" height="54" fill="`#888888`" fill-opacity="0.18" />  
<rect x="360" y="42" width="160" height="54" fill="`#e8590c`" fill-opacity="0.35" />  
<rect x="520" y="42" width="160" height="54" fill="`#888888`" fill-opacity="0.18" />  
<g font-size="13" text-anchor="middle" fill="currentColor">  
<text x="200" y="65">Same result</text>  
<text x="200" y="83">both bids win and pay R</text>  
<text x="440" y="65" font-weight="bold">600 is WORSE</text>  
<text x="440" y="83">wins at a loss</text>  
<text x="600" y="65">Same result</text>  
<text x="600" y="83">both bids lose</text>  
<text x="360" y="134">Value: 500</text>  
<text x="520" y="134">High bid: 600</text>  
<text x="360" y="161">Highest rival bid R rises to the right →</text>  
</g>  
<line x1="40" y1="108" x2="680" y2="108" stroke="currentColor" stroke-width="2" />  
<line x1="360" y1="42" x2="360" y2="118" stroke="currentColor" stroke-width="2" />  
<line x1="520" y1="42" x2="520" y2="118" stroke="currentColor" stroke-width="2" />  
</svg>

**Step 3: Test one value of $R$ in each region.**

| Rival's best $R$ | Gain from bidding $500 | Gain from bidding $600 | Why |
| --- | --- | --- | --- |
| $450 (below both) | $50 | $50 | Both win and pay $450 |
| $550 (between) | $0 | −$50 | Only the high bid wins, and it overpays |
| $650 (above both) | $0 | $0 | Both lose |

**Step 4: Conclude.** The high bid ties in two regions and is worse in the third. It is better in none.

**Step 5: Generalize.** For any $b > V$, the only new wins occur when $R$ is between $V$ and $b$. There the gain $V - R$ is negative.

*Ties:* if two top bids are equal, assume a coin flip picks the winner. This does not change the conclusion. A tie at your true value gives zero gain whether you win or lose.

> [!question] Faded step: now test bidding low  
> An item is worth $800 to you. Compare a $650 bid with a truthful $800 bid.
>
> 1. Where do you cut the range of $R$?
> 2. Find both gains when $R$ is $600, $720 and $900.
> 3. State the conclusion and its cause.

> [!check]- Answer & Why
>
> 1. Cut at $650 and $800, the only places where the outcome can change.
> 2. The gains are:
>
| $R$ | Bid $800 | Bid $650 |
| --- | --- | --- |
| $600 | $200 | $200 |
| $720 | $80 | $0 |
| $900 | $0 | $0 |
>
> 3. Bidding low is never better and is sometimes worse. It does not reduce your price when you win, because $R$ sets the price. Its only new effect is to give up wins where $R$ is between your low bid and your value, and each of those wins was profitable.

#### Misconception repair

**Claim:** "Bidding above my value can only help, because the winner pays the second price."

**What is right:** you never pay your own bid, and a higher bid does win more often.

**What is wrong:** the second price can itself be higher than your value. Raising your bid from $V$ to $b$ adds wins only where $R$ lies between them, so **every added win is a losing one**.

Chances make the cost visible. Take Maya's $500 value, and suppose $R$ is $450 half the time, $550 with chance 0.3, and $650 with chance 0.2.

| Her bid | Chance-weighted average gain |
| --- | --- |
| $500 | 0.5(50) = **$25** |
| $600 | 0.5(50) + 0.3(−50) = **$10** |
| $700 | 0.5(50) + 0.3(−50) + 0.2(−150) = **−$20** |

Different chances would change these averages, but not the ranking rule: the truthful bid is never behind.

#### Put both directions into one payoff table

Value is $500. Rows are your bid, columns are the best rival bid, and each cell is your gain in dollars.

| Your bid | $R$ = 350 | $R$ = 450 | $R$ = 550 | $R$ = 650 |
| --- | --- | --- | --- | --- |
| 400 | 150 | 0 | 0 | 0 |
| **500** | **150** | **50** | **0** | **0** |
| 600 | 150 | 50 | −50 | 0 |

Read down each column: the $500 row is always at least as high as the others. Game theorists call such a choice **weakly dominant**, meaning never worse and sometimes better.

If everyone bids their own value, no one can gain by changing alone, so this is a Nash equilibrium. It need not be the only one. But it is the one that does not require you to guess correctly what others will do.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain why truthful bidding is safe here. Use the words **cutoff** and **price**.

> [!check]- Answer & Why  
> A sound answer: "My bid is only the cutoff that decides whether I win. The highest rival bid sets the price. Setting the cutoff at my value wins every profitable case and avoids every loss-making one."
>
> The key causal link is that changing your bid cannot change your price for a given win.

> [!question] 2. Transfer: a platform labor auction  
> A delivery platform offers one evening shift. Riders submit secret asking prices. The **lowest** ask gets the shift and is paid the **second-lowest** ask. The least you would accept for the shift is $60.
>
> Should you ask $75, $60 or $45? Argue both directions.

> [!check]- Answer & Why  
> Ask $60. Let $R$ be the lowest rival ask. If you win, you are paid $R$ and your gain is $R - 60$.
>
> - **Asking $75:** if $R$ = $70, a $60 ask wins and gains $10, but $75 loses the shift. Asking more does not raise your pay when you win.
> - **Asking $45:** if $R$ = $50, you win and are paid $50 for work you value at $60, a loss of $10.
>
> Outside the range between your alternative ask and $60, the result is the same as asking truthfully. The auction is reversed, but the logic holds: your number decides whether you win, and someone else's sets your pay.

> [!question] 3. Diagnose a changed pricing rule  
> A seller announces: "The highest bid wins and pays the **average of the top two bids**." Your value is $500. Is truthful bidding still dominant? Give one case that proves your answer.

> [!check]- Answer & Why  
> No. Suppose $R$ = $300.
>
> - Bid $500: you pay (500 + 300) / 2 = $400 and gain $100.
> - Bid $350: you pay (350 + 300) / 2 = $325 and gain $175.
>
> Your bid now affects your price, so the missing arrow in the diagram has appeared. A lower bid saves money when it still wins, but risks losing when rivals bid more. The best number now depends on what you expect others to do.

### Retention Anchors

**Core primitives**

- **Private value $V$:** what the item is worth to you.
- **Second-price sealed bid:** secret bids, highest wins, pays the second-highest.
- **Truthful bidding dominance:** $b = V$ is never worse than any other bid.

**Causal edges**

- Your bid → whether you win.
- Highest rival bid → what you pay.
- Bid above $V$ → extra wins, all at a loss.
- Bid below $V$ → missed wins, all of them profitable.
- Everyone truthful → the item goes to the person who values it most.

**Boundary conditions**

- "Never worse" does not mean you will win or gain.
- The argument needs a private value. If learning others' bids would change what the item is worth to you, it does not cover your case.
- It needs a price your bid cannot influence. A seller who peeks at your bid and slips in a fake bid just below it breaks this protection.
- It does not carry over automatically to other pricing rules. Always ask: **can my own bid change what I pay?**

## First-Price Shading and the Winner's Curse

## First-Price Shading and the Winner's Curse

### Advance Organizer

You already know one auction rule: the second-price sealed bid. This unit changes two things, one at a time.

| Question | What changes | New idea |
| --- | --- | --- |
| What if the winner pays **their own** bid? | The payment rule | **Bid shading** |
| What if nobody knows what the item is worth? | The information | **Common value** and the **winner's curse** |

Three refreshers:

- **Chance-weighted average:** multiply each outcome by its chance, then add the results.
- **The used motorbike:** a seller saying "yes" to your price is itself news, because owners of bad bikes say yes more readily.
- **Second-price auction:** the top bidder wins but pays the runner-up's bid, so bidding your true value is a dominant strategy.

The problem solved here is how to bid when your own bid sets your price, and when winning tells you something you did not want to hear.

> [!question] Entry Prediction  
> A sealed jar of cash is auctioned. Five people each estimate its contents. Each person's estimate is sometimes high and sometimes low, but **right on average**. Everyone bids exactly their estimate, and the highest bidder pays their own bid.
>
> Over many such jars, will the winners gain, break even, or lose? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **They lose.** The estimates are right on average, but the auction does not pick an average estimate. It picks the **highest** one, and the highest of five is usually too high. Step 3 below puts a number on the loss.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Why bid below your value?

A **first-price sealed-bid auction** works like this: each bidder submits one hidden bid, the highest bid wins, and the winner pays what they bid.

Mara values a market-stall permit at $100. This is a **private value**: she knows what it is worth to her. If she bids $100 and wins, she pays $100 for something worth $100 to her and gains nothing.

So she bids less than her value. This is **bid shading**. The trade-off is that a lower bid earns more if it wins but wins less often.

**Worked example.** Suppose her one rival's bid is equally likely to be anywhere from $0 to $100. Then a bid of $60 wins with a 60% chance.

| Mara's bid | Chance of winning | Gain if she wins | Chance-weighted gain |
| --- | --- | --- | --- |
| $100 | 100\% | $0 | $0 |
| $80 | 80\% | $20 | $16 |
| $60 | 60\% | $40 | $24 |
| **$50** | **50\%** | **$50** | **$25** |
| $40 | 40\% | $60 | $24 |
| $20 | 20\% | $80 | $16 |

Why does the best bid sit in the middle? Raising a bid has a marginal benefit (more chances to win) and a marginal cost (paying more in the cases you would have won anyway). That cost resembles a seller's price cut on earlier units. Mara should raise her bid only while the benefit covers the cost.

#### Step 2: When everyone shades

Now let the rival think too. Suppose there are two bidders, each value is equally likely to be anywhere from $0 to $100, and each cares only about average gain.

**Claim:** "both bid half their value" is a Nash equilibrium.

**Test it for a unilateral deviation.** If the rival bids half their value, rival bids run from $0 to $50. A bid of $40 therefore wins 40 out of 50 times, or 80\%. If your value is $80:

| Your bid | $20 | $30 | **$40** | $50 |
| --- | --- | --- | --- | --- |
| Chance of winning | 40% | 60% | **80%** | 100% |
| Gain if you win | $60 | $50 | **$40** | $30 |
| Chance-weighted gain | $24 | $30 | **$32** | $30 |

Half your value is your best response, and the same holds for your rival.

> [!question] Faded step  
> Your value is now $60 and the rival still bids half their value. Compare bids of $20, $30 and $40. Which is best?

> [!check]- Answer & Why
>
> - $20: 40\% × $40 = $16
> - **$30: 60\% × $30 = $18**
> - $40: 80\% × $20 = $16
>
> $30 is best, again half your value. Going higher buys extra wins at too high a price, and going lower gives up too many wins.

The "half" is specific to this setup. With more rivals you shade **less**, because a low bid is more likely to be beaten. Under the same assumptions with $n$ bidders, the equilibrium bid is $\frac{n-1}{n}$ of your value: half with 2 bidders, four-fifths with 5.

#### Step 3: The jar nobody can see inside

The jar is different from the permit. It holds the same amount of money whoever wins it, but no bidder knows the amount. This is a **common value**: one worth, shared by all, seen only through imperfect estimates.

Say the jar truly holds $100. Each estimate is off by −$20, $0 or +$20, each equally likely, and one person's error has no link to another's.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 190" width="100%" role="img">  
<title>Five estimates around a true value of 100, with the highest one winning (svg_diagram)</title>  
<line x1="40" y1="130" x2="480" y2="130" stroke="currentColor" stroke-width="2" />  
<line x1="260" y1="35" x2="260" y2="138" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
<text x="260" y="22" text-anchor="middle" fill="currentColor" font-size="14">true value: 100</text>  
<circle cx="100" cy="112" r="8" fill="currentColor" />  
<circle cx="260" cy="112" r="8" fill="currentColor" />  
<circle cx="260" cy="90" r="8" fill="currentColor" />  
<circle cx="260" cy="68" r="8" fill="currentColor" />  
<circle cx="420" cy="112" r="9" fill="`#e8590c`" />  
<circle cx="420" cy="112" r="15" fill="none" stroke="`#e8590c`" stroke-width="2" />  
<text x="420" y="82" text-anchor="middle" fill="`#e8590c`" font-size="14">wins: 20 too high</text>  
<text x="100" y="152" text-anchor="middle" fill="currentColor" font-size="13">80</text>  
<text x="260" y="152" text-anchor="middle" fill="currentColor" font-size="13">100</text>  
<text x="420" y="152" text-anchor="middle" fill="currentColor" font-size="13">120</text>  
<text x="260" y="178" text-anchor="middle" fill="currentColor" font-size="13">The five estimates average 100. The auction picks 120.</text>  
</svg>

With just two bidders, list all nine equally likely cases and record the **higher** error:

| Your error ↓ / Rival's error → | −20 | 0 | +20 |
| --- | --- | --- | --- |
| **−20** | −20 | 0 | +20 |
| **0** | 0 | 0 | +20 |
| **+20** | +20 | +20 | +20 |

The higher error is +20 in five cases, 0 in three and −20 in only one. Its average is $(5 \times 20 - 1 \times 20)/9 \approx +8.9$.

The same counting for more bidders gives:

| Bidders | 1 | 2 | 5 | 10 |
| --- | --- | --- | --- | --- |
| Average error of the highest estimate | $0 | +$8.9 | +$17.3 | +$19.7 |

Each person is right on average, but **the winner is not**. If everyone bids their raw estimate, winners among five bidders lose about $17.30 per jar on average. This loss from failing to allow for what winning reveals is the **winner's curse**.

#### Step 4: The abstract rule

$$
\text{bid} = \text{estimate} - \text{winning discount} - \text{profit margin}
$$

- The **winning discount** corrects your belief: "If I win, my estimate was probably the high one."
- The **profit margin** is ordinary bid shading: "I want to pay less than I think it is worth."
- With a private value, the winning discount is zero.

**Worked example.** Five bidders, the error pattern above, and your estimate is $150. Assume that everyone bids higher when their estimate is higher, and that before looking you had no reason to favour one true value over nearby ones.

1. **Imagine you have won.** Why first? Your bid only costs you money in that case.
2. **Apply the discount.** The jar is then worth on average $150 - 17.3 = 132.7$.
3. **Treat $132.70 as your ceiling.** Paying more loses money on average.
4. **Subtract a margin.** If you choose $10, bid about $122.70. The $10 is an illustration, not a calculated best margin.

> [!question] Faded example  
> Same error pattern, **two** bidders, and your estimate is $70. You want a $5 margin. What do you bid, and what is wrong with bidding $70?

> [!check]- Answer & Why  
> The discount is $8.90, so your ceiling is $70 - 8.9 = 61.1$. With a $5 margin, bid about **$56.10**.
>
> Bidding $70 ignores that winning makes a high error more likely. Among raw-estimate bidders in this two-person auction, the winner loses $8.90 on average.

### First-Principles Mechanism & Misconceptions

```mermaid
flowchart TD
    V["True value: same for all, unknown"] --> E["Each estimate = true value + own error"]
    E --> R["Higher estimate leads to higher bid"]
    R --> W["Highest bid wins"]
    N["More bidders"] -->|"pushes the top error higher"| W
    W --> S["Winner likely had a large upward error"]
    S --> Q{"Did the bid allow for this?"}
    Q -->|"No"| L["Overpays on average"]
    Q -->|"Yes"| P["Avoids the curse on average"]
```

**Why it happens:** winning is a filter. It does not change the jar or your estimate. It changes **which situations you end up paying in**, and those lean toward the ones where you guessed high.

**Predict → Refute → Repair**

> [!question] Predict  
> You outbid four others for the jar. A friend says, "You won, so your estimate must have been good." Using the five-bidder case, what is the chance your estimate was too high?

> [!check]- Answer & Why  
> About **87%** (211 of 243 equally likely error combinations have at least one +20 error). The chance it was exactly right is about 13%, and the chance it was too low is under 1%.
>
> **Refute:** winning does not confirm your estimate. It shows that nobody else's estimate led them to bid above you, which is a warning.
>
> **Repair:** before bidding, ask, "If I learn that I have won, what will I then think it is worth?" Bid from that number.

**Boundary conditions**

- The curse needs an **uncertain** value, **differing** estimates and a winner picked by those estimates. If everyone knows the jar holds $100, there is nothing to misjudge.
- Correcting protects you **on average**. A careful bidder can still lose on a particular jar.
- Many real items mix both kinds of value. A house has a personal value to you and an uncertain resale value shared with others.
- More competition does not repair this information problem. With more bidders, the top estimate tends to be further off.

This was noticed in real markets: in 1971, three petroleum engineers (Capen, Clapp and Campbell) argued that winners of oil-drilling rights were often earning poor returns for this reason.

### Contrasting Cases

|  | **Private value** | **Common value** |
| --- | --- | --- |
| **First-price** (pay your bid) | A permit for your own stall: shade for margin, no winning discount | A jar of cash: winning discount **and** margin |
| **Second-price** (pay runner-up) | Bid your true value | Discount your estimate; bidding it raw is no longer dominant |

The bottom-right cell matters. "Bid your value" relied on knowing your value. In the five-person jar case, raw-estimate bidders paying the second-highest bid still lose about $9.90 on average. The rule softens the problem without removing it.

**The mirror image.** A city asks five firms to bid on repairing a bridge and hires the **lowest** bid. The true cost is similar for all but uncertain. The winner is likely the firm that **underestimated** the cost most, so each firm should raise its bid to correct for winning.

**Non-example.** You bid on dinner with an old friend at a charity auction. Someone else's lower bid says nothing about how much you enjoy your friend's company. You may shade, but there is no winner's curse.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in two or three sentences how every bidder can be right on average while the winner overpays.

> [!check]- Answer & Why  
> "Right on average" describes all of a bidder's estimates, including the ones that lose. Payment happens only on winning, and winning is more likely when the estimate is high. Among winning cases, errors therefore lean upward.

> [!question] 2. Discrimination  
> Which carry a winner's curse risk?  
> (a) A painting you will hang at home and never sell.  
> (b) An unopened storage unit that every bidder plans to resell.  
> (c) A lowest-bid contract to clear storm debris of unknown volume.

> [!check]- Answer & Why
>
> - **(a) Little or none.** The value is your own taste, so others' bids do not change it. In a first-price sale you would still shade.
> - **(b) Yes.** The resale worth is shared and uncertain, and the highest estimate wins.
> - **(c) Yes, mirrored.** The lowest cost estimate wins, so the danger is bidding too **low**.

> [!question] 3. Novel transfer  
> A firm is bidding a fixed fee to run a city's parking lots and keep the takings. Takings are uncertain. Last time there were two bidders; now there are eight. A manager says, "More rivals, so we must raise our bid." Diagnose this, and say what happens if the city publishes detailed past traffic counts.

> [!check]- Answer & Why  
> Two forces pull in opposite directions. More rivals favour a smaller **margin**, but they also call for a larger **winning discount**, because beating seven firms suggests a higher error than beating one. Raising the bid without the second correction risks overpaying. Which force is larger depends on the details.
>
> Traffic counts shrink estimation errors. That shrinks the needed discount and lets careful bidders bid closer to their estimates. A firm that had badly overestimated would also be likely to bid less than before.

> [!question] 4. Spiral link  
> What do the used-motorbike buyer and the auction winner have in common?

> [!check]- Answer & Why  
> Each completes a deal partly **because of what someone else knows or believes**. The buyer gets a "yes" more often when the bike is bad. The bidder gets a win more often when their estimate is too high. In both cases, value the item **assuming the deal goes through**, then decide what to offer.
>
> As in the markets that surprised you in Chapter 1, the obvious reading ("I got it, great") can point the wrong way.

### Retention Anchors

**Primitives**

- **Bid shading:** bidding below what you think the item is worth, to leave a gain if you win.
- **Common value:** one true worth for all bidders, known only through estimates.
- **Winner's curse:** overpaying on average because you did not allow for what winning reveals.

**Causal edges**

- Own bid sets the price → shade.
- More rivals, private values → less shading.
- More rivals, common value → larger winning discount.
- Highest estimate wins → winner's estimate leans high.
- Lowest cost bid wins → winner's cost estimate leans low.

**Refuted**

- "I won, so I was right." Winning is evidence that your estimate may be high.
- "Second-price means I just bid my number." That holds when you know your private value.
- "Right on average is enough." You pay only in the cases where you win.

## Chapter 7 Synthesis: Strategic Choice: Games and Auctions

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Strategic interdependence: my payoff depends on your choice"] --> B["Write down players, choices, payoffs"]
    B --> C{"Does a later mover see the earlier move?"}

    C -- "No" --> D["Find each side's best responses"]
    D --> E["Nash equilibrium: no profitable solo switch"]
    E --> F["Dominant strategies: possible prisoner's dilemma"]
    E --> G["Several equilibria: coordination or chicken"]
    E --> H["No pure equilibrium: mixed strategies"]
    G --> I["Expectations, focal points, history select one"]

    C -- "Yes" --> J["Backward induction: solve the last move first"]
    J --> K["Only credible threats count"]
    K --> L["Commitment changes a later best choice"]
    L -. "can settle a standoff" .-> G

    M["Penalties or binding rules"] --> N["Payoffs or available choices change"]
    N --> D

    A --> O["Auctions: rivals' information is hidden"]
    O --> P{"Can my bid change the price I pay?"}
    P -- "No, and my value is private" --> Q["Bid your value"]
    P -- "Yes" --> R["Shade the bid"]
    O --> S{"One true worth, known only by estimates?"}
    S -- "Yes" --> T["Lower your estimate to allow for the winner's curse"]
```

**The thread through the chapter:** ask what the other side will do, check whether anyone would want to switch, and then ask what could change that answer.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A: Best response** vs **B: Dominant strategy** | You are replying to *one* given rival choice | One choice is strictly best against *every* rival choice | "I have no dominant strategy, so I have no good reply" |
| **A: Strictly dominant** vs **B: Never worse** (weakly dominant) | It always pays more than the alternatives | It pays at least as much, sometimes exactly the same (truthful second-price bid) | Reading "never worse" as "always wins" or "always gains" |
| **A: Prisoner's dilemma** vs **B: Chicken** | Grabbing is best whatever the rival does | You would rather yield if the rival pushes | Calling every bad clash a prisoner's dilemma |
| **A: Coordination** vs **B: Chicken** | Each side wants to **match** | Each side wants to push while the **other** gives way | Assuming a focal point removes the conflict of interest |
| **A: Pure strategy** vs **B: Mixed strategy** | At least one set of certain choices is stable (mixing may also exist) | Every set of certain choices tempts someone to switch | Using your own payoffs to find your own mixing chance |
| **A: Payoff table** vs **B: Game tree** | Choices are made without seeing the other's move | A later player sees the earlier move | Believing a threat without checking the last step |
| **A: Cheap threat or promise** vs **B: Commitment** | Words leave later payoffs unchanged | A visible, hard-to-undo action changes later choices | Treating a loud statement as binding |
| **A: Second-price** vs **B: First-price** | The highest rival bid sets your price | Your own bid sets your price | Bidding your full value in first-price and gaining nothing |
| **A: Private value** vs **B: Common value** | Rivals' information would not change what the item is worth to you | Their estimates would tell you something about its worth | Forgetting that winning suggests your estimate was high |

### Interleaved Practice Set

> [!question] Problem 1: One town, one bakery  
> Two bakers, Ana and Ben, each choose whether to open in a small town. Payoffs are (Ana, Ben).
>
|  | Ben: Open | Ben: Stay out |
| --- | --- | --- |
| **Ana: Open** | (−4, −4) | (6, 0) |
| **Ana: Stay out** | (0, 6) | (0, 0) |
>
> a) Find the pure-strategy Nash equilibria. What kind of game is this?  
> b) Ana can first sign a lease that cannot be cancelled and that Ben will see. The payoffs above already include rent. What happens?  
> c) Would announcing "I will definitely open" work just as well?

> [!check]- Answer & Why  
> a) The equilibria are **(Open, Stay out)** and **(Stay out, Open)**. This is **chicken**: each wants the other to give way, and both opening is worst.
>
> b) Ana is now locked into Open. Ben compares −4 with 0 and stays out. Ana gets 6. The lease works because it is visible, hard to undo, and removes her option to back down.
>
> c) Not on the facts given. An announcement leaves her free to stay out. It might act as a focal point, but Ben could announce the same thing.

> [!question] Problem 2: The half-strength fine  
> Two fishers each choose to Restrain or Grab.
>
|  | B: Restrain | B: Grab |
| --- | --- | --- |
| **A: Restrain** | (10, 10) | (3, 14) |
| **A: Grab** | (14, 3) | (6, 6) |
>
> a) Show that this is a prisoner's dilemma.  
> b) A village rule imposes an expected penalty of **3.5** on anyone who grabs. What game is it now?  
> c) How large must the expected penalty be to make restraint dominant?

> [!check]- Answer & Why  
> a) $T=14 > R=10 > P=6 > S=3$. Grab is dominant for both, yet (6, 6) is worse for each than (10, 10).
>
> b) Subtract 3.5 from a player's payoff only when that player grabs:
>
|  | B: Restrain | B: Grab |
| --- | --- | --- |
| **A: Restrain** | (10, 10) | (3, 10.5) |
| **A: Grab** | (10.5, 3) | (2.5, 2.5) |
>
> If the other restrains, grab (10.5 > 10). If the other grabs, restrain (3 > 2.5). It is now **chicken**, with two pure equilibria in which exactly one fisher grabs. A weak penalty changed the type of game without securing cooperation.
>
> c) It must exceed both $T-R=4$ and $P-S=3$, so it must be **greater than 4**.

> [!question] Problem 3: A strange but stable auction  
> In a one-time second-price sealed-bid auction, Ana values a lamp at $80 and Ben values it at $60. These are private values. For this exercise, each knows the other's value. Ana bids $50 and Ben bids $90.
>
> a) Is this a Nash equilibrium?  
> b) Does the lamp go to the person who values it most?  
> c) Is Ben's $90 bid a good general strategy?

> [!check]- Answer & Why  
> a) **Yes.** Ben wins, pays $50, and gains $10. Any bid above $50 leaves that unchanged, and lowering it cannot earn him more. Ana could win only by bidding above $90, which would mean paying $90 for something worth $80 to her.
>
> b) **No.** A stable outcome need not give the item to the highest-value bidder.
>
> c) **No.** If Ana had bid $80, Ben would win, pay $80, and lose $20. Bidding $60 is never worse than bidding $90. A Nash equilibrium tests a reply to *these particular* bids, while dominance compares choices against *all* rival bids.

> [!question] Problem 4: Fare checks  
> A rider chooses to Pay or Dodge. Paying gives the rider −2. Dodging gives 0 if unchecked and −10 if checked. An inspector gets +9 for checking a dodger, −3 for checking a payer, and 0 for not checking. Both compare average payoffs.
>
> a) Find the checking chance and the share of dodging in the mixed equilibrium.  
> b) The fine rises so that being caught gives −20. The inspector's payoffs stay the same. What changes?  
> c) With the original −10, the company makes a public, binding rule to check 30% of the time. What does the rider do?

> [!check]- Answer & Why  
> a) Let $p$ be the checking chance. The **rider's** indifference gives $-10p=-2$, so $p=20\%$. Let $q$ be the dodging share. The **inspector's** indifference gives $9q-3(1-q)=0$, so $q=25\%$.
>
> b) Checking falls to **10%**, because $-20p=-2$. Dodging stays at **25%**, because the inspector's payoffs did not change.
>
> c) Dodging averages $0.3\times(-10)=-3$, which is worse than −2, so the rider **pays**. The binding rule stops the inspector from reducing checks after riders start paying. This is commitment applied to a game that otherwise needs mixing.

### Novel Transfer Challenge

> [!question] The school canteen contract  
> Several firms submit sealed bids for the right to run a school canteen. The highest bid wins and pays its own bid. Nobody knows true student demand, and each firm has its own estimate.
>
> Your firm's estimate implies the following yearly profits **before the auction fee**, in thousands. After winning, you may sign a visible, binding supply contract. A snack kiosk then decides whether to enter. If it enters, you choose to Fight on price or Share the market.
>
| Your earlier choice | Kiosk stays out: (you, kiosk) | Enters, you Fight | Enters, you Share |
| --- | --- | --- | --- |
| No supply contract | (50, 0) | (10, −5) | (25, 15) |
| Sign supply contract | (45, 0) | (22, −5) | (18, 15) |
>
> a) Should you sign the contract?  
> b) A colleague says, "The canteen is worth 45 to us, so bid 45." What is wrong?  
> c) Why might your decision in (a) need checking again after you learn actual demand, before signing?

> [!check]- Answer & Why  
> a) Work backward.
>
> - **Without the contract:** after entry you Share (25 > 10). The kiosk therefore enters (15 > 0), and you get **25**.
> - **With the contract:** after entry you Fight (22 > 18). The kiosk therefore stays out (0 > −5), and you get **45**.
>
> **Sign**, because 45 > 25. The contract lowers your profit from 50 to 45 if the kiosk would stay out anyway, but its effect on the kiosk makes that cost worthwhile.
>
> b) Two things call for a **lower bid**:
>
> - **First-price shading:** bidding the full worth leaves no gain even if the estimate is right.
> - **Winner's curse:** winning suggests your demand estimate may be higher than your rivals' estimates. The 45 should be adjusted downward for what winning would reveal.
>
> The information given does not determine an exact bid.
>
> c) Lower demand could change several payoffs. Recheck whether Fight still beats Share, whether the kiosk still wants to enter, and whether the contract is still worth its cost. The auction fee is already committed after you win and is the same in every branch, so it does not change these comparisons.


# Price Wars and Unaided Market Diagnosis

## Gas Stations Across the Road

## Gas Stations Across the Road

### Advance Organizer

In **ch04.it02: Monopoly Output and Markup**, a lone seller sold less and charged more than **marginal cost**, the cost of one more unit. In **ch07.it03: The Prisoner's Dilemma in Markets**, each rival had a private reason to cut price even though both earned less when both did.

This unit follows that cut all the way down. If two sellers offer the same thing and can keep changing prices, **where does the cutting stop?**

| Market | Who sets price | What limits it |
| --- | --- | --- |
| Monopoly | one seller | buyers' willingness to pay |
| **This unit** | two sellers of identical goods | the rival's next move |

> [!question] Entry Prediction  
> Two gas stations face each other. Each pays $3.00 for every extra gallon it sells, and both now charge $4.00. Either may change its price at any time. Where do prices end up?
>
> A) Near $4.00, because neither wants a war  
> B) Around $3.50, splitting the difference  
> C) Within a few cents of $3.00  
> D) Near $3.00 only if many more stations open
>
> Pick one and write down your reason.

> [!check]- Answer & Why  
> **C**, under the conditions below. At any price comfortably above $3.00, one station can shave a penny, take every driver and earn more. That reason to cut survives until the margin is almost gone. Two sellers are enough.

### Intuition to Formalism (Concreteness Fading)

#### The road

Station A and Station B sell **identical fuel**. Drivers see both price boards, can cross the road at no cost, and buy wherever it is cheaper.

<!-- tapestry-visual:start id=ch08.it01.v1 -->
![Two matching gas stations across a road. Cars crowd the station with the slightly lower price while the other station's pumps are empty.](Attachments/ch08_it01_v1.jpg)
*Same fuel, visible prices, easy crossing: the slightly cheaper station gets the drivers.*
<!-- tapestry-visual:end id=ch08.it01.v1 -->

Together the stations face drivers who buy **1,000 gallons a day** at any price in the range we study. The rules:

- **Equal prices:** they split the drivers, 500 gallons each.
- **One cheaper:** it sells all 1,000, and either station is able to serve them all.
- **Daily profit:** (price − $3.00) × gallons sold. Rent comes later.

This setup is **price competition with identical goods**, often called *Bertrand competition* after the mathematician Joseph Bertrand.

#### The first temptation

|  | B stays at $4.00 | B charges $3.99 |
| --- | --- | --- |
| **A stays at $4.00** | A $500, B $500 | A $0, B $990 |
| **A charges $3.99** | A $990, B $0 | A $495, B $495 |

With only these two choices, cutting is better whatever the other does ($990 beats $500, and $495 beats $0). Both cut, and both end below $500. That is the prisoner's dilemma.

#### Now keep going

A **best response** is the price that earns you the most, given the rival's current price. Let the stations take turns, moving in one-cent steps.

| Move | A's price | B's price | A's profit | B's profit |
| --- | --- | --- | --- | --- |
| Start | $4.00 | $4.00 | $500 | $500 |
| A cuts | $3.99 | $4.00 | $990 | $0 |
| B cuts | $3.99 | $3.98 | $0 | $980 |
| A cuts | $3.97 | $3.98 | $970 | $0 |
| … | … | … | … | … |
| B cuts | $3.03 | $3.02 | $0 | $20 |
| A matches | $3.02 | $3.02 | $10 | $10 |

This chain of cuts is the **undercutting spiral**. At $3.02, going down to $3.01 would double A's gallons but halve its margin, so it still earns $10. No further cut pays *more*. (If A takes that equally good $3.01 instead, B matches it and the spiral stops there.)

```mermaid
flowchart TD
    A["Look at the rival's price"] --> B{"Would a one-cent undercut earn more than matching?"}
    B -- "Yes" --> C["Cut: take all the drivers"]
    C --> D["Rival now sells nothing"]
    D -- "Rival faces the same question" --> A
    B -- "No" --> E["Spiral stops within 2 cents of cost"]
```

The turn-taking is a way to *test* prices, not a claim that real stations move politely in order. A resting point is a **Nash equilibrium**: neither station can earn more by changing only its own price.

#### The general rule

Let $p$ be the shared price, $c$ the cost per gallon, $s$ the smallest price step, and $Q$ the total gallons.

- Matching earns $(p-c)\times \frac{Q}{2}$.
- Undercutting earns $(p-s-c)\times Q$.

Undercutting pays more when

$$
(p-s-c)\,Q > (p-c)\,\frac{Q}{2}
$$

Divide by $Q$, double both sides and rearrange:

$$
p - c > 2s
$$

**Invariant:** while the margin is more than two price steps, someone gains by cutting. As the step shrinks toward zero, the resting price closes in on cost. If any price at all is allowed, the only equilibrium is $p = c$. This is **price driven to marginal cost**.

### First-Principles Mechanism & Misconceptions

#### Why a penny moves so much

Total fuel buying did not change at all in our model. Each *station's* sales, however, are extremely price-sensitive, because a perfect substitute sits across the road.

Cutting from $4.00 to $3.99 is a price change of −0.25%. The cutter's gallons go from 500 to 1,000, a change of +100%. That ratio, about 400 in size, is enormous **elasticity** for one seller inside a market whose total demand does not budge.

The cutter gains a lot of volume and gives up only one cent on the gallons it already sold.

#### Refuting a tempting idea

**Predict:** "Only a market with many firms can force price down to cost." Do you agree?

> [!question] Commit first  
> What is the smallest number of sellers needed for the spiral to run, and why?

> [!check]- Answer & Why  
> **Two.** The spiral needs one rival whose customers can be captured with a tiny cut. A third or tenth station adds more would-be cutters, but the reason to cut already exists with one opponent.

**Refute:** in the table above, two stations took the margin from $1.00 to about a cent or two.

**Repair:** don't just count firms. Ask: *can a small price cut capture the rival's buyers, can the cutter serve them, and does the extra volume earn more?*

#### Boundary conditions

| If this changes | Then |
| --- | --- |
| Drivers can't see prices before pulling in | A cut attracts few or none, so price can stay above cost |
| Crossing the road is costly | A penny is too small a reason to switch |
| Fuels are not seen as the same | Some drivers stay despite a higher price |
| A station cannot serve the extra drivers | The rival keeps some customers, and the simple rule can fail |
| Costs differ | The cheaper-cost station can win while keeping a margin |

#### Second-order effects

**Who gains:** joint daily profit falls from $1,000 to $10 or $20. Drivers keep the difference. Since gallons are unchanged here, this is mainly a **transfer** from stations to drivers, not new value created. If cheaper fuel led people to buy more, total surplus would also rise.

**What about rent?** Suppose each station owes $100 a day under its current lease. At $3.02, each earns $10 toward it and loses $90. The signed rent is **sunk** for today's pricing, so selling still beats closing. When a lease comes up for renewal, rent becomes avoidable and one station may leave. The survivor can then raise price, unless a new rival can easily enter.

### Contrasting Cases

|  | Case 1: twin stations | Case 2: unequal costs | Non-example: hidden prices |
| --- | --- | --- | --- |
| Costs | $3.00 each | A $3.00, B $3.20 | $3.00 each |
| Drivers | see both prices | see both prices | must pull in to learn a price; crossing is a hassle |
| Effect of a penny cut | captures everyone | captures everyone | goes unnoticed |
| Likely resting price | $3.01 or $3.02 | A at $3.19, B at $3.20 | can remain well above $3.00 |
| Profit | tiny | A earns $190, B $0 | can be substantial |

In Case 2, A could match B at $3.20 and earn $100, but charging $3.19 earns $190. B cannot go lower without losing money. The winner's price is pinned just under the **rival's** cost.

The non-example also has two sellers and identical fuel. What is missing is the link that drives the spiral: a lower price bringing in the rival's buyers.

#### Faded example: copy shops

Two neighboring copy shops pay 2¢ per extra page and both charge 10¢. Customers buy 2,000 pages a day, split equally on ties. Prices move in 1¢ steps, and either shop can print all the pages.

**Step 1 (worked).** Matching earns 8¢ × 1,000 = $80. Charging 9¢ earns 7¢ × 2,000 = $140. Cut.

> [!question] Step 2  
> Both now charge 5¢. Does undercutting still pay? Show both profits.

> [!check]- Answer & Why  
> Matching earns 3¢ × 1,000 = $30. Charging 4¢ earns 2¢ × 2,000 = $40. **Yes**, because the doubled volume outweighs the lost cent.

> [!question] Step 3  
> Where does the spiral stop, and why there?

> [!check]- Answer & Why  
> At **3¢ or 4¢**. At 4¢, matching earns $20 and cutting to 3¢ also earns $20. The margin, 2¢, is no longer *more than* two price steps.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why is a shared price of $3.40 at the two gas stations not an equilibrium? Use numbers.

> [!check]- Answer & Why  
> Each earns $0.40 × 500 = $200. One station can charge $3.39 and earn $0.39 × 1,000 = $390. A profitable solo move exists, so $3.40 fails the **unilateral deviation test**.

> [!question] 2. Discrimination  
> Where is price most likely to be pushed near cost?  
> (a) Two side-by-side vendors selling the same bottled water with large price signs  
> (b) Two identical pharmacies in towns 40 km apart  
> (c) Ten identical food stalls that reveal prices only after you sit and order

> [!check]- Answer & Why  
> **(a)**, provided each vendor has enough bottles. A small cut is visible and switching is easy. In (b) travel protects each seller. In (c) there are many firms, but a hidden cut cannot draw buyers in.

> [!question] 3. Novel transfer: a new regulation  
> A law bans selling fuel below $3.30. Both stations cost $3.00. Predict the price, each station's profit, who gains compared with a price of $3.02, and one likely second-order effect.

> [!check]- Answer & Why  
> Both charge **$3.30**, since the **price floor** stops the spiral there. Each earns $0.30 × 500 = **$150**. Stations gain and drivers pay 28¢ more per gallon. With gallons fixed in this model, that is a transfer. Likely next: rivalry moves to free extras or faster service, or the protected margin attracts entry that thins each station's sales. If real demand fell at the higher price, there would also be deadweight loss.

> [!question] 4. Spiral link: ch07.it03  
> The first penny cut formed a prisoner's dilemma. Does "undercut" remain best at *every* rival price?

> [!check]- Answer & Why  
> **No.** A dominant strategy is best whatever the rival does. Here the best response depends on the rival's price: undercut when it is high, match when it is one cent above cost, and price higher (selling nothing) if it is below cost. The spiral is a series of best responses that ends at a Nash equilibrium.

> [!question] 5. Spiral link: ch01.it01, Four Markets That Surprise Us  
> A friend says, "With just two sellers, they must have nearly monopoly power." Explain the surprise in two sentences.

> [!check]- Answer & Why  
> Power depends on whether buyers can readily leave, as well as on the number of sellers. When identical goods, visible prices and free switching let one cent move every buyer, each of the two sellers has a strong reason to cut until price is close to cost.

### Retention Anchors

**Primitives**

- **Price competition with identical goods:** buyers go to the lower price.
- **Undercutting spiral:** each best response invites another cut.
- **Price driven to marginal cost:** with equal costs and very fine price steps, the margin nearly vanishes.

**Causal edges**

- Visible, identical, easy to switch → tiny cut captures the market → cutting pays → margin shrinks.
- Margin of two price steps or less → no strictly profitable undercut.
- Price near marginal cost + fixed rent → losses → possible exit → price may rise.

**Refuted**

- "It takes many firms to push price to cost." Two can do it under these conditions.
- "Many firms guarantee price at cost." Not if buyers cannot find or reach the cheaper one.

**Carry forward:** before predicting a price war, ask what a one-cent cut actually wins. Next, **Choosing Capacity** looks at rivals deciding how much to be able to sell.

## Choosing Capacity: Cournot Rivalry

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

## Escaping the Price War

## Escaping the Price War

### Advance Organizer

In the gas-station unit, two sellers of the same fuel undercut each other until price reached **marginal cost** (the cost of supplying one more unit). Yet many rival sellers charge well above cost for years. This unit asks **what stops the undercutting**.

Four ideas you will reuse:

- **Elasticity** (ch02.it04) measures how strongly the quantity bought responds to a price change.
- **Network effects** (ch04.it05) mean a service becomes more valuable to you when more people use it.
- **Gas stations** (ch08.it01): with identical goods, a slightly lower price can capture the whole market.
- **Cournot rivalry** (ch08.it02): when firms compete by choosing *how much* to supply, price can stay above cost.

Three new terms:

| Term | Plain meaning |
| --- | --- |
| **Product differentiation** | Buyers do not see the two sellers' goods as perfect swaps (because of brand, taste, location or service). |
| **Capacity limit** | The most a seller can physically supply in a given period. |
| **Price-matching guarantee** | A promise: "Show us a rival's lower price and we will charge you that price." |

All numbers below are invented for illustration.

> [!question] Entry Prediction  
> Two gas stations face each other. Both put up signs saying "We match the other station's price." What happens to prices?
>
> (a) They fall to cost. (b) They can stay high. (c) The signs change nothing.
>
> Pick one and write down your reason.

> [!check]- Answer & Why  
> **(b) can happen.** A price cut pays only if it wins you customers. If your rival automatically matches, its customers have no reason to come to you.
>
> If you chose (a), you probably reasoned that "matching means lower prices." That describes what happens *after* someone cuts. The key question is whether anyone still *wants* to cut. If you chose (c), watch how the sign changes each station's payoffs.

### Intuition to Formalism

#### Step 1: The concrete war

Stations A and B each charge $3.00 per litre. Fuel costs each of them $2.00 per litre. Drivers buy 1,000 litres a day in total, split 500 each.

Each station earns $1.00 × 500 = **$500** a day above its fuel cost. We call this "profit" here and ignore fixed bills.

Station A considers cutting to $2.90. A cut has two effects:

- **Loss:** A gives up 10 cents on each of the 500 litres it was already selling, which is $50.
- **Gain:** A earns 90 cents on every *extra* litre it wins.

With identical fuel, A wins all 500 of B's litres. The gain is $450, far more than the $50 loss. B then reasons the same way, and the price slides toward $2.00.

#### Step 2: See it as areas

Width is litres, height is price above cost, and area is money.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 280" role="img" aria-label="Gain and loss rectangles from a ten cent price cut (svg_diagram)" width="100%" fill="currentColor" font-size="14">  
<title>Gain versus loss from a price cut (svg_diagram)</title>  
<text x="50" y="30" font-weight="bold">Identical fuel (svg_diagram)</text>  
<text x="390" y="30" font-weight="bold">Differentiated stations</text>  
<rect x="50" y="80" width="110" height="14" fill="`#d9534f`" />  
<rect x="50" y="94" width="110" height="126" fill="`#888888`" fill-opacity="0.3" />  
<rect x="160" y="94" width="110" height="126" fill="`#3c9d5d`" fill-opacity="0.75" />  
<rect x="390" y="80" width="110" height="14" fill="`#d9534f`" />  
<rect x="390" y="94" width="110" height="126" fill="`#888888`" fill-opacity="0.3" />  
<rect x="500" y="94" width="11" height="126" fill="`#3c9d5d`" fill-opacity="0.75" />  
<line x1="50" y1="220" x2="320" y2="220" stroke="currentColor" />  
<line x1="390" y1="220" x2="660" y2="220" stroke="currentColor" />  
<line x1="50" y1="60" x2="50" y2="220" stroke="currentColor" />  
<line x1="390" y1="60" x2="390" y2="220" stroke="currentColor" />  
<text x="12" y="82">$3.00</text>  
<text x="12" y="100">$2.90</text>  
<text x="12" y="224">$2.00</text>  
<text x="352" y="82">$3.00</text>  
<text x="352" y="100">$2.90</text>  
<text x="352" y="224">$2.00</text>  
<text x="55" y="72">Loss $50</text>  
<text x="180" y="160">Gain $450</text>  
<text x="395" y="72">Loss $50</text>  
<text x="520" y="160">Gain $45</text>  
<text x="140" y="240">500</text>  
<text x="250" y="240">1,000 litres</text>  
<text x="470" y="240">500 → 550 litres</text>  
<text x="50" y="268">Grey: profit A keeps. Red: given up. Green: newly won.</text>  
</svg>

The red strip is the same size in both pictures. Only the **width of the green block** differs: how many litres the cut actually wins.

#### Step 3: The invariant rule

Let $P$ be the current price, $c$ the marginal cost (assumed constant), $d$ the size of the cut, $q$ what you sell now, and $\Delta q$ the extra units the cut wins. A cut pays **exactly when**:

$$
\underbrace{(P-d-c)\times \Delta q}_{\text{gain on units won}} \; > \; \underbrace{d \times q}_{\text{loss on units you already sold}}
$$

**The diagnostic habit:** ask what keeps $\Delta q$ small.

```mermaid
flowchart TD
    S["Seller A considers a price cut"] --> Q1{"Would a rival's buyer pay less by moving to A?"}
    Q1 -- "No, the rival matches" --> L1["Lock: price-matching guarantee"]
    Q1 -- Yes --> Q2{"Does the buyer see A's good as a close swap?"}
    Q2 -- No --> L2["Lock: brand or other differentiation"]
    Q2 -- Yes --> Q3{"Is the saving bigger than the cost of moving?"}
    Q3 -- No --> L3["Lock: switching cost"]
    Q3 -- Yes --> Q4{"Can A actually serve the extra buyer?"}
    Q4 -- No --> L4["Lock: capacity limit"]
    Q4 -- Yes --> W["A wins the unit: more pressure to undercut"]
```

A lock can be partial. It may hold back some buyers and not others, so you still compare gain with loss.

#### Worked Example 1: Differentiation

Station A has a shop some drivers love, and B is handier for other people's commute. Now every 10-cent gap between the stations moves only 50 litres.

1. **Test a cut to $2.90.** A sells 550 litres at 90 cents each, earning $495. That is below $500, because the $45 gain is smaller than the $50 loss.
2. **Test a rise to $3.10.** A sells 450 litres at $1.10 each, also $495.
3. **Apply the unilateral deviation test.** Changing only your own price does not pay in either direction. B's position is the same, so both charging $3.00 is a **Nash equilibrium**.

**Why:** many drivers stay with their preferred station despite a small price gap, so a cut mostly hands money to people who were already buying.

**Elasticity link:** using midpoint percent changes, A's cut to $2.90 gives an elasticity of about **2.8** here. With identical fuel, the same cut gives about **20**. Differentiation makes *one seller's* buyers less responsive to that seller's price.

#### Worked Example 2: Capacity limit

The fuel is identical again, but each station can pump at most **520 litres** a day. Total purchases stay at 1,000.

1. **Test A's cut to $2.90.** A can add only 20 litres. The gain is 20 × $0.90 = $18, against a $50 loss. The cut does not pay.
2. **Ask whether price could rest at cost.** At $2.00 both earn nothing. Suppose A raises to $2.50. B can serve only 520 drivers' litres, leaving 480 for A. A now earns 480 × $0.50 = $240.
3. **Conclude.** Price equal to cost is no longer an equilibrium.

**Why:** a rival that cannot serve everyone leaves you customers even when you charge more.

This does *not* prove that $3.00 is the resting price. At $3.00, A would in fact gain by raising to $3.10 (480 × $1.10 = $528). Where prices settle needs a fuller analysis, and they may keep moving. Under specific assumptions, firms that first choose capacity and then set prices reach the Cournot outcome.

> [!question] Faded Example: Switching cost  
> Station B runs a loyalty card. A driver who leaves gives up rewards. Both charge $3.00, cost is $2.00, and each sells 500 litres. A cuts to $2.90.
>
> A typical fill is 40 litres. Only drivers whose rewards are worth less than the saving per fill will move. Those drivers buy 30 litres a day.
>
> 1. What does one fill save?
> 2. Would a driver with $5 of rewards at stake move?
> 3. Does A's cut pay?

> [!check]- Answer & Why
>
> 1. 40 × $0.10 = **$4**.
> 2. **No.** Moving gains $4 and loses $5.
> 3. **No.** The gain is 30 × $0.90 = $27, and the loss is 500 × $0.10 = $50, so A is $23 worse off.
>
> **Why:** the rewards are a cost of leaving, which keeps $\Delta q$ small even though the fuel is identical. A bigger cut might clear many drivers' threshold, so you would need to test that move separately.

### First-Principles Mechanism & Misconceptions

#### Why the war starts, and what stops it

Each station trades a lower profit per litre for more litres. With identical goods, that trade is very attractive to each station alone and harmful to both together. This is the **prisoner's dilemma**. A lock works by making the trade less rewarding.

| Lock | Why a cut wins less | When it fails |
| --- | --- | --- |
| Differentiation | Buyers prefer what they have | The difference is something buyers do not value |
| Switching cost | Moving costs more than it saves | The saving exceeds the cost, or the buyer is new and not yet tied |
| Capacity limit | Extra buyers cannot be served | Sellers have spare room or can expand |
| Price-matching guarantee | Rival's buyers get the low price without moving | Claims are a hassle, or key rivals offer no guarantee |

#### Misconception: "A price-match guarantee must lower prices"

**Predict.** Each station can post $3.00 (High) or $2.80 (Low). Cost is $2.00 and purchases are 1,000 litres. Before reading on, which price would you post with no guarantee? With one?

**Refute.** Payoffs are daily profit, written as (A, B). First, **no guarantee**:

|  | B posts High | B posts Low |
| --- | --- | --- |
| **A posts High** | (500, 500) | (0, 800) |
| **A posts Low** | (800, 0) | (400, 400) |

Low is each station's **dominant strategy**, the better choice whatever the rival does. Both end at (400, 400).

Now **both guarantee**, and claiming is free and instant. If either posts Low, every driver pays $2.80 at either station, so they stay split evenly.

|  | B posts High | B posts Low |
| --- | --- | --- |
| **A posts High** | (500, 500) | (400, 400) |
| **A posts Low** | (400, 400) | (400, 400) |

Cutting against a High rival now *reduces* your profit from 500 to 400. High is never worse than Low and is sometimes better.

(Low, Low) still passes the deviation test, because moving alone changes nothing. But (High, High) is better for both and is a natural **focal point**, the outcome each expects the other to choose.

**Repair.** The guarantee lowers *your* bill after a rival posts a lower price, but it can remove the rival's reason to post one. Here drivers pay $3.00 instead of $2.80, or $200 more per day. The sign is a **commitment**: it fixes your response in advance, where the rival can see it.

The correct claim is "it *can* hold prices up," not "it always does." If drivers rarely claim, or a rival has much lower costs, cutting may still pay.

**Second-order effects.** With purchases fixed, the extra $200 is a **transfer** from drivers to stations. If higher prices made some drivers stop buying worthwhile fuel, there would also be **deadweight loss**. Higher profits may also attract new sellers over time.

> [!question] Faded Example: Only A offers the guarantee  
> Use the same prices and costs. B has no guarantee.
>
> Fill in A's and B's profits when (i) A posts High and B posts Low, and (ii) A posts Low and B posts High. Then find the equilibrium.

> [!check]- Answer & Why  
> (i) **(400, 400)**: A matches B, so drivers have no reason to move.
>
> (ii) **(800, 0)**: B does not match, so its drivers move to A.
>
> The equilibrium is **(Low, Low)**. From (High, High), A gains by cutting (800 instead of 500). Once A is Low, B does better at Low (400 instead of 0).
>
> **Why:** A's guarantee protects *A's* customers from B's cuts. It does nothing to protect B's customers from A.

### Contrasting Cases

| Case | What a cut runs into | Diagnosis |
| --- | --- | --- |
| Two cafés; regulars like one café's coffee much more | Few regulars move for a small saving | **Differentiation** blunts the cut |
| Two ferries, both nearly full at the busy hour | A cheaper ferry has few empty seats | **Capacity** blunts the cut at that hour |
| Two appliance shops, both matching, with easy claims | The rival's buyer gets the same price by staying | **Guarantee** blunts the cut |
| **Non-example:** two sand suppliers; one adopts a new logo, buyers only compare price, both have spare supply | Buyers move freely and can be served | **No lock.** Undercutting continues |

The logo changes how the seller *looks*, not whether buyers treat the sand as a swap. The ferry case also shows that a lock can depend on timing: at quiet hours, with many empty seats, capacity no longer protects anyone.

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can the same 10-cent cut be profitable with identical goods and unprofitable with differentiated goods?

> [!check]- Answer & Why  
> The loss on existing sales is the same (10 cents on each). The gain depends on how many extra units the cut wins. Differentiation shrinks that number until the gain no longer covers the loss.

> [!question] 2. Discrimination  
> Name the lock, if any.
>
> - (a) Two garages have 100 spaces each, and 180 drivers want to park.
> - (b) Leaving either internet provider triggers a $100 fee.
> - (c) A cement seller announces "limited stock!" but can supply the whole city twice over.

> [!check]- Answer & Why
>
> - (a) **Capacity.** Neither garage can take all 180 drivers.
> - (b) **Switching cost.** A saving must beat $100 before moving makes sense.
> - (c) **No capacity lock.** What matters is what the seller can actually supply, not what it announces.

> [!question] 3. Novel transfer: a new rule  
> A regulator lets phone customers keep their number when changing carriers. Predict the pressure on prices, and name one way carriers might respond.

> [!check]- Answer & Why  
> The rule **lowers switching costs**. A price cut can now win more customers, so there is more downward pressure on prices.
>
> **Possible responses:** carriers may build other ties (contracts, phone instalment plans, family bundles) or differentiate through better coverage. **Why:** the rule removes one lock, but carriers still gain from keeping $\Delta q$ small for their rivals. How far prices fall depends on the other locks left in place.

> [!question] 4. Spiral link: platforms and elasticity  
> A food-delivery app has far more restaurants than its rival. It raises its fee from $2.00 to $2.20, and daily orders fall from 1,000 to 980. Compute the elasticity using midpoints. Then name the lock.

> [!check]- Answer & Why  
> Quantity changes by 20 ÷ 990, about 2.0%. Price changes by 0.20 ÷ 2.10, about 9.5%. Elasticity is about **0.21** in size, which is **inelastic**, so fee revenue rises.
>
> The **network effect** makes the larger app more valuable to diners, which differentiates it. Leaving means giving up restaurant choice, which also acts as a cost of switching. This advantage can weaken if restaurants join both apps.

### Retention Anchors

**Primitives**

- Cut pays when the gain on units won exceeds the loss on units already sold.
- Four locks: differentiation, switching cost, capacity limit, price-matching guarantee.

**Causal edges**

- Buyers see goods as less swappable → fewer move → less reason to cut.
- Moving is costly → small savings are ignored → less reason to cut.
- Rival has limited room → you keep some buyers at a higher price → price need not fall to cost.
- Rival matches automatically → cutting wins no buyers → high prices can persist.

**Refuted misconceptions**

- "A price-match guarantee must lower prices." It can remove the reason to cut.
- "Any branding stops a price war." Buyers must actually value the difference.
- "A lock fixes price at its current level." A lock changes the incentive; where price settles still needs checking.

## Repeat Rivals and Tacit Collusion

## Repeat Rivals and Tacit Collusion

### Advance Organizer

**Where this fits.** In *The Prisoner's Dilemma in Markets*, two sellers each gained by undercutting, and both ended up worse off. In *Gas Stations Across the Road*, a station could take the other's customers with a penny cut, pushing price down toward cost.

Yet many rivals charge well above cost for years. This unit explains one reason: **tonight's price cut can be answered tomorrow**.

| New term | Plain meaning |
| --- | --- |
| **Repeated game** | The same players face the same choice again and again, and remember what happened before |
| **Punishment strategy** | A rule for responding: "I cooperate while you do; if you cheat, I hit back" |
| **Conditions that break collusion** | Features of a market that make cheating pay despite the punishment |
| **Tacit collusion** | Rivals hold prices high with no agreement and no communication ("tacit" means unspoken) |

**One refresher.** From *Moving First*: a threat changes behaviour only if carrying it out will make sense when the time comes, or if the threatener has tied their own hands.

### Entry Prediction

> [!question] Entry Prediction  
> Stations A and B face each other. Fuel costs each $3.00 a gallon, and both charge $3.50. Drivers buy wherever it is cheaper. The owners have never spoken.
>
> 1. Both expect to be neighbours for years. Where will the price be next month?
> 2. Both know the road closes for good after Friday. Where will it be on Friday?

> [!check]- Answer & Why
>
> 1. It **can stay at $3.50**. A penny cut wins one good day, but it can trigger a price war that costs far more later.
> 2. Expect **about $3.00**. After Friday there is no "later", so nothing can punish a cut.
>
> The fuel, costs and drivers are the same in both cases. What differs is whether a future exists.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one tempting night

Together the stations sell 1,000 gallons a day. At equal prices they split sales evenly. At $3.50, each earns $500 \times 0.50 = 250$ dollars a day.

Tonight A considers charging $3.49. A would sell all 1,000 gallons and earn $1000 \times 0.49 = 490$ dollars.

B sees the sign the next morning. Suppose B's rule is: "If A ever undercuts me, I charge $3.00, my cost, from then on." A must match or sell nothing, so both earn zero.

#### Representational: two money streams

| A's choice (B starts at 3.50) | Day 1 profit | Each later day |
| --- | --- | --- |
| Keep 3.50 | 250 | 250 |
| Cut to 3.49 | 490 | 0 |
| Effect of cutting | **+240, once** | **−250, again and again** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img" aria-label="Daily profit when keeping the high price versus undercutting (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Keep versus undercut over six days (svg_diagram)</title>  
<rect width="640" height="310" fill="`#ffffff`" />  
<text x="20" y="22" font-size="15" fill="`#111111`">Daily profit in dollars: keep vs undercut (svg_diagram)</text>  
<rect x="20" y="34" width="14" height="14" fill="`#2563eb`" />  
<text x="40" y="46" font-size="13" fill="`#111111`">Keep 3.50</text>  
<rect x="130" y="34" width="14" height="14" fill="`#ea580c`" />  
<text x="150" y="46" font-size="13" fill="`#111111`">Undercut on day 1, then price war</text>  
<line x1="30" y1="250" x2="620" y2="250" stroke="`#111111`" />  
<g fill="`#2563eb`"><rect x="56" y="168" width="30" height="82" /><rect x="156" y="168" width="30" height="82" /><rect x="256" y="168" width="30" height="82" /><rect x="356" y="168" width="30" height="82" /><rect x="456" y="168" width="30" height="82" /><rect x="556" y="168" width="30" height="82" /></g>  
<rect x="90" y="90" width="30" height="160" fill="`#ea580c`" />  
<g font-size="12" fill="`#111111`" text-anchor="middle"><text x="71" y="162">250</text><text x="171" y="162">250</text><text x="271" y="162">250</text><text x="371" y="162">250</text><text x="471" y="162">250</text><text x="571" y="162">250</text><text x="105" y="84">490</text><text x="205" y="244">0</text><text x="305" y="244">0</text><text x="405" y="244">0</text><text x="505" y="244">0</text><text x="605" y="244">0</text><text x="88" y="268">Day 1</text><text x="188" y="268">Day 2</text><text x="288" y="268">Day 3</text><text x="388" y="268">Day 4</text><text x="488" y="268">Day 5</text><text x="588" y="268">Day 6</text></g>  
<text x="130" y="96" font-size="13" fill="`#111111`">Gain of 240, once</text>  
<line x1="156" y1="128" x2="620" y2="128" stroke="`#111111`" stroke-dasharray="5 4" />  
<text x="388" y="120" font-size="13" fill="`#111111`" text-anchor="middle">Loss of 250 on every later day</text>  
<text x="320" y="295" font-size="13" fill="`#111111`" text-anchor="middle">Each later day happens only if the rivalry is still going</text>  
</svg>

#### How much is "later" worth?

The rivalry might end: a station sells up, or the road is rerouted. Let $p$ be the chance that, after any given day, there is another one.

Let $S$ be the **expected number of future days**, a chance-weighted average. There is a chance $p$ of reaching tomorrow. If you reach it, you count that day, plus another $S$ expected days beyond it:

$$
S = p(1+S) \quad\Rightarrow\quad S = \frac{p}{1-p}
$$

With $p = 0.9$, you expect 9 more days. With $p = 0.5$, you expect 1.

#### Abstract: the invariant rule

Call the one-time gain from cheating $G$ and the loss on each punished day $L$. When cheating is noticed after one day, **high prices can hold if**

$$
L \times \frac{p}{1-p} \;\ge\; G
$$

In words: expected future loss is at least as large as today's gain.

#### Worked example

| Step | Long-lived rivalry, $p=0.9$ | Shaky rivalry, $p=0.3$ | Why this step |
| --- | --- | --- | --- |
| 1. Gain $G$ | $490-250=240$ | 240 | This is the temptation |
| 2. Loss per day $L$ | $250-0=250$ | 250 | This is what the war takes away |
| 3. Future days $S$ | $0.9/0.1=9$ | $0.3/0.7\approx0.43$ | Losses count only on days that happen |
| 4. Future loss $L\times S$ | 2,250 | about 107 | Size of the punishment |
| 5. Compare with $G$ | $2250>240$: **keep** | $107<240$: **cut** | The unilateral deviation test, across time |

The tipping point is where $250 \times S = 240$, so $S = 0.96$ and $p \approx 0.49$.

This ignores that money later is usually worth less to people than money now. That impatience weakens the punishment, much as a lower $p$ would.

#### Faded example: a shorter war

> [!question] Your turn  
> B's rule changes: "If you undercut, I charge 3.00 for **three days**, then go back to 3.50."  
> The expected number of punished days is now $p + p^2 + p^3$.  
> Does A keep the high price when $p = 0.6$? When $p = 0.5$?

> [!check]- Answer & Why
>
> - $p=0.6$: expected days $=0.6+0.36+0.216=1.176$. Loss $=250\times1.176=294>240$, so **keep**.
> - $p=0.5$: expected days $=0.5+0.25+0.125=0.875$. Loss $\approx219<240$, so **cut**.
>
> At $p=0.5$, a permanent war would have deterred A (loss $=250>240$), but a three-day war does not. A shorter punishment is more forgiving, and therefore needs a more durable rivalry to work. Only the three war days are compared, because afterwards both paths earn the same.

### First-Principles Mechanism & Misconceptions

#### The punishment rule as a machine

```mermaid
stateDiagram-v2
    state "Charge 3.50 and watch the rival" as Hold
    state "Charge 3.00 in a price war" as War
    [*] --> Hold
    Hold --> Hold: rival matched
    Hold --> War: rival undercut
    War --> War: permanent rule
    War --> Hold: three-day rule, after day 3
```

**Why the threat is believable.** During the war, suppose your rival charges 3.00. If you charge more, you sell nothing. If you charge less, you lose money on each gallon. So charging 3.00 is a best response, and carrying out the threat does not require acting against your own interest.

**Why no conversation is needed.** Each station only has to watch prices and expect the other to react. A familiar price, such as a round number or last year's level, can act as a focal point.

**What the rule does not promise.** A repeated game has many possible equilibria. Charging 3.00 forever is still one of them. Passing the test means high prices **can** hold, not that they **must**.

#### Misconception 1: "Matching high prices prove a secret agreement"

> [!question] Predict  
> Both stations raise their price from 3.50 to 3.65 on the same morning. Have they been talking?

> [!check]- Answer & Why  
> **Refute:** You cannot tell from this. Several causes produce matching prices:
>
| Cause | Communication needed? |
| --- | --- |
| Both wholesale costs rose by 0.15 | No |
| Competition has pushed both to cost | No |
| One moved first and the other followed (tacit collusion) | No signal beyond public prices |
| A secret cartel | Yes |
>
> **Repair:** Matching is a clue to investigate. To separate the causes, ask what happened to costs, how price compares with cost, and whether there is evidence of contact. In US antitrust law, for example, matching prices alone are generally not enough to prove an illegal agreement.

#### Misconception 2: "A cartel agreement enforces itself once made"

A **cartel** is a group of sellers who explicitly agree to limit competition.

> [!question] Predict  
> The two owners shake hands on 3.50. The chance of another day is only 0.3. What happens tonight?

> [!check]- Answer & Why  
> **Refute:** Each still gains 240 by cheating and expects to lose only about 107. The handshake changed neither number. Nor can a cheated owner ask a court to enforce an illegal price deal.
>
> **Repair:** An agreement may help rivals **choose** a price. What **keeps** them there is that cheating does not pay, because detection and punishment are strong enough.

### Contrasting Cases

#### Same test, different markets

| Case | Repeats? | Cheating seen? | Forecast |
| --- | --- | --- | --- |
| Two stations with public signs, no end in sight | Yes | By next day | High price can hold |
| Two builders bidding once for one huge bridge | No | Too late to answer | Bid aggressively |
| Two suppliers giving private, secret discounts | Yes | Slowly | Collusion is fragile |
| Two shops with automatic price-matching guarantees | Yes | Customers report it | Cutting wins little, so high price is easier to hold |
| **Non-example:** thousands of wheat farmers charging one price | Yes | No single farm matters | Competition sets the matching price |

A price-matching guarantee sounds generous to buyers. Yet it can act as an instant, automatic punishment.

#### Conditions that break collusion

| Condition | What it changes | Effect |
| --- | --- | --- |
| Rivalry likely to end | $p$ falls | Less future to lose |
| Known last day | No punishment on that day | Unravels backward |
| Slow detection | More days of cheating profit | Cheating pays longer |
| More firms | $G$ rises and $L$ falls | Harder to sustain |
| One unusually large order | $G$ jumps today | Temptation spikes |
| Weak punishment, such as a rival with no spare capacity | $L$ falls | Threat loses force |
| Very different costs | Rivals prefer different prices | Harder to settle on one |

**Known last day.** On Friday, cut, since nothing follows. On Thursday, Friday is already going to be a war, so there is nothing left to protect: cut. Backward induction repeats this to the first day. An **uncertain** end is different, because there may always be a tomorrow.

**More firms.** With $n$ stations, each earns $500/n$ at the high price, while a cheater still grabs 490 for a day.

| Firms | Gain from cheating | Loss per later day | Minimum $p$ |
| --- | --- | --- | --- |
| 2 | 240 | 250 | about 0.49 |
| 5 | 390 | 100 | about 0.80 |
| 10 | 440 | 50 | about 0.90 |

**Slow detection.** If cheating goes unseen for two days, the cheater collects 240 today and again tomorrow (if tomorrow happens). Punishment starts only on the third day. The tipping point rises from about 0.49 to about 0.70. At $p=0.7$, both sides of the comparison are about 408.

#### Second-order effects

- **Buyers pay more.** If drivers also buy less at 3.50, some worthwhile trades disappear, creating deadweight loss.
- **Transparency cuts both ways.** Public prices help buyers compare, but also help rivals catch cheating. When Denmark's competition authority began publishing ready-mixed concrete prices in the 1990s, prices rose sharply. Economists studying the case argued that easier tacit coordination was the likely reason.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking up, explain how two sellers who never speak can both keep prices high. Why is the threat believable?

> [!check]- Answer & Why  
> Each compares a one-time gain from undercutting with expected losses from the rival's reaction. If the losses are at least as large, neither gains by cutting alone. The threat of pricing at cost is believable because, when the rival prices at cost, no other price earns you more.
>
> A complete answer needs **repetition, detection, punishment and a comparison**. "They both like high prices" is not enough, since each would also like to grab all the customers.

> [!question] 2. Discrimination  
> Which case best fits tacit collusion?  
> (a) Many egg sellers at one market charge the same price, close to cost.  
> (b) Two stations raise prices 10 cents the week wholesale cost rises 10 cents.  
> (c) Two ferry firms keep fares far above cost for years. When one cuts, the other matches the next day. No contact has been found.

> [!check]- Answer & Why  
> **(c).** It has high margins, repetition, quick detection and a reaction to cuts. (a) looks like competition. (b) is explained by a shared cost change. For (c), "no contact found" does not prove there was none, so the conclusion is "consistent with", not "proven".

> [!question] 3. Novel transfer  
> Two delivery apps are the only ones in town. Both pay couriers well below what each delivery earns the app. Couriers can switch instantly to whichever pays more.  
> (a) What counts as "undercutting" here?  
> (b) Can low pay hold without an agreement?  
> (c) What if one app announces it will leave in three months?

> [!check]- Answer & Why  
> (a) **Raising** courier pay to attract the other app's couriers. The firms are competing as buyers of labor, so the price war runs upward.  
> (b) **Yes, it can.** Pay rates are visible and can be matched within hours, so a raise wins little before the rival answers. Both expect a pay war to erase their margins.  
> (c) Expect low pay to become fragile. In the strict model, a known end unravels cooperation all the way back to the announcement. Real firms may hold on until closer to the date, so the timing is less certain than the direction.

> [!question] 4. Spiral link  
> In the one-day Prisoner's Dilemma, cheating wins. What did repetition change? And why would "Cut once and I will charge 2.00 forever" be a weak threat?

> [!check]- Answer & Why  
> Repetition did not change today's payoffs: cutting still gains 240 today. It **attached future consequences** to today's move, so the payoff of the whole strategy changed.
>
> Charging 2.00 when fuel costs 3.00 loses money on every sale. When the time came, the threatener would rather not do it. Without a binding commitment, the threat is not credible.

### Retention Anchors

**Primitives**

- **Repeated game:** today's choice affects how others treat you later.
- **Punishment strategy:** cooperate, watch, and respond to cheating.
- **Tipping test:** compare $G$ with $L \times p/(1-p)$, when detection takes one day.

**Causal edges**

- Longer expected rivalry → more future to lose → high prices easier to hold.
- Slower detection → more cheating profit → harder to hold.
- More firms → bigger grab and smaller share to lose → harder to hold.
- Known last day → no final punishment → backward unraveling.

**Refuted**

- Matching prices do **not** by themselves prove an agreement.
- An agreement does **not** by itself remove the reason to cheat.

**One sentence to keep:** *High prices hold when the best cheat today is not worth what it costs tomorrow.*

## Building Your Diagnosis Protocol

## Building Your Diagnosis Protocol

### Advance Organizer

**Goal.** Take a case you have never seen and produce a forecast you can defend, without hints.

**When to use this.** Use it whenever a price rule, regulation, pay scheme, job-market change or rival's move appears and someone asks, "What will happen?" In *Four Markets That Surprise Us*, first guesses failed. This procedure slows the guess down.

**Tools you already have**

| Earlier unit | One-sentence refresher |
| --- | --- |
| Winners-and-Losers Ledger | List who gains, who loses, and whether total gains grow or shrink. |
| Pricing or Capping the Harm | A charge or a tradable cap can make people count harm done to others. |
| Regulating Market Power | A rule on a powerful seller can help or hurt, depending on its design. |
| Minimum Wage | Find out how the job market works before predicting job effects. |
| Platform Pay and Rider Flooding | Higher pay can draw in more riders, leaving each with more idle time. |
| Ratings and Certification | Trusted signals can reduce problems caused by hidden quality. |
| Shading and Winner's Curse | Auction bidders adjust bids for the rules and for what winning reveals. |
| Escaping the Price War | Sellers can avoid head-to-head price cuts, for example by being different. |
| Tacit Collusion | Rivals who meet repeatedly may keep prices high without any agreement. |

> [!question] Entry Prediction  
> Two towns pass the same rule: **"To help buyers, a bag of ice may cost no more than $10."**
>
> In both towns, buyers are identical. The most eager buyer would pay $19 for a bag, the next $18, and so on. Costs are identical too. The 1st bag each hour costs $3 to make, the 2nd costs $4, and so on.
>
> - **Town A** has many small stalls, each too small to move the price. It sells 9 bags an hour at $11.
> - **Town B** has one seller. It sells 6 bags an hour at $14.
>
> In each town, do bag sales rise, fall or stay the same?

> [!check]- Answer & Why
>
|  | Town A: many stalls | Town B: one seller |
| --- | --- | --- |
| Before the cap | 9 bags at $11 | 6 bags at $14 |
| With the $10 cap | 8 bags | 8 bags |
| Direction of sales | **Down** | **Up** |
>
> The wording, buyers, costs and cap are the same. Only the number of sellers differs, and the quantity moves in opposite directions.
>
> Notice also that 10 buyers want a bag at $10, but only 8 get one. A cap meant to help buyers does not help all of them.

### Conceptual Why + Worked Example

#### Why the two towns split

**Town A.** A stall makes another bag only if the price covers that bag's cost. The 9th bag costs $11, so a $10 cap stops it from being made.

**Town B.** One seller must lower the price to sell more, and the lower price applies to the earlier bags too.

| Bag | Price needed to sell it | Extra revenue from it | Cost of it | Sell it without a cap? |
| --- | --- | --- | --- | --- |
| 5th | $15 | $11 | $7 | Yes |
| 6th | $14 | $9 | $8 | Yes |
| 7th | $13 | $7 | $9 | No |
| 8th | $12 | $5 | $10 | No |

With a $10 cap, the seller cannot charge the early buyers more than $10 anyway. Up to 10 bags, each extra sale brings in a full $10, with no price cut on earlier bags. So it makes every bag costing $10 or less, which is 8 bags.

**One cap, two kinds of market (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Ice market with a price cap (svg_diagram)</title>  
<line x1="60" y1="360" x2="560" y2="360" stroke="currentColor" />  
<line x1="60" y1="360" x2="60" y2="30" stroke="currentColor" />  
<text x="20" y="20" fill="currentColor">Price (dollars)</text>  
<text x="520" y="390" fill="currentColor">Bags</text>  
<line x1="60" y1="40" x2="540" y2="232" stroke="`#2b7bb9`" stroke-width="2.5" />  
<line x1="60" y1="328" x2="540" y2="136" stroke="`#d9822b`" stroke-width="2.5" />  
<line x1="60" y1="40" x2="460" y2="360" stroke="`#8a5cc2`" stroke-width="2.5" />  
<line x1="60" y1="200" x2="540" y2="200" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="7 5" />  
<text x="545" y="236" fill="currentColor">Demand</text>  
<text x="545" y="134" fill="currentColor">Bag cost</text>  
<text x="545" y="204" fill="currentColor">Cap</text>  
<text x="380" y="300" fill="currentColor">One seller's extra revenue</text>  
<line x1="300" y1="136" x2="300" y2="360" stroke="currentColor" stroke-dasharray="2 4" opacity="0.5" />  
<line x1="380" y1="200" x2="380" y2="360" stroke="currentColor" stroke-dasharray="2 4" opacity="0.5" />  
<line x1="420" y1="184" x2="420" y2="360" stroke="currentColor" stroke-dasharray="2 4" opacity="0.5" />  
<circle cx="300" cy="136" r="5" fill="currentColor" />  
<circle cx="420" cy="184" r="5" fill="currentColor" />  
<circle cx="380" cy="200" r="5" fill="currentColor" />  
<text x="296" y="123" fill="currentColor" font-weight="bold">B</text>  
<text x="416" y="171" fill="currentColor" font-weight="bold">A</text>  
<text x="368" y="219" fill="currentColor" font-weight="bold">C</text>  
<text x="35" y="45" fill="currentColor">20</text>  
<text x="35" y="141" fill="currentColor">14</text>  
<text x="35" y="187" fill="currentColor">11</text>  
<text x="35" y="206" fill="currentColor">10</text>  
<text x="296" y="378" fill="currentColor">6</text>  
<text x="376" y="378" fill="currentColor">8</text>  
<text x="416" y="378" fill="currentColor">9</text>  
<text x="454" y="378" fill="currentColor">10</text>  
</svg>

**A** is Town A before the cap. **B** is Town B before the cap. **C** is where both end up. The smooth lines summarize the bag-by-bag numbers. Under the cap, the one seller's extra revenue is no longer the sloping line: it follows the flat cap up to 10 bags.

The ice case refutes the idea that **one favorite model fits every case**. "Caps cause sales to fall" is right for Town A and wrong for Town B.

#### The four-line protocol

```mermaid
flowchart TD
    C["New case"] --> M["1. MAP: who decides, at which margin?"]
    M --> S["2. SCREEN: spillover, power, information, strategy, or none?"]
    S --> A["3. ADJUST: what do people do next?"]
    A --> F["Forecast, plus winners and losers"]
    F --> V["4. FLIP: which assumption would reverse it?"]
    V --> E{"Does the evidence support that assumption?"}
    E -->|"Yes"| K["Keep the forecast"]
    E -->|"No"| M
    E -->|"Unknown"| U["Report both branches"]
```

**1. Actor-and-margin map.** List each person or firm whose choice could change. For each, name the **margin**, meaning the "one more or one less" choice: one more bag, one more hour, one small price cut. Then say whether its extra benefit or extra cost has changed.

*Why:* rules do not produce outcomes by themselves. People's next choices do.

**2. Market-failure screen.** A **market failure** is a case where individual choices leave possible gains unused or create avoidable losses. Ask all four questions, even after one says yes.

| Screen line | Plain question | Familiar examples |
| --- | --- | --- |
| Spillover | Does a choice help or harm someone who has no say in it? | Pollution, common resources, free riding |
| Power | Can one side move the price or wage by changing how much it trades? | Monopoly, monopsony (a dominant employer) |
| Information | Does one side know or do something the other cannot see? | Adverse selection, moral hazard |
| Strategy | Does my best move depend on what a rival does? | Price wars, collusion, auction bidding |

A "yes" on strategy is a warning to trace the replies, not proof of failure. A price war can hurt sellers and help buyers.

**3. What adjusts next.** Follow the response chain: quantity, quality, queues, entry, exit, side payments and rivals' replies.

*Why:* the first effect changes someone else's incentive, which can undo or reverse it.

**4. Assumptions that flip the forecast.** Name a specific fact which, if different, would reverse your forecast. Then name the evidence that would settle it.

*Why:* this turns "I think prices will rise" into a claim that can be checked. In Town B, the forecast "sales rise" flips if the cap is below $8. At a $6 cap, the seller makes only 4 bags, down from 6.

#### Worked Example: the public price list

All cases from here on are made up.

**Case.** Two feed suppliers sell to farms by private quote. A new rule requires every price to be posted online. Its stated goal is lower prices for farmers.

**Step 1: Map**

| Actor | Margin | What changes |
| --- | --- | --- |
| Farmer | Switch the next order or stay | Comparing prices gets cheaper. |
| Each supplier | Cut the price or hold it | The rival learns of a cut much sooner. |

*Why:* the rule informs **two** audiences, buyers and rivals. Looking only at farmers misses half of the case.

**Step 2: Screen**

- Spillover: no important outside effect appears in the facts.
- Power: yes, there are only two sellers.
- Information: the rule changes who can see prices, and how quickly.
- Strategy: yes, these rivals meet again and again.

*Why:* power and strategy tell you to work out the rival's reply before forecasting a price.

**Step 3: Adjust**

Each supplier compares profits over the next 10 weeks. Weekly profit, in thousands of dollars, is:

- 10 if both hold a high price
- 16 if you cut and your rival has not yet noticed
- 6 once both charge the low price, which then lasts

|  | Weeks before rival notices | Profit if you cut | Profit if you hold | Best choice |
| --- | --- | --- | --- | --- |
| Before the rule | 8 | $8(16)+2(6)=140$ | $10(10)=100$ | Cut |
| After the rule | 1 | $1(16)+9(6)=70$ | $10(10)=100$ | Hold |

*Why:* faster detection shortens the reward for cutting and lengthens the punishment.

**Forecast:** high prices become easier to sustain, so prices rise. Suppliers gain and farmers lose, with no conversation between the suppliers.

**Step 4: Flip**

Suppose public prices make farmers switch in large numbers, so one week of undercutting earns 70 instead of 16. Cutting now earns $70+9(6)=124$, which beats 100. The forecast flips toward **lower** prices.

Evidence to collect: how often farmers switch after a price difference appears.

The stated goal was "lower prices." **A policy's goal does not tell you its effect.** The effect runs through the choices people make under the rule.

### Faded Example

**Case.** A care home is the only employer of aides in a remote town. A new $16 hourly minimum wage aims to raise aides' incomes.

- The 1st aide will work for $9, the 2nd for $10, and so on. All aides are paid the same wage.
- The 1st aide adds $25 of revenue per hour, the 2nd adds $24, and so on.
- Today the home hires 6 aides at $14. A 7th would add $19, but raise the wage bill from $84 to $105, an extra $21.

> [!question] Complete Steps 2 to 4  
> **Step 1, done for you:** The employer decides whether to hire one more aide. Each resident of the town who could work as an aide decides whether to take the job at the offered wage.
>
> **Step 2:** Which screen line is flagged, and why?
>
> **Step 3:** How many aides are hired at the $16 floor? Check both the 8th and 9th aide. Name one non-wage adjustment to watch.
>
> **Step 4:** What level of minimum wage would reverse the direction of the job effect?

> [!check]- Answer & Why  
> **Step 2: Power.** This is monopsony. Hiring one more aide means raising pay for the others too, so the extra cost of hiring is above the wage. The facts show no major spillover, hidden information or rival employer.
>
> **Step 3: 8 aides are hired.** At $16, eight people are willing to work, and each of them adds $16 to the wage bill. The 8th adds $18 of revenue, so hire. A 9th requires $17 for everyone: the bill rises from $128 to $153, an extra $25, while revenue rises only $17. Do not hire.
>
> Jobs rise from 6 to 8 and pay rises from $14 to $16. Watch for cuts in paid breaks, training or schedule flexibility.
>
> **Step 4: A floor above $20 cuts jobs below 6.** At $22, only the first 4 aides add at least $22, so the home hires 4.
>
> **Why it matters:** the best forecast depends on both the market's structure and the size of the rule. With many competing employers and these same numbers, the wage would already be $17, and a $16 floor would do nothing.

### Boundary Conditions & Failure Modes

The protocol organizes reasoning. It cannot supply missing facts.

| Where it can fail | What goes wrong | Repair |
| --- | --- | --- |
| Key facts are unknown | A guess sounds like a result. | State both branches and the fact that decides between them. |
| You need the size of an effect | A direction is mistaken for an amount. | Get data, such as elasticities (how strongly quantity responds to price). |
| The time frame is vague | Early and late effects get mixed. | Forecast each separately. A rent cap may change the housing stock little at first and much more later. |
| The screen is empty | You invent a failure to fit a favorite story. | Accept "none" and use ordinary supply and demand. |
| The screen finds a failure | You assume any fix will help. | Run the protocol again on the fix, including how people might game it. |
| Information is hidden | You assume competition will correct the problem. | Check who leaves as the price changes. A rising premium can drive away low-risk buyers. |

Also keep the ledger separate from the forecast. A voluntary, informed trade can benefit both sides, so it is not automatically "one wins, one loses." A policy can also raise total gains while leaving a particular group worse off.

### Exit Check (Unassisted Problem & Transfer)

Close or cover the material above before starting.

> [!question] Recall the checklist  
> Write the four lines of the protocol from memory.

> [!check]- Answer & Why
>
> 1. **Who** decides, at which margin?
> 2. **What fails:** spillover, power, information, strategy, or nothing?
> 3. **What adjusts** next?
> 4. **Which assumption** would reverse the forecast?
>
> The order matters. You identify choices before predicting outcomes, and you test the forecast before trusting it.

> [!question] Unassisted Problem: bike insurance  
> There are 100 careful parkers and 100 street parkers. An insurer cannot tell them apart, and has no costs apart from paying claims.
>
| Rider type | Average yearly claim cost | Most they will pay |
| --- | --- | --- |
| Careful parker | $40 | $60 |
| Street parker | $200 | $230 |
>
> To make cover affordable, the city caps the yearly price at $120. Buying is voluntary. Run all four lines.

> [!check]- Answer & Why  
> **Map.** Each rider decides whether to buy. The insurer decides whether to keep selling policies.
>
> **Screen.** Information: riders know their parking risk, but the insurer does not. This creates adverse selection, where higher-risk people are more likely to buy.
>
> **Adjust.** At $120, careful parkers will not buy, since they value cover at only $60. Street parkers buy, costing $200 each. The insurer loses $80 per policy and stops selling. Forecast: **no one is covered**.
>
> Without the cap, the price would settle at $200 if competing insurers just break even. Street parkers would be covered and careful parkers would not. The market does not correct the information problem by itself.
>
> **Flip.** If everyone *must* buy, the average claim cost is $120 and the insurer can stay. Everyone is covered. Check whether a mandate exists and is enforced.
>
> **Ledger for the mandate version,** compared with the uncapped market:
>
> - Each careful parker goes from 0 net benefit to $60-120=-60$.
> - Each street parker goes from $230-200=30$ to $230-120=110$.
> - Total net benefit rises from $3,000 to $5,000.
>
> Total gains grow, yet careful parkers lose.

> [!question] Transfer: free downtown parking  
> A town has 100 parking spaces, open 10 hours a day. To help shops, it ends the $2 hourly fee.
>
> - With the fee, 10 workers park all day and shoppers make 450 one-hour visits.
> - Without it, 70 workers would park all day and shoppers would want 600 one-hour visits.
> - Workers arrive first, and shopper visits spread evenly over the day.
>
> Run the protocol. What happens to shopper visits, and what fact would reverse your forecast?

> [!check]- Answer & Why  
> **Map.** Workers choose between parking and another way to travel. Shoppers choose whether to make one more trip.
>
> **Screen.** Spillover: a worker taking a space denies it to someone else. The free spaces become a common resource.
>
> **Adjust.** There are $100\times10=1{,}000$ space-hours (one space for one hour). Workers use $70\times10=700$, leaving 300. Shopper visits **fall from 450 to at most 300**. Some shoppers may circle or go elsewhere.
>
> **Flip.** With 200 spaces, there are 2,000 space-hours. After workers use 700, all 600 shopper visits fit, so visits **rise**. Count how full the spaces are at busy times. An enforced time limit that keeps workers from staying all day could also change the result.
>
> **Why:** "free" lowers the money price, but a space still has an opportunity cost when someone else wants it.

### Retention Anchors

**Memory line:** **Map → Screen → Adjust → Flip.**

**Decision triggers**

| When you notice | Do this |
| --- | --- |
| "This rule will help..." | Set the goal aside and map the choices. |
| One dominant seller or employer | Check the extra revenue or extra hiring cost. |
| Someone outside the deal is affected | Flag spillover. |
| One side cannot see quality, risk or effort | Ask who joins, who leaves and who changes behavior. |
| "My best move depends on theirs" | Trace the rival's reply and later rounds. |

**Invariants**

- Every forecast rests on someone's choice at a margin.
- Every forecast comes with a condition that could overturn it.
- "What happens?" and "Who gains or loses?" are separate questions.

**Error traps**

- **"I know this policy."** The same cap moved ice sales down in one town and up in the other.
- **"The goal says what it does."** Posting prices to help farmers could help suppliers hold prices high.
- **"Helping buyers means helping every buyer."** A capped price is no use to someone who cannot get the product.

Next is the capstone, where you will run these four lines on unseen cases without help.

## Capstone: Unseen Cases, Unaided

## Capstone: Unseen Cases, Unaided

### Advance Organizer

This is the last unit. Earlier units usually told you which tool to use. Here you get a story and choose the tools yourself.

**Refresher:** your diagnosis protocol maps each actor and the choice they control, traces their responses, screens for market failures, and names the assumption that would change your forecast.

Two ideas complete it:

- **Model selection for a novel case:** choosing your model from the *structure* of a situation (who sets price, who knows what, who bears costs, who watches whom), not from its surface story.
- **Interacting market failures:** two or more failures acting on the same choice, so that repairing one changes the damage done by another.

All cases below are invented, with numbers chosen for easy arithmetic.

> [!question] Entry Prediction  
> One plant sells all the block ice in a fishing town. Its generator smoke harms the neighbours. The town splits the plant into many competing sellers.
>
> Counting buyers, sellers **and** neighbours together, is the town better off, worse off, or unchanged? Write your answer and one causal reason.

> [!check]- Answer & Why  
> **With the numbers below, it is worse off.** Competition lowers the price and raises output. The single seller had been producing too little for an ordinary market, and that restraint also held down smoke. Removing it pushes output far past the point where a block is worth its full cost.
>
> This is not a general rule that monopoly is good. With little or no smoke harm, the split would help.

---

### Concrete-to-Abstract Model

#### The grounded case: ice and smoke

- Buyers' demand is $P = 100 - Q$, where $Q$ is blocks per day.
- Making one more block costs the plant $20.
- Each block's smoke does $30 of harm to neighbours.

So the full cost to society of one more block is $20 + 30 = 50$. The best output is where the last buyer's willingness to pay equals that cost: $100 - Q = 50$, so $Q = 50$.

Now solve what actually happens under four policies:

| Policy | How the seller decides | Price | Blocks | Total surplus after smoke harm |
| --- | --- | --- | --- | --- |
| Do nothing | Marginal revenue = cost: $100 - 2Q = 20$ | $60 | 40 | $1,200 |
| Split into competitors | Price driven to cost: $P = 20$ | $20 | 80 | $800 |
| Charge $30 per block, keep monopoly | $100 - 2Q = 50$ | $75 | 25 | $937.50 |
| Price cap of $50 | Sells to all who will pay $50 | $50 | 50 | $1,250 |

**How to get the surplus column.** The most possible is a triangle: $\tfrac12 \times 50 \times 50 = 1{,}250$. Then subtract the lost triangle between your output and 50. For "do nothing," that is $\tfrac12 \times (50-40) \times (60-50) = 50$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 180" role="img" aria-label="Quantity line showing where each ice policy lands (svg_diagram)" width="100%">  
<title>Where each ice policy lands on the quantity line (svg_diagram)</title>  
<line x1="40" y1="90" x2="600" y2="90" stroke="currentColor" stroke-width="2" />  
<text x="40" y="112" text-anchor="middle" font-size="12" fill="currentColor">0</text>  
<text x="600" y="112" text-anchor="middle" font-size="12" fill="currentColor">100 blocks</text>  
<line x1="320" y1="30" x2="320" y2="130" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<circle cx="180" cy="90" r="7" fill="currentColor" />  
<circle cx="264" cy="90" r="7" fill="currentColor" />  
<circle cx="320" cy="90" r="7" fill="currentColor" />  
<circle cx="488" cy="90" r="7" fill="currentColor" />  
<text x="180" y="138" text-anchor="middle" font-size="13" fill="currentColor">Charge only: 25</text>  
<text x="264" y="66" text-anchor="end" font-size="13" fill="currentColor">Do nothing: 40</text>  
<text x="320" y="152" text-anchor="middle" font-size="13" fill="currentColor">Best, and price cap: 50</text>  
<text x="488" y="66" text-anchor="middle" font-size="13" fill="currentColor">Split up: 80</text>  
<text x="320" y="20" text-anchor="middle" font-size="12" fill="currentColor">too little ← best → too much</text>  
</svg>

Two textbook repairs, each aimed at a real failure, **each made the town worse off than doing nothing**. Market power pushed output down, and the unpriced smoke pushed it up. The two partly cancelled.

#### From the case to a method

**Model selection** means reading clues before reaching for a diagram:

| Clue in the story | Model to try | First thing to check |
| --- | --- | --- |
| Legal limit on a price | Price ceiling or floor | Does it bind? |
| One seller, or one employer | Monopoly, or monopsony | Marginal revenue, or marginal cost of hiring |
| A few rivals watching each other | Payoff table, price or quantity rivalry, repeated game | Each rival's best response |
| One side knows more **before** the deal | Adverse selection | Who leaves the market? |
| Behaviour unseen **after** the deal | Moral hazard, principal–agent | What does the pay rule reward? |
| Costs or benefits land on outsiders | Externality | Gap between private and social margins |
| Open access to something that gets used up | Common resource | What does each new user take from others? |
| Sealed bids | Auction | Private value or common value? |

A case can match several rows. Keep every match.

**Interacting failures** commonly show three patterns:

| Pattern | What happens | Danger of a single repair |
| --- | --- | --- |
| **Offset** | Failures push one choice in opposite directions | Can make things worse |
| **Compound** | Failures push it the same way | Leaves much of the damage, or feeds it |
| **Block** | One failure stops the repair for another | May achieve nothing |

```mermaid
flowchart TD
  A["Unseen case"] --> B["Map actors and the choice each controls"]
  B --> C["Match clues to one or more models"]
  C --> D["Solve the starting equilibrium"]
  D --> E["Screen for every failure"]
  E --> F{"Do failures touch the same choice?"}
  F -->|Yes| G["Solve together: offset, compound or block"]
  F -->|No| H["Solve separately"]
  G --> I["Propose a remedy package"]
  H --> I
  I --> J["Re-run all responses under the remedy"]
  J -->|New distortion| E
  J -->|Stable| K["Name what would flip the forecast"]
```

> **Invariant:** judge a remedy by the equilibrium it produces after everyone responds, counting all failures together. Removing the failure you targeted is not enough.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a labour shock on a delivery app

**Case.** An app has 600 orders an hour and pays riders $5 per order. Anyone may sign up. Running a bike costs $3 an hour. Riders could earn $12 an hour elsewhere. A factory then closes, and that outside figure falls to $7. The city responds by requiring $6 per order. Riders who rush endanger pedestrians.

**Step 1. Select the models.**  
*Why:* sign-up is open and orders are shared, which signals free entry into a common resource. Pay per finished order signals a principal–agent problem. Harm to pedestrians signals an external cost.  
A monopsony minimum-wage model is tempting. It does not fit this setup: the rule fixes pay per order, while hourly earnings are settled by how many riders join.

**Step 2. Solve the starting point.**  
*Why:* riders keep joining while hourly net pay beats their other option.

$$
\frac{600 \times 5}{N} - 3 = 12 \quad\Rightarrow\quad N = 200
$$

Each rider completes 3 orders an hour.

**Step 3. Apply the labour shock.**  
*Why:* opportunity cost fell, so more people find riding worthwhile.

$$
\frac{3000}{N} - 3 = 7 \quad\Rightarrow\quad N = 300
$$

Each now completes 2 orders.

**Step 4. Apply the rule, holding orders at 600.**  
*Why:* higher pay attracts entry until the advantage disappears.

$$
\frac{600 \times 6}{N} - 3 = 7 \quad\Rightarrow\quad N = 360
$$

Net hourly pay is **still $7**. The extra $600 an hour is used up by 60 more riders, each spending $3 on the bike and giving up $7 elsewhere.

**Step 5. Combine the failures.**  
*Why:* both act on how many ride and how they ride. Open entry adds riders who mostly divide the same orders. Each added bike adds road risk if riders cruise while waiting, and higher pay per order strengthens the reward for rushing. The failures **compound**.

**Step 6. Build a remedy and re-run it.**  
Limit active riders to 240, keep $5 per order, and withhold a safety bonus after verified violations.  
*Why:* the limit targets entry, and the bonus targets unsafe behaviour. Before any bonus, each rider nets $600 \times 5 / 240 - 3 = 9.50$.

That is above $7, so more people want slots than exist. The city must ration them by lottery, queue or another rule. Riders with slots gain; those shut out do not.

**Step 7. Name what flips it.** If more riders sharply shorten waits and customers value that highly, a limit of 240 could be too tight. If safety violations cannot be observed, the bonus will not work.

#### Faded example: you finish the diagnosis

**Case.** There are 50 good and 50 faulty used scooters. Only sellers know which is which. Buyers outnumber sellers.

| Scooter | Seller will accept at least | Buyer will pay at most |
| --- | --- | --- |
| Good | $600 | $800 |
| Faulty | $200 | $300 |

**Given, step 1:** an unlabelled scooter is worth $0.5(800) + 0.5(300) = 550$ to a buyer.  
**Given, step 2:** that is below $600, so good sellers leave. Only faulty scooters trade, at $300.

> [!question] Your steps 3 to 5  
> A trustworthy inspection costs the seller $40 per scooter. The government also considers capping all scooter prices at $500.
>
> 1. What does the cap achieve alone?
> 2. What does inspection achieve while the cap is in force?
> 3. What happens with inspection and no cap?

> [!check]- Answer & Why
>
> 1. **Nothing changes.** The $300 price is already below $500, so the cap does not bind. Good scooters stay away because buyers cannot identify them.
> 2. **Good scooters still do not trade.** A good seller would receive at most $500 - 40 = 460$, below the $600 required. The cap **blocks** the information repair.
> 3. **Good scooters trade.** With buyers competing, the price reaches $800. Sellers net $760, which beats $600. Each sale creates $800 - 600 - 40 = 160$ of value, or $8,000 across 50 scooters.
>
> Faulty sellers skip inspection, since paying to be identified as faulty gains them nothing. Buyers can then read "uninspected" as a sign of a faulty scooter.

#### Misconception repair

| Tempting claim | Why it fails | Replace it with |
| --- | --- | --- |
| "A real case has one market failure." | The ice plant had market power **and** smoke harm. | Screen to the end, even after the first hit. |
| "Fixing one leaves other incentives alone." | The smoke charge also cut a monopolist's output from 40 to 25. | Re-solve the whole case after each repair. |
| "A price control helps all its target buyers." | A binding cap in a competitive market helps those who get units, while others face a shortage. The scooter cap would have shut out good scooters. | Ask who obtains the good, at what quality, and at what waiting cost. |
| "One side's gain in trade is the other's loss." | A good scooter sale creates $160 of new value. The price only divides it. | Separate the size of the gain from its split. |
| "Competition will correct hidden quality by itself." | Many competing buyers and sellers still lost the good scooters. | Look for a working signal, warranty, reputation or certificate, then ask how it could be gamed. |

The ice cap is not a contradiction. There the cap limited a **monopolist** and stayed above its $20 cost, so output rose without a shortage. It helped buyers, but added smoke for neighbours.

**One more flip.** Suppose a $10-per-block filter cuts smoke harm from $30 to $5. A price cap alone gives the plant no reason to buy it. A charge on *measured smoke* does, because clean production costs $20 + 10 + 5 = 35$ instead of 50. Pair that charge with a cap just above $35, such as $36. The charge changes the method, and the cap holds output near the new best level.

---

### Exit Check (Production & Transfer)

Use a blank page. Do not look back at the tables.

> [!question] A. Explain the cause  
> The $30 charge exactly equalled the smoke harm. Why did it still lower total surplus? Answer in three sentences or fewer.

> [!check]- Answer & Why  
> The monopolist was already producing less than the best amount (40 rather than 50), because selling more meant cutting the price on earlier blocks. The charge added a real cost signal about smoke but left that restraint in place, so output fell further, to 25. The lost value from too little ice outweighed the gain from less smoke.

> [!question] B. Unseen case: the water war  
> Two firms sell identical jugs of water pumped from the same underground supply. Demand is $Q = 1000 - 100P$ jugs a day. Each jug costs $2 to pump and deliver, and the firms are in a price war. Pumping also does $1.50 of harm per jug to well owners and future supply, which neither firm counts.
>
> A nearby mine closes, drivers become cheaper to hire, and cost per jug falls to $1.50. The town then sets a **$3 minimum price** "to end the destructive price war."
>
> Produce:
>
> 1. The equilibrium before the closure, after it, and under the floor
> 2. The failures, and how they interact with the rule
> 3. Two second-order effects
> 4. A remedy
> 5. One assumption that would flip your forecast

> [!check]- Answer & Why  
> **1. Equilibria.** With identical goods and enough capacity, rivalry drives price to cost.
>
| Stage | Price | Jugs |
| --- | --- | --- |
| Before closure | $2.00 | 800 |
| After closure | $1.50 | 850 |
| With floor | $3.00 | 700 |
>
> **2. Failures.** The harm to the shared water supply is an external cost on a common resource. Full cost is $1.50 + 1.50 = 3$, so the best output is 700. After the closure, excess pumping loses $\tfrac12 \times 150 \times 1.50 = 112.50$ a day. The price war delivers low prices but worsens depletion. The floor happens to **offset** that and hits the best quantity.
>
> **3. Second-order effects** (any two):
>
> - A $1.50 margin per jug invites secret discounts or free extras. Discounts push quantity back up, and costly extras use up value.
> - The margin attracts new sellers.
> - Fewer jugs than at $1.50 means less delivery work just as more drivers are looking.
> - Households pay more, while the $1,050 daily margin goes to the firms.
>
> **4. Remedy.** Drop the floor and charge $1.50 per metered jug pumped, or use a tradable permit cap of 700 jugs. With the charge, rivalry gives price $3 and quantity 700, and the town collects $1,050. It could return that money to households as a fixed payment, which helps their budgets without making extra pumping cheaper.
>
> **5. Flips** (any one):
>
> - If the firms sustain collusion through repeated play, price rises above cost. Acting as one firm while paying the charge, they would sell only 350 jugs, so the collusion would need its own remedy.
> - If capacity is limited or the water brands differ, price need not fall to cost.
> - If pumping cannot be measured, the charge cannot be applied as designed.
>
> **Check yourself:** did you calculate all three equilibria, see that the floor's quantity can be right while its incentives stay flawed, and re-run responses under your own remedy?

> [!question] C. Return to the four opening markets  
> This unit takes them to be a rent cap, an auction, platform pay and a price war. Compare these with what you first wrote. For each, predict the outcome **and** name what would reverse it.

> [!check]- Answer & Why
>
| Market | Forecast under stated conditions | What can reverse or change it |
| --- | --- | --- |
| Rent cap | A binding cap in a competitive market helps tenants who get units, creates a shortage, and can reduce quality or supply over time | A landlord with market power and a cap above marginal cost can lead to more units rented |
| Auction | When the item has one uncertain value for everyone, the most optimistic bidder tends to win and may overpay unless bidders allow for this | With private values in a second-price sealed bid, bidding your true value is the dominant strategy |
| Platform pay | With open entry and fixed orders, higher pay per order is absorbed by more riders and idle time | Limited entry, or few additional people willing to ride, lets earnings rise |
| Price war | In a one-time contest with identical goods, equal costs and ample capacity, price falls to marginal cost | Repeated play with punishment, differences between products, or capacity limits can sustain higher prices |
>
> A strong revision states a mechanism and a condition. "It depends" alone does not.

---

### Retention Anchors

**Core primitives**

- **Actor and margin:** who chooses how much of what?
- **Model selection:** let the structure of the case choose the model.
- **Interacting failures:** check for offset, compound and block.
- **Remedy test:** solve the equilibrium again after the remedy.

**Causal edges**

- Market power → less output; unpriced external harm → more output.
- Open entry into shared earnings → more entrants → gains spread thin.
- Hidden quality → good sellers leave → the average quality on sale falls.
- A repair → new incentives → new responses.

**Boundary conditions**

- A price limit matters only when it binds, and its effect depends on the market structure.
- A correct corrective charge can lower surplus if another failure remains.
- A forecast is only as good as its assumptions about entry, information, capacity, repetition and measurement.

**The question to carry out of this course:** *When this rule changes, who responds, on which margin, and what happens after everyone else responds too?*

## Chapter 8 Synthesis: Price Wars and Unaided Market Diagnosis

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Map: who chooses what, and at which margin?"] --> B{"What do rivals commit to?"}
    B -->|"Price"| C["Price competition"]
    B -->|"Quantity"| D["Cournot rivalry"]
    C --> E{"Does a tiny cut raise profit today?"}
    E -->|"Yes"| F["Undercutting pressure"]
    E -->|"No"| G["Price can stay above cost"]
    H["Locks: differentiation, switching cost,<br/>capacity limit, price matching"] -->|"Weaken the gain from cutting"| E
    D --> I["Price above cost,<br/>output above monopoly level"]
    F --> J{"Is future loss bigger than today's gain?"}
    I --> J
    J -->|"Yes"| K["Tacit collusion can hold"]
    J -->|"No, or known last day"| L["One-day rivalry returns"]
    G --> M["Screen: market power, spillover, hidden information"]
    K --> M
    L --> M
    M --> N["Adjust: let everyone respond to the remedy"]
    N --> O["Flip: which fact would overturn the forecast?"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Price competition** vs **Cournot** | Sellers set prices and can serve whoever arrives | Sellers commit quantities, then one price clears the market | Predicting price at cost just because goods are identical |
| **Monopoly** vs **Cournot** | One seller, or a group acting as one, chooses total output | Each seller chooses its own output, taking the rival's as given | Forgetting that each Cournot seller ignores the rival's price loss |
| **Capacity as a lock** vs **capacity as a choice** | Capacity is already fixed and you are asking about today's price | Sellers are deciding how much to be able to sell | Treating a current limit as permanent |
| **Price-match guarantee** vs **tacit collusion** | The seller's stated policy automatically removes the gain from cutting | High prices rest on the threat of a later response | Calling any matching prices an agreement |
| **A lock** vs **repetition** | Cutting does not pay even today | Cutting pays today but costs more later | Removing the wrong support and expecting prices to fall |
| **Market power** vs **spillover** | A seller restricts output to keep price high | Outsiders bear a cost that the seller ignores, so output tends to be too high | Fixing one and worsening the other |

### Interleaved Practice Set

> [!question] Problem 1: The two ice carts  
> Two carts sell identical bags of ice. Each bag costs $2 to supply. Both charge $5, and 100 buyers (one bag each) split evenly. Buyers move at once to a cheaper cart.
>
> Does cutting to $4.99 pay if each cart can serve (a) all 100 buyers, (b) at most 60, (c) at most 50?

> [!check]- Answer & Why  
> At $5, each cart earns 50 × $3 = **$150**.
>
| Capacity | Sales after cut | Profit after cut | Cut? |
| --- | --- | --- | --- |
| 100 | 100 | $299.00 | Yes |
| 60 | 60 | $179.40 | Yes |
| 50 | 50 | $149.50 | No |
>
> **Why:** a cut pays only if the extra units won outweigh the penny lost on units already sold. A capacity limit stops this cut only if it leaves too little room to win extra buyers. "There is a limit" is not enough; check how tight it is.

> [!question] Problem 2: The quiet understanding  
> Two sellers of identical gravel choose quantities each day. Price is P = 14 − total quantity, and cost is $2 per unit. They could each make 3 units (half the monopoly output). A cheat is seen after one day, after which both play Cournot forever.
>
> Can the 3-and-3 arrangement hold if the chance of meeting again, p, is 0.9? What if it is 0.5?

> [!check]- Answer & Why
>
> 1. **Cooperate:** total is 6, price is $8, and each earns 3 × $6 = **$18**.
> 2. **Cheat:** if the rival makes 3, your residual demand is P = 11 − q. Setting 11 − 2q = 2 gives q = 4.5. Price is $6.50 and profit is **$20.25**.
> 3. **Punishment:** each Cournot seller makes 4, price is $6, and each earns **$16**.
>
> So G = 20.25 − 18 = **$2.25** and L = 18 − 16 = **$2**.
>
> - p = 0.9: L × p/(1−p) = $18, which exceeds $2.25, so cooperation **holds**.
> - p = 0.5: L × p/(1−p) = $2, which is below $2.25, so cheating **pays**.
>
> **Why:** the same market gives different outcomes because the value of the future differs.

> [!question] Problem 3: The fuel price app  
> Two stations have posted matching high prices for months. The city now requires every price change to appear instantly on a public app. A councillor says, "Prices are sure to fall."
>
> Is that right?

> [!check]- Answer & Why  
> **Not necessarily.** The app can push in two directions:
>
> - **Buyers** find the cheaper station more easily, so a cut wins more sales. This pushes prices down.
> - **Sellers** spot a cut immediately, so they can respond sooner. This shrinks the gain from cheating and helps high prices hold.
>
> **Flip condition:** a fall is more likely if many drivers use the app and can easily switch. High prices are more likely to persist if few drivers use it while the stations watch it closely.
>
> Matching prices before the rule also do not prove an agreement.

> [!question] Problem 4: The only cement plant  
> A town's only cement seller faces P = 20 − Q. Production costs $4 per unit, and dust causes another $4 of harm per unit to neighbours. The town proposes a $4 charge per unit, with no other change.
>
> Does total surplus rise?

> [!check]- Answer & Why  
> **No, it falls.**
>
| Case | Output | Price | Total surplus, after harm |
| --- | --- | --- | --- |
| Monopoly, no charge | 8 | $12 | 64 |
| Monopoly, $4 charge | 6 | $14 | 54 |
| Best output | 12 | $8 | 72 |
>
> Surplus here is buyers' value minus production cost and harm, so it equals 12Q − Q²/2. The charge itself is only a transfer.
>
> **Why:** market power already holds output below the best level. The charge pushes it further down. With competitive sellers, the same charge would move output from 16 to the best level of 12.

### Novel Transfer Challenge

> [!question] The last month of the island ferries  
> Two companies run the only ferries to an island. About 100 people cross each day, and each would pay up to $10. Each company has room for 60, and carrying one more passenger costs $2. The cheaper ferry fills first.
>
> Both have charged $10 for three years. The government now announces that the harbour will close permanently in exactly 30 days.
>
> 1. Do three years of matching fares prove collusion?
> 2. What does the closing date change?
> 3. Will fares settle at $2?
> 4. Name one fact that would change your forecast.

> [!check]- Answer & Why  
> **1. No.** Matching fares alone do not show an agreement. Repeated rivalry could support them without one, but you need evidence about how each firm reacts to cuts.
>
> **2. The future threat unravels.** On day 30 there is nothing left to punish with. Knowing this, the firms have no credible reward for restraint on day 29, and so on backward. This assumes both firms reason this way.
>
> **3. No.** A cut from $10 still pays: 60 × $7.99 = $479.40, compared with 50 × $8 = $400. But a company that stays at $10 can still carry the 40 people its rival has no room for, earning 40 × $8 = **$320**.
>
> Undercutting beats that only while the fare is above about **$7.33**, because 60 × (fare − 2) must exceed 320. Below that, jumping back to $10 is better. So fares have no single stable resting point in this setup. Expect them to move around above cost, not settle at $2.
>
> **4. Possible answers:**
>
> - If each ferry could carry all 100, a tiny cut would win the whole market, pushing fares toward $2.
> - If each could carry only 50, this cut would no longer pay, and $10 could hold without any threat.
> - If passengers were strongly loyal to one company, a small cut might win too few of them.
>
> **The lesson:** ending repetition removes one support for high fares. It does not remove the capacity limit. Check each support separately.

