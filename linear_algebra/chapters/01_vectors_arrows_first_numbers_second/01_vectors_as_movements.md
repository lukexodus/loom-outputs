## Vectors as Movements

### Advance Organizer

**Where this fits.** This course runs from arrows to numbers to operations to matrices to eigen-decomposition. This unit lays the first brick: what a *vector* is, and how one arrow and one pair of numbers can describe the same thing.

**The problem it solves.** How do you describe a movement so that two people (or a computer) agree on it, no matter where each starts?

**Prerequisites, checked before we begin:**

| Needed skill | One-sentence refresher |
| --- | --- |
| Points, axes, ordered pairs (ch00.it04) | A point $(x, y)$ sits $x$ steps right of the origin (left if negative) and $y$ steps up (down if negative). |
| Unaided signed arithmetic (ch00.it12) | You can subtract signed numbers, such as $2 - 5$, without help. |

> [!question] Prerequisite Check  
> Compute $2 - 5$ and $-3 - (-7)$.

> [!check]- Answer & Why  
> $2 - 5 = -3$ and $-3 - (-7) = -3 + 7 = 4$. Subtracting a negative number turns into adding its positive. This unit's main skill is "end minus start", so if either answer felt shaky, revisit signed-number subtraction first.

**New terms, defined as we go:**

- **Displacement:** the net change from where you start to where you finish, ignoring the route taken.
- **Tail and tip:** the starting end and the arrowhead end of an arrow.

---

> [!question] Entry Prediction  
> Alex starts at home and walks 3 blocks east, then 2 blocks north. Maya starts at the library, which is a different spot, and also walks 3 blocks east, then 2 blocks north. Did Alex and Maya make the **same movement** or **different movements**? Commit to an answer before reading on.

> [!check]- Answer & Why  
> They made the **same movement**. Their starting places and ending places differ, but the instruction "3 east, 2 north" is identical. A movement is defined by how far you shift in each direction, not by where you begin. The rest of this unit makes that precise.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete scenario

Three people walk on a city grid. Each makes the same walk: **3 blocks right, 2 blocks up**.

| Walker | Start (tail) | Walk | End (tip) |
| --- | --- | --- | --- |
| Alex | $(0, 0)$ | 3 right, 2 up | $(3, 2)$ |
| Maya | $(1, 3)$ | 3 right, 2 up | $(4, 5)$ |
| Sam | $(4, 0)$ | 3 right, 2 up | $(7, 2)$ |

#### Stage 2: Representational diagram

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 280" role="img" aria-label="(svg_diagram) Three arrows with different tails, all showing 3 right and 2 up" width="380" height="280">  
 <title>(svg_diagram) Three arrows with different tails, all showing the same movement: 3 right, 2 up</title>  
 <rect x="40" y="40" width="320" height="200" fill="url(#g)" stroke="currentColor" stroke-opacity="0.15" />  
 <line x1="40" y1="240" x2="365" y2="240" stroke="currentColor" />  
 <line x1="40" y1="240" x2="40" y2="30" stroke="currentColor" />  
 <g font-size="11" fill="currentColor" text-anchor="middle" font-family="sans-serif">  
 <text x="40" y="256">0</text><text x="80" y="256">1</text><text x="120" y="256">2</text>  
 <text x="160" y="256">3</text><text x="200" y="256">4</text><text x="240" y="256">5</text>  
 <text x="280" y="256">6</text><text x="320" y="256">7</text><text x="360" y="256">8</text>  
 <text x="368" y="236" text-anchor="start">x</text>  
 <text x="46" y="28" text-anchor="start">y</text>  
 </g>  
 <g font-size="11" fill="currentColor" text-anchor="end" font-family="sans-serif">  
 <text x="30" y="204">1</text><text x="30" y="164">2</text>  
 <text x="30" y="124">3</text><text x="30" y="84">4</text><text x="30" y="44">5</text>  
 </g>  
 <g stroke="`#1f6feb`" stroke-width="2.5" marker-end="url(#ah)">  
 <line x1="40" y1="240" x2="158" y2="162" />  
 <line x1="80" y1="120" x2="198" y2="42" />  
 <line x1="200" y1="240" x2="318" y2="162" />  
 </g>  
 <g fill="`#1f6feb`">  
 <circle cx="40" cy="240" r="3" /><circle cx="80" cy="120" r="3" /><circle cx="200" cy="240" r="3" />  
 </g>  
 <g font-size="11" fill="currentColor" font-family="sans-serif">  
 <text x="108" y="214">Alex</text>  
 <text x="148" y="94">Maya</text>  
 <text x="268" y="214">Sam</text>  
 <text x="166" y="156">(3,2)</text>  
 <text x="206" y="48">(4,5)</text>  
 <text x="326" y="164">(7,2)</text>  
 <text x="48" y="116" text-anchor="start">tail (1,3)</text>  
 <text x="206" y="232">tail (4,0)</text>  
 <text x="200" y="18" text-anchor="middle">Same movement: 3 right, 2 up</text>  
 </g>  
