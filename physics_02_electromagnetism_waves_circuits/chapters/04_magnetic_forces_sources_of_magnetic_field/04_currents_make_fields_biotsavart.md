## Currents Make Fields: Biot–Savart

### Advance Organizer

**Goal.** Given steady currents in wires, you will find the magnetic field $\vec B$ (size and direction) they produce, then the force that field puts on another wire.

**Three refreshers**

- **Antiderivatives (ch00.it10):** to evaluate a definite integral, find a function whose rate is the integrand, then subtract its values at the two limits.
- **Slice, then integrate (ch01.it06):** cut a charged rod into tiny pieces, find each piece's field, then add the fields as vectors.
- **Force on a wire (ch04.it03):** a straight piece of length $\ell$ carrying current $I$ in a field $\vec B$ feels $\vec F = I\vec\ell\times\vec B$.

**Words and symbols used here**

| Term | Meaning |
| --- | --- |
| Steady current | A current that does not change with time |
| Current element $I\,d\vec l$ | A tiny piece of wire of length $dl$, pointing the way the current flows |
| Tesla (T) | Unit of $\vec B$; $1\text{ T} = 1\text{ N/(A·m)}$ and $1\ \mu\text{T} = 10^{-6}\text{ T}$ |
| $\mu_0$ | A constant of nature setting how strong a field a current makes; $\mu_0/4\pi = 1.00\times10^{-7}\text{ T·m/A}$ |
| ⊙ and ⊗ | An arrow pointing out of the page (⊙) or into it (⊗) |

**When to use this.** You know where the current flows and want the field it creates.

### The anchor picture: compasses around a wire

A compass needle is a small magnet whose north end turns to point along $\vec B$. Picture a vertical wire passing through a table, with current flowing up toward you. Four compasses sit around it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 290" width="360" role="img">  
<title>Compass needles around a wire carrying current out of the page (svg_diagram)</title>  
<circle cx="180" cy="140" r="90" fill="none" stroke="currentColor" stroke-dasharray="5 5" opacity="0.5" />  
<circle cx="180" cy="140" r="14" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="180" cy="140" r="4" fill="currentColor" />  
<line x1="270" y1="165" x2="270" y2="118" stroke="currentColor" stroke-width="4" />  
<polygon points="270,108 263,124 277,124" fill="currentColor" />  
<line x1="205" y1="50" x2="158" y2="50" stroke="currentColor" stroke-width="4" />  
<polygon points="148,50 164,43 164,57" fill="currentColor" />  
<line x1="90" y1="115" x2="90" y2="162" stroke="currentColor" stroke-width="4" />  
<polygon points="90,172 83,156 97,156" fill="currentColor" />  
<line x1="155" y1="230" x2="202" y2="230" stroke="currentColor" stroke-width="4" />  
<polygon points="212,230 196,223 196,237" fill="currentColor" />  
<text x="180" y="174" text-anchor="middle" font-size="13" fill="currentColor">I out (⊙)</text>  
<text x="180" y="272" text-anchor="middle" font-size="13" fill="currentColor">Needles lie along a circle (svg_diagram)</text>  
</svg>

> [!question] Entry Prediction
>
> 1. The current is reversed so it flows down into the table. What do the needles do?
> 2. A second wire is placed beside the first, with current in the **same** direction. Do the wires attract or repel?
>
> Commit to both answers before opening the key.

> [!check]- Answer & Why
>
> 1. Every needle flips to point the opposite way around the circle. Reversing the current reverses every current element, so it reverses every contribution to $\vec B$. The needles do **not** point toward or away from the wire in either case.
> 2. They **attract**. "Like repels like" is a rule about charges at rest. These wires carry equal amounts of positive and negative charge, so they are neutral overall. The force comes from one wire's moving charges sitting in the other's magnetic field, and its direction is set by a cross product. You will derive it below.
>
> This assumes the wire's field is much stronger than Earth's, so Earth's effect on the needles can be ignored.

