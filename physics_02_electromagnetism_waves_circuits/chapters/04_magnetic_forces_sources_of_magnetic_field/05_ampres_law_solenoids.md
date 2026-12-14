## Ampère's Law & Solenoids

### Advance Organizer

**Goal.** Find the magnetic field $B$ of a long wire or a long coil using one line of algebra, and recognise when that shortcut is not available.

A **solenoid** is a wire wound into a long coil, like the spring in a pen. It is the anchor for this unit. Adding up the Biot–Savart contribution of every piece of every turn takes real work. Ampère's law gets the field of an ideal solenoid from one rectangle.

**What we need first, and why**

| Prerequisite | One-sentence refresher | Why we need it |
| --- | --- | --- |
| Path sums | Add up $\vec F\cdot\Delta\vec l$ over small steps along a path. | We will do the same sum with $\vec B$, around a closed path. |
| Symmetry shortcuts | Choose a shape on which the field is constant or contributes nothing. | This is what turns a sum into simple multiplication. |
| Biot–Savart | Steady currents make magnetic fields; a long straight wire gives $B=\mu_0 I/(2\pi r)$, circling the wire. | This is our first test case. |

Here $\mu_0 = 4\pi\times10^{-7}\ \text{T·m/A}$ is the magnetic constant, $I$ is current, and $r$ is distance from the wire. A **steady** current is one that does not change with time and does not pile up charge anywhere.

> [!question] Readiness check  
> You take a 0.10 m step where $B = 2\ \text{T}$. Find $\vec B\cdot\Delta\vec l$ if the step is (a) along $\vec B$, (b) at right angles to it, (c) against it.

> [!check]- Answer & Why  
> (a) $+0.20$ T·m, (b) $0$, (c) $-0.20$ T·m. The dot product keeps only the part of $\vec B$ that lies along your step.

---

> [!question] Entry Prediction  
> A closed loop drawn in the air surrounds a wire carrying 5 A. A second wire carrying 8 A runs just **outside** the loop.
>
> 1. Does the 8 A wire change $\vec B$ at points on the loop?
> 2. Does it change the total of $\vec B\cdot\Delta\vec l$ once all the way around?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **Yes.** Every current contributes to the field at every point.
> 2. **No.** Its contributions are positive on some parts of the loop and negative on others, and they cancel exactly over a full trip.
>
> "No effect on the total" and "no effect on the field" are different statements. The next section shows the cancellation happening.

---

### Conceptual Why + Worked Example

#### Step 1: Walk around a wire

Take a long wire carrying 10 A. Walk a circle around it, going the same way the field points.

| Radius $r$ | $B=\mu_0I/(2\pi r)$ | Path length $2\pi r$ | $B\times$ length |
| --- | --- | --- | --- |
| 0.02 m | $1.0\times10^{-4}$ T | 0.126 m | $1.26\times10^{-5}$ T·m |
| 0.10 m | $2.0\times10^{-5}$ T | 0.628 m | $1.26\times10^{-5}$ T·m |

The field weakens as $1/r$ while the path grows as $r$, so the product stays fixed. It equals $\mu_0 I$.

**New term: circulation.** A **closed loop** is a path that ends where it started. The circulation of $\vec B$ is the path sum around such a loop:

$$
\oint \vec B\cdot d\vec l
$$

The symbol $\oint$ means "add up over one complete trip", and $d\vec l$ is a tiny step along the path.

Circulation uses the same arithmetic as work, but it is **not** work. $\vec B$ is not a force, and the magnetic force on a moving point charge does no work.

#### Step 2: A loop that leaves the wire outside

Now walk a loop made of two arcs and two straight radial pieces, with the wire outside it.

<svg viewBox="0 0 360 230" width="100%" style="max-width:420px" role="img" aria-label="Loop that does not surround the wire (svg_diagram)" fill="none" stroke="currentColor">  
<title>Loop that does not surround the wire (svg_diagram)</title>  
<circle cx="60" cy="200" r="9" />  
<circle cx="60" cy="200" r="2.5" fill="currentColor" />  
<path d="M154,165.8 L229.1,138.4 A180,180 0 0 0 121.6,30.9 L94.2,106 A100,100 0 0 1 154,165.8 Z" stroke-width="2" />  
<g stroke="none" fill="currentColor" font-size="13">  
<text x="30" y="225">wire (current out of page)</text>  
<text x="205" y="65">outer arc: counts +</text>  
<text x="10" y="100">inner arc:</text>  
<text x="10" y="116">counts −</text>  
<text x="195" y="172">radial sides: 0</text>  
</g>  
</svg>

