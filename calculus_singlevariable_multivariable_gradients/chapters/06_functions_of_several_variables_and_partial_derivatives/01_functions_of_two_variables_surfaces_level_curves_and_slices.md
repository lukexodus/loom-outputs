## Functions of two variables: surfaces, level curves, and slices

### Advance Organizer

So far every function you have met takes **one** input and gives one output, like $f(x)$, and its graph is a curve you can draw on paper. Real quantities usually depend on several inputs. The height of a hill depends on where you stand, which takes two numbers, east-west and north-south. A temperature depends on position. A model's error depends on many adjustable settings at once.

**The problem this unit solves:** how do you *see* a function with two inputs, and how do you read from a picture where it is steep and where it is flat?

You will learn three tools:

1. **A surface:** $z = f(x, y)$ drawn as a height over the plane.
2. **Level curves (contour lines):** the flat map view of "everywhere the height equals $c$."
3. **Slices:** freeze one input so the problem collapses back to a one-variable function you already know.

**Quick refreshers.** A function is a rule giving exactly one output per input, with a domain (allowed inputs) and a range (possible outputs). The slope between two points on a curve is rise over run, $\Delta y/\Delta x$, and the line through those two points is a secant line.

This unit is only about pictures and setup. The next unit (ch06.it02) measures the slope of a slice exactly, using the limit definition you already know.

```mermaid
flowchart TD
  F["f(x, y): rule with two inputs, one output"] --> S["Surface: all points (x, y, f(x, y))"]
  S -->|"cut with horizontal plane z = c"| L["Level curve f(x, y) = c, drawn flat on the xy-map"]
  S -->|"cut with vertical plane y = b or x = a"| SL["Slice: one-variable function of the unfrozen input"]
  L -->|"equal height steps c, c+1, c+2"| R["Contour spacing: tight means steep, wide means flat"]
  SL -->|"secant slope = rise over run"| R
```

---

### Entry Prediction

> [!question] Entry Prediction  
> A hill has height (in meters) $h(x, y) = x^2 + y^2$ at map point $(x, y)$. Here $x$ and $y$ are map coordinates, and the origin is the bottom of the hill.
>
> **(a)** A hiker starts at $(2, 0)$ and walks along the circle of radius 2 around the origin to $(0, 2)$. Does her altitude go up, go down, or stay the same?
>
> **(b)** Someone draws circles around the origin at heights $1, 2, 3, 4$ m. Will those four circles be evenly spaced, or not?
>
> Commit to both answers before reading on.
>
> > [!check]- Answer & Why  
> > **(a)** The altitude stays exactly the same. At the start, $2^2 + 0^2 = 4$. At the end, $0^2 + 2^2 = 4$. Every point on the circle of radius 2 satisfies $x^2 + y^2 = 4$ by the Pythagorean theorem (squared distance from the origin), so the height is 4 m the whole way.
> >
> > **(b)** They are *not* evenly spaced. The radii are $1, \sqrt2, \sqrt3, 2$, which is $1, 1.414, 1.732, 2$. The gaps shrink. You will see why this matters in the first worked example.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 (Concrete): the hill as a table of heights

Use the hill $f(x, y) = x^2 + y^2$ as a rule with **two inputs** and **one output**. Feed it a point of the plane and it returns one height.

| $(x, y)$ | computation | height $z$ |
| --- | --- | --- |
| $(0, 0)$ | $0 + 0$ | 0 |
| $(1, 0)$ | $1 + 0$ | 1 |
| $(0, 1)$ | $0 + 1$ | 1 |
| $(1, 1)$ | $1 + 1$ | 2 |
| $(-2, 0)$ | $4 + 0$ | 4 |
| $(1, 2)$ | $1 + 4$ | 5 |

Each row is a point in space with **three** coordinates $(x, y, z)$. To draw it, keep the usual $x$-$y$ plane flat like a floor, and stand a third axis, $z$, straight up from the origin. The row $(1, 2)\mapsto 5$ becomes the point $(1, 2, 5)$, five units above the floor point $(1, 2)$.

**Definition.** The **graph** of $f$ is the set of all points $(x, y, f(x, y))$. For a two-input function this set forms a **surface**, like a landscape floating over the floor. This is the same idea as "graph = set of points $(x, f(x))$," with one more coordinate.