### Conceptual Why + Worked Example

#### Step 1: the field of one current element

Start with numbers. A piece of wire $1.0$ mm long carries $5.0$ A. You measure its contribution at a point $2.0$ cm away. Experiments on complete circuits are consistent with this rule for each piece:

| Angle $\theta$ between the piece and the line to the point | Contribution $dB$ |
| --- | --- |
| $90^\circ$ (point is broadside) | $1.25\ \mu\text{T}$ |
| $30^\circ$ | $0.625\ \mu\text{T}$ |
| $0^\circ$ (point is straight ahead) | $0$ |

The pattern is that $dB$ grows with $I$ and with $dl$, falls off as $1/r^2$, and scales with $\sin\theta$. This is the **Biot–Savart law**:

$$
d\vec B = \frac{\mu_0}{4\pi}\,\frac{I\,d\vec l\times\hat r}{r^2}, \qquad dB = \frac{\mu_0}{4\pi}\,\frac{I\,dl\,\sin\theta}{r^2}
$$

Here $r$ is the distance from the piece to the point, and $\hat r$ is the unit vector pointing **from the piece to the point**.

Check the first row: $dB = (10^{-7})(5.0)(0.0010)(1)/(0.020)^2 = 1.25\times10^{-6}$ T.

**Why it matters.** A cross product is perpendicular to both of its inputs. So $d\vec B$ is perpendicular to $\hat r$: it never points toward or away from the piece that made it.

**Right-hand grip.** Point your right thumb along the current. Your curled fingers show which way $\vec B$ circles around the wire.

#### Step 2: a long straight wire

Lay the wire along the $x$-axis with current toward $+x$. Put point P a perpendicular distance $s$ above the middle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 240" width="420" role="img">  
<title>Geometry of one current element and the field point P (svg_diagram)</title>  
<line x1="20" y1="170" x2="400" y2="170" stroke="currentColor" stroke-width="2" />  
<polygon points="400,170 386,164 386,176" fill="currentColor" />  
<line x1="90" y1="170" x2="115" y2="170" stroke="currentColor" stroke-width="7" />  
<line x1="102" y1="170" x2="260" y2="55" stroke="currentColor" stroke-width="1.5" />  
<line x1="260" y1="170" x2="260" y2="55" stroke="currentColor" stroke-dasharray="4 4" />  
<path d="M137,170 A35,35 0 0 0 130.3,149.4" fill="none" stroke="currentColor" />  
<circle cx="260" cy="55" r="10" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="260" cy="55" r="3" fill="currentColor" />  
<text x="102" y="192" text-anchor="middle" font-size="14" fill="currentColor">dl at x</text>  
<text x="143" y="162" font-size="14" fill="currentColor">θ</text>  
<text x="170" y="105" font-size="14" fill="currentColor">r</text>  
<text x="268" y="120" font-size="14" fill="currentColor">s</text>  
<text x="276" y="52" font-size="14" fill="currentColor">P: dB out of page</text>  
<text x="388" y="194" text-anchor="end" font-size="14" fill="currentColor">current I</text>  
<text x="210" y="228" text-anchor="middle" font-size="13" fill="currentColor">Slice the wire, find one piece's field (svg_diagram)</text>  
</svg>

**Slice.** A piece at position $x$ has $r=\sqrt{x^2+s^2}$ and $\sin\theta = s/r$.

**Direction.** Every piece gives $d\vec B$ out of the page at P. Nothing cancels, so you can add magnitudes. (For the charged rod in ch01.it06, the sideways components cancelled.)

$$
dB = \frac{\mu_0 I}{4\pi}\,\frac{s\,dx}{(x^2+s^2)^{3/2}}
$$

**Add.** For a wire of length $L$, this is the same integral you met for the charged rod:

$$
\int_{-L/2}^{L/2}\frac{dx}{(x^2+s^2)^{3/2}} = \left[\frac{x}{s^2\sqrt{x^2+s^2}}\right]_{-L/2}^{L/2} = \frac{L}{s^2\sqrt{(L/2)^2+s^2}}
$$

