## Chapter 0 Synthesis: Pre-training: Units, Rates, Triangles, Arrows and Time Steps

The chapter builds one skill: **describe how something is now, say how fast it is changing, and work out what it becomes.** Units check each step, algebra rearranges it, and triangles and arrows handle direction.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    U["Units: quantity = number x unit"]
    A["Algebra: rearrange, square, substitute"]
    R["Rate: slope of a quantity graph"]
    S["Accumulation: signed area of a rate graph"]
    T["Triangles: Pythagoras, sine, cosine"]
    V["Vectors: signed components"]
    E["Time-stepping: read old state, update"]
    F["Predicted final state"]

    U -->|"rate unit = quantity unit / time unit"| R
    U -->|"every added term must match"| E
    U -->|"mismatch exposes a wrong equation"| A
    R -->|"reverse question: given rate, find change"| S
    A -->|"solve rate x time = change"| S
    A -->|"squares and square roots"| T
    T -->|"size and angle to and from components"| V
    V -->|"after minus before, divided by time"| R
    R -->|"rate at the start of each step"| E
    S -->|"one thin strip per step"| E
    V -->|"update each component separately"| E
    S -->|"starting value + change"| F
    E -->|"starting value + summed steps"| F
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if mixed up | Quick test |
| --- | --- | --- | --- | --- |
| **Value** vs **rate** | Asked "how much is there?" (graph height) | Asked "how fast is it changing?" (graph slope) | A large amount is read as fast change | A full tank with the tap off has a large value and zero rate |
| **Average** vs **instantaneous rate** | You care about a whole stretch | You care about one moment | Stops and reversals get hidden | A round trip can have zero average velocity |
| **Slope** vs **area** | Going from a quantity graph to its rate | Going from a rate graph to a change | Answer has the wrong units | Slope divides the axis units; area multiplies them |
| **Change** vs **final value** | Asked what was gained or lost | Asked what is there at the end | The starting amount is forgotten | Did you use the initial value? |
| **Linear** vs **square scaling** | The relation is $kx$ | The relation is $kx^2$ | Doubling predicts $2\times$ instead of $4\times$ | Put in $x=1$, then $x=2$ |
| **Sine** vs **cosine** | You want the side opposite the angle | You want the side adjacent to the angle | Components are swapped | Set the angle to $0^\circ$ and see which side vanishes |
| **Adding sizes** vs **adding components** | Arrows are parallel and point the same way | Any other case | The total comes out too large | 3 east plus 4 north has size 5 |
| **Change in size** vs **size of the change** | Asked how much longer or shorter the arrow got | Asked how big $\Delta\vec A$ is | A turn is reported as "no change" | Same length with a new direction gives nonzero $\Delta\vec A$ |
| **Units match** vs **equation correct** | Ruling out a wrong equation | Proving it needs another argument | A missing $\tfrac12$ slips through | Test a simple case or find the area |

### Interleaved Practice Set

> [!question] Problem 1: The tank that changes its mind  
> A tank starts with $200\ \text{L}$. The net flow rate into it starts at $+12\ \text{L/min}$ and falls in a straight line to $-6\ \text{L/min}$ over $6$ minutes.
>
> (a) When is the tank fullest, and how much does it hold then?  
> (b) How much does it hold at $6$ minutes?  
> (c) What is the average rate of change of volume, in $\text{L/s}$?

> [!check]- Answer & Why  
> The slope of the rate graph is $(-6-12)/6 = -3\ \text{L/min}$ per minute, so the rate reaches zero at $t = 4\ \text{min}$.
>
> **(a)** The volume rises while the rate is positive, so it peaks at $4$ min. The area is $\tfrac12(4)(12) = 24\ \text{L}$, giving $224\ \text{L}$.
>
> **(b)** From $4$ to $6$ min the area is $\tfrac12(2)(-6) = -6\ \text{L}$, giving $218\ \text{L}$.
>
> **(c)** The change is $+18\ \text{L}$ in $360\ \text{s}$, which is $0.05\ \text{L/s}$.
>
> **Why:** The rate graph falls the whole time, yet the volume rises for the first four minutes. The sign of the rate decides which way the volume goes.

> [!question] Problem 2: Same speed, new direction  
> A scooter moves east at $10\ \text{m/s}$. Four seconds later it moves north at $10\ \text{m/s}$. A student says, "The speed didn't change, so the average rate of change of velocity is zero." Find the correct size and direction.

> [!check]- Answer & Why  
> Take east as $x$ and north as $y$.
>
> $$
> \Delta \vec v = (0, 10) - (10, 0) = (-10, +10)\ \text{m/s}
> $$
>
> Its size is $\sqrt{(-10)^2 + 10^2} \approx 14.1\ \text{m/s}$. Dividing by $4\ \text{s}$ gives about $3.54\ \text{m/s}^2$, pointing **northwest**.
>
> **Why:** Velocity is an arrow, so turning it changes it. The student found the change in the arrow's size, which is a different quantity.