**Domain and range** work as before. The domain is now a set of floor points (here, every $(x, y)$). The range is the set of heights that can occur. Since squares are never negative, $x^2 + y^2 \ge 0$, so the range is $z \ge 0$.

---

#### Stage 2 (Representational): worked example, the bowl $x^2 + y^2$

**Step 1: Level curves.** A **level curve** (also called a **contour line**) of height $c$ is the set of floor points where the function equals $c$:

$$
f(x, y) = c.
$$

Think of slicing the surface with a perfectly flat horizontal knife at height $c$, then looking straight down at the cut. For the bowl, $x^2 + y^2 = c$.

*Why it's a circle:* by the Pythagorean theorem, $x^2 + y^2$ is the squared distance from the origin. So the equation says "squared distance equals $c$," which is a circle of radius $\sqrt c$ when $c > 0$. When $c = 0$ the only solution is $(0, 0)$, a single point. When $c < 0$ there are no solutions, because squares can't sum to a negative number. This matches the range $z \ge 0$.

**Step 2: Slices.** A **slice** (cross-section) freezes one input at a fixed number, so only one input still varies.

- Freeze $y = 0$: $f(x, 0) = x^2$, an ordinary parabola.
- Freeze $y = 3$: $f(x, 3) = x^2 + 9$, the same parabola lifted 9 units.
- Freeze $x = a$: $f(a, y) = a^2 + y^2$, again an upward parabola.

*Why this helps:* a slice is a function of one variable, so everything you already know (graphs, secant slopes) applies directly.

**Step 3: Assemble.** Every slice is an upward parabola and every level curve is a circle around the origin. The surface is a round **bowl** with its lowest point at $(0, 0, 0)$.

The map below shows contours at equal height steps $c = 1, 2, 3, 4$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 345" role="img" aria-label="Contour map of the bowl (svg_diagram)" width="360">  
 <title>Contour map of z = x^2 + y^2 at heights 1, 2, 3, 4: circles get closer together moving outward (svg_diagram)</title>  
 <line x1="40" y1="170" x2="325" y2="170" stroke="currentColor" stroke-width="1" opacity="0.5" />  
 <line x1="180" y1="25" x2="180" y2="315" stroke="currentColor" stroke-width="1" opacity="0.5" />  
 <text x="318" y="186" font-size="13" fill="currentColor">x</text>  
 <text x="186" y="36" font-size="13" fill="currentColor">y</text>  
 <circle cx="180" cy="170" r="60" fill="none" stroke="currentColor" stroke-width="2" />  
 <circle cx="180" cy="170" r="84.9" fill="none" stroke="currentColor" stroke-width="2" />  
 <circle cx="180" cy="170" r="103.9" fill="none" stroke="currentColor" stroke-width="2" />  
 <circle cx="180" cy="170" r="120" fill="none" stroke="currentColor" stroke-width="2" />  
 <circle cx="180" cy="170" r="3" fill="currentColor" />  
 <text x="186" y="107" font-size="12" fill="currentColor">c = 1</text>  
 <text x="186" y="82" font-size="12" fill="currentColor">c = 2</text>  
 <text x="186" y="63" font-size="12" fill="currentColor">c = 3</text>  
 <text x="186" y="47" font-size="12" fill="currentColor">c = 4</text>  
 <circle cx="240" cy="170" r="3" fill="currentColor" />  
 <circle cx="264.9" cy="170" r="3" fill="currentColor" />  
 <circle cx="283.9" cy="170" r="3" fill="currentColor" />  
 <circle cx="300" cy="170" r="3" fill="currentColor" />  
 <text x="40" y="335" font-size="12" fill="currentColor">Gaps along +x: 1, 0.41, 0.32, 0.27 (shrinking)</text>  
</svg>

---

#### Stage 2 continued: why the spacing shrinks

Walk outward along the slice $y = 0$, where the height is $z = x^2$. The contours cross the $x$-axis at $x = \sqrt c$. For each equal rise of 1 m, compute the horizontal distance (the "run") and the secant slope, rise over run:

| $c$ | radius $\sqrt c$ | run since previous contour | rise over run |
| --- | --- | --- | --- |
| 0 | 0 | none | none |
| 1 | 1 | 1 | $1/1 = 1$ |
| 2 | 1.414 | 0.414 | $1/0.414 \approx 2.41$ |
| 3 | 1.732 | 0.318 | $\approx 3.15$ |
| 4 | 2 | 0.268 | $\approx 3.73$ |

**Why this must happen, by algebra.** The secant slope of $z = x^2$ between $x_1$ and $x_2$ is

$$
\frac{x_2^2 - x_1^2}{x_2 - x_1} = \frac{(x_2 - x_1)(x_2 + x_1)}{x_2 - x_1} = x_1 + x_2,
$$

using the difference of squares and cancelling the common *factor*. Farther out, $x_1 + x_2$ is bigger, so the bowl gets steeper. The same 1-meter rise is covered in less horizontal distance, so the contours crowd together.

**Reading rule (first form).** With contours drawn at *equal height steps*, **tighter spacing means steeper terrain** and **wider spacing means flatter terrain**.

---

#### Stage 3 (Abstract): the invariants

For any function $f(x, y)$:

- **Surface:** $\{(x, y, f(x, y))\}$. There is exactly one height per floor point.
- **Level curve at $c$:** $\{(x, y) : f(x, y) = c\}$. It lives in the **input plane** (the map). Along it, the output never changes.
- **Slice at $y = b$:** $g(x) = f(x, b)$, an ordinary one-variable function. A slice at $x = a$ is $f(a, y)$.
- **Contours of *different* heights never cross.** One floor point has one height, because $f$ gives exactly one output per input.

**Sketching recipe:** (1) tabulate a few heights, (2) solve $f = c$ for several $c$, (3) take the two axis slices, (4) assemble the shape.

---

### First-Principles Mechanism & Misconceptions

#### Faded Example 1: the saddle $f(x, y) = x^2 - y^2$

Now you do the steps. Each has a collapsed answer.

> [!question] Faded Step A: slices  
> Find the two axis slices of $f(x, y) = x^2 - y^2$ (set $y = 0$, then set $x = 0$). Describe each curve. What does it tell you about the surface near the origin?
>
> > [!check]- Answer & Why  
> > With $y = 0$: $f(x, 0) = x^2$, an **upward** parabola. With $x = 0$: $f(0, y) = -y^2$, a **downward** parabola. Both have their vertex at $(0, 0, 0)$. Walking along $x$ you go uphill on both sides of the origin. Walking along $y$ you go downhill on both sides. The surface curves up in one direction and down in the other, like a horse saddle or a mountain pass.

> [!question] Faded Step B: the level curve $c = 0$  
> Solve $x^2 - y^2 = 0$. (Hint: you have a factoring tool for $a^2 - b^2$, and the zero-product property.)
>
> > [!check]- Answer & Why  
> > $x^2 - y^2 = (x - y)(x + y) = 0$. A product is zero only if a factor is zero, so $x = y$ or $x = -y$. The level curve is **two crossing lines**. This does not break the "contours never cross" rule. The rule is about *different* heights, and this is one contour (height 0) that happens to cross itself at the origin.

> [!question] Faded Step C: $c = 4$ and $c = -4$  
> For $x^2 - y^2 = 4$, find where the curve crosses the $x$-axis ($y = 0$) and the $y$-axis ($x = 0$). Repeat for $x^2 - y^2 = -4$. Which way does each curve open?
>
> > [!check]- Answer & Why  
> > **$c = 4$:** with $y = 0$, $x^2 = 4$ gives $x = \pm 2$. With $x = 0$, $-y^2 = 4$ has no solution. The curve crosses only the $x$-axis, at $(\pm 2, 0)$, and opens left and right. **$c = -4$:** with $y = 0$, $x^2 = -4$ has no solution. With $x = 0$, $y^2 = 4$ gives $y = \pm 2$. The curve crosses only the $y$-axis and opens up and down. So the plane splits into four wedges: the left and right wedges are high ($f > 0$) and the top and bottom wedges are low ($f < 0$), separated by the lines $y = \pm x$.

---

#### Misconception 1: "Level curves are paths that climb the surface"