Multiplying by $\mu_0 I s/4\pi$ gives

$$
B = \frac{\mu_0 I}{2\pi s}\cdot\frac{L/2}{\sqrt{(L/2)^2+s^2}}
$$

**Take the long-wire limit.** When $L \gg s$ ("$L$ is much larger than $s$"), the last fraction approaches $1$:

$$
\boxed{B_{\text{long wire}} = \frac{\mu_0 I}{2\pi s}}
$$

**Number check.** At $I=5.0$ A and $s=1.0$ cm, $B = 2(10^{-7})(5.0)/0.010 = 100\ \mu\text{T}$. That is a few times Earth's field, so the compasses mostly follow the wire.

#### Run it: how long is "long"?

This script adds up 20,000 pieces directly, without using the integral.

```python
MU0_OVER_4PI = 1e-7          # T·m/A
I = 5.0                      # current, A
s = 0.010                    # perpendicular distance to the point, m

def B_segment(L, N=20000):
    dx = L / N
    total = 0.0
    for k in range(N):
        x = -L/2 + (k + 0.5) * dx        # middle of piece k
        r = (x**2 + s**2) ** 0.5         # piece-to-point distance
        sin_theta = s / r                # angle between piece and r
        total += MU0_OVER_4PI * I * dx * sin_theta / r**2
    return total

B_long = 2 * MU0_OVER_4PI * I / s
for ratio in [2, 10, 20, 100]:
    B = B_segment(ratio * s)
    print(f"L/s = {ratio:3d}   B = {B*1e6:6.2f} uT   {100*B/B_long:6.2f}% of long-wire value")
```

Output:

```text
L/s =   2   B =  70.71 uT    70.71% of long-wire value
L/s =  10   B =  98.06 uT    98.06% of long-wire value
L/s =  20   B =  99.50 uT    99.50% of long-wire value
L/s = 100   B =  99.98 uT    99.98% of long-wire value
```

At the middle of the wire, $L \ge 10s$ puts the long-wire formula within about 2%.

**Compare with the line of charge (ch01.it09).** Both fall off as $1/s$, but they point differently.

|  | Long line of charge | Long straight current |
| --- | --- | --- |
| Size | $E = \lambda/(2\pi\varepsilon_0 s)$, where $\lambda$ is charge per length | $B = \mu_0 I/(2\pi s)$ |
| Direction | Radial: straight away from or toward the line | Tangent to circles around the wire |
| Why | Field of each charge lies along $\hat r$ | $d\vec l\times\hat r$ is perpendicular to $\hat r$ |

#### Step 3: the center of a circular loop

Bend the wire into a circle of radius $R$. Look at the center.

- Every piece is the same distance away: $r=R$.
- Every piece is broadside to the center: $\sin\theta = 1$.
- Every $d\vec B$ points the same way, along the loop's axis (the line through the center, perpendicular to the loop).

So only the lengths need adding, and they total the circumference $2\pi R$:

$$
B = \frac{\mu_0 I}{4\pi R^2}(2\pi R) \quad\Rightarrow\quad \boxed{B_{\text{center}} = \frac{\mu_0 I}{2R}}
$$

**Direction.** Curl your right fingers along the current; your thumb points along $\vec B$ at the center.

**Number check.** For $I = 2.0$ A and $R = 4.0$ cm: $B = (4\pi\times10^{-7})(2.0)/0.080 = 31\ \mu\text{T}$.

**Two extensions from the same reasoning**

- **$N$ turns** stacked tightly (stack much thinner than $R$): the fields add, so $B = N\mu_0 I/(2R)$.
- **An arc** spanning angle $\phi$ in radians has length $R\phi$, so at its center $B = \mu_0 I\phi/(4\pi R)$.

#### Step 4: the force between parallel currents

Two long parallel wires are a distance $D$ apart. Use a two-stage chain:

1. Wire 1 makes a field at wire 2's location: $B_1 = \mu_0 I_1/(2\pi D)$.
2. That field pushes a length $\ell$ of wire 2: $F = I_2\,\ell\,B_1$, because $B_1$ is perpendicular to wire 2.

$$
\boxed{\frac{F}{\ell} = \frac{\mu_0 I_1 I_2}{2\pi D}}
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 230" width="420" role="img">  
<title>Two parallel currents attract (svg_diagram)</title>  
<line x1="30" y1="55" x2="300" y2="55" stroke="currentColor" stroke-width="3" />  
<polygon points="300,55 286,49 286,61" fill="currentColor" />  
<line x1="30" y1="160" x2="300" y2="160" stroke="currentColor" stroke-width="3" />  
<polygon points="300,160 286,154 286,166" fill="currentColor" />  
<line x1="165" y1="55" x2="165" y2="92" stroke="currentColor" stroke-width="3" />  
<polygon points="165,100 158,86 172,86" fill="currentColor" />  
<line x1="165" y1="160" x2="165" y2="123" stroke="currentColor" stroke-width="3" />  
<polygon points="165,115 158,129 172,129" fill="currentColor" />  
<circle cx="90" cy="35" r="9" fill="none" stroke="currentColor" />  
<circle cx="90" cy="35" r="3" fill="currentColor" />  
<circle cx="90" cy="182" r="9" fill="none" stroke="currentColor" />  
<path d="M84,176 L96,188 M96,176 L84,188" stroke="currentColor" />  
<text x="106" y="40" font-size="13" fill="currentColor">B from wire 1 (out)</text>  
<text x="106" y="187" font-size="13" fill="currentColor">B from wire 2 (in)</text>  
<text x="310" y="60" font-size="13" fill="currentColor">wire 2, I₂</text>  
<text x="310" y="165" font-size="13" fill="currentColor">wire 1, I₁</text>  
<text x="175" y="88" font-size="13" fill="currentColor">F on 2</text>  
<text x="175" y="135" font-size="13" fill="currentColor">F on 1</text>  
<text x="210" y="220" text-anchor="middle" font-size="13" fill="currentColor">Same direction: the forces point inward (svg_diagram)</text>  
</svg>

**Direction.** At wire 2, $\vec B_1$ is out of the page. Current to the right crossed with "out" points down, toward wire 1. Reversing either current reverses the force, giving repulsion.

**Newton's third law.** The two forces per length are equal and opposite even when $I_1 \ne I_2$, since the formula contains the product $I_1I_2$.

#### Complete worked example

**Problem.** Two long wires are $4.0$ cm apart. Wire A carries $10$ A to the right. Wire B, above it, carries $5.0$ A to the left. Find (a) $\vec B$ midway between them and (b) the force per length.

| Step | Work | Why |
| --- | --- | --- |
| 1. Size from A | $B_A = 2(10^{-7})(10)/0.020 = 100\ \mu\text{T}$ | Use the distance to the point, $2.0$ cm |
| 2. Direction from A | Out of page | Thumb right; fingers come out above the wire |
| 3. Size from B | $B_B = 2(10^{-7})(5.0)/0.020 = 50\ \mu\text{T}$ | Same distance, half the current |
| 4. Direction from B | Out of page | Thumb left; fingers come out below the wire |
| 5. Add as vectors | $B = 150\ \mu\text{T}$, out | Superposition: the fields are aligned |
| 6. Force per length | $2(10^{-7})(10)(5.0)/0.040 = 2.5\times10^{-4}$ N/m | Use the wire separation, $4.0$ cm |
| 7. Force direction | Repulsive | The currents are opposite |

**Units check:** $(\text{T·m/A})(\text{A}^2)/\text{m} = \text{T·A} = \text{N/m}$.

### The procedure