</svg>

The three arrows sit in different places, but each is the other two slid sideways without turning.

#### Stage 3: Abstract rule

A **vector** (in this unit) is a displacement, a movement from one place to another. It is drawn as an arrow and described by two numbers called its **components**:

- **First component:** the horizontal change. Right is positive, left is negative.
- **Second component:** the vertical change. Up is positive, down is negative.

We write the components stacked in a column, so they are not confused with a point:

$$
\vec{v} = \begin{pmatrix} a \\ b \end{pmatrix}
$$

The two directions of conversion are:

```mermaid
flowchart LR
  A["Arrow: a tail point and a tip point"] -- "tip minus tail, one coordinate at a time" --> B["Components: a, b"]
  B -- "from ANY chosen tail, move a across and b up" --> C["Arrow drawn at that tail"]
```

In symbols, with tail $(x_0, y_0)$ and tip $(x_1, y_1)$:

$$
a = x_1 - x_0, \qquad b = y_1 - y_0
$$

**Vector equality (the definition):** two vectors are equal exactly when their first components match **and** their second components match.

$$
\begin{pmatrix} a \\ b \end{pmatrix} = \begin{pmatrix} c \\ d \end{pmatrix} \iff a = c \text{ and } b = d
$$

Notice that the tail is not part of the definition. Where the arrow starts is a drawing choice.

---

#### Worked Example 1: Draw an arrow from its components

**Task:** Draw $\begin{pmatrix} -2 \quad  3 \end{pmatrix}$ with its tail at $(1, 1)$.

1. **Read the first component, $-2$.** It is negative, so the movement is 2 units *left*. From $x = 1$ we land at $x = 1 + (-2) = -1$.
2. **Read the second component, $3$.** It is positive, so the movement is 3 units *up*. From $y = 1$ we land at $y = 1 + 3 = 4$.
3. **The tip is $(-1, 4)$.** Draw the arrow from $(1, 1)$ to $(-1, 4)$.
4. **Check by substitution:** tip minus tail is $(-1 - 1,\ 4 - 1) = (-2,\ 3)$. ✓

#### Worked Example 2: Recover components from an arrow

**Task:** An arrow has tail $(2, 5)$ and tip $(6, 3)$. Find its components.

1. **Horizontal change:** $6 - 2 = 4$. The arrow goes 4 right, so $a = 4$.
2. **Vertical change:** $3 - 5 = -2$. The arrow goes 2 down, so $b = -2$.
3. **Result:** $\begin{pmatrix} 4 \quad  -2 \end{pmatrix}$.
4. **Why "tip minus tail":** you always compute *where you ended minus where you started*, which is the change.
5. **Sanity check:** the tip is to the right of and below the tail, so a positive first component and a negative second component make sense. ✓

#### Faded Example 1: Recover components (negatives involved)

> [!question] Your turn, with the first step shown  
> An arrow has tail $(4, -1)$ and tip $(-2, 3)$.  
> **Step 1 (given):** The first component is tip $x$ minus tail $x$.  
> **Step 2:** Compute the first component, $-2 - 4$.  
> **Step 3:** Compute the second component, $3 - (-1)$.  
> **Step 4:** Write the vector and check that the tip is where the components say it should be.

> [!check]- Answer & Why  
> First component: $-2 - 4 = -6$ (6 units left). Second component: $3 - (-1) = 3 + 1 = 4$ (4 units up). The vector is $\begin{pmatrix} -6 \quad  4 \end{pmatrix}$.  
> Check: starting at $(4, -1)$, moving $-6$ in $x$ gives $-2$, and moving $4$ in $y$ gives $3$, which is the tip $(-2, 3)$. ✓  
> Subtracting a negative number (the $-1$) is where errors hide, which is why this example includes one.

