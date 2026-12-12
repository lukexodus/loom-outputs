## Adding, Scaling, and Subtracting

### Advance Organizer

**Where you are:** Chapter 1 treats vectors as arrows first and numbers second. You can already draw a vector as a movement and read off its components. This unit is the first time you *combine* vectors.

**Refreshers:**

- A vector is an arrow recording a movement, and $(3,1)$ means "3 right, 1 up". Two arrows with the same components are the same vector wherever they start.
- Signed numbers: a negative number means the opposite direction, and subtracting a negative number adds, so $2-(-1)=3$.

**Problem solved:** Two movements in a row should collapse into one equivalent movement. A movement should be stretchable, shrinkable, or reversible. Two movements should be comparable by asking "what move turns one into the other?" This unit names the three operations: **tip-to-tail addition**, **scalar multiplication**, and **vector subtraction**.

Two pieces of vocabulary: the **tail** of an arrow is where it starts, and the **tip** is where it ends. A **scalar** is an ordinary number used to scale an arrow, such as $2$, $-1$, or $\tfrac12$.

> [!question] Entry Prediction  
> You walk $\mathbf{u}=(3,1)$ (3 east, 1 north), then immediately walk $\mathbf{v}=(1,2)$ (1 east, 2 north). Predict the single straight arrow from your start to your finish. What are its components, and how would you compute them without drawing?
>
> > [!check]- Answer & Why  
> > The arrow is $(4,3)$. East movements add ($3+1=4$) and north movements add ($1+2=3$), because each walk contributes its own east and north distance to the total trip. Keep this prediction in mind. The next section confirms it with a drawing.

### Concrete-to-Abstract Model

**Grounded case.** Slide the second arrow so its tail sits on the tip of the first. This is allowed because an arrow keeps its components when moved. The arrow from the very first tail to the very last tip is the combined movement.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 280 240" width="420" role="img">  
<title>(svg_diagram) Tip-to-tail: u = (3,1), then v = (1,2), gives u + v = (4,3)</title>  
<line x1="40" y1="200" x2="260" y2="200" stroke="currentColor" stroke-width="1" />  
<line x1="40" y1="200" x2="40" y2="20" stroke="currentColor" stroke-width="1" />  
<line x1="40" y1="200" x2="160" y2="160" stroke="`#2563eb`" stroke-width="2.5" marker-end="url(#ahb)" />  
<line x1="160" y1="160" x2="200" y2="80" stroke="`#16a34a`" stroke-width="2.5" marker-end="url(#ahg)" />  
<line x1="40" y1="200" x2="200" y2="80" stroke="`#dc2626`" stroke-width="2.5" stroke-dasharray="6 4" marker-end="url(#ahr)" />  
<text x="26" y="214" font-size="12" fill="currentColor">O</text>  
<text x="92" y="186" font-size="13" fill="`#2563eb`">u</text>  
<text x="186" y="128" font-size="13" fill="`#16a34a`">v</text>  
<text x="96" y="122" font-size="13" fill="`#dc2626`">u + v</text>  
<text x="166" y="178" font-size="11" fill="currentColor">(3,1)</text>  
<text x="206" y="76" font-size="11" fill="currentColor">(4,3)</text>  
</svg>

The solid arrows are the two walks, with $\mathbf{v}$ moved to start at the tip of $\mathbf{u}$. The dashed arrow is the shortcut, and it ends at $(4,3)$, matching your prediction.

**Invariant for addition.** Place the tail of $\mathbf{v}$ on the tip of $\mathbf{u}$, and $\mathbf{u}+\mathbf{v}$ is the arrow from the tail of $\mathbf{u}$ to the tip of $\mathbf{v}$. The components confirm it:

$$
(3,1)+(1,2)=(3+1,\;1+2)=(4,3).
$$

**Scalar multiplication.** Multiplying by a scalar $c$ stretches or shrinks the arrow. Each component is multiplied by $c$. With $\mathbf{u}=(3,1)$:

| Scalar $c$ | Picture | $c\,\mathbf{u}$ |
| --- | --- | --- |
| $2$ | same direction, twice as long | $(6,2)$ |
| $\tfrac12$ | same direction, half as long | $(\tfrac32,\tfrac12)$ |
| $-1$ | reversed, same size | $(-3,-1)$ |
| $-2$ | reversed, twice as long | $(-6,-2)$ |

A positive scalar keeps the direction. A negative scalar flips it, just as a negative number flips the side of zero you land on.

**Subtraction.** Define $\mathbf{u}-\mathbf{v}$ as $\mathbf{u}+(-1)\mathbf{v}$: reverse $\mathbf{v}$, then add. Subtraction is built from the other two operations.

```mermaid
flowchart LR
  v["v"] -->|"scale by -1"| nv["-v"]
  u["u"] --> add(("add tip-to-tail"))
  nv --> add
  add --> r["u - v"]
```

Placing $\mathbf{u}$ and $\mathbf{v}$ at the same starting point, $\mathbf{u}-\mathbf{v}$ is the arrow from the **tip of $\mathbf{v}$ to the tip of $\mathbf{u}$**. It answers: "what move takes me from $\mathbf{v}$'s endpoint to $\mathbf{u}$'s endpoint?"

### Worked → Faded Practice + Misconception Repair

**Worked example.** Let $\mathbf{u}=(3,1)$ and $\mathbf{v}=(1,2)$. Find $\mathbf{u}-\mathbf{v}$.