Let both arcs span the same angle $\theta$ (in radians), so each has length $r\theta$.

- **Outer arc**, walked along $\vec B$: $+\dfrac{\mu_0I}{2\pi r_2}\,r_2\theta = +\dfrac{\mu_0 I\theta}{2\pi}$
- **Inner arc**, walked against $\vec B$: $-\dfrac{\mu_0 I\theta}{2\pi}$
- **Radial sides:** $\vec B$ is at right angles to the step, so each gives $0$.

The total is **zero**, although $B$ is nonzero everywhere on the loop. If the loop surrounds the wire instead, the angles add to a full $2\pi$ and the total is $\mu_0 I$. The radius drops out both times.

#### Step 3: The law, with signs

**Ampère's law** (for steady currents):

$$
\oint \vec B\cdot d\vec l=\mu_0 I_{\text{enc}}
$$

We have checked it for one straight wire and special loops. The general law, for any closed loop and any steady currents, is an established result that we will use without proving it here.

**New term: signed enclosed current, $I_{\text{enc}}$.** Imagine a soap film stretched across your loop. Count each current that pierces the film, with a sign.

- Curl your right-hand fingers the way you walk the loop.
- Current piercing the film along your thumb counts $+$.
- Current piercing the other way counts $-$.
- A wire that pierces 4 times counts 4 times.

This parallels Gauss's law:

|  | Gauss (electric) | Ampère (magnetic) |
| --- | --- | --- |
| What you draw | closed surface | closed loop |
| What you add | $\vec E\cdot d\vec A$ | $\vec B\cdot d\vec l$ |
| What fixes the total | enclosed charge, $Q_{\text{enc}}/\varepsilon_0$ | enclosed current, $\mu_0I_{\text{enc}}$ |
| Outside sources | affect $\vec E$, not the total | affect $\vec B$, not the total |

For fields from charges at rest, the path sum of $\vec E$ around a closed loop is zero. The circulation of $\vec B$ need not be zero.

**Run it yourself.** This script adds up $\vec B\cdot\Delta\vec l$ around square loops.

```python
import math

mu0 = 4 * math.pi * 1e-7
wires = [(0.0, 0.0, 10.0)]   # (x, y, current); + is out of page

def field(x, y):
    Bx = By = 0.0
    for wx, wy, I in wires:
        dx, dy = x - wx, y - wy
        k = mu0 * I / (2 * math.pi * (dx*dx + dy*dy))
        Bx += -k * dy
        By += k * dx
    return Bx, By

def circulation(cx, cy, half, N=2000):
    corners = [(cx-half, cy-half), (cx+half, cy-half),
               (cx+half, cy+half), (cx-half, cy+half)]  # counterclockwise
    total = 0.0
    for i in range(4):
        x0, y0 = corners[i]
        x1, y1 = corners[(i+1) % 4]
        dx, dy = (x1-x0)/N, (y1-y0)/N
        for j in range(N):
            Bx, By = field(x0 + (j+0.5)*dx, y0 + (j+0.5)*dy)
            total += Bx*dx + By*dy
    return total

print("mu0 * I     ", mu0 * 10.0)
print("centred     ", circulation(0.00, 0.00, 0.10))
print("off-centre  ", circulation(0.05, 0.03, 0.10))
print("wire outside", circulation(0.30, 0.00, 0.10))
```

Ampère's law predicts that the first three lines agree and the last is essentially zero. Then add a second wire, `(0.25, 0.0, 8.0)`, and predict all the loop totals before running it.

> [!question] Checkpoint  
> A loop walked counterclockwise encloses 4 A out of the page and 9 A into the page. A 20 A wire lies outside. Find the circulation. What changes if you walk clockwise?

> [!check]- Answer & Why  
> $I_{\text{enc}}=4-9=-5$ A, so the circulation is $\mu_0(-5)=-6.28\times10^{-6}$ T·m. The 20 A wire does not pierce the film, so it does not enter the total. Walking clockwise reverses every step $d\vec l$, so the answer becomes $+6.28\times10^{-6}$ T·m.

#### Step 4: Choosing a useful loop

The law gives a **total**. To get $B$ itself, you need to pull $B$ out of the sum.

**New term: symmetric Amperian loop.** This is an imaginary loop chosen so that each piece does one of three things:

1. Runs along $\vec B$, where $B$ has one constant size.
2. Runs at right angles to $\vec B$.
3. Runs where $B=0$.

Then the left side becomes $B\times(\text{useful length})$. You must know this pattern from symmetry **before** using the law.