```mermaid
flowchart TD
    A["Identify each steady current and its direction"] --> B{"What shape is it?"}
    B -->|"Long straight, point near its middle"| C["B = mu0 I / (2 pi s)"]
    B -->|"Circular loop or arc, at center"| D["B = mu0 I phi / (4 pi R)"]
    B -->|"Another shape"| E["Slice: dB from Biot-Savart, then integrate"]
    C --> F["Direction: right-hand rule"]
    D --> F
    E --> F
    F --> G["Add the fields from all currents as vectors"]
    G --> H{"Is there a second wire to push?"}
    H -->|"Yes"| I["F = I L x B, using only the OTHER sources' field"]
    H -->|"No"| J["Report size, unit and direction"]
```

### Faded Example

Fill in each blank before opening the key.

**Part A.** Two long wires are $8.0$ cm apart. Both carry current to the right: wire 1 (bottom) has $6.0$ A and wire 2 (top) has $2.0$ A. Let $y$ be the height above wire 1.

- Between the wires, wire 1's field points ______ and wire 2's field points ______.
- The total field is zero where $\dfrac{6.0}{y} = $ ______, so $y = $ ______.
- Force per length: ______ N/m, and the wires ______.

**Part B.** A flat coil has $N=20$ turns, $R = 5.0$ cm and $I = 0.50$ A.

- Field at the center: $B = $ ______ $=$ ______ $\mu$T.

> [!question] Faded Example  
> Complete all the blanks in Parts A and B.

> [!check]- Answer & Why  
> **Part A**
>
> - Wire 1's field is **out of the page**; wire 2's is **into the page**. The space between is above wire 1 but below wire 2, so the grip rule gives opposite directions.
> - $\dfrac{6.0}{y} = \dfrac{2.0}{8.0-y}$, so $48 - 6y = 2y$ and $y = 6.0$ cm. The zero point sits closer to the weaker current, because you must be near the weak source for it to match the strong one.
> - $F/\ell = 2(10^{-7})(6.0)(2.0)/0.080 = 3.0\times10^{-5}$ N/m, **attracting**. The force is not zero even though the field has a zero point: each wire sits in the other's field, not at the zero point.
>
> **Part B**
>
> - $B = \dfrac{N\mu_0 I}{2R} = \dfrac{20(4\pi\times10^{-7})(0.50)}{0.10} = 126\ \mu\text{T}$. All 20 turns give fields in the same direction at the center.

### Boundary Conditions & Failure Modes

| Result | Valid when | What breaks |
| --- | --- | --- |
| Biot–Savart law | Steady currents, summed over a **complete** circuit | A lone current element cannot keep a steady current, since charge would pile up at its ends. Rapidly changing currents need more physics. |
| $\mu_0 I/(2\pi s)$ | $L \gg s$, point away from the ends and outside the wire | Level with one end of a long wire, the field is **half** this value. It does not apply inside the wire's metal. |
| $\mu_0 I/(2R)$ | Exactly at the center of a thin circular loop | Elsewhere the distances and angles differ from piece to piece. |
| $F/\ell$ formula | Long parallel wires with $L \gg D$ and $D$ much larger than their thickness | Short, angled or very thick wires need slicing. |

**Other limits**

- These constants assume vacuum or air with no iron or other magnetic material nearby.
- The formula $F/\ell$ gives only the **magnetic** force. If the two wires are at very different voltages, they also attract electrically, as capacitor plates do.
- A real circuit's return wire and leads make fields too. Ignore them only if they are far away or contribute nothing by geometry.

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back.

> [!question] Problem 1: two wires and a point off the line  
> Two long wires run perpendicular to the page through $(-3.0, 0)$ cm and $(+3.0, 0)$ cm. Each carries $6.0$ A out of the page. Find (a) the size and direction of $\vec B$ at $(0, 3.0)$ cm and (b) the force per length on the right-hand wire.