1. **Sketch first.** From the same start, the tip of $\mathbf{v}$ is at $(1,2)$ and the tip of $\mathbf{u}$ is at $(3,1)$. Going from $(1,2)$ to $(3,1)$ means 2 right and 1 down.
2. **Confirm with components.** $(3-1,\;1-2)=(2,-1)$. This matches the sketch: 2 right, 1 down.
3. **Self-check by adding back.** $\mathbf{v}+(\mathbf{u}-\mathbf{v})=(1,2)+(2,-1)=(3,1)=\mathbf{u}$. Walking to $\mathbf{v}$'s tip and then taking the difference arrow lands on $\mathbf{u}$'s tip.

**Faded step.** Let $\mathbf{u}=(1,2)$ and $\mathbf{v}=(4,-1)$. Find $\mathbf{u}-\mathbf{v}$.

> [!question] Your turn  
> (a) Sketch both arrows from the same start. Which tip is the difference arrow's tail, and which is its head? From $(4,-1)$ to $(1,2)$, how far horizontally and vertically? (b) Compute with components, and take care with the second component. (c) Check by adding $\mathbf{v}$ back.
>
> > [!check]- Answer & Why  
> > (a) The tail is $\mathbf{v}$'s tip $(4,-1)$ and the head is $\mathbf{u}$'s tip $(1,2)$. The move is 3 left and 3 up. (b) $(1-4,\;2-(-1))=(-3,\,3)$. The second component is $2-(-1)=2+1=3$, because subtracting a negative adds. This agrees with the sketch. (c) $(4,-1)+(-3,3)=(1,2)=\mathbf{u}$ ✓. The sketch and the arithmetic must agree, so a mismatch signals an arithmetic or sign slip.

**Misconception to refute:** *"The length of $\mathbf{u}+\mathbf{v}$ is the sum of the two lengths."*

Test it with $\mathbf{u}=(3,0)$ and $\mathbf{v}=(0,4)$. The arrows are 3 and 4 units long, so the sum of lengths is $7$. But $\mathbf{u}+\mathbf{v}=(3,4)$, and by the Pythagorean theorem its length is $\sqrt{3^2+4^2}=5$. The tip-to-tail path takes a detour, east then north, and the sum arrow is the straight shortcut across it. Lengths add only when the arrows point the same way: $(3,0)+(2,0)=(5,0)$, and $3+2=5$. When they point in different directions, the shortcut is shorter than the detour.

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> **Part 1 (causal).** Explain in two or three sentences why $\mathbf{u}-\mathbf{v}$ is the arrow from the tip of $\mathbf{v}$ to the tip of $\mathbf{u}$. Use the definition $\mathbf{u}-\mathbf{v}=\mathbf{u}+(-1)\mathbf{v}$ or the add-back check.
>
> **Part 2 (transfer).** A drone flies $\mathbf{a}=(-2,3)$ km, then $\mathbf{b}=(4,1)$ km. (i) Find its net displacement from the start. (ii) Find the single move that returns it to the start. (iii) A colleague says the drone is "$\sqrt{13}+\sqrt{17}\approx 7.73$ km from the start." Decide whether that is right, using $\sqrt{20}\approx 4.47$.
>
> > [!check]- Answer & Why  
> > **Part 1.** The difference arrow is the one move that, added to $\mathbf{v}$, gives $\mathbf{u}$: $\mathbf{v}+(\mathbf{u}-\mathbf{v})=\mathbf{u}$. Starting at $\mathbf{v}$'s tip and taking that move must land at $\mathbf{u}$'s tip, so the arrow runs from tip of $\mathbf{v}$ to tip of $\mathbf{u}$.
> >
> > **Part 2.** (i) $\mathbf{a}+\mathbf{b}=(-2+4,\;3+1)=(2,4)$. (ii) The return move reverses this: $(-1)(2,4)=(-2,-4)$. Check: $(2,4)+(-2,-4)=(0,0)$, meaning no net movement. (iii) The colleague is wrong. $\sqrt{13}+\sqrt{17}$ is the total distance *flown*, the detour. The drone's straight-line distance from the start is the length of $(2,4)$, which is $\sqrt{2^2+4^2}=\sqrt{20}\approx 4.47$ km. The two flights point in different directions, so their lengths do not add.

### Retention Anchors

**Core primitives**

- Tip-to-tail sum: place $\mathbf{v}$'s tail on $\mathbf{u}$'s tip, and $\mathbf{u}+\mathbf{v}$ runs from $\mathbf{u}$'s tail to $\mathbf{v}$'s tip. Components: $(u_1+v_1,\;u_2+v_2)$.
- Scalar multiple: $c\,\mathbf{u}$ scales every component by $c$. The sign of $c$ sets the direction and the size of $c$ sets the stretch.
- Difference: $\mathbf{u}-\mathbf{v}=\mathbf{u}+(-1)\mathbf{v}$, which is the arrow from tip of $\mathbf{v}$ to tip of $\mathbf{u}$ when both start together.

**Causal edges**

- Moving an arrow without changing its components does not change the vector, which is why tip-to-tail placement is legal.
- Negative scalar → reversal. Subtraction → reversal followed by addition.
- Difference arrow + $\mathbf{v}$ = $\mathbf{u}$, which gives you a built-in check for every subtraction.

**Boundary conditions**

- The length of $\mathbf{u}+\mathbf{v}$ equals the sum of the lengths only when the arrows point the same way. Otherwise the sum arrow is the shortcut across the detour.
- Sign slips happen when a component of $\mathbf{v}$ is negative: $2-(-1)=3$, not $1$.
- Always sketch first, compute second, and check that the two agree.
