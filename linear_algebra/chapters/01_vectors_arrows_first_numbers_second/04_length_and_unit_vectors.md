## Length and Unit Vectors

### Advance Organizer

**Goal.** By the end of this unit you will be able to do three things by hand: compute the *length* of a vector, rescale any nonzero vector so that its length is exactly 1, and predict how multiplying a vector by a number $c$ changes its length.

**What you already have.**

- From *Adding, Scaling, and Subtracting*: a vector is a displacement arrow with components, and scaling by $c$ multiplies every component by $c$.
- From *Area, Square Roots, and Pythagoras*: in a right triangle with legs $a$ and $b$, the hypotenuse $h$ satisfies $h^2 = a^2 + b^2$, so $h = \sqrt{a^2 + b^2}$.

**When this procedure applies.** Any time you need to know "how long is this arrow?" or "give me an arrow pointing the same way but of length exactly 1."

**New words, defined now.**

- **Length (also called norm)**: how far the arrow reaches from tail to tip. For a vector $\vec v$, we write it $\|\vec v\|$.
- **Unit vector**: a vector whose length is exactly 1.
- **Normalization**: the procedure of turning a nonzero vector into a unit vector pointing the same way.

---

> [!question] Entry Prediction  
> The vector $\vec v = (3, 4)$ points 3 units right and 4 units up. Someone suggests its length is $3 + 4 = 7$ because "you walk 3 then 4." Before reading on, decide: is the arrow's length 7, more than 7, or less than 7? Then guess: if you scale $\vec v$ by $-2$, what happens to the length?

> [!check]- Answer & Why  
> The length is **less than 7**. Walking 3 right then 4 up is a two-leg trip, but the arrow itself is the shortcut straight across. A straight line is shorter than a detour, so the arrow's length is below $3 + 4 = 7$. (The true value is 5, as you will compute below.)
>
> For scaling by $-2$: the length becomes **double**, not negative. The minus sign flips the arrow's direction, but a length measures how far something reaches, which can never be negative. The arrow now points the opposite way and is twice as long.

---

### Conceptual Why + Worked Example

#### Why the length formula works

Take a vector $\vec v = (a, b)$. Drawn from the origin, its tail sits at $(0,0)$ and its tip at $(a, b)$. Now draw a horizontal segment from the tail to $(a, 0)$, then a vertical segment up to the tip. Those two segments meet at a right angle, so the arrow is the hypotenuse of a right triangle whose legs have lengths $|a|$ and $|b|$.

(svg_diagram) Right triangle for the length of $(3,4)$:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 240" role="img" aria-label="(svg_diagram) Vector (3,4) as hypotenuse of a right triangle with legs 3 and 4">  
 <line x1="30" y1="200" x2="300" y2="200" stroke="currentColor" stroke-width="1" />  
 <line x1="30" y1="200" x2="30" y2="20" stroke="currentColor" stroke-width="1" />  
 <line x1="30" y1="200" x2="210" y2="200" stroke="currentColor" stroke-width="3" />  
 <line x1="210" y1="200" x2="210" y2="80" stroke="currentColor" stroke-width="3" />  
 <line x1="30" y1="200" x2="210" y2="80" stroke="currentColor" stroke-width="3" stroke-dasharray="6 4" />  
 <polyline points="196,200 196,186 210,186" fill="none" stroke="currentColor" stroke-width="1" />  
 <text x="108" y="220" font-size="14" fill="currentColor">leg = 3</text>  
 <text x="218" y="145" font-size="14" fill="currentColor">leg = 4</text>  
 <text x="80" y="125" font-size="14" fill="currentColor">length = ?</text>  
 <text x="14" y="214" font-size="12" fill="currentColor">O</text>  
 <text x="214" y="74" font-size="12" fill="currentColor">(3, 4)</text>  
</svg>

By the Pythagorean theorem, the hypotenuse squared equals the sum of the legs squared. Squaring also erases signs (because $(-3)^2 = 3^2$), so we can drop the absolute values:

$$
\|\vec v\| = \sqrt{a^2 + b^2}
$$

#### The three-step procedure

1. **Square** each component.
2. **Add** the squares.
3. **Take the square root** of the sum (the positive root, since a length is not negative).

#### Worked Example 1: compute a length

Find $\|\vec v\|$ for $\vec v = (3, 4)$.

