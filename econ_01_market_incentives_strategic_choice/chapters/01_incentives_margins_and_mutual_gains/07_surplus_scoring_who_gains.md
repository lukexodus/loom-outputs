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
