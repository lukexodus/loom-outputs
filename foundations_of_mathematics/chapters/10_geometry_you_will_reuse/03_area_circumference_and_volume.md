## Area, Circumference, and Volume

### Advance Organizer

You already own three tools that this unit simply puts to work:

- **Distribution as an area picture:** a rectangle with sides $a$ and $b$ holds $a \cdot b$ unit squares, counted in rows and columns.
- **Similarity:** a scaled copy of a shape keeps equal ratios of corresponding lengths (ch05.it02).
- **Counting factors:** $k \cdot k = k^2$ and $k \cdot k \cdot k = k^3$ (ch06.it01).

The unit adds a small shelf of formulas that calculus problems assume you know, and one prediction rule: if every length is multiplied by $k$, area is multiplied by $k^2$ and volume by $k^3$. Rearranging formulas (ch03.it04) lets you run each formula backward.

Plain-language terms used below:

- **Area:** how many unit squares cover a flat shape.
- **Volume:** how many unit cubes fill a solid.
- **Radius** $r$: distance from the centre of a circle to its edge.
- **Diameter** $d$: the distance straight across through the centre, so $d = 2r$.
- **Circumference** $C$: the distance around a circle.

> [!question] Entry Prediction  
> A square has side 3, so its area is $3 \cdot 3 = 9$. Now double the side to 6. Predict the new area: is it 18, 36, or something else? Then predict what happens to the volume of a cube when its edge is doubled.
>
> > [!check]- Answer & Why  
> > The area is $6 \cdot 6 = 36$, which is 4 times 9, not 2 times. Area multiplies two lengths together, so doubling each length doubles twice: $2 \cdot 2 = 4$. A cube multiplies three lengths, so its volume becomes $2 \cdot 2 \cdot 2 = 8$ times larger. If you predicted 18, you applied the scale factor once instead of once per length in the product.

### Chunked Structure & Dual Coding

Scaling is the idea behind every formula in this unit, so the picture comes first.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 170" role="img" aria-labelledby="scale-title" width="300" height="170">  
<title id="scale-title">Doubling the side of a square turns 1 unit square into 4 unit squares (svg_diagram)</title>  
<text x="150" y="20" font-size="13" text-anchor="middle" fill="currentColor">length ×2 gives area ×4</text>  
<rect x="20" y="80" width="40" height="40" fill="`#4c8bf5`" fill-opacity="0.3" stroke="currentColor" />  
<text x="40" y="145" font-size="12" text-anchor="middle" fill="currentColor">side 1: 1 square</text>  
<text x="85" y="105" font-size="18" text-anchor="middle" fill="currentColor">→</text>  
<rect x="120" y="40" width="40" height="40" fill="`#4c8bf5`" fill-opacity="0.3" stroke="currentColor" />  
<rect x="160" y="40" width="40" height="40" fill="`#4c8bf5`" fill-opacity="0.3" stroke="currentColor" />  
<rect x="120" y="80" width="40" height="40" fill="`#4c8bf5`" fill-opacity="0.3" stroke="currentColor" />  
<rect x="160" y="80" width="40" height="40" fill="`#4c8bf5`" fill-opacity="0.3" stroke="currentColor" />  
<text x="160" y="145" font-size="12" text-anchor="middle" fill="currentColor">side 2: 4 squares</text>  
</svg>

**Group 1: area of flat shapes** (each uses a **base** $b$ and a **height** $h$ measured at a right angle to it)

| Shape | Area | Why it holds |
| --- | --- | --- |
| Rectangle, length $l$ and width $w$ | $lw$ | rows × columns of unit squares |
| Triangle | $\tfrac12 bh$ | two copies fit together into a $b \times h$ rectangle (or parallelogram) |
| Trapezoid, parallel sides $a$ and $c$ | $\tfrac12 (a+c)h$ | average of the two parallel sides, times height |
| Circle | $\pi r^2$ | see below |