> [!question] Predict  
> A friend points at the circle $x^2 + y^2 = 4$ on the contour map and says, "That's the path going up the bowl." Using your Entry Prediction result, is the friend right? What is the circle really?
>
> > [!check]- Answer & Why  
> > **Refute:** the circle is drawn where the height is *constant*. At $(2,0)$, $(0,2)$, and $(\sqrt2,\sqrt2)$, the height is $4$, $4$, and $2+2 = 4$. Walking along a contour does not climb at all. Climbing means moving from one contour to *another*.
> >
> > **Repair:** a level curve is the shadow, on the floor map, of the horizontal ring where the flat knife at height $c$ cuts the surface. It records *which input points share a height*. The surface itself is a separate object living above the map.

#### Misconception 2: "Closer contour lines mean flatter terrain"

> [!question] Predict  
> Two neighboring contours are 0.27 apart on the bowl's map (between $c=3$ and $c=4$) and the next pair out is, say, even closer. A friend says, "Crowded lines mean the ground is packed together and gentle." Check against the table above: is the terrain flatter or steeper where lines crowd?
>
> > [!check]- Answer & Why  
> > **Steeper.** Neighboring contours always differ by the *same* height step (1 m here). Crowded lines mean that rise happens over a tiny horizontal run, so rise over run is large. In the table, the run shrinks from 1 to 0.27 while the slope grows from 1 to about 3.7. **Repair:** read spacing as "how much horizontal distance one height step costs." Little distance means steep. Large distance means gentle.

---

#### Boundary conditions and the bridge forward

- **Equal steps are required.** Spacing reflects steepness only if the contours are labeled at equal height steps, and the same scale is used on both map axes.
- **Domain matters.** The upper half of a sphere, $f(x,y) = \sqrt{4 - x^2 - y^2}$, only exists where $x^2 + y^2 \le 4$.
- **Picture limits.** One input gives a curve, and two inputs give a surface with a contour map. With three inputs the level sets are surfaces and the graph would need four dimensions, so you cannot draw it. The algebra (slices, level sets) still works for any number of inputs.

**Bridge to Physics and Machine Learning.** "Height" can be anything: potential energy in a physics field, or the error ("loss") of a model with two adjustable settings $(w_1, w_2)$. A contour map of the loss is a map of how good each setting pair is. Training a model means moving toward lower contours, and steepness tells you how fast the loss changes. With a million settings you cannot draw the map, but you can still freeze all settings except one, which gives an ordinary one-variable function. That slice trick is what the next unit makes exact.

---

### Contrasting Cases

|  | **Bowl** | **Saddle** | **Plane** | **Non-example: sphere** |
| --- | --- | --- | --- | --- |
| Rule | $x^2 + y^2 = z$ | $z = x^2 - y^2$ | $z = 2x + y$ | $x^2 + y^2 + z^2 = 4$ |
| Level curves | circles, radius $\sqrt c$ | hyperbolas; two crossing lines at $c=0$ | parallel lines $y = c - 2x$ | not defined: no single $f$ |
| Slice $y=0$ | $x^2$ | $x^2$ | $2x$ (a line) | n/a |
| Slice $x=0$ | $y^2$ | $-y^2$ | $y$ (a line) | n/a |
| Spacing at equal height steps | shrinks outward | shrinks outward | **constant** | n/a |
| Steepness | grows with distance | grows with distance | same everywhere | n/a |

**Plane details.** Along the $x$-axis the contour $2x + y = c$ crosses at $x = c/2$. So each 1-m step costs 0.5 horizontally and the slope is 2, everywhere. Along the $y$-axis it crosses at $y = c$, so each step costs 1 and the slope is 1. The plane is steeper along $x$ than along $y$ everywhere, but at any given direction its steepness never changes with position.

**Why the sphere fails.** For $(x, y) = (0, 0)$ the equation gives $z = 2$ and $z = -2$: two outputs for one input, which violates "exactly one output per input." It is a surface but not the graph of a function. The upper half, $z = \sqrt{4 - x^2 - y^2}$, is a function.