```mermaid
flowchart TD
    A{"Are the currents steady?"} -- "No" --> X["Stop: this form of the law fails"]
    A -- "Yes" --> B{"Does symmetry fix the direction of B and where its size is constant?"}
    B -- "No" --> Y["Use Biot-Savart or a numerical sum"]
    B -- "Yes" --> C["Choose a loop: along B, across B, or where B is zero"]
    C --> D["Count signed current through the loop"]
    D --> E["Solve: B x useful length = mu0 x enclosed current"]
```

#### Worked Example: the long solenoid

**Problem.** A solenoid has 600 turns over 0.30 m, radius 2.0 cm, and carries 2.0 A. Find $B$ near its middle.

**Model.** We treat it as an **ideal** solenoid: infinitely long, tightly wound, equivalent to a stack of circular loops. Let $n$ be the number of turns per metre.

<svg viewBox="0 0 520 260" width="100%" style="max-width:560px" role="img" aria-label="Solenoid cut lengthwise with rectangular Amperian loop (svg_diagram)" fill="none" stroke="currentColor">  
<title>Solenoid cut lengthwise with rectangular Amperian loop (svg_diagram)</title>  
<g>  
<circle cx="60" cy="80" r="9" /><circle cx="100" cy="80" r="9" /><circle cx="140" cy="80" r="9" /><circle cx="180" cy="80" r="9" /><circle cx="220" cy="80" r="9" /><circle cx="260" cy="80" r="9" /><circle cx="300" cy="80" r="9" /><circle cx="340" cy="80" r="9" /><circle cx="380" cy="80" r="9" /><circle cx="420" cy="80" r="9" /><circle cx="460" cy="80" r="9" />  
<circle cx="60" cy="200" r="9" /><circle cx="100" cy="200" r="9" /><circle cx="140" cy="200" r="9" /><circle cx="180" cy="200" r="9" /><circle cx="220" cy="200" r="9" /><circle cx="260" cy="200" r="9" /><circle cx="300" cy="200" r="9" /><circle cx="340" cy="200" r="9" /><circle cx="380" cy="200" r="9" /><circle cx="420" cy="200" r="9" /><circle cx="460" cy="200" r="9" />  
</g>  
<path stroke-width="4" stroke-linecap="round" d="M60,80h0 M100,80h0 M140,80h0 M180,80h0 M220,80h0 M260,80h0 M300,80h0 M340,80h0 M380,80h0 M420,80h0 M460,80h0" />  
<path d="M55,195l10,10m0,-10l-10,10 M95,195l10,10m0,-10l-10,10 M135,195l10,10m0,-10l-10,10 M175,195l10,10m0,-10l-10,10 M215,195l10,10m0,-10l-10,10 M255,195l10,10m0,-10l-10,10 M295,195l10,10m0,-10l-10,10 M335,195l10,10m0,-10l-10,10 M375,195l10,10m0,-10l-10,10 M415,195l10,10m0,-10l-10,10 M455,195l10,10m0,-10l-10,10" />  
<rect x="200" y="45" width="160" height="80" stroke-width="2" stroke-dasharray="7 4" />  
<g fill="currentColor" stroke="none">  
<polygon points="288,125 274,119 274,131" />  
<polygon points="272,45 286,39 286,51" />  
<polygon points="300,160 284,153 284,167" />  
<text x="150" y="165" font-size="14">B inside</text>  
<text x="270" y="35" font-size="13">outside: B = 0</text>  
<text x="272" y="117" font-size="13">length ℓ</text>  
<text x="60" y="235" font-size="13">top dots: current out of page; bottom crosses: into page</text>  
</g>  
<path d="M230,160H290" stroke-width="2" />  
</svg>

**1. Direction: only along the axis.**

- *No outward (radial) part.* Turn the solenoid end over end. An outward field would still point outward. But the turned solenoid is the original with its current reversed, which must reverse the field. Only zero satisfies both.
- *No part circling the axis.* A circle centred on the axis has no net current through it in the stacked-loop model, so its circulation is zero.

**2. Inside is uniform.** Draw a rectangle entirely inside. It encloses no current. The end sides give zero, so the two long sides must cancel. $B$ is therefore the same at both distances from the axis.

**3. Outside is zero.** The same rectangle argument shows that $B$ outside is the same at every distance. The field must die away very far from the coil, so that constant is zero.

**4. Straddle the winding.** Use the dashed rectangle, walked counterclockwise.

| Side | Contribution | Reason |
| --- | --- | --- |
| Inside, length $\ell$ | $B\ell$ | along $\vec B$ |
| Two ends | $0$ | at right angles to $\vec B$, or $B=0$ |
| Outside, length $\ell$ | $0$ | $B=0$ |

The rectangle encloses $n\ell$ turns, each carrying $I$ in the positive direction:

