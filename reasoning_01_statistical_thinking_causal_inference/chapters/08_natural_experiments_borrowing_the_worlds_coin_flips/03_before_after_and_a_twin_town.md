## Before, After, and a Twin Town

### Advance Organizer

**Goal.** Estimate what a policy did when nobody flipped a coin, and say what has to be true for that estimate to be trusted.

**Refresher.** In *Lottery Winners*, a real lottery flipped the coin, so winners and losers matched on average. A town that adopts a policy was not picked that way.

**When this procedure applies.** You need all of these:

- A policy starts in one place (the **treated** town) but not in another (the **twin**, your comparison group).
- The same outcome is measured in both places.
- You have numbers from both before and after the policy started.

The twin does not have to be identical to the treated town. You will see exactly what it does have to do.

> [!question] Entry Prediction  
> A headline says: **"New street lamps slash burglaries."**
>
| Burglaries per 1,000 homes | Year before | Year after |
| --- | --- | --- |
| Lamp town | 50 | 38 |
| Twin town (no lamps) | 30 | 22 |
>
> How much of a change would you credit to the lamps? Write one number, and one thing you had to assume.

> [!check]- Answer & Why  
> A defensible estimate is **4 fewer burglaries per 1,000 homes**, not 12.
>
> The lamp town fell by 12, but the twin fell by 8 with no lamps at all. The estimate assumes that, without lamps, the lamp town would also have fallen by 8.
>
> If you answered 12, you treated everything that happened after the lamps as caused by the lamps.

### Conceptual Why + Worked Example

#### Two broken studies

**Broken study 1: before versus after.** "Burglaries fell from 50 to 38, so lamps prevented 12."

This is the problem from *'I Took It and Got Better'*: you never see the road not taken. Mild weather, more jobs, or anything else that changed that year is mixed into the 12.

**Broken study 2: lamp town versus twin, afterwards only.** "The lamp town has 38 and the twin has 22, so lamps are linked to 16 **more** burglaries."

The lamp town already had more burglaries before any lamp was installed. This association is not the effect of the lamps.

Each study is broken in a different way, and that lets us combine them.

```mermaid
flowchart LR
    T["Fixed town traits<br/>size, layout"] -->|"removed by comparing a town with itself"| Y["Burglary rate"]
    S["That year's shared conditions<br/>weather, jobs"] -->|"removed by subtracting the twin"| Y
    L["Lamps installed"] -->|"the effect we want"| Y
    D["A town's own private drift"] -->|"survives both subtractions"| Y
    D -.->|"danger: may also prompt the policy"| L
    T -.-> L
```

A town's **own private drift** is a change over time that is happening to that town and not to the other.

#### Worked example: the lamps

**Step 1. Lay out four numbers.** Use the same outcome, in the same units, for both towns at both times.

**Step 2. Find the treated town's change.** $38 - 50 = -12$.  
*Why:* comparing the town with itself removes its fixed traits. The 12 still contains both the lamp effect and whatever else happened that year.

**Step 3. Find the twin's change.** $22 - 30 = -8$.  
*Why:* the twin had no lamps, so its change is our reading of "whatever else happened."

**Step 4. Subtract the twin's change from the treated change.** $(-12) - (-8) = -4$.  
*Why:* this takes the shared change out of the lamp town's change.

