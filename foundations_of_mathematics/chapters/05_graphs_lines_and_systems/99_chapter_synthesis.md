## Chapter 5 Synthesis: Graphs, Lines, and Systems

The chapter's main thread: **an equation describes a set of points, a line is a set with a constant rate of change, and a system asks which points belong to two sets at once.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Ordered pair (x, y)<br/>horizontal value, then vertical value"] --> B["Graph = all pairs that<br/>make the equation true"]
    B --> C["Intercepts<br/>set y = 0 or x = 0"]
    D["Similar triangles<br/>one scale factor, equal ratios"] -->|"every slope triangle on a line is similar"| E["Constant slope<br/>m = change in y / change in x"]
    A -->|"two points give the changes"| E
    E --> F["Equation of a line<br/>y - y1 = m(x - x1) or y = mx + b"]
    B -->|"a point is on the line only if it satisfies the equation"| F
    C -->|"y-intercept gives b"| F
    F --> G["System of two lines<br/>which points satisfy both?"]
    G --> H["Compare slopes, then intercepts"]
    H -->|"different slopes"| I["One solution"]
    H -->|"same slope, different intercept"| J["No solution"]
    H -->|"same slope, same intercept"| K["Infinitely many solutions"]
    I --> L["Substitution or elimination<br/>then check both equations"]
    F -->|"vertical line x = c has no slope"| M["Handle separately:<br/>compare x-values"]
    M --> G
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or recognize A when | Use or recognize B when | Failure mode to watch |
| --- | --- | --- | --- |
| **A:** slope $m$ vs **B:** y-intercept $b$ | You need the change per 1 unit of input | You need the value when the input is $0$ | Reading a starting amount as a rate |
| **A:** x-intercept vs **B:** y-intercept | Set $y = 0$ | Set $x = 0$ | Setting the wrong variable to zero |
| **A:** zero slope vs **B:** undefined slope | Horizontal line, $y = c$ | Vertical line, $x = c$ | Calling a vertical line "slope $0$" |
| **A:** parallel vs **B:** perpendicular | Slopes are equal | Slopes multiply to $-1$ (neither line vertical) | Changing the sign without flipping |
| **A:** parallel vs **B:** coincident | Same $m$, different $b$: no solution | Same $m$, same $b$: infinitely many | Stopping after comparing $m$ |
| **A:** point-slope vs **B:** slope-intercept | You know any point and the slope | You know, or want to read, the starting value | Treating any point's $y$-value as $b$ |
| **A:** substitution vs **B:** elimination | A variable is alone or easy to isolate | Coefficients match, are opposite, or scale easily | Finding one unknown and stopping |
| **A:** scaling vs **B:** adding | Making a similar shape: multiply every side by $k$ | Shifting a value by a fixed amount | Adding the same length to each side and expecting the same shape |

### Interleaved Practice Set

Before calculating, decide what each question is asking for: a rate, a point, a line, or a shared solution.

> [!question] Problem 1: The bigger triangle  
> A line passes through $(1, 2)$ and $(5, 8)$. You start at $(1, 2)$ and draw a new slope triangle with a run of $10$.
>
> 1. What is its rise, and where does it end?
> 2. Is $(21, 31)$ on the line?

> [!check]- Answer & Why  
> **1.** The first triangle has run $4$ and rise $6$. The new run is $10$, so the scale factor is $k = \frac{10}{4} = 2.5$. The rise is $6 \times 2.5 = 15$, and the triangle ends at $(11, 17)$.
>
> **2.** The slope is $\frac{6}{4} = \frac{3}{2}$, so $y - 2 = \frac{3}{2}(x - 1)$, which gives $y = \frac{3}{2}x + \frac{1}{2}$. At $x = 21$, $y = 32$. Since $31 \neq 32$, the point is **not** on the line.
>
> **Why:** Similar slope triangles keep rise/run the same. Being "on the line" is decided by substitution, even if a point looks close on a drawing.

> [!question] Problem 2: Three lines
>
> - Line A: $2x + 3y = 12$
> - Line B: $4x + 6y = 30$
> - Line C: $3x - 2y = 5$
>
> How many solutions does the system A and B have? What about A and C? Find any single solution, and describe how those two lines meet.

