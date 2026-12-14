## Adding Fields: Field Maps & the Dipole

### Advance Organizer

**Where you are.** In ch01.it04 you learned that every point in space has a field $\vec E$, defined as force per unit test charge. For a single point charge, $E = kq/r^2$, pointing away from $+$ and toward $-$. The Python skill from that unit (running a short script and reading its output) is used again here.

**The problem.** Real situations have more than one charge. Two questions follow:

1. How do you combine fields from several charges? You will reuse the arrow-adding skill from *Vectors: Arrows You Can Add* (ch00.it03) and the force-adding rule from *Coulomb's Law & Superposition of Forces* (ch01.it03).
2. How do you draw the whole pattern at once? The tool for that is **field lines**.

**Three new ideas:**

- **Superposition of fields:** the net field is the vector sum of each charge's field.
- **Field lines:** curves drawn to show field direction.
- **Electric dipole:** the simplest two-charge system, $+q$ and $-q$ held a small distance apart.

> [!question] Entry Prediction  
> Place $+q$ and $-q$ (equal size) 1.0 m apart. Take the **midpoint** between them. A single charge $q$ alone, 0.5 m away, would make a field of 36 N/C there. With *both* charges present, which is true: (A) the net field is zero, (B) it is 36 N/C, or (C) it is about 72 N/C? Also say which way it points. Commit before reading on.

> [!check]- Answer & Why  
> **(C): about 72 N/C, pointing from the $+$ charge toward the $-$ charge.** The $+$ charge pushes a positive test charge *away* from itself, and the $-$ charge pulls it *toward* itself. At the midpoint, "away from $+$" and "toward $-$" are the same direction, so the two contributions add. Cancellation (A) happens only when the two arrows point opposite ways. That happens for two *like* charges, not for opposite ones.

### Concrete-to-Abstract Model

#### Concrete case: three points near a +q/−q pair

**Setup (stated defaults).** $q = 1.0$ nC $= 1.0\times10^{-9}$ C. $+q$ sits at $(+0.5, 0)$ m and $-q$ at $(-0.5, 0)$ m, so they are $d = 1.0$ m apart. For hand arithmetic use $k \approx 9.0\times10^{9}$ N·m²/C², so $kq = 9.0$ N·m²/C.

**Rule for each charge's arrow.** Its length is $kq/r^2$ and it points away from $+$ or toward $-$. Units check: N·m²/C² × C ÷ m² = N/C ✓.

| Point | From $+q$ | From $-q$ | Net |
| --- | --- | --- | --- |
| Origin $(0,0)$ | $r=0.5$: $9/0.25=36$ N/C, away from $+$: $-x$ | $r=0.5$: 36 N/C, toward $-$: $-x$ | $72$ N/C, $-x$ |
| On the axis $(1.5,0)$ | $r=1.0$: $9$ N/C, $+x$ | $r=2.0$: $9/4=2.25$ N/C, toward $-$: $-x$ | $9-2.25=6.75$ N/C, $+x$ |
| On the **perpendicular bisector** $(0,1.2)$ (the line cutting midway between the charges at right angles) | see below | see below | see below |

**The bisector point.** The distance to each charge is $\sqrt{0.5^2+1.2^2}=1.3$ m, so each arrow has length $9/1.69 = 5.33$ N/C. Split each arrow into components (Vector components):

- From $+q$, pointing away: $(-0.5,\,1.2)/1.3$ gives $\vec E_+ = (-2.05,\ +4.92)$ N/C.
- From $-q$, pointing toward it: $(-0.5,\,-1.2)/1.3$ gives $\vec E_- = (-2.05,\ -4.92)$ N/C.
- Add components: $\vec E_{net} = (-4.10,\ 0)$ N/C.

The up and down parts are equal and opposite here, and the sideways parts add.

