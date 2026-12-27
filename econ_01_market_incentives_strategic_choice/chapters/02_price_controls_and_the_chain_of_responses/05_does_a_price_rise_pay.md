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