> [!check]- Answer & Why  
> **(a)** Each wire is $s = 3.0\sqrt2 = 4.24$ cm from the point, so each gives $B_1 = 2(10^{-7})(6.0)/0.0424 = 28.3\ \mu\text{T}$.
>
> Each field is perpendicular to the line from its wire to the point, circling counterclockwise:
>
> - Left wire: along $(-1, +1)/\sqrt2$
> - Right wire: along $(-1, -1)/\sqrt2$
>
> The $y$-components cancel and the $x$-components add: $B = 2(28.3)(0.707) = 40\ \mu\text{T}$ toward $-x$. Adding the sizes to get $57\ \mu$T is wrong because the two vectors are at $90^\circ$.
>
> **(b)** The separation is $6.0$ cm: $F/\ell = 2(10^{-7})(6.0)^2/0.060 = 1.2\times10^{-4}$ N/m, toward $-x$. Parallel currents attract.

> [!question] Problem 2: a bent wire  
> A wire runs rightward along the $x$-axis toward point C, detours **over the top** of C along a semicircle of radius $5.0$ cm centered on C, then continues rightward along the $x$-axis. It carries $4.0$ A. Find $\vec B$ at C.

> [!check]- Answer & Why  
> **Straight parts:** they contribute zero. Their $d\vec l$ lies along the line to C, so $d\vec l\times\hat r = 0$.
>
> **Semicircle:** $\phi = \pi$, so $B = \dfrac{\mu_0 I}{4R} = \dfrac{(4\pi\times10^{-7})(4.0)}{4(0.050)} = 25\ \mu\text{T}$.
>
> **Direction:** into the page. At the top of the arc the current moves right and C is below it; "right" crossed with "down" is "in".

> [!question] Transfer: why do paired wires stay magnetically quiet?  
> A power cord holds two long wires $2.0$ mm apart, carrying a steady $5.0$ A in opposite directions. A sensor lies in the same plane as the wires, $10.0$ cm from the nearer one.
>
> 1. Find the net field and compare it with the field of one wire alone.
> 2. A classmate says, "The currents cancel, so there is no field anywhere and no force between the wires." Evaluate both claims.

> [!check]- Answer & Why  
> **1.** The nearer wire gives $2(10^{-7})(5.0)/0.100 = 10.00\ \mu\text{T}$. The farther one gives $2(10^{-7})(5.0)/0.102 = 9.80\ \mu\text{T}$ in the opposite direction. The net is about $0.20\ \mu\text{T}$, roughly $2\%$ of one wire alone.
>
> **2.** Both claims are wrong.
>
> - The fields cancel only **partly**, because the two wires are at slightly different distances. Between the wires, the two fields point the same way and add.
> - Each wire sits in the other's field, so they repel with $F/\ell = 2(10^{-7})(5.0)^2/0.0020 = 2.5\times10^{-3}$ N/m.
>
> **Design lesson:** keeping a current's outgoing and return paths close together reduces the stray field around them. The same idea guides the layout of signal and return traces on circuit boards.

### Retention Anchors

**Decision triggers**

| When you see | Reach for |
| --- | --- |
| "Long straight wire" | $\mu_0 I/(2\pi s)$, after checking $L \gg s$ |
| "Center of a loop or arc" | $\mu_0 I\phi/(4\pi R)$ |
| A straight segment aimed at the field point | Zero contribution |
| Any other shape | Slice, apply Biot–Savart, integrate |
| Force between wires | Field of one, then $I\vec\ell\times\vec B$ on the other |

**Invariants**

- $d\vec B$ is perpendicular to both the current element and $\hat r$.
- Reversing a current reverses its field.
- Fields from several currents add as vectors.
- Parallel currents attract; antiparallel (opposite-direction) currents repel.

**Error traps**

- Drawing $\vec B$ radially, like $\vec E$ from a line charge. It circles the wire.
- Applying "like repels like" to currents. That rule is for charges.
- Confusing the distance to a field point ($s$) with the separation of two wires ($D$).
- Mixing up $2\pi s$ (straight wire) with $2R$ (loop center, no $\pi$).
- Letting a wire's own field push it when computing the force from a neighbor.
- Forgetting to convert cm and mm to meters.
