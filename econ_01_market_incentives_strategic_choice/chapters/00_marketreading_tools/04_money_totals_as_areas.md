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
