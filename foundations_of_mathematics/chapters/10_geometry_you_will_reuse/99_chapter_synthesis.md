## Chapter 10 Synthesis: Geometry You Will Reuse

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Right angle: legs a, b and hypotenuse c"] -->|"area rearrangement proof"| B["Theorem: a² + b² = c²"]
    B -->|"same three sides means similar triangles"| C["Converse: a² + b² = c² means right angle"]
    D["Two points on a grid"] -->|"horizontal and vertical changes meet at 90°"| A
    B -->|"apply to the two changes"| E["Distance formula"]
    E -->|"hold the distance fixed at r from a center"| F["Circle equation"]
    D -->|"go half of each change"| G["Midpoint formula"]
    E -->|"sides of a triangle on the grid"| C
    H["All circles are similar"] -->|"same ratio for every circle"| I["Circumference C = πd, area πr²"]
    F -->|"r is the radius"| I
    B -->|"height and radius as legs"| J["Slant height of a cone"]
    I --> K["Solid volumes: cylinder, cone, sphere"]
    J --> K
    L["Scale factor k"] -->|"length × k, area × k², volume × k³"| K
    L -->|"why all circles are alike"| H
```

Reading the map: the Pythagorean theorem is the hub. It turns grid changes into distance, and distance defines the circle. Similarity (scale factor $k$) explains why $\pi$ is the same for every circle and why area and volume grow faster than length.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode to watch for |
| --- | --- | --- | --- |
| **Theorem vs. converse** | **Theorem:** you know the angle is $90^\circ$ and need a missing side. | **Converse:** you know all three sides and want to know if the angle is $90^\circ$. | Using $a^2+b^2=c^2$ on a triangle that is not right (for example $2,3,4$). Putting a leg in the $c$ spot. The test must use the longest side as $c$. |
| **Distance vs. midpoint** | **Distance:** you want how far apart two points are (subtract, square, add, root). | **Midpoint:** you want the point halfway between them (add matching coordinates, divide by $2$). | Dividing by $2$ in a distance calculation. Forgetting the square root. Averaging only one coordinate. |
| **Circle equation, three cases of $c$** | $c>0$: a circle of radius $\sqrt c$. | $c=0$: one point. $c<0$: nothing, since squares cannot sum to a negative. | Reading $c$ as the radius instead of $r^2$. Getting the sign of the center wrong: $(x+1)$ means $h=-1$. |
| **Circumference vs. area** | **Circumference:** the distance around the circle ($2\pi r$), in cm. | **Area:** the flat space inside ($\pi r^2$), in $\text{cm}^2$. | Mixing the formulas. Using the diameter where $\pi r^2$ needs the radius. |
| **Area vs. volume scaling** | Area: multiply by $k^2$. | Volume: multiply by $k^3$. | Saying doubling all lengths doubles the area or volume (it gives $\times4$ and $\times8$). Scaling only some of the lengths. |
| **Cone vs. cylinder** | Cylinder: $\pi r^2 h$. | Cone with the same $r$ and $h$: $\tfrac13\pi r^2 h$. | Forgetting the $\tfrac13$. Using the slanted side where the perpendicular height $h$ belongs. |

### Interleaved Practice Set

> [!question]  
> **Problem 1.** The equation $(x-3)^2+(y+1)^2=c$ is graphed for three values of $c$: $16$, $0$, and $-4$. Describe each graph. For the $c=16$ graph, find the circumference and the area.

> [!check]- Answer & Why  
> The center is $(h,k)=(3,-1)$, because the minus signs measure change from the center, so $y+1$ means $k=-1$.
>
> - $c=16$: a circle with radius $\sqrt{16}=4$. Circumference $=2\pi r=8\pi$ units. Area $=\pi r^2=16\pi$ square units.
> - $c=0$: only the single point $(3,-1)$, because a sum of squares is $0$ only when both squares are $0$.
> - $c=-4$: no points, because a sum of squares cannot be negative.
>
> Note that $c$ is $r^2$, not $r$. Using $r=16$ would give a far too large circle.

> [!question]  
> **Problem 2.** A triangle has corners $P(0,0)$, $Q(2,1)$, and $R(-1,2)$. Is it a right triangle? If so, where is the right angle, and what is its area?

> [!check]- Answer & Why  
> Find each squared side length with the distance idea (no need to take roots yet):
>
> - $PQ^2=2^2+1^2=5$
> - $PR^2=(-1)^2+2^2=5$
> - $QR^2=(-3)^2+1^2=10$
>
> The longest side is $QR$, so it plays the role of $c$. Since $5+5=10$, the converse says the triangle is right. The right angle is opposite $QR$, which is at $P$.
>
> The legs are $PQ=\sqrt5$ and $PR=\sqrt5$, so the area is $\tfrac12\cdot\sqrt5\cdot\sqrt5=\tfrac52$ square units. A common mistake is to test with $QR$ as a leg. That breaks the converse's rule that $c$ is the longest side.

> [!question]  
> **Problem 3.** A cone has base radius $3$ cm and perpendicular height $4$ cm. (a) Find its slant height. (b) Find its volume. (c) A larger cone has every length doubled. What is its volume?

> [!check]- Answer & Why  
> (a) The height is perpendicular to the base, so the radius, height, and slant height form a right triangle with the slant height as the hypotenuse. $3^2+4^2=25$, so the slant height is $5$ cm.
>
> (b) Volume $=\tfrac13\pi r^2h=\tfrac13\pi(9)(4)=12\pi\ \text{cm}^3$, about $37.7\ \text{cm}^3$. The slant height is not needed here. Only $r$ and the perpendicular $h$ go into the volume formula.
>
> (c) Doubling every length means $k=2$, so volume is multiplied by $k^3=8$. The new volume is $96\pi\ \text{cm}^3$, not $24\pi$. Check: the new cone has $r=6$, $h=8$, so $\tfrac13\pi(36)(8)=96\pi$. Its slant height is $10$ cm, which is double $5$, as expected for a length.

> [!question]  
> **Problem 4.** A circle has a diameter with endpoints $A(-3,1)$ and $B(5,7)$. Find the center, the radius, and the equation of the circle. A student says the area is $\pi\cdot10^2=100\pi$. Is that right? Does the point $(1,9)$ lie on the circle?

> [!check]- Answer & Why  
> **Center:** the midpoint of the diameter is $\left(\frac{-3+5}{2},\frac{1+7}{2}\right)=(1,4)$.
>
> **Radius:** the horizontal change is $8$ and the vertical change is $6$, so the distance $AB=\sqrt{64+36}=10$. That is the diameter, so the radius is $5$.
>
> **Equation:** $(x-1)^2+(y-4)^2=25$.
>
> **Student's claim:** not right. The $10$ is the diameter, but $\pi r^2$ needs the radius. The area is $\pi\cdot5^2=25\pi$.
>
> **Point $(1,9)$:** $(1-1)^2+(9-4)^2=0+25=25$, so it lies on the circle.

### Novel Transfer Challenge

> [!question]  
> A garden is mapped on a grid where each unit is $1$ meter. A sprinkler at $S(2,1)$ waters every point within $5$ m of it. A fence post stands at $F(6,4)$, and a water tap is at $T(8,9)$.
>
> (a) Is the fence post inside, outside, or exactly on the edge of the watered region?  
> (b) A hose runs straight from the sprinkler to the tap. How long is it, and where is its midpoint? Is that midpoint watered?  
> (c) The sprinkler leaves a layer of water $2$ cm deep over its whole watered region. How many cubic meters of water is that? (Note $2\text{ cm}=0.02\text{ m}$.)  
> (d) A stronger sprinkler doubles the radius to $10$ m, still leaving a $2$ cm layer. By what factor do the watered area and the water volume change?

> [!check]- Answer & Why  
> **Setup:** the watered region is a circle with center $(2,1)$ and radius $5$, so its equation is $(x-2)^2+(y-1)^2=25$.
>
> **(a)** For $F(6,4)$: $(6-2)^2+(4-1)^2=16+9=25$. That equals the radius squared, so the post is exactly on the edge. (The distance is $\sqrt{4^2+3^2}=5$, a right triangle with sides $3,4,5$.)
>
> **(b)** From $S$ to $T$ the horizontal change is $6$ and the vertical change is $8$, so the hose length is $\sqrt{36+64}=10$ m. The midpoint is $\left(\frac{2+8}{2},\frac{1+9}{2}\right)=(5,5)$. Its distance from the sprinkler is $\sqrt{3^2+4^2}=5$, so the midpoint is also on the edge of the watered region. This fits the picture: half of the $10$ m hose is $5$ m, which equals the radius.
>
> **(c)** The watered region is a flat circle, so its area is $\pi r^2=25\pi\ \text{m}^2$. A layer of water is a very short cylinder, so volume $=\text{area}\times\text{depth}=25\pi\times0.02=0.5\pi\approx1.57\ \text{m}^3$. Converting centimeters to meters first keeps the units consistent.
>
> **(d)** With $r=10$, the area is $100\pi\ \text{m}^2$, which is $\times4$ (doubling a length multiplies area by $k^2=4$). The depth stays $2$ cm, so only the circle's lengths were scaled. The volume is $100\pi\times0.02=2\pi\ \text{m}^3$, also $\times4$, not $\times8$. The factor $k^3=8$ applies only when every length is scaled, including the depth.