#### Faded Example 2: Recover the tail

> [!question] Your turn, with less support  
> A vector $\begin{pmatrix} 3 \quad  -1 \end{pmatrix}$ is drawn so that its **tip** is at $(5, 2)$. Where is its tail? Hint: the vector says how far the tail was moved to reach the tip. Check your answer by substitution.

> [!check]- Answer & Why  
> Going from tail to tip, $x$ increased by 3 and $y$ changed by $-1$. Undo that from the tip: tail $x = 5 - 3 = 2$, tail $y = 2 - (-1) = 3$. The tail is $(2, 3)$.  
> Check: $(2 + 3,\ 3 + (-1)) = (5, 2)$ ✓.  
> This works because "tip minus tail equals components" can be rearranged (one equation, inverse operation) to "tail equals tip minus components".

---

### First-Principles Mechanism & Misconceptions

**Why the tail does not matter.** Each component records a *change*: how much $x$ changed and how much $y$ changed. A change is the difference of two coordinates, such as $x_1 - x_0$. If we shift both the tail and the tip right by the same amount, $x_1$ and $x_0$ both grow by that amount, so their difference does not move. The same holds vertically. So sliding an arrow without turning it cannot change its components.

**Boundary conditions.**

- **Order matters.** $\begin{pmatrix} 3 \quad  2 \end{pmatrix}$ means 3 across and 2 up, and $\begin{pmatrix} 2 \quad  3 \end{pmatrix}$ means 2 across and 3 up. They are different vectors.
- **Direction of subtraction matters.** Tail minus tip gives numbers that describe the trip *backwards*. For Example 2 it would give $\begin{pmatrix} -4 \quad  2 \end{pmatrix}$.
- **Zero is allowed.** $\begin{pmatrix} 0 \quad  0 \end{pmatrix}$ means no movement (tail and tip coincide), and $\begin{pmatrix} 0 \quad  5 \end{pmatrix}$ is a purely vertical movement.

#### Misconception 1: "The same arrow drawn from a different start is a different vector."

[Inference] Learners often think this, because the arrows sit in different places on the page.

> [!question] Predict  
> Alex's arrow runs from $(0, 0)$ to $(3, 2)$. Maya's runs from $(1, 3)$ to $(4, 5)$. Predict: are these the same vector or different vectors? Then test your prediction by computing tip minus tail for each.

> [!check]- Answer & Why  
> **Refute.** Alex: $(3 - 0,\ 2 - 0) = (3, 2)$. Maya: $(4 - 1,\ 5 - 3) = (3, 2)$. The components are identical, so by the definition of equality the vectors are **equal**.  
> **Repair.** The starting point is a choice about where to draw the arrow, not part of the vector. "Go 3 east and 2 north" is a valid instruction from any corner of the city.

#### Misconception 2: "A vector is a location rather than a movement."

[Inference] This confusion is common because points and vectors are both written with two numbers.

> [!question] Predict  
> Sam's arrow has components $\begin{pmatrix} 3 \quad  2 \end{pmatrix}$ and tip $(7, 2)$. Predict: does the vector's pair "3, 2" tell you where Sam *is*?

> [!check]- Answer & Why  
> **Refute.** Sam is at $(7, 2)$, not $(3, 2)$. The numbers 3 and 2 tell you how Sam *moved*, not where Sam ended up.  
> **Repair.** A point answers "where?" and a vector answers "how did you move?". They look alike only when the tail is the origin, because then tip minus tail is tip minus $(0, 0)$, which is just the tip's own coordinates. That is a special case caused by the starting choice, not a sign that vectors are points.

---

### Contrasting Cases

Compare each case with **Case A**, whose vector is $\begin{pmatrix} 3 \quad  2 \end{pmatrix}$.