(svg_diagram) The diagram below shows the bisector point as arrows. Arrows are drawn to a common scale only within the bisector point.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" aria-label="Field arrows at three points near a plus/minus charge pair (svg_diagram)" font-family="sans-serif" font-size="13">  
 <title>Field arrows at three points near a +q/−q pair (svg_diagram)</title>  
 <line x1="150" y1="230" x2="620" y2="230" stroke="currentColor" stroke-opacity="0.3" />  
 <line x1="320" y1="20" x2="320" y2="230" stroke="currentColor" stroke-opacity="0.3" stroke-dasharray="4 4" />  
 <line x1="380" y1="230" x2="320" y2="86" stroke="`#c0392b`" stroke-opacity="0.45" stroke-dasharray="3 3" />  
 <line x1="260" y1="230" x2="320" y2="86" stroke="`#2c6fbb`" stroke-opacity="0.45" stroke-dasharray="3 3" />  
 <circle cx="380" cy="230" r="12" fill="`#c0392b`" /><text x="380" y="235" text-anchor="middle" fill="#fff">+</text>  
 <circle cx="260" cy="230" r="12" fill="`#2c6fbb`" /><text x="260" y="235" text-anchor="middle" fill="#fff">−</text>  
 <line x1="320" y1="230" x2="283" y2="230" stroke="currentColor" stroke-width="3" marker-end="url(#aK)" />  
 <text x="320" y="262" text-anchor="middle" fill="currentColor">origin: 72 N/C, toward −</text>  
 <circle cx="500" cy="230" r="3" fill="currentColor" />  
 <line x1="500" y1="230" x2="548" y2="230" stroke="currentColor" stroke-width="3" marker-end="url(#aK)" />  
 <text x="520" y="262" text-anchor="middle" fill="currentColor">(1.5, 0): 6.75 N/C</text>  
 <circle cx="320" cy="86" r="3" fill="currentColor" />  
 <line x1="320" y1="86" x2="304" y2="47" stroke="`#c0392b`" stroke-width="2" marker-end="url(#aR)" />  
 <line x1="320" y1="86" x2="304" y2="125" stroke="`#2c6fbb`" stroke-width="2" marker-end="url(#aB)" />  
 <line x1="320" y1="86" x2="288" y2="86" stroke="currentColor" stroke-width="3" marker-end="url(#aK)" />  
 <text x="335" y="60" fill="`#c0392b`">E from + (away)</text>  
 <text x="335" y="120" fill="`#2c6fbb`">E from − (toward)</text>  
 <text x="170" y="82" fill="currentColor">net: 4.10 N/C, up-parts cancel</text>  
</svg>

#### Running the same calculation in Python

```python
import numpy as np
import matplotlib.pyplot as plt

k, q, a = 8.99e9, 1.0e-9, 0.5            # N·m²/C², C, m
charges = [(+q, (+a, 0.0)), (-q, (-a, 0.0))]

def E_at(x, y):
    """Net field = sum of one arrow per charge (superposition)."""
    Ex, Ey = 0.0, 0.0
    for Q, (cx, cy) in charges:
        dx, dy = x - cx, y - cy
        r = np.hypot(dx, dy)
        mag = k * Q / r**2               # negative Q flips the direction
        Ex = Ex + mag * dx / r
        Ey = Ey + mag * dy / r
    return Ex, Ey

# Arrow map: direction from arrows, strength from color.
g = np.arange(-2.75, 3.0, 0.5)           # never lands exactly on a charge
X, Y = np.meshgrid(g, g)
Ex, Ey = E_at(X, Y)
mag = np.hypot(Ex, Ey)
plt.quiver(X, Y, Ex/mag, Ey/mag, np.log10(mag), pivot="mid")

# Field lines from the same function, on a finer grid.
f = np.linspace(-3, 3, 240)
FX, FY = np.meshgrid(f, f)
FEx, FEy = E_at(FX, FY)
plt.figure()
plt.streamplot(FX, FY, FEx, FEy, color="k", density=1.4)

for name, (x, y) in {"origin": (0.0, 0.0), "axis 1.5": (1.5, 0.0),
                     "bisector 1.2": (0.0, 1.2)}.items():
    ex, ey = E_at(x, y)
    print(f"{name}: Ex={ex:.2f}  Ey={ey:.2f} N/C")
plt.show()
```

