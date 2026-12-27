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