| Case | Tail | Tip | Tip minus tail | Same vector as A? |
| --- | --- | --- | --- | --- |
| A | $(0, 0)$ | $(3, 2)$ | $(3,\ 2)$ | (reference) |
| B | $(-2, 4)$ | $(1, 6)$ | $(3,\ 2)$ | **Yes.** Different start, same changes |
| C | $(5, -1)$ | $(2, 1)$ | $(-3,\ 2)$ | **No.** The first component has the opposite sign, so this arrow goes left |
| D | $(0, 0)$ | $(2, 3)$ | $(2,\ 3)$ | **No.** The components are swapped |
| **Non-example** | the *point* $(3, 2)$ | — | — | **Not a vector at all.** It is a location, with no start, end, or movement |

**What to notice.**

- A and B look different on paper but are equal, because equality compares components only.
- C and D both start near A's tail or tip, yet they differ, because one component is wrong.
- The non-example shows that the same two numbers can name a *place* or a *movement*. Ask which one you mean.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, state (a) what the tail and tip of an arrow are, (b) how to find components from a tail and a tip, and (c) how to draw an arrow from components and a chosen tail.

> [!check]- Answer & Why  
> (a) The tail is the starting end and the tip is the arrowhead end. (b) Subtract coordinate by coordinate: first component is tip $x$ minus tail $x$, second is tip $y$ minus tail $y$. (c) From the tail, move the first component horizontally (right if positive, left if negative) and the second vertically (up if positive, down if negative); you arrive at the tip.  
> Both rules rest on one idea: components record the *change* between tail and tip.

> [!question] 2. Discrimination  
> Which of these arrows show the **same vector**? (a) tail $(0, 0)$, tip $(4, 1)$. (b) tail $(2, 2)$, tip $(6, 3)$. (c) tail $(3, 1)$, tip $(4, 5)$. (d) tail $(-1, 0)$, tip $(3, 1)$.

> [!check]- Answer & Why  
> Compute tip minus tail: (a) $(4, 1)$; (b) $(6 - 2,\ 3 - 2) = (4, 1)$; (c) $(4 - 3,\ 5 - 1) = (1, 4)$; (d) $(3 - (-1),\ 1 - 0) = (4, 1)$.  
> So **(a), (b), and (d)** are the same vector. Arrow (c) has the components in the opposite order, so it is a different vector even though it uses the same digits.

> [!question] 3. Novel transfer  
> A drone flies from $(-2, 6)$ to $(3, 2)$. (a) Find its displacement vector. (b) A second drone starts at $(0, 0)$ and makes the *same movement*. Where does it end? (c) Is the second drone's movement the same vector as the first's?

> [!check]- Answer & Why  
> (a) $(3 - (-2),\ 2 - 6) = (5, -4)$, so the vector is $\begin{pmatrix} 5 \quad  -4 \end{pmatrix}$ (5 right, 4 down).  
> (b) From $(0, 0)$: $(0 + 5,\ 0 + (-4)) = (5, -4)$.  
> (c) Yes. Same movement means same components, and starting places do not matter. Check: $(5 - 0,\ -4 - 0) = (5, -4)$ ✓.

> [!question] 4. Spiral link (Points, Axes, and Lines)  
> From earlier work, a point is written as an ordered pair measured from the origin. An arrow starts at the origin and ends at the point $(-4, 5)$. (a) What are its components? (b) Why does this match the point's coordinates, and why does it *not* mean a vector is a point?

> [!check]- Answer & Why  
> (a) Tip minus tail is $(-4 - 0,\ 5 - 0) = (-4, 5)$, so the vector is $\begin{pmatrix} -4 \quad  5 \end{pmatrix}$.  
> (b) The match happens only because the tail is $(0, 0)$, and subtracting zero changes nothing. Draw the same vector from tail $(1, 1)$ and the tip is $(-3, 6)$, a different place with the same components. The point depends on where you start. The vector does not.

---

### Retention Anchors

**Lean primitives**

- **Vector:** a displacement (a movement), drawn as an arrow.
- **Components:** two numbers, horizontal change first and vertical change second. Right and up are positive.
- **Equality:** equal components, nothing else.

**Causal edges**

- Components are *differences* of coordinates, so shifting the tail and tip together leaves them unchanged.
- Arrow to numbers: tip minus tail. Numbers to arrow: tail plus components gives the tip.
- Changing the tail changes where the arrow sits and never what it says.

**Refuted misconceptions**

- Same arrow, different start: it is the **same** vector, because components match.
- Vector as a location: **false**. A vector says *how you moved*, and a point says *where you are*. They only share numbers when the tail is the origin.