> [!check]- Answer & Why  
> Rewrite each line:
>
> - A: $y = -\frac{2}{3}x + 4$
> - B: $y = -\frac{2}{3}x + 5$
> - C: $y = \frac{3}{2}x - \frac{5}{2}$
>
> **A and B:** same slope, different intercepts, so they are parallel with **no solution**.
>
> **A and C:** different slopes, so there is **one solution**. Because $\left(-\frac{2}{3}\right)\left(\frac{3}{2}\right) = -1$, they meet at a right angle.
>
> Multiply A by $2$ and C by $3$:
>
> $$
> 4x + 6y = 24
> $$
>
>
>
> $$
> 9x - 6y = 15
> $$
>
> Adding gives $13x = 39$, so $x = 3$. Then $6 + 3y = 12$, so $y = 2$.
>
> The solution is $(3, 2)$. Check C: $9 - 4 = 5$ ✓
>
> **Why:** Comparing slopes first tells you whether solving is worthwhile. Opposite $y$-coefficients are easy to create here, so elimination is a good choice.

> [!question] Problem 3: Two tanks  
> Tank P starts with $16$ L and gains $5$ L each minute. Tank Q drains at a steady rate. It holds $74$ L at minute $2$ and $62$ L at minute $6$.
>
> When do the tanks hold the same amount, and how much is it? What does the crossing point on the graph mean?

> [!check]- Answer & Why  
> For Q, the slope is $\frac{62 - 74}{6 - 2} = -3$ L/min. Using $(2, 74)$ gives $y = -3x + 80$.
>
> For P, $y = 5x + 16$.
>
> Substitute: $5x + 16 = -3x + 80$, so $8x = 64$ and $x = 8$. Then $y = 56$.
>
> Check Q: $-3(8) + 80 = 56$ ✓
>
> **At minute 8, each tank holds 56 L.**
>
> **Why:** The crossing is a pair (time, amount) that is true for both tanks. It does not mean the tanks or their water physically meet. Note that $74$ is not Q's starting amount, because it was measured at minute $2$.

> [!question] Problem 4: Find the mistake  
> Line 1 passes through $(4, 1)$ and $(4, 7)$. Line 2 is $y = 2x - 3$.
>
> A student writes: "Line 1 has slope $0$, so it is $y = 4$. Then $4 = 2x - 3$, so the lines meet at $(3.5, 4)$."
>
> Where did this go wrong, and what is the correct solution?

> [!check]- Answer & Why  
> Both points have $x = 4$, so Line 1 is the **vertical** line $x = 4$. Its run is $0$, so its slope is undefined, not zero.
>
> Substitute $x = 4$ into Line 2: $y = 2(4) - 3 = 5$. The solution is $(4, 5)$.
>
> **Why:** The student's point $(3.5, 4)$ satisfies Line 2 but not Line 1, since $3.5 \neq 4$. A system's solution must pass both checks.

### Novel Transfer Challenge

> [!question] The crossed ropes  
> Two vertical poles stand $12$ m apart on flat ground. The left pole is $6$ m tall and the right pole is $3$ m tall. A tight, straight rope runs from the **top of each pole to the bottom of the other**.
>
> 1. How high above the ground do the ropes cross?
> 2. Confirm the height using similar triangles.
> 3. **Predict first:** if the poles are moved $20$ m apart, does the crossing get higher, get lower, or stay the same? Then test your prediction.

> [!check]- Answer & Why  
> **1. Build a coordinate plane.** Put the bottom of the left pole at $(0, 0)$.
>
> - Rope from $(0, 6)$ to $(12, 0)$: slope $-\frac{1}{2}$, so $y = -\frac{1}{2}x + 6$.
> - Rope from $(0, 0)$ to $(12, 3)$: slope $\frac{1}{4}$, so $y = \frac{1}{4}x$.
>
> Set them equal: $\frac{1}{4}x = -\frac{1}{2}x + 6$, so $x = 8$ and $y = 2$.
>
> The ropes cross **2 m above the ground**, $8$ m from the left pole.
>
> **2. Similar triangles.** Look at the rope rising from $(0, 0)$. The small triangle ending below the crossing and the large triangle ending at the right pole share an angle, and each has a right angle. They are therefore similar, with $k = \frac{8}{12} = \frac{2}{3}$. The height is $3 \times \frac{2}{3} = 2$ m ✓
>
> **3. It stays the same.** With the poles $20$ m apart:
>
> $$
> \frac{3}{20}x = 6 - \frac{6}{20}x
> $$
>
> This gives $x = \frac{40}{3}$, and $y = \frac{3}{20} \cdot \frac{40}{3} = 2$.
>
> **Why:** Spreading the poles stretches every horizontal distance by the same factor and leaves every height unchanged. The crossing moves sideways but stays $\frac{2}{3}$ of the way across, so its height is still $2$ m. The rope slopes do change, but they change together.
