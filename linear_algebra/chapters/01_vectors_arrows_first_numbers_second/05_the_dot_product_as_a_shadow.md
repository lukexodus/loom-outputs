## The Dot Product as a Shadow

### Advance Organizer

**Where this fits.** In this chapter you have treated a vector as an arrow. You can add arrows tip to tail, stretch them by a number, subtract them, and measure how long they are. Every one of those operations takes arrows in and gives an arrow (or a length) back.

**The problem this unit solves.** Suppose you hold two arrows and ask, "How much does one arrow point along the other?" You need a single number that is large and positive when they lean the same way, zero when they are at right angles, and negative when they lean in opposite ways. That number is the **dot product**, written $u \cdot v$.

**Quick refreshers from earlier units:**

- The *length* of a vector $v$, written $|v|$, is the distance from its tail to its tip (found with the Pythagorean theorem). It is never negative.
- On the unit circle, the *cosine* of an angle is the horizontal coordinate of the point at that angle. In a right triangle it equals adjacent side divided by hypotenuse. $\cos 60^\circ = \tfrac12$, $\cos 90^\circ = 0$, and cosine is negative for angles between $90^\circ$ and $180^\circ$.

**New terms, in plain words (three in all):**

- **Projection (shadow):** the arrow you get when light shines straight onto a line from the side and an arrow casts its shadow on that line.
- **Dot product:** one number built from two arrows using the shadow.
- **Perpendicularity test:** a quick check, using the dot product, for whether two arrows meet at a right angle.

---

> [!question] Entry Prediction  
> Draw the horizontal axis as a "ground line." Let $u$ be the arrow from the origin to the point $(-2, 3)$. A lamp shines straight down onto the ground line, so its light rays are vertical. Predict, before reading on:  
> (a) Where does the tip of $u$'s shadow land on the ground line?  
> (b) Does the shadow point right or left?  
> (c) Would you call the "overlap" between $u$ and a rightward arrow positive or negative?
>
> > [!check]- Answer & Why  
> > (a) The tip lands at $(-2, 0)$. Vertical light rays do not change the horizontal position of a point, so the tip slides straight down to the ground line.  
> > (b) The shadow points **left**, because it runs from the origin to $(-2,0)$.  
> > (c) It should be **negative**: $u$ leans against a rightward arrow, and the shadow, which is the part of $u$ that lies along the ground, points the opposite way. The rest of this unit turns that intuition into a precise number.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (a lamp and a ground line)

Imagine arrow $v$ lying along the ground, pointing right, and arrow $u$ sticking up and to the right. A lamp is directly overhead, with rays perpendicular to the ground. The tip of $u$ casts a dot of shadow on the ground. The arrow from the origin to that dot is the **shadow of $u$ on $v$** (its projection).

Two details matter:

- The shadow lands on the whole *line* through $v$, not just on the arrow $v$. Even if $v$ is short, its line extends forever in both directions. So **the direction of $v$ matters here, but its length does not.**
- The rays always hit the line at a right angle. That is why this works as a "straight-down" shadow.

#### Step 2: Representational (the picture)

In the diagram, the orange arrow is the shadow. The dashed segment is the light ray. The small square marks the right angle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 175" role="img" aria-labelledby="shadowTitle" style="max-width:100%;height:auto">  
 <title id="shadowTitle">Shadow of u on the line of v: positive, zero, and negative cases (svg_diagram)</title>  
 <g stroke="currentColor" fill="none" stroke-width="2" font-family="sans-serif">  
   
 <line x1="20" y1="120" x2="170" y2="120" marker-end="url(#arr)" />  
 <line x1="20" y1="120" x2="100" y2="52" marker-end="url(#arr)" />  
 <line x1="100" y1="52" x2="100" y2="120" stroke-dasharray="4 4" stroke-width="1.5" />  
 <path d="M92 120 V112 H100" stroke-width="1.5" />  
 <line x1="20" y1="120" x2="98" y2="120" stroke="`#d9822b`" stroke-width="5" />  
   
 <line x1="240" y1="120" x2="390" y2="120" marker-end="url(#arr)" />  
 <line x1="240" y1="120" x2="240" y2="42" marker-end="url(#arr)" />  
 <path d="M240 112 H248 V120" stroke-width="1.5" />  
 <circle cx="240" cy="120" r="4" fill="`#d9822b`" stroke="`#d9822b`" />  
   
 <line x1="500" y1="120" x2="600" y2="120" marker-end="url(#arr)" />  
 <line x1="500" y1="120" x2="415" y2="120" stroke-dasharray="2 4" stroke-width="1.5" />  
 <line x1="500" y1="120" x2="440" y2="52" marker-end="url(#arr)" />  
 <line x1="440" y1="52" x2="440" y2="120" stroke-dasharray="4 4" stroke-width="1.5" />  
 <path d="M448 120 V112 H440" stroke-width="1.5" />  
 <line x1="500" y1="120" x2="442" y2="120" stroke="`#d9822b`" stroke-width="5" />  
 </g>  
 <g fill="currentColor" font-family="sans-serif" font-size="13">  
 <text x="172" y="115">v</text><text x="86" y="46">u</text>  
 <text x="20" y="150">shadow points with v: positive</text>  
 <text x="392" y="115">v</text><text x="250" y="48">u</text>  
 <text x="226" y="150">shadow is a single point: zero</text>  
 <text x="602" y="115">v</text><text x="428" y="46">u</text>  
 <text x="420" y="150">shadow points against v: negative</text>  
 </g>  
