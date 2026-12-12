## Points, Axes, and Lines

### Advance Organizer

**Where you are:** Foundations, Unit 4. Linear algebra relies heavily on pictures, and this unit builds the grid they are drawn on.

**What you bring:** In ch00.it03 you solved equations such as $2x + 1 = 7$ by applying inverse operations to both sides, then checked the answer by substitution (putting the number back in).

**The new problem:** The equation $y = 2x + 1$ has *two* letters. One number can't answer it, because you need a value for $x$ **and** a value for $y$. This unit shows how to record such an answer and how to draw all the answers at once.

> [!question] Entry Prediction  
> Look at $y = 2x + 1$. Commit to an answer for each before reading on.
>
> 1. How many choices of $x$ and $y$ make it true: exactly one, just a few, or more than you could ever list?
> 2. If you marked each choice as a dot on grid paper, would you see a scattered cloud, a straight line, or a curve?
> 3. Do "$x = 2, y = 5$" and "$x = 5, y = 2$" both work?

> [!check]- Answer & Why
>
> 1. **More than you could ever list.** You may pick *any* number for $x$, and the equation then tells you the matching $y$.
> 2. **A straight line.** Each time $x$ goes up by 1, $y$ goes up by the same amount, 2.
> 3. **Only the first.** $2(2) + 1 = 5$ is true. But $2(5) + 1 = 11$, which is not 2. Each number has its own job.

### Concrete-to-Abstract Model

#### 1. A concrete case: walking from a fountain

Picture a town square paved with square tiles, with a fountain in the middle. To describe a spot, you give two instructions:

- **First:** how many tiles to walk east (a negative number means west).
- **Second:** how many tiles to walk north (a negative number means south).

"2, then 5" means 2 east and 5 north. "5, then 2" means 5 east and 2 north. You end up on a different tile.

#### 2. The picture: axes and origin

On paper, draw one number line running left to right and another running up and down, crossing at their zeros.

- These two number lines are the **axes** (one is an *axis*). The left-right one is the **$x$-axis**, and the up-down one is the **$y$-axis**.
- The spot where they cross is the **origin**. It plays the role of the fountain: every walk starts there.

#### 3. The notation: ordered pair

We write a spot as $(x, y)$, for example $(2, 5)$. This is an **ordered pair**: two numbers where the order carries meaning. The first says how far to step right (or left), and the second how far to step up (or down). These two numbers are called the point's **coordinates**. The origin is $(0, 0)$.