**Step 5. Say the counterfactual aloud.** Without lamps, the lamp town would have gone from 50 to $50 - 8 = 42$. It actually reached 38.  
*Why:* this exposes the assumption. The number 42 was never observed. We built it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 360" role="img" aria-label="Twin-town comparison (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif" font-size="14" fill="currentColor">  
<title>Twin-town comparison (svg_diagram)</title>  
<text x="20" y="22" font-size="15">Burglaries per 1,000 homes (svg_diagram)</text>  
<line x1="90" y1="320" x2="520" y2="320" stroke="currentColor" stroke-width="1" />  
<line x1="160" y1="70" x2="440" y2="130" stroke="`#2f80ed`" stroke-width="3" />  
<line x1="160" y1="170" x2="440" y2="210" stroke="`#d9822b`" stroke-width="3" />  
<line x1="160" y1="70" x2="440" y2="110" stroke="`#2f80ed`" stroke-width="2" stroke-dasharray="7 6" />  
<circle cx="160" cy="70" r="4" />  
<circle cx="440" cy="130" r="4" />  
<circle cx="440" cy="110" r="4" fill="none" stroke="currentColor" />  
<circle cx="160" cy="170" r="4" />  
<circle cx="440" cy="210" r="4" />  
<text x="148" y="75" text-anchor="end">50</text>  
<text x="148" y="175" text-anchor="end">30</text>  
<text x="452" y="108">42 assumed</text>  
<text x="452" y="140">38 seen</text>  
<text x="452" y="215">22 seen</text>  
<path d="M540 110 H550 V130 H540" fill="none" stroke="currentColor" />  
<text x="558" y="125">effect: −4</text>  
<text x="300" y="70" fill="`#2f80ed`">Lamp town without lamps (dashed)</text>  
<text x="230" y="128" fill="`#2f80ed`">Lamp town, actual</text>  
<text x="260" y="174" fill="`#d9822b`">Twin town, actual</text>  
<text x="160" y="342" text-anchor="middle">Before</text>  
<text x="440" y="342" text-anchor="middle">After</text>  
</svg>

The dashed line runs parallel to the twin's line. The estimate is the space between the dashed point and the real one.

#### Why the subtraction works, and when it does not

Write each change as its parts:

- Treated change = **policy effect** + the treated town's change without the policy
- Twin change = the twin's change

Subtract the second line from the first:

$$
\text{estimate} = \text{policy effect} + (\text{treated town's no-policy change} - \text{twin's change})
$$

The estimate equals the policy effect only when the bracket is zero.

This procedure is called **difference-in-differences**: take each town's difference over time, then the difference between those two differences.

Making the bracket zero is the **parallel-trends assumption**: without the policy, both towns would have changed by the same amount. A *trend* is simply how a number is moving over time. In the diagram above, this assumption says the two towns have no private drifts that differ.

**Step 6. Check the earlier years.**

| Year | Lamp town | Twin | Gap |
| --- | --- | --- | --- |
| 1 | 58 | 38 | 20 |
| 2 | 54 | 34 | 20 |
| 3 (last before lamps) | 50 | 30 | 20 |
| 4 (lamps on) | 38 | 22 | **16** |

The gap held at 20, then dropped to 16. A steady earlier gap makes the assumption believable. It does not prove it, because year 4 without lamps is never seen.

**Step 7. State the claim with its condition.** "Lamps reduced burglaries by about 4 per 1,000 homes, **if** the towns would otherwise have kept moving together."

### Faded Example

> [!question] Fill the gaps  
> City A cut bus fares after year 3. City B did not. The numbers are weekly rides per 1,000 residents.
>
| Year | City A | City B |
| --- | --- | --- |
| 1 | 180 | 130 |
| 2 | 190 | 140 |
| 3 | 200 | 150 |
| 4 (cheap fares in A) | 260 | 180 |
>
> 1. Outcome and groups: rides per 1,000 residents; A is treated, B is the twin.
> 2. Treated change: $260 - 200 = +60$.
> 3. Twin change: ______
> 4. Estimate: ______
> 5. City A without the fare cut would have reached: ______
> 6. Gaps in years 1 to 3: ______
> 7. The claim holds only if: ______

> [!check]- Answer & Why  
> 3. $180 - 150 = +30$. Ridership rose even where fares did not change.  
> 4. $60 - 30 = +30$ rides per 1,000 residents.  
> 5. $200 + 30 = 230$. The estimate is $260 - 230$.  
> 6. 50, 50, 50. Both cities had been rising by 10 a year, so the earlier years support the assumption.  
> 7. Without the fare cut, A would have risen by the same 30 as B in year 4.
>
> "Ridership jumped 60 after the cut" is true as a description. As a causal claim it credits the fare cut with twice the estimate.

### Boundary Conditions & Failure Modes

#### 1. The towns were already drifting apart

Keep the last two years of the lamp example exactly the same, and change only the history.

| Year | Lamp town | Twin | Gap |
| --- | --- | --- | --- |
| 1 | 66 | 38 | 28 |
| 2 | 58 | 34 | 24 |
| 3 | 50 | 30 | 20 |
| 4 (lamps on) | 38 | 22 | 16 |

The estimate is still $-4$. But the gap was **already** shrinking by 4 every year. Drift alone would produce exactly what we saw, so these data give no reason to credit the lamps.

The four numbers in the headline cannot tell these two stories apart. You need the history.

#### 2. The town acted because of a spike

| Year | Lamp town | Twin | Gap |
| --- | --- | --- | --- |
| 1 | 38 | 30 | 8 |
| 2 | 38 | 30 | 8 |
| 3 (spike, lamps ordered) | 50 | 30 | 20 |
| 4 (lamps on) | 38 | 30 | 8 |

Using year 3 as "before" gives an estimate of $-12$. Yet the town merely returned to its usual level. This is **regression to the mean**, as in *The Worst Stores Improved*. The twin cannot cancel it, because the twin was not picked for having an extreme year.

#### 3. The twin is touched by the policy

Suppose burglars leave the lit town and work in the twin. The twin then falls by only 5 instead of 8, and the estimate becomes $(-12) - (-5) = -7$. This spillover **inflates** the apparent benefit. If the benefit leaks into the twin instead, the estimate shrinks.

#### 4. Different people are being counted

If households move in or out unevenly after the policy starts, "before" and "after" describe different groups. A selection filter can then create or hide a change.

#### 5. "Same change" depends on the scale

The twin fell from 30 to 22. You could read that as "8 points" or as "keeping 22/30 of its burglaries."

- Same **points**: the lamp town would have reached 42, so the estimate is $-4$.
- Same **share**: it would have reached $50 \times 22 \div 30 \approx 36.7$, so the estimate is about $+1.3$.

The sign flips. These are two different assumptions. In the steady history above, the point gap stayed at 20 while the ratio between towns kept changing, so points is the better-supported choice.

#### 6. Luck and reach

- Small towns bounce around a lot, so $-4$ may sit inside the luck margin.
- More data shrinks that margin but leaves drift untouched. A larger sample does not remove bias.
- A p-value below 0.05 says a result would be unusual if nothing were going on. It does not say the policy produced it.
- Even a sound estimate comes from particular towns. External validity (who, where, what dose) still needs its own argument.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Clinic R began sending text reminders after year 3. Clinic S did not. The numbers are the share of appointments missed.
>
| Year | Clinic R | Clinic S |
| --- | --- | --- |
| 1 | 26% | 20% |
| 2 | 25% | 19% |
| 3 | 24% | 18% |
| 4 (reminders in R) | 15% | 14% |
>
> a) Estimate the effect of reminders.  
> b) State what Clinic R's year 4 would have been without them.  
> c) How many appointments must be booked under reminders to gain one extra kept appointment?