</svg>

#### Step 3: Abstract (the rule)

Give the shadow a **signed length**:

- positive if the shadow points the same way as $v$,
- negative if it points the opposite way,
- zero if the shadow collapses to a point.

**Definition.** The dot product of $u$ with $v$ is

$$
u \cdot v = (\text{signed length of the shadow of } u \text{ on the line of } v) \times |v|.
$$

Because $|v| \ge 0$, the sign of $u\cdot v$ always comes from the shadow.

```mermaid
flowchart TD
  A["Two arrows u and v with tails together"] --> B["Drop a perpendicular from the tip of u onto the line through v"]
  B --> C["Shadow arrow: tail at origin, tip at the foot of the perpendicular"]
  C --> D{"Which way does the shadow point?"}
  D -->|"same way as v"| E["Signed length is positive"]
  D -->|"opposite way"| F["Signed length is negative"]
  D -->|"it is just a point"| G["Signed length is zero"]
  E --> H["Multiply signed length by the length of v"]
  F --> H
  G --> H
  H --> I["One single number: u dot v"]
```

---

#### Worked Example 1: shadow onto a horizontal arrow

**Problem.** Let $u = (3, 2)$ and $v = (4, 0)$. Find $u \cdot v$.

1. **Find the line of $v$.** $v$ has no vertical part, so it lies along the horizontal axis. *Why:* the shadow always lands on the line through $v$, so we need that line first.
2. **Drop the perpendicular from the tip of $u$.** The tip is $(3,2)$. Light rays are perpendicular to a horizontal line, so they are vertical, and the tip lands at $(3, 0)$. *Why:* a vertical drop keeps the horizontal position and removes the height.
3. **Read the shadow.** It is the arrow from $(0,0)$ to $(3,0)$. It points right, the same way as $v$. *Why:* the sign depends only on direction, so we compare directions.
4. **Signed length.** $+3$.
5. **Multiply by $|v|$.** $|v| = 4$, so $u \cdot v = 3 \times 4 = 12$.

**Result:** $u\cdot v = 12$, a single positive number. Sketch check: $u$ leans rightward along $v$, so positive is what we predicted.

#### Worked Example 2: a negative case

**Problem.** Let $u = (-2, 3)$ and $v = (4, 0)$. Find $u \cdot v$.

1. **Line of $v$:** the horizontal axis, as before.
2. **Drop the perpendicular** from $(-2,3)$. The foot is $(-2, 0)$.
3. **Read the shadow:** the arrow from $(0,0)$ to $(-2,0)$ points left, opposite to $v$. *Why:* the signed length records "against $v$" as a minus sign.
4. **Signed length:** $-2$.
5. **Multiply:** $u\cdot v = (-2)\times 4 = -8$.

Notice that the height $3$ of $u$ never entered the answer. Vertical rays erase it.

#### Worked Example 3: when you know an angle instead of coordinates

Sometimes a sketch gives you the angle between the arrows rather than coordinates. The right triangle formed by $u$, its shadow, and the dashed ray has hypotenuse $|u|$, and the shadow is the side next to the angle. By the right-triangle cosine from the earlier unit, the **signed shadow length is $|u|\cos(\text{that angle})$**, and past $90^\circ$ the unit circle gives a negative cosine, matching the "against $v$" picture.

**Problem.** $|u| = 6$, $|v| = 5$, and the angle between them is $60^\circ$.

1. Shadow: $6 \cos 60^\circ = 6 \times \tfrac12 = 3$. *Why:* $\cos 60^\circ = \tfrac12$ from the key angle values.
2. Multiply by $|v|$: $3 \times 5 = 15$.

**Result:** $u \cdot v = 15$. The same pair at $120^\circ$ gives shadow $6\cos 120^\circ = 6 \times (-\tfrac12) = -3$, so $u\cdot v = -15$.

---

#### Faded Example A (one step is yours)