Expected printout, with $k=8.99\times10^9$ (about 0.1% below the hand values): origin $\approx(-71.9,\,0)$; axis $\approx(+6.74,\,0)$; bisector $\approx(-4.09,\,0)$. A tiny $E_y$ like `-0.00` is rounding.

#### Abstraction: what the picture and numbers say

**Superposition of fields.** Put a test charge $q_0$ in the pair's field. The force on it is $\vec F_{net}=\vec F_1+\vec F_2$, from Coulomb superposition. Divide every term by $q_0$ and you get

$$
\vec E_{net}=\vec E_1+\vec E_2+\cdots
$$

Each charge makes its field as if the others were absent. Fields "overlap" by *adding*.

**Field lines.** A field line is a curve whose tangent at every point lies along the local $\vec E$ arrow. This is the same "follow the arrows in tiny steps" idea as Euler time-stepping, and `streamplot` does it for you. Three drawing rules:

1. Lines leave $+$ charges and end on $-$ charges.
2. Lines never cross.
3. Closer-together lines roughly mean a stronger field. It is only a rough guide, so read strength from numbers or arrow colors.

**Electric dipole.** Two equal and opposite charges $\pm q$ separated by distance $d$ form a dipole. Its **dipole moment** is $p = qd$, with direction taken from $-$ to $+$. Here $p = 10^{-9}\ \text{C}\cdot\text{m}$. In our numbers, the field points *along* $\vec p$ on the axis outside the charges. It points *against* $\vec p$ between the charges and on the bisector.

**Far-field limit.** "Far" means a distance $r\gg d$. Along the axis the exact result is $E=\dfrac{4kqa}{x^2-a^2}\cdot\dfrac{x}{x^2-a^2}\ \to\ \dfrac{2kp}{x^3}$, because the sum has the form $kq\left[\tfrac{1}{(x-a)^2}-\tfrac{1}{(x+a)^2}\right]$. Check with $x=5$ m: exact $=0.147$, approximation $2kp/x^3=0.144$ N/C. Moving the point from 5 m to 10 m shrinks the exact field by a factor of about **8**, not the factor 4 a lone charge gives. The $+$ and $-$ arrows nearly cancel, and what survives shrinks faster. Along the bisector the far field is $kp/y^3$, half the axis value and opposite to $\vec p$.

### Worked → Faded Practice + Misconception Repair

**Procedure to reuse for any point:**

| Step | Action | Why |
| --- | --- | --- |
| 1 | Write each charge's position and the target point. | Distances and directions both come from positions. |
| 2 | For each charge, find $r$ and the magnitude $kq/r^2$. | One charge at a time is all the field formula covers. |
| 3 | Choose direction: away from $+$, toward $-$. | The field is what a *positive* test charge would feel. |
| 4 | Split into $x,y$ components, then add components. | Arrows add by components. Adding magnitudes ignores direction. |
| 5 | Sanity-check direction and units. | Catches sign slips. |

The origin and bisector rows above are the worked examples. Now try a new point yourself.

> [!question] Faded Step  
> Same charges. Find the field at $(-1.5,\,0)$, on the axis to the left of $-q$. Use $kq=9.0$ N·m²/C. Give magnitude and direction. Steps 1 and 3 are done for you: $r_+=2.0$ m, $r_-=1.0$ m. Do steps 2, 4 and 5.

> [!check]- Answer & Why  
> $E_+=9/4=2.25$ N/C, directed away from $+q$, which is $-x$ here. $E_-=9/1=9$ N/C, directed toward $-q$, which is $+x$ here. Net $=9-2.25=\mathbf{6.75}$ N/C in $+x$. The closer charge ($-q$) wins, and its arrow points along $\vec p$. This matches the $(1.5,0)$ result, so on the axis both far ends point along $\vec p$. Check: the same number as at $x=+1.5$, as expected when swapping $+$ and $-$ across a mirror also flips the direction.

#### Misconception repair