**Circumference and π.** Any circle is a scaled copy of any other circle, so by similarity the ratio $C/d$ is the same for every circle. That constant ratio is named $\pi$ (pi). So $C = \pi d = 2\pi r$. $\pi$ is irrational: its decimal never ends or repeats, and $3.14$ is only an approximation. Answers written as multiples of $\pi$, like $6\pi$, are exact.

**Why area is $\pi r^2$.** Slice the circle into thin wedges and lay them side by side, alternating point-up and point-down. The result is nearly a parallelogram. Its base is half the circumference, $\pi r$, and its height is about $r$. Area is base times height: $\pi r \cdot r = \pi r^2$.

**Group 2: volume of solids**

| Solid | Volume | Reading |
| --- | --- | --- |
| Box, $l \times w \times h$ | $lwh$ | base area × height |
| Cylinder | $\pi r^2 h$ | circular base area × height |
| Cone (same base and height as the cylinder) | $\tfrac13 \pi r^2 h$ | one third of that cylinder |
| Sphere | $\tfrac43 \pi r^3$ | radius used three times |

The $\tfrac13$ and $\tfrac43$ are established facts. Their proofs need calculus ideas, so here you recall them rather than derive them.

**Worked Example 1: circle, then double the radius.**

1. Radius 3. Circumference: $C = 2\pi r = 2\pi \cdot 3 = 6\pi \approx 18.85$. Use $2\pi r$ because $r$ is given directly.
2. Area: $A = \pi r^2 = \pi \cdot 3^2 = 9\pi \approx 28.27$. Square only the $r$, then multiply by $\pi$.
3. Double the radius to 6: $C = 12\pi$ and $A = \pi \cdot 36 = 36\pi$.
4. Compare: $12\pi / 6\pi = 2$ and $36\pi / 9\pi = 4$.

Circumference contains $r$ once, so it scales by $2^1$. Area contains $r$ twice, so it scales by $2^2$.

**Worked Example 2: cylinder, doubling both $r$ and $h$.**

1. Original ($r = 2$, $h = 5$): $V = \pi \cdot 2^2 \cdot 5 = 20\pi$.
2. Doubled ($r = 4$, $h = 10$): $V = \pi \cdot 4^2 \cdot 10 = 160\pi$.
3. Ratio: $160\pi / 20\pi = 8$.

Counting factors explains it: $r$ appears twice and $h$ once, three lengths in all, so the scale is $2^3 = 8$.

**Faded Example: cone with radius 3 and height 4.**

> [!question] Step A  
> Write the cone's volume formula and substitute $r = 3$, $h = 4$ (keep parentheses around the substituted numbers).
>
> > [!check]- Answer & Why  
> > $V = \tfrac13 \pi r^2 h = \tfrac13 \pi (3)^2 (4)$. The formula comes straight from the table, and substitution with parentheses keeps $3^2$ from being misread.

> [!question] Step B  
> Simplify to an exact value, then say what units it has if the lengths are in centimetres.
>
> > [!check]- Answer & Why  
> > $\tfrac13 \pi \cdot 9 \cdot 4 = \tfrac13 \cdot 36\pi = 12\pi \approx 37.7$. The units are cubic centimetres ($\text{cm}^3$), because volume counts unit cubes: three lengths multiplied give a length cubed.

> [!question] Step C  
> Rearrange $V = \tfrac13 \pi r^2 h$ to solve for $h$, then check it with $V = 12\pi$ and $r = 3$.
>
> > [!check]- Answer & Why  
> > Undo operations from the outside in: multiply both sides by 3, then divide by $\pi r^2$ (nonzero for any real circle), giving $h = \dfrac{3V}{\pi r^2}$. Check: $\dfrac{3 \cdot 12\pi}{\pi \cdot 9} = \dfrac{36\pi}{9\pi} = 4$, which matches the original height.

### Discriminative Contrast