| Step | Work | Why |
| --- | --- | --- |
| Square each component | $3^2 = 9$, $4^2 = 16$ | These are the squared leg lengths of the right triangle. |
| Add | $9 + 16 = 25$ | This is the hypotenuse squared, $h^2$. |
| Square root | $\sqrt{25} = 5$ | Undoes the squaring to recover $h$ itself. |

So $\|\vec v\| = 5$. Check against the entry prediction: $5 < 7$, as the shortcut argument said.

#### Why scaling by $c$ multiplies length by $|c|$

Scale $\vec v = (a, b)$ by $c$ to get $c\vec v = (ca, cb)$. Using the formula:

$$
\|c\vec v\| = \sqrt{(ca)^2 + (cb)^2} = \sqrt{c^2a^2 + c^2b^2} = \sqrt{c^2(a^2 + b^2)} = \sqrt{c^2}\,\sqrt{a^2+b^2} = |c|\,\|\vec v\|
$$

The key step is factoring $c^2$ out of the sum (the distributive property in reverse). The step $\sqrt{c^2} = |c|$ is where the sign disappears: the square root always returns the non-negative value, so $\sqrt{(-2)^2} = \sqrt{4} = 2$, not $-2$. This is exactly why scaling by $-2$ cannot produce a negative length.

> **Rule:** $\|c\vec v\| = |c|\,\|\vec v\|$.

#### Worked Example 2: scaling by a negative number

Let $\vec v = (3, 4)$ and compute the length of $-2\vec v$.

1. Scale: $-2\vec v = (-6, -8)$. *Each component is multiplied by $-2$.*
2. Square: $(-6)^2 = 36$, $(-8)^2 = 64$. *Squaring turns both negatives positive.*
3. Add: $36 + 64 = 100$.
4. Root: $\sqrt{100} = 10$.

So $\|-2\vec v\| = 10 = |-2| \cdot 5$. The arrow reversed direction and doubled in length; the length is positive.

#### Normalization: building a unit vector

We want an arrow with the *same direction* as $\vec v$ but length 1. Scaling by a positive number keeps the direction, and scaling by $c$ multiplies length by $|c|$. So choose $c$ to make the new length 1:

$$
|c|\,\|\vec v\| = 1 \quad\Longrightarrow\quad c = \frac{1}{\|\vec v\|} \quad(\text{positive, so direction is kept})
$$

This requires $\|\vec v\| \neq 0$, because we cannot divide by zero. The **normalized vector** is

$$
\hat v = \frac{1}{\|\vec v\|}\,\vec v
$$

(The small "hat" on $\hat v$ is the usual way to mark a unit vector.)

#### Worked Example 3: normalize $(3, 4)$

1. Length: $\|\vec v\| = 5$ (from Example 1).
2. Scale factor: $c = \frac{1}{5}$. *Positive, so the direction is unchanged.*
3. Scale each component: $\hat v = \left(\frac{3}{5}, \frac{4}{5}\right)$.
4. **Check by substitution** (always do this): $\left(\frac35\right)^2 + \left(\frac45\right)^2 = \frac{9}{25} + \frac{16}{25} = \frac{25}{25} = 1$, and $\sqrt{1} = 1$. ✓

---

### Faded Example

Normalize $\vec w = (5, -12)$. Parts of the solution are blank; fill them in before opening the answer.

1. Square each component: $5^2 = 25$ and $(-12)^2 = \;\_\_\_\_$.
2. Add: $25 + ____ = ____$.
3. Root: $\|\vec w\| = \sqrt{\_\_\_\_} = \_\_\_\_$.
4. Scale factor: $c = \_\_\_\_$.
5. Normalized vector: $\hat w = (\_\_\_\_,\ \_\_\_\_)$.
6. Check: the squares of the new components should add to $\_\_\_\_$.

> [!question] Fill in the blanks  
> Complete all six steps, then open the answer to compare.

