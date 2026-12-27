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