$$
B\ell=\mu_0(n\ell)I\quad\Rightarrow\quad \boxed{B=\mu_0 nI}
$$

**New result: the solenoid field.** It does not depend on the radius, or on position inside, within the ideal model. The loop length $\ell$ cancels, as it should for an imaginary loop.

**5. Numbers.** $n = 600/0.30 = 2000\ \text{m}^{-1}$.

$$
B=(4\pi\times10^{-7})(2000)(2.0)=5.0\times10^{-3}\ \text{T}
$$

**Unit check:** $(\text{T·m/A})(1/\text{m})(\text{A})=\text{T}$.

> [!question] Checkpoint  
> Double the number of turns **and** double the length, at the same current. Then separately double the radius. What happens to $B$?

> [!check]- Answer & Why  
> Neither change affects $B$. Doubling turns and length leaves $n$ unchanged. The radius does not appear in $\mu_0 nI$, because the current enclosed by the rectangle depends only on turns per metre.

---

### Faded Example: inside a thick wire

**Problem.** A long solid wire of radius $R=2.0$ mm carries 10 A, spread evenly over its cross-section. Find $B$ at $r=1.0$ mm and at $r=4.0$ mm.

**Step 1 (given).** By symmetry, $\vec B$ circles the axis and its size depends only on $r$. Choose a circle of radius $r$.

**Step 2 (given).** The left side is $\oint\vec B\cdot d\vec l = B\,(2\pi r)$.

> [!question] Your steps 3 to 5  
> 3. Write $I_{\text{enc}}$ for $r<R$. (Hint: compare areas.)  
> 4. Solve for $B(r)$ inside and outside.  
> 5. Evaluate at 1.0 mm and 4.0 mm. Where is $B$ largest?

> [!check]- Answer & Why  
> **3.** Current is spread evenly, so the enclosed share equals the area share: $I_{\text{enc}}=I\dfrac{\pi r^2}{\pi R^2}=I\dfrac{r^2}{R^2}$. At 1.0 mm this is 2.5 A.
>
> **4.** Inside: $B=\dfrac{\mu_0 I r}{2\pi R^2}$. Outside, all of $I$ is enclosed: $B=\dfrac{\mu_0 I}{2\pi r}$.
>
> **5.** Both points give $5.0\times10^{-4}$ T. The largest value is at the surface, $1.0\times10^{-3}$ T.
>
> **Why:** inside, enclosed current grows as $r^2$ while path length grows as $r$, so $B$ rises in proportion to $r$. Outside, enclosed current stops growing, so $B$ falls as $1/r$. The two formulas agree at $r=R$.

---

### Boundary Conditions & Failure Modes

#### Misconception 1: "Outside currents contribute nothing to $B$ on the loop"

They contribute nothing to the **net circulation**. They can contribute to $\vec B$ at every point, as Step 2 showed. In $\oint\vec B\cdot d\vec l$, the $\vec B$ is the total field from all currents.

This matters when choosing a loop. An outside wire placed off to one side spoils the symmetry, so you can no longer pull $B$ out of the sum.

#### Misconception 2: "Ampère's law gives $B$ for any wire shape"

The law holds for any loop around steady currents. **Holding** and being **solvable for $B$** are different. One equation about a total cannot tell you a value that varies from point to point.

> [!question] Checkpoint  
> At a point near a square loop of wire, a classmate draws a small circle around one side and writes $B=\mu_0I/(2\pi r)$. What is wrong?

> [!check]- Answer & Why  
> The circulation around that circle does equal $\mu_0 I$. But the other three sides also contribute to $\vec B$, so its size is not the same all around the circle. $B$ cannot be factored out. The formula is only an approximation very close to one side and far from the corners. Use Biot–Savart and superposition for the exact field.

#### A real solenoid is finite

On the axis at the centre of a solenoid of length $L$ and radius $a$, Biot–Savart gives:

$$
B=\mu_0nI\,\frac{L}{\sqrt{L^2+4a^2}}
$$

For our example ($L=0.30$ m, $a=0.020$ m) the factor is 0.991, so the ideal formula is about 1% high. At the **end** of a long solenoid the axial field is about half of $\mu_0 nI$. A short, wide coil is poorly described by the ideal result. A real winding also advances along the axis as a spiral, which adds a small circling field outside.

#### A charging capacitor breaks this form