**Problem.** $u = (-5, 2)$ and $v = (0, 3)$. Here $v$ points straight up, so its line is the vertical axis. Light rays are therefore horizontal.

Steps 1 and 2 are done: the tip $(-5,2)$ slides horizontally onto the vertical axis and lands at $(0, 2)$. The shadow is the arrow from $(0,0)$ to $(0,2)$.

> [!question] Finish it  
> What is the signed length of the shadow, what is $|v|$, and what is $u\cdot v$?
>
> > [!check]- Answer & Why  
> > The shadow points up, the same way as $v$, so its signed length is $+2$. $|v| = 3$, so $u \cdot v = 2 \times 3 = 6$. The $-5$ (how far $u$ sits to the left) vanished because horizontal light rays remove it, just as the height vanished in Example 1.

#### Faded Example B (more is yours)

**Problem.** $u = (4, -6)$ and $v = (-5, 0)$.

> [!question] Do all of it  
> (a) Which axis is the line of $v$? (b) Where does the tip of $u$ land? (c) Does the shadow point with or against $v$? (d) Compute $u\cdot v$.
>
> > [!check]- Answer & Why  
> > (a) The horizontal axis, since $v$ has no vertical part. (b) $(4, 0)$, by a vertical drop. (c) The shadow points **right**, but $v$ points **left** (it has $-5$), so it is **against** $v$: signed length $-4$. (d) $|v| = 5$, so $u\cdot v = (-4)\times 5 = -20$. The trap is judging the sign by the shadow alone. You must compare the shadow's direction with $v$'s direction.

---

### First-Principles Mechanism & Misconceptions

**Why a shadow?** A shadow keeps exactly the part of $u$ that lies along $v$'s line and throws away the part sideways to it. The dot product asks how much of $u$ is "in the direction of $v$," so a shadow gives the right answer. The sideways part carries no information about agreement with $v$.

**Why multiply by $|v|$?** The shadow depends only on $v$'s *line*. Multiplying by $|v|$ makes the result scale with $v$. If you double $v$, the shadow of $u$ is unchanged but $|v|$ doubles, so $u\cdot v$ doubles.

**Why the sign tells you the picture.** The sign comes entirely from the shadow's direction:

- shadow with $v$: $u \cdot v > 0$
- shadow a point: $u \cdot v = 0$
- shadow against $v$: $u \cdot v < 0$

#### Misconception Refutation: "The dot product is another vector"

> [!question] Predict  
> A classmate says: "Adding two vectors gives a vector, scaling gives a vector, so $u \cdot v$ must give a vector too, probably the shadow." Using $u=(3,2)$ and $v=(4,0)$ from Example 1, what would you say?
>
> > [!check]- Answer & Why  
> > **Refute:** The shadow *is* an arrow, namely $(3,0)$, but we did not report that arrow. We reported $3 \times 4 = 12$, a single number. A vector in the plane needs two components, and $12$ has no direction.  
> > **Repair:** Say it like this: the dot product takes **two arrows in and returns one number out**. The shadow is a *step* in finding it, and the final answer measures that shadow's signed length scaled by $|v|$. Arrows in, number out.

**Boundary conditions:**

- If $v$ is the zero vector, it has no direction, so there is no line to cast a shadow on. By the definition's multiplication, $u \cdot v = 0$ anyway, but this "zero" says nothing about perpendicularity.
- The perpendicularity test, stated carefully:
  - **If** $u$ and $v$ are perpendicular, **then** $u\cdot v = 0$ (the shadow is a point).
  - **Converse:** **if** $u \cdot v = 0$ for two *nonzero* arrows, **then** they are perpendicular (the only way to get zero is a zero-length shadow, and that happens only when the tip drops straight onto the origin).
  - Both directions hold, so for nonzero arrows, $u\cdot v = 0$ **if and only if** $u \perp v$.

> [!question] Check the converse's condition  
> Why does the converse need "nonzero"?
>
> > [!check]- Answer & Why  
> > If $u$ were the zero vector, then $u\cdot v = 0$ for every $v$, including ones that are not perpendicular to anything in particular. Zero arrows have no direction, so "perpendicular" is meaningless for them. Requiring both arrows to be nonzero keeps the converse true.

---

### Contrasting Cases