> [!check]- Answer & Why  
> a) $(15 - 24) - (14 - 18) = (-9) - (-4) = -5$ percentage points.
>
> b) $24 - 4 = 20\%$. The observed 15% is 5 points below that.
>
> c) $1 \div 0.05 = 20$ appointments.
>
> The gap held at 6 points for three years, then fell to 1, which supports parallel trends. The claim still depends on R having followed S in year 4 without reminders. Reporting all 9 points would include the 4-point fall that S had without any reminders.

> [!question] Transfer case  
> A report says: **"Cycle lanes boost shop sales. Based on 2 million receipts, p < 0.001."** District A got lanes after year 3. District B did not. Sales are shown as an index, meaning each district's year 1 is set to 100.
>
| Year | District A | District B |
| --- | --- | --- |
| 1 | 100 | 100 |
| 2 | 106 | 101 |
| 3 | 112 | 102 |
| 4 (lanes in A) | 118 | 103 |
>
> Compute the difference-in-differences. Then judge the headline.

> [!check]- Answer & Why  
> The calculation gives $(118 - 112) - (103 - 102) = 6 - 1 = +5$ index points.
>
> The headline is not supported. The gap went 0, 5, 10, 15, so A was already pulling ahead by 5 points a year **before** any lane existed. The "effect" of 5 is just that drift continuing.
>
> The 2 million receipts and the small p-value argue that the difference is not luck. They say nothing about whether lanes caused it.
>
> Stronger evidence would be a gap that stayed steady for years and then jumped when the lanes opened. You would still need to ask whether shoppers had simply moved from B to A.

### Retention Anchors

**Decision triggers**

- "Since the policy began, X fell": ask what happened to X where there was no policy.
- "Town P has less X than town Q": ask what the gap was before.
- "The policy was a response to a bad year": suspect regression to the mean.

**Invariants**

- Estimate = treated change − twin change.
- The twin may start at a different level. It must stand in for the treated town's **change**.
- Parallel trends concerns a world you never observe. Earlier years can support or undermine it, but cannot prove it.

**Error traps**

- Treating everything after a policy as its effect.
- Accepting four numbers without asking for the history.
- Letting a huge sample or a tiny p-value stand in for a believable twin.
- Ignoring whether the policy spilled into the twin.
- Switching between points and shares without noticing.
