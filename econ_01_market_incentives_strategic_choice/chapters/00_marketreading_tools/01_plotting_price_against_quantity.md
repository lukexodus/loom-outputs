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