To **plot** a point means to mark it on the grid.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 340" width="340" role="img" aria-label="The points (2, 5) and (5, 2) are in different places (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Order matters: (2, 5) and (5, 2) (svg_diagram)</title>  
<path d="M20 40V320M100 40V320M140 40V320M180 40V320M220 40V320M260 40V320M300 40V320M20 40H300M20 80H300M20 120H300M20 160H300M20 200H300M20 240H300M20 320H300" stroke="currentColor" stroke-opacity="0.15" fill="none" />  
<path d="M20 280H310M60 320V30" stroke="currentColor" stroke-width="2" fill="none" />  
<g fill="currentColor" font-size="12">  
<text x="316" y="284">x</text><text x="57" y="22">y</text>  
<text x="96" y="296">1</text><text x="136" y="296">2</text><text x="176" y="296">3</text><text x="216" y="296">4</text><text x="256" y="296">5</text><text x="296" y="296">6</text>  
<text x="46" y="244">1</text><text x="46" y="204">2</text><text x="46" y="164">3</text><text x="46" y="124">4</text><text x="46" y="84">5</text><text x="46" y="44">6</text>  
<text x="14" y="296">origin</text>  
</g>  
<circle cx="60" cy="280" r="4" fill="currentColor" />  
<path d="M60 80H140V280" stroke="`#2f7ed8`" stroke-width="2" stroke-dasharray="5 4" fill="none" />  
<path d="M60 200H260V280" stroke="`#d9730d`" stroke-width="2" stroke-dasharray="5 4" fill="none" />  
<circle cx="140" cy="80" r="6" fill="`#2f7ed8`" />  
<circle cx="260" cy="200" r="6" fill="`#d9730d`" />  
<text x="148" y="74" font-size="14" fill="`#2f7ed8`">(2, 5)</text>  
<text x="268" y="194" font-size="14" fill="`#d9730d`">(5, 2)</text>  
</svg>

#### 4. A rule that picks out spots

Now give the walker a rule: **"The north number must be one more than twice the east number."** In symbols, $y = 2x + 1$.

A pair that makes the equation true is called a **solution** of the equation. Choose some values of $x$ and calculate $y$:

| $x$ (you choose) | $2x + 1$ | Solution $(x, y)$ |
| --- | --- | --- |
| $-2$ | $-3$ | $(-2, -3)$ |
| $-1$ | $-1$ | $(-1, -1)$ |
| $0$ | $1$ | $(0, 1)$ |
| $1$ | $3$ | $(1, 3)$ |
| $2$ | $5$ | $(2, 5)$ |
| $3$ | $7$ | $(3, 7)$ |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 420" width="300" role="img" aria-label="Solutions of y = 2x + 1 lie on one straight line; the point (3, 2) is off it (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>The line y = 2x + 1 (svg_diagram)</title>  
<path d="M30 40V400M60 40V400M90 40V400M150 40V400M180 40V400M210 40V400M240 40V400M30 40H240M30 70H240M30 100H240M30 130H240M30 160H240M30 190H240M30 220H240M30 250H240M30 310H240M30 340H240M30 370H240M30 400H240" stroke="currentColor" stroke-opacity="0.15" fill="none" />  
<path d="M30 280H250M120 400V30" stroke="currentColor" stroke-width="2" fill="none" />  
<g fill="currentColor" font-size="11">  
<text x="256" y="284">x</text><text x="117" y="22">y</text>  
<text x="53" y="294">-2</text><text x="83" y="294">-1</text><text x="147" y="294">1</text><text x="177" y="294">2</text><text x="207" y="294">3</text>  
<text x="108" y="224">2</text><text x="108" y="164">4</text><text x="108" y="104">6</text><text x="104" y="344">-2</text>  
</g>  
<path d="M45 400L225 40" stroke="`#2f7ed8`" stroke-width="2.5" fill="none" />  
<g fill="`#2f7ed8`"><circle cx="60" cy="370" r="5" /><circle cx="90" cy="310" r="5" /><circle cx="120" cy="250" r="5" /><circle cx="150" cy="190" r="5" /><circle cx="180" cy="130" r="5" /><circle cx="210" cy="70" r="5" /></g>  
<g fill="currentColor" font-size="12">  
<text x="52" y="374" text-anchor="end">(-2, -3)</text><text x="82" y="308" text-anchor="end">(-1, -1)</text><text x="128" y="256">(0, 1)</text><text x="158" y="196">(1, 3)</text><text x="188" y="136">(2, 5)</text><text x="218" y="76">(3, 7)</text>  
</g>  
<circle cx="210" cy="220" r="5" fill="none" stroke="`#d9730d`" stroke-width="2.5" />  
<text x="218" y="224" font-size="12" fill="`#d9730d`">(3, 2) off</text>  
</svg>

#### 5. Why it is straight, and the invariant

Replace $x$ with $x + 1$ and use the distributive property:

$$
2(x + 1) + 1 = 2x + 3 = (2x + 1) + 2
$$

So one step right *always* means two steps up, wherever you start. A climb that never changes makes a straight path.

The gaps between dots count too. For $x = \frac{1}{2}$, we get $y = 2$, and $(\frac{1}{2}, 2)$ sits right on the line.

> **A line is the picture of all solutions of its equation.** A point is on the line exactly when its coordinates make the equation true.

"Exactly when" works in both directions: true means on the line, and false means off it. The drawing continues past the edges of your paper.

```mermaid
flowchart TD
    A["A point (x, y) and an equation"] --> B["Put the first number in place of x<br/>and the second in place of y"]
    B --> C["Work out each side"]
    C --> D{"Are the two sides equal?"}
    D -->|Yes| E["The point is ON the line"]
    D -->|No| F["The point is OFF the line"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Task:** Plot $3x + 2y = 6$, then decide whether $(4, -3)$ and $(3, -1)$ are on it.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Choose $x = 0$ | $2y = 6$, so $y = 3$. Point $(0, 3)$ | Zero removes the $x$ term, leaving an easy equation. This point is on the $y$-axis. |
| 2. Choose $y = 0$ | $3x = 6$, so $x = 2$. Point $(2, 0)$ | The same shortcut for the other letter. This point is on the $x$-axis. |
| 3. Find a third point: $x = -2$ | $-6 + 2y = 6$, so $2y = 12$ and $y = 6$. Point $(-2, 6)$ | Two points fix a straight line. The third catches mistakes: if it doesn't line up, recheck. |
| 4. Draw | Plot all three, lay a ruler through them, and extend past the end dots | The solutions don't stop at the points you calculated. |
| 5. Test $(4, -3)$ | $3(4) + 2(-3) = 12 - 6 = 6$ ✓ | Both sides match, so it is **on** the line. |
| 6. Test $(3, -1)$ | $3(3) + 2(-1) = 9 - 2 = 7 \neq 6$ ✗ | The sides differ (the symbol $\neq$ means "is not equal to"), so it is **off** the line. |

#### Faded example 1: you finish it

> [!question] Complete the plot of $x - 2y = 4$  
> The first point is done: choosing $x = 0$ gives $-2y = 4$, so $y = -2$, giving $(0, -2)$.
>
> 1. Choose $y = 0$. What is the point?
> 2. Choose $x = 2$ as a check. What is the point?
> 3. Draw the line. Does it rise or fall as you move right?

> [!check]- Answer & Why
>
> 1. $x - 2(0) = 4$, so $x = 4$. The point is $(4, 0)$.
> 2. $2 - 2y = 4$. Subtract 2 from both sides: $-2y = 2$. Divide by $-2$: $y = -1$. The point is $(2, -1)$.
> 3. It **rises**. Going from $(0, -2)$ to $(2, -1)$ to $(4, 0)$, each 2 steps right brings 1 step up.

#### Faded example 2: less support

> [!question] Plot and test  
> For $y = -x + 3$, find three points and draw the line. Then decide whether $(5, -2)$ and $(-2, 1)$ are on it.

> [!check]- Answer & Why  
> Possible points are $(0, 3)$, $(1, 2)$ and $(3, 0)$. Yours may differ and still lie on the same line.
>
> - $(5, -2)$: the right side is $-5 + 3 = -2$, which matches $y$. **On.**
> - $(-2, 1)$: the right side is $-(-2) + 3 = 5$, but $y = 1$. **Off.** Watch the two negative signs.

#### Misconception repair: "The order inside $(x, y)$ doesn't matter"

**Why it is tempting:** Order doesn't matter in $2 + 5 = 5 + 2$, so a pair of numbers can look the same way.

**Why it is wrong:** The comma is not an addition. The first position always means left-right and the second always means up-down. Swapping the numbers swaps the instructions. For $3x + 2y = 6$, the point $(2, 0)$ is on the line, but testing $(0, 2)$ gives $4$, not $6$.

> [!question] A tricky case  
> Both $(1, 4)$ and $(4, 1)$ satisfy $x + y = 5$. Does this show they are the same point?

> [!check]- Answer & Why  
> **No.** One is 1 right and 4 up; the other is 4 right and 1 up. They are two different dots on the same line. This happens here because $x$ and $y$ play matching roles in this equation. A swapped pair can sometimes work, but you must test it. The swapped pair is the same point only when both numbers are equal, as in $(3, 3)$.

### Exit Check (Production & Transfer)

Try these without looking back.

> [!question] 1. Explain the cause  
> A classmate draws $y = 3x - 2$ and says, "$(4, 11)$ looks like it's on my line, so it is." How would you settle this, and why is your method more trustworthy than the drawing?

> [!check]- Answer & Why  
> Substitute $x = 4$: $3(4) - 2 = 10$, not $11$. The point is **off** the line, one step above $(4, 10)$.
>
> The line is *defined* as the picture of all pairs that make the equation true, so substitution tests membership directly. A hand drawing has thick strokes and small errors that can hide a near miss.

> [!question] 2. Find the missing number  
> The point $(6, ?)$ lies on $4x - 3y = 12$. Find the missing number. Then decide whether the swapped pair is also on the line.

> [!check]- Answer & Why  
> Being on the line means the equation is true, so $24 - 3y = 12$. Then $-3y = -12$ and $y = 4$. The point is $(6, 4)$.
>
> Swapped, $(4, 6)$ gives $16 - 18 = -2 \neq 12$, so it is **off** the line.

> [!question] 3. New setting  
> Pens cost $2 each and notebooks cost $3 each. You spend exactly $18. Let $x$ be the number of pens and $y$ the number of notebooks.
>
> 1. Write the equation.
> 2. Which describes a valid purchase: $(3, 4)$ or $(4, 3)$?
> 3. Is every point on the drawn line a possible purchase?

> [!check]- Answer & Why
>
> 1. $2x + 3y = 18$, since pen cost plus notebook cost equals the total.
> 2. $(3, 4)$: $6 + 12 = 18$ ✓. But $(4, 3)$ gives $8 + 9 = 17$ ✗. The first position counts pens and the second counts notebooks.
> 3. **No.** You can't buy $-3$ pens or half a notebook. The equation gives a whole line, and the real situation allows only the points with whole numbers that are zero or more.

> [!question] 4. Stretch: a missing letter  
> On the same grid, what does $x = 3$ look like? Is $(3, -7)$ on it? Is $(-7, 3)$?

> [!check]- Answer & Why  
> It is a **straight up-and-down line** crossing the $x$-axis at $(3, 0)$. The equation requires the first number to be 3 and places no limit on the second. So $(3, -7)$ is on it, and $(-7, 3)$ is not.

### Retention Anchors

**Core primitives**

- **Axes and origin:** two number lines, left-right ($x$) and up-down ($y$), crossing at $(0, 0)$.
- **Ordered pair $(x, y)$:** right or left first, then up or down.
- **Line of an equation:** the picture of all its solutions.

**Causal edges**

- Choose one value → the equation determines the other → you get a point.
- Equal steps in $x$ produce equal changes in $y$ → the points form a straight line.
- Substitution makes the equation true ↔ the point is on the line.

**Boundary conditions**

- Straight lines come from equations where $x$ and $y$ are only multiplied by fixed numbers and added or subtracted, with at least one of the two present. By contrast, $y = x^2$ passes through $(0, 0)$, $(1, 1)$ and $(2, 4)$, which are not in a straight line.
- $x = \text{number}$ is up-and-down; $y = \text{number}$ is left-to-right.
- A real situation may allow only some points on the line.

**Next:** ch00.it05, *Two Equations, Two Unknowns*, puts two of these rules on the table together.