| Case | Picture | Shadow of $u$ on $v$'s line | $u\cdot v$ | Reading |
| --- | --- | --- | --- | --- |
| **A** $u=(3,2)$, $v=(4,0)$ | $u$ leans along $v$ | $+3$ (with $v$) | $+12$ | positive: agreeing directions |
| **B** $u=(0,5)$, $v=(4,0)$ | $u$ straight up, $v$ right | point at origin, $0$ | $0$ | perpendicular |
| **C** $u=(-2,3)$, $v=(4,0)$ | $u$ leans back | $-2$ (against $v$) | $-8$ | negative: opposing directions |
| **Non-example 1:** the shadow arrow $(3,0)$ in Case A | an arrow, two components | n/a | not a dot product | it is a *vector*; the dot product is a *number* |
| **Non-example 2:** $u+v$ for Case A, $(7,2)$ | tip-to-tail sum | n/a | not a dot product | adding arrows gives an arrow, a different operation |

**What varies and what stays fixed:** in all three genuine cases the *height* of $u$ above the line of $v$ differs (2, 5, 3) but never appears in the result. Only the signed shadow length and $|v|$ matter. The non-examples look related because they also come from $u$ and $v$, but they return vectors.

> [!question] Discriminate  
> For each, say whether it is a dot product (number) or not: (i) $12$ from Case A; (ii) the arrow $(3,0)$; (iii) $u - v$.
>
> > [!check]- Answer & Why  
> > (i) Yes, it is the dot product. (ii) No, it is the shadow, a vector. (iii) No, subtraction returns an arrow. The test is the output type: one number versus an arrow with two components.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, give the steps for finding $u\cdot v$ from a sketch, and say which step decides the sign.
>
> > [!check]- Answer & Why  
> > (1) Find the line through $v$. (2) Drop a perpendicular from the tip of $u$ onto that line, which gives the shadow arrow. (3) Give the shadow a signed length: positive if it points the same way as $v$, negative if the opposite way, zero if it is a point. (4) Multiply by $|v|$. Step 3 decides the sign, because $|v|$ is never negative.

> [!question] 2. Discrimination  
> Without computing, give the sign of $u\cdot v$ in each sketch: (a) $u$ and $v$ are $30^\circ$ apart; (b) $u$ and $v$ are $90^\circ$ apart; (c) $u$ and $v$ are $150^\circ$ apart. Then say which of these statements is false: "$u\cdot v$ is a number," "$u\cdot v=0$ for nonzero arrows means perpendicular," "$u\cdot v$ is an arrow along $v$."
>
> > [!check]- Answer & Why  
> > (a) positive, since the shadow is with $v$ ($\cos30^\circ>0$). (b) zero, since the shadow is a point. (c) negative, since $\cos150^\circ<0$ and the shadow is against $v$. The false statement is "$u\cdot v$ is an arrow along $v$": it is a number. The other two are true.

> [!question] 3. Novel transfer  
> Let $u=(5,-7)$ and $v=(0,-2)$. Find $u\cdot v$ by sketching and using shadows. Then say whether $u=(0,-9)$ is perpendicular to $w=(7,0)$.
>
> > [!check]- Answer & Why  
> > $v$ points straight down, so its line is the vertical axis and the light rays are horizontal. The tip $(5,-7)$ slides to $(0,-7)$. The shadow points down, the same way as $v$, so its signed length is $+7$. $|v|=2$, so $u\cdot v = 7\times2 = 14$. For the second part, the tip of $(0,-9)$ dropped onto the horizontal line through $w$ lands at the origin, so the shadow is a point and the dot product is $0$. Both arrows are nonzero, so they are perpendicular.

> [!question] 4. Spiral link (angles, cosine, sine)  
> $|u|=10$, $|v|=2$, and the angle between them is $150^\circ$. Find $u\cdot v$. What does the sign tell you about the sketch?
>
> > [!check]- Answer & Why  
> > The signed shadow length is $10\cos150^\circ = 10\times\left(-\tfrac{\sqrt3}{2}\right) = -5\sqrt3$. Multiplying by $|v|=2$ gives $u \cdot v = -10\sqrt3$. The negative sign says the shadow points against $v$, so $u$ leans away from $v$. That is expected for an angle past $90^\circ$, where the unit-circle cosine is negative.

---

### Retention Anchors

- **Primitives:** projection = shadow of $u$ on the line through $v$, found by a perpendicular drop; signed length = $+$, $-$, or $0$ by direction; $u\cdot v$ = (signed shadow length) $\times$ $|v|$.
- **Causal edges:**
  - the shadow throws away the sideways part, so only agreement with $v$'s direction remains;
  - $|v|\ge0$, so the shadow's direction alone fixes the sign;
  - a point-shadow means a right angle, so $u\cdot v=0$ goes with perpendicular for nonzero arrows.
- **Sign reading:** positive = leaning together, zero = perpendicular, negative = leaning apart.
- **Refuted misconception:** the dot product is **not** a vector. Two arrows go in, one number comes out; the shadow is only a step along the way.
- **Looking ahead:** the next unit derives a way to compute this number directly from the components of the two vectors, without drawing the shadow.