> [!question] Problem 3: Stopping distance  
> A car travelling at $72\ \text{km/h}$ slows steadily, losing $5\ \text{m/s}$ of speed each second.
>
> (a) How far does it travel before stopping?  
> (b) A classmate proposes $d = v^2/a$. Can a dimension check reject it?  
> (c) What happens to $d$ if the starting speed doubles?

> [!check]- Answer & Why  
> **(a)** $72\ \text{km/h} = 20\ \text{m/s}$, and stopping takes $20/5 = 4\ \text{s}$. The area under the speed graph is a triangle: $\tfrac12(4)(20) = 40\ \text{m}$.
>
> **(b)** No. $(\text{m/s})^2 \div (\text{m/s}^2) = \text{m}$, so the units match. The area shows that the correct formula is $d = v^2/(2a)$. The proposed one is twice too large.
>
> **(c)** $d$ becomes four times as large, or $160\ \text{m}$. Both the stopping time and the starting height of the triangle double.

> [!question] Problem 4: Launch and step  
> A ball leaves the origin at $5\ \text{m/s}$, angled $53.13^\circ$ above horizontal. Its horizontal velocity stays constant. Its vertical velocity changes by $-10\ \text{m/s}$ each second.
>
> (a) Step it to $t = 0.4\ \text{s}$ with $\Delta t = 0.2\ \text{s}$, using the velocity at the start of each step.  
> (b) Compare the height with the area under the vertical velocity graph.  
> (c) Predict the height error for $\Delta t = 0.1\ \text{s}$.

> [!check]- Answer & Why  
> The components are $v_x = 5\cos 53.13^\circ = 3\ \text{m/s}$ and $v_y = 5\sin 53.13^\circ = 4\ \text{m/s}$.
>
> **(a)**
>
| $t$ (s) | $x$ (m) | $y$ (m) | $v_y$ (m/s) |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 4 |
| 0.2 | 0.6 | 0.8 | 2 |
| 0.4 | 1.2 | 1.2 | 0 |
>
> **(b)** The exact area is $\tfrac12(0.4)(4) = 0.8\ \text{m}$. Stepping gives $1.2\ \text{m}$, which is $0.4\ \text{m}$ too high, because each strip uses the larger starting velocity.
>
> **(c)** About $0.2\ \text{m}$. Checking: $0.1(4+3+2+1) = 1.0\ \text{m}$, so the error is exactly half here.

### Novel Transfer Challenge

> [!question] The river with a lazy edge  
> A river is $60\ \text{m}$ wide. The current flows parallel to the banks. It is zero at each bank and rises in a straight line to $1.5\ \text{m/s}$ at the middle. A model boat moves at a steady $2.5\ \text{m/s}$ **relative to the water**.
>
> (a) The boat points straight across. How long does it take, and how far downstream does it land?  
> (b) You want it to land directly opposite while holding **one fixed heading**. What angle upstream from straight across should it point, and how long will the crossing take?  
> (c) With that heading, does it travel in a straight line? Find its position along the river a quarter of the way through the crossing time.  
> (d) A teammate calculates drift as (peak current) × (river width). What is wrong?

> [!check]- Answer & Why  
> Split the motion into **across** and **along** the river. The current affects only the along part.
>
> **(a)** The time is $60/2.5 = 24\ \text{s}$. The current felt by the boat rises and then falls over that time, so the current-time graph is a triangle:
>
> $$
> \text{drift} = \tfrac12(24)(1.5) = 18\ \text{m}
> $$
>
> **(b)** The average current over the crossing is half the peak, $0.75\ \text{m/s}$, however long the crossing takes. The boat's upstream component must cancel it:
>
> $$
> 2.5\sin\theta = 0.75 \;\Rightarrow\; \sin\theta = 0.3 \;\Rightarrow\; \theta \approx 17.5^\circ
> $$
>
> The across component is $2.5\cos 17.5^\circ \approx 2.38\ \text{m/s}$, so the time is about $25.2\ \text{s}$. Aiming upstream spends some of the boat's speed, so the crossing takes longer.
>
> **(c)** No. The along-river rate is (current − $0.75$). It starts at $-0.75\ \text{m/s}$ and reaches zero at a quarter of the crossing time, about $6.3\ \text{s}$. The signed area is
>
> $$
> \tfrac12(6.3)(-0.75) \approx -2.4\ \text{m}
> $$
>
> The boat is about $2.4\ \text{m}$ **upstream** there. It returns to the straight-across line at midstream, swings $2.4\ \text{m}$ downstream, and comes back. The path is an S shape.
>
> **(d)** $(\text{m/s}) \times \text{m} = \text{m}^2/\text{s}$, which is not a distance. Drift is current multiplied by **time**, summed as the current changes.
>
> **Units used together:** components and triangles, signed area, a changing rate, and the dimension check.