**"Field lines are the paths released charges follow."**  
A field line shows the direction of the *force* at each point. A released charge has momentum, and the force changes its velocity, not its position directly. Take the bisector point $(0,1.2)$, where the field is $-x$. A $+$ charge released from rest starts moving $-x$, but the field line through there bends toward $-q$. The charge's built-up leftward velocity makes it swing *outward* of that bend. Path and line coincide only if the line is straight and the charge starts at rest (for example on the axis beyond the charges).

**"Where two charges' fields overlap, field lines cross."**  
At any point, $\vec E_{net}$ is a *single* vector, so there is a single direction. Two crossing lines would give two directions at one point. The two fields have already been added into one arrow, and lines are drawn from that sum, not from each charge separately. The one place lines appear to meet is where $\vec E_{net}=0$, where the field has no direction at all. Two equal like charges produce such a point midway between them.

**Boundary conditions:**

- Superposition applies to point charges in a vacuum, as established so far.
- The dipole $1/r^3$ law holds only for $r\gg d$. Near the charges the field looks like single charges ($1/r^2$).
- Real molecules are not two point charges. A neutral object that polarizes (bound charge shifting slightly) acts like a dipole at a distance.

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> Same geometry and $q=1.0$ nC, $kq=9.0$ N·m²/C. Now put $+q$ at $(+0.5,0)$ **and** $+q$ at $(-0.5,0)$ (two *like* charges).
>
> **(a)** Find $\vec E$ at the origin.  
> **(b)** Find $\vec E$ at $(0,\,1.2)$, in components.  
> **(c)** Far away, does this pair's field fall like $1/r^2$ or $1/r^3$? Explain *why* it differs from the dipole. Describe how the field lines leave the charges.

> [!check]- Answer & Why  
> **(a)** From $+q$ at $+0.5$: $36$ N/C, away, so $-x$. From $+q$ at $-0.5$: $36$ N/C, away, so $+x$. Net $=\mathbf{0}$. Opposite arrows cancel. This is a point where the field is zero.
>
> **(b)** Each arrow has length $9/1.69=5.33$ N/C. From the right charge: $(-2.05,\,+4.92)$. From the left charge: $(+2.05,\,+4.92)$. Net $=(0,\ \mathbf{+9.83})$ N/C, pointing up. Sideways parts now cancel because both charges push away, and the vertical parts add.
>
> **(c)** It falls like $1/r^2$. Far away, the pair looks like one charge $2q$, so $E\approx 2kq/r^2$ (at $y=5$ m: $0.72$ vs exact $0.709$ N/C). Doubling the distance gives a factor 4. Like charges contribute arrows in the same general direction, so they add rather than cancel. In a dipole the opposite signs make the far arrows nearly cancel, giving the faster $1/r^3$ falloff. Field lines leave both charges and bend away from each other, ending far away. They never cross, and none passes through the zero-field point at the midpoint.

### Retention Anchors

**Core primitives**

- Net field = vector sum of each charge's field: $\vec E_{net}=\sum\vec E_i$.
- Each arrow: length $kq/r^2$, direction away from $+$ or toward $-$.
- Field line: a curve tangent to $\vec E$ everywhere. It starts on $+$, ends on $-$, never crosses, and its spacing is a rough strength cue.
- Dipole: $\pm q$ separated by $d$, with $p=qd$ pointing from $-$ to $+$.

**Causal edges**

- Force superposition, divided by $q_0$, gives field superposition.
- Opposite signs put the arrows of the two charges in the same direction *between* them, so the field is strong there. Far away they nearly cancel, so the dipole field falls as $1/r^3$.
- One net vector per point gives one direction per point, so lines cannot cross.

**Boundaries**

- Field lines show direction, and strength only roughly. They are not particle paths, except for straight lines with a charge starting from rest.
- $1/r^3$ holds for $r\gg d$ only. Near the charges, single-charge $1/r^2$ behavior dominates.
- Next, *Charged Rings & Rods* (ch01.it06) extends adding fields from a few point charges to many tiny pieces of a charged object.