**Takeaway.** Contours encode *where* a function is a given height, and spacing encodes *how steep*. Bowl and saddle have the same $y=0$ slice and different surfaces. One slice never determines the surface.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> For $f(x, y) = x^2 + y^2$, explain in your own words what the level curve at $c = 9$ is, give two points on it, and state what happens to the height as you walk along it.
>
> > [!check]- Answer & Why  
> > It is the set of floor points where $x^2 + y^2 = 9$, a circle of radius 3 around the origin. Two points: $(3, 0)$ and $(0, -3)$. The height stays 9 the whole way, because every point on the curve satisfies $f = 9$ by definition. That is why walking along a contour never climbs.

> [!question] 2. Discrimination  
> For $f(x, y) = x^2 - y^2$, decide whether each is a *level curve* or a *slice*, and write its equation. **(i)** Set $y = 3$. **(ii)** Require $f = -9$.
>
> > [!check]- Answer & Why  
> > **(i)** Slice: $z = x^2 - 9$, an upward parabola in the $x$-$z$ direction. Freezing an input leaves a one-variable function whose height varies. **(ii)** Level curve: $x^2 - y^2 = -9$, so $y^2 = x^2 + 9$. It crosses the $y$-axis at $(0, \pm 3)$ and opens up and down. It lives on the map, and the height is the constant $-9$ all along it.

> [!question] 3. Novel transfer  
> Take $f(x, y) = x^2 + 4y^2$. **(a)** Describe the level curve at $c = 4$ and its crossings with each axis. **(b)** Find the contour crossings on the $x$-axis and on the $y$-axis for $c = 1$ and $c = 4$, compute each axis's gap between them, and say in which direction the surface is steeper.
>
> > [!check]- Answer & Why  
> > **(a)** $x^2 + 4y^2 = 4$. With $y = 0$, $x = \pm 2$. With $x = 0$, $4y^2 = 4$, so $y = \pm 1$. It is an oval (ellipse), longer in $x$. **(b)** On the $x$-axis ($y=0$): $x^2 = c$ gives $x = 1$ and $x = 2$, a gap of 1. On the $y$-axis ($x=0$): $4y^2 = c$ gives $y = 0.5$ and $y = 1$, a gap of 0.5. The same 3-m rise costs half the horizontal distance along $y$, so the surface is **steeper in the $y$ direction**. This agrees with the tighter contours squeezed in $y$.

> [!question] 4. Spiral link (secant slopes)  
> On the bowl's slice $y = 0$, use the contours $c = 4$ and $c = 9$ to compute a secant slope as rise over run. Then check it with the shortcut $x_1 + x_2$.
>
> > [!check]- Answer & Why  
> > The contours cross at $x = 2$ and $x = 3$. Rise = $9 - 4 = 5$, run = $3 - 2 = 1$, so slope = $5$. The shortcut gives $2 + 3 = 5$. ✓ The shortcut comes from $(x_2^2 - x_1^2)/(x_2 - x_1)$ with the difference of squares and a cancelled common factor. A contour-map reading is therefore just a secant slope along a slice.

---

### Retention Anchors

- **Primitives:**
  - A two-input function assigns **one height to each floor point**.
  - Its graph is a **surface** $(x, y, f(x, y))$.
  - A **level curve** is $f(x, y) = c$, drawn flat on the input map.
  - A **slice** freezes one input and leaves an ordinary one-variable function.
- **Causal edges:**
  - Equal height steps plus small horizontal gaps give a large rise over run, which means steep.
  - Slice secant slopes explain contour spacing. For $x^2$, the slope is $x_1 + x_2$.
  - Different heights cannot share a point, so different contours never cross. Only one contour can touch itself, as in the saddle at $c = 0$.
- **Shapes to sketch from memory:**
  - Bowl $x^2 + y^2$: circular contours, tighter outward.
  - Saddle $x^2 - y^2$: crossing lines at $c = 0$, hyperbolas opening left-right for $c > 0$ and up-down for $c < 0$.
  - Plane $2x + y$: equally spaced parallel lines.
- **Refuted misconceptions:**
  - Level curves do **not** climb. Height is constant along them.
  - Closer contours do **not** mean flatter. Closer contours mean **steeper**, if height steps are equal.
- **Boundary:** pictures work for one or two inputs. The slice and level-set *algebra* works for any number of inputs.