| Confusable pair | How to tell them apart |
| --- | --- |
| Circumference $2\pi r$ vs. area $\pi r^2$ | $2\pi r$ has one length factor and measures distance around (units: cm). $\pi r^2$ has two length factors and measures covered surface (units: $\text{cm}^2$). |
| Radius $r$ vs. diameter $d$ | The area formula wants $r$. Given a diameter of 10, use $r = 5$, so $A = 25\pi$, not $100\pi$. |
| Area vs. volume scaling | Area scales by $k^2$ and volume by $k^3$, never by $k$. Count the length factors in the formula. |
| Cylinder $\pi r^2 h$ vs. cone $\tfrac13 \pi r^2 h$ | Same base and height. The cone holds exactly one third as much. |
| Sphere volume $\tfrac43 \pi r^3$ vs. sphere surface area $4\pi r^2$ | Three length factors means volume. Two means surface. |

A preview that is not needed yet: each pair above is linked in calculus. $2\pi r$ is how fast $\pi r^2$ grows per unit of added radius, and $4\pi r^2$ is the same for $\tfrac43 \pi r^3$.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Production  
> A circular table has diameter 10 ft. Find its area as an exact value and as a decimal.
>
> > [!check]- Answer & Why  
> > Radius $= 10/2 = 5$. $A = \pi \cdot 5^2 = 25\pi \approx 78.5\ \text{ft}^2$. The formula uses the radius, so using 10 directly (giving $100\pi$) overstates the area by a factor of 4.

> [!question] 2. Scaling  
> A sphere's radius is tripled. By what factor do its volume and its surface area change?
>
> > [!check]- Answer & Why  
> > Volume has three length factors: $3^3 = 27$. Surface area ($4\pi r^2$) has two: $3^2 = 9$. Both follow from the rule "scale factor $k$ gives $k^2$ for area and $k^3$ for volume."

> [!question] 3. Real-world scaling  
> A 16-inch round pizza and an 8-inch round pizza have the same thickness. How many 8-inch pizzas hold as much pizza as one 16-inch pizza?
>
> > [!check]- Answer & Why  
> > The diameter doubles, so the area multiplies by $2^2 = 4$. Four 8-inch pizzas match one 16-inch pizza. Direct check: $\pi \cdot 8^2 = 64\pi$ versus $\pi \cdot 4^2 = 16\pi$, and $64/16 = 4$.

> [!question] 4. Rearranging  
> A cylinder has volume $100\pi\ \text{cm}^3$ and height 4 cm. Find its radius.
>
> > [!check]- Answer & Why  
> > From $V = \pi r^2 h$: $100\pi = \pi r^2 \cdot 4$. Divide both sides by $4\pi$: $r^2 = 25$. A radius is a length, so take the positive root: $r = 5$ cm. Check: $\pi \cdot 25 \cdot 4 = 100\pi$. ✓

> [!question] 5. Counterexample  
> True or false: "If every length of a shape is doubled, its area and volume both double." Defend your answer.
>
> > [!check]- Answer & Why  
> > False. A square of side 3 has area 9, but side 6 gives area 36, four times as much, not double. One counterexample refutes a "for all" claim. The corrected statement: doubling lengths multiplies area by 4 and volume by 8.

### Retention Anchors

- Flat shapes: $lw$, $\tfrac12 bh$, $\tfrac12(a+c)h$, $\pi r^2$. Solids: $lwh$, $\pi r^2 h$, $\tfrac13 \pi r^2 h$, $\tfrac43 \pi r^3$.
- $C = \pi d = 2\pi r$. $\pi$ is the same circumference-to-diameter ratio for every circle, because all circles are similar.
- Scale $k$: length $\times k$, area $\times k^2$, volume $\times k^3$. Count the length factors.
- Circle area uses the radius. Diameter first, then halve.
- Units: cm, $\text{cm}^2$, $\text{cm}^3$ for length, area, volume.
- Cone $=\tfrac13$ cylinder. Sphere volume has $r^3$; sphere surface area has $r^2$.
- Doubling every length does not double area or volume. It gives $\times 4$ and $\times 8$.