> [!check]- Answer & Why
>
> 1. $(-12)^2 = 144$. *The negative sign vanishes when squaring, so the downward direction does not shrink the length.*
> 2. $25 + 144 = 169$.
> 3. $\|\vec w\| = \sqrt{169} = 13$.
> 4. $c = \frac{1}{13}$.
> 5. $\hat w = \left(\frac{5}{13}, -\frac{12}{13}\right)$. *The second component stays negative: the scale factor is positive, so the arrow still points down and to the right.*
> 6. $\frac{25}{169} + \frac{144}{169} = \frac{169}{169} = 1$ ✓.
>
> The most common slip is dropping the minus sign on the second component of $\hat w$. Normalizing never changes direction, so signs of components must be preserved.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| $\vec v = (0, 0)$ | $\|\vec v\| = 0$, so $\frac{1}{\|\vec v\|}$ means dividing by zero. The zero vector has no direction to preserve. | Normalization is **undefined**. Say so and stop. |
| Forgetting the root | You get $\|\vec v\|^2$ (25 instead of 5), and $\frac{1}{25}\vec v$ has length $\frac15$, not 1. | Always take the root; verify with the check step. |
| $\sqrt{a^2+b^2} = a + b$ | False in general. Example: $\sqrt{9+16} = 5 \neq 7$. Square roots do not distribute over sums. | Add the squares *first*, then take one root. |
| Scaling by negative $c$ and expecting negative length | Length is never negative. The $-$ flips direction only. | Use $\|c\vec v\| = |c|\,\|\vec v\|$. |
| Normalizing with a negative factor | $-\frac{1}{5}(3,4)$ has length 1 but points the *opposite* way. | Use the **positive** factor $\frac{1}{\|\vec v\|}$ to keep direction. |

(svg_diagram) Decision flow for normalization:

```mermaid
flowchart TD
    A["Given vector v"] --> B["Compute length: square, add, root"]
    B --> C{"Is length 0?"}
    C -- "Yes" --> D["Zero vector: cannot normalize"]
    C -- "No" --> E["Multiply v by 1 / length"]
    E --> F["Check: squares of new components add to 1"]
```

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A (unassisted)  
> Let $\vec u = (-8, 6)$.
>
> 1. Find $\|\vec u\|$.
> 2. Find the unit vector $\hat u$ pointing the same way as $\vec u$, and verify it has length 1.
> 3. Without recomputing from components, state $\|{-3}\vec u\|$.

> [!check]- Answer & Why
>
> 1. $(-8)^2 + 6^2 = 64 + 36 = 100$, so $\|\vec u\| = 10$.
> 2. $c = \frac{1}{10}$, so $\hat u = \left(-\frac{8}{10}, \frac{6}{10}\right) = \left(-\frac45, \frac35\right)$. Check: $\frac{16}{25} + \frac{9}{25} = 1$ ✓.
> 3. $\|{-3}\vec u\| = |{-3}|\cdot 10 = 30$. The arrow flips direction and triples in length; the length is positive.
>
> Why: parts 1 and 2 apply the three-step length procedure and the positive scale factor; part 3 uses the rule $\|c\vec v\| = |c|\,\|\vec v\|$ directly, which is faster than recomputing.

> [!question] Problem B (transfer)  
> A vector $\vec p$ has length 7 and points in some direction. You scale it to get $\vec q = -\frac{3}{7}\vec p$.
>
> 1. What is $\|\vec q\|$?
> 2. Is $\vec q$ a unit vector? If not, what single number should you multiply $\vec q$ by (keeping its direction) to make it one?
>
> You are not given the components of $\vec p$.

> [!check]- Answer & Why
>
> 1. $\|\vec q\| = \left|-\frac37\right|\cdot 7 = \frac37 \cdot 7 = 3$.
> 2. No, since $3 \neq 1$. Multiply by $\frac{1}{3}$ (positive, to keep direction): the result has length $\frac13\cdot 3 = 1$.
>
> Why: the scaling rule needs only the length of $\vec p$, not its components. This is the power of the rule: you can reason about lengths without ever writing a coordinate. The positive factor $\frac13$ preserves the direction that $\vec q$ already has (opposite to $\vec p$).

---

### Retention Anchors

**Decision triggers**

- "How long is this arrow?" → square each component, add, take the root.
- "Make it length 1 / same direction" → divide by the length (multiply by the *positive* $\frac{1}{\|\vec v\|}$).
- "What does scaling by $c$ do to length?" → multiply the length by $|c|$.

**Invariants**

- Length is never negative, and it equals 0 only for the zero vector.
- Normalizing keeps direction and signs of components; only the size changes.
- A correct unit vector always passes the check: squared components sum to 1.

**Common error traps**

- Adding components instead of squares ($3+4$ instead of $\sqrt{9+16}$).
- Stopping before the square root.
- Letting a negative scale factor leak into "length" (it flips direction, not length).
- Trying to normalize the zero vector.

**Spiral links.** The length formula is the Pythagorean theorem from *Area, Square Roots, and Pythagoras* wearing a vector costume, and the absolute value $|c|$ in the scaling rule is the same absolute value from *Signed Numbers and Fractions*: it keeps the size and discards the sign. Next unit, you will see how length and direction combine in the dot product.