<svg viewBox="0 0 420 230" width="100%" style="max-width:460px" role="img" aria-label="One loop with two surfaces around a charging capacitor (svg_diagram)" fill="none" stroke="currentColor">  
<title>One loop with two surfaces around a charging capacitor (svg_diagram)</title>  
<path d="M20,120H220 M300,120H400" stroke-width="3" />  
<path d="M220,70V170 M300,70V170" stroke-width="5" />  
<ellipse cx="110" cy="120" rx="18" ry="65" stroke-width="2" />  
<path d="M110,55 C200,20 260,30 260,70 V170 C260,210 200,220 110,185" stroke-dasharray="7 4" />  
<polygon points="60,120 46,113 46,127" fill="currentColor" stroke="none" />  
<g fill="currentColor" stroke="none" font-size="13">  
<text x="30" y="110">I</text>  
<text x="60" y="40">loop</text>  
<text x="20" y="210">flat film: wire pierces it</text>  
<text x="255" y="215">bulging film: passes through the gap</text>  
</g>  
</svg>

Both films are bounded by the same loop. The flat film is pierced by current $I$. The bulging film passes between the plates, where no charge flows, so it encloses zero current. One circulation cannot equal both $\mu_0 I$ and $0$.

The cause is that charge is piling up on the plates, so the current is not steady in the sense defined above. The law is repaired in chapter 7.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before attempting these.

> [!question] Unassisted problem: a cable  
> A long solid inner wire of radius 1.0 mm carries 6.0 A out of the page, spread evenly. A thin cylindrical metal tube of radius 4.0 mm, with the same axis, carries 6.0 A into the page.
>
> Find $B$ at $r=0.50$ mm, $3.0$ mm and $6.0$ mm. Justify your loop.

> [!check]- Answer & Why  
> Both conductors share one axis, so $\vec B$ circles it with constant size on each circle. Use $B(2\pi r)=\mu_0 I_{\text{enc}}$.
>
| $r$ | $I_{\text{enc}}$ | $B$ |
| --- | --- | --- |
| 0.50 mm | $6.0\times(0.5/1.0)^2=1.5$ A | $6.0\times10^{-4}$ T |
| 3.0 mm | 6.0 A | $4.0\times10^{-4}$ T |
| 6.0 mm | $6.0-6.0=0$ | $0$ |
>
> **Why:** the tube lies outside the first two circles and has no net effect there. In fact its own field inside is zero, by the same symmetry and zero enclosed current. Outside the cable, zero enclosed current **plus** symmetry gives $B=0$. Zero enclosed current alone would only give zero circulation.

> [!question] Transfer: a doughnut-shaped coil  
> Bend a solenoid into a closed ring (a **toroid**). It has $N=500$ tightly wound turns carrying 3.0 A. Treat it as ideal, with $\vec B$ circling the ring's central axis.
>
> 1. Find $B$ inside the winding at distance $r=0.10$ m from the central axis.
> 2. Find $B$ in the empty central hole.
> 3. Find $B$ outside the whole ring, in the plane of the ring.
> 4. Is $B$ uniform within the winding?

> [!check]- Answer & Why  
> Choose circles centred on the ring's axis. Symmetry gives $B$ one size all around each circle.
>
> 1. The film is pierced by the inner side of all 500 turns: $B(2\pi r)=\mu_0NI$, so $B=\mu_0NI/(2\pi r)=3.0\times10^{-3}$ T.
> 2. No current pierces the film, so $B=0$.
> 3. Each turn pierces the film twice in opposite directions, so $I_{\text{enc}}=NI-NI=0$ and $B=0$.
> 4. No. It varies as $1/r$, so it is stronger toward the hole. For a thin ring of large radius the variation is small, and $N/(2\pi r)$ plays the role of $n$, recovering $\mu_0nI$.

**Ready to move on** if you can solve both without looking back and can explain why zero circulation does not by itself mean zero field.

---

### Retention Anchors

**Decision triggers**

| You see | You do |
| --- | --- |
| Long straight wire, cylinder or tube | circle centred on the axis |
| Long solenoid | rectangle straddling the winding |
| Toroid | circle centred on the ring's axis |
| Short wire, square loop, single circular loop | Biot–Savart |
| Current that charges a capacitor | this form of Ampère's law is not enough |

**Invariants**

- Circulation equals $\mu_0 I_{\text{enc}}$ for every closed loop around steady currents.
- $\vec B$ on the loop comes from **all** currents.
- $B=\mu_0 nI$ inside an ideal solenoid, and $0$ outside.

**Error traps**

- Pulling $B$ out of the sum without a symmetry reason.
- Forgetting signs, or counting a many-turn coil only once.
- Using total current $I$ at a point inside a thick wire.
- Using $N$ (total turns) where $n$ (turns per metre) belongs.

**Say it from memory:** "Symmetry tells me the shape of the field; enclosed current tells me its size."
