## Charged Rings & Rods: Slice, Then Integrate

### Advance Organizer

**Goal.** Find the electric field of charge that is **spread out** along a line, around a curve, or over a flat disk.

**Why you need a new step.** The point-charge formula $E = kq/r^2$ needs one charge at one distance $r$. A charged rod has charge at many distances, and a charged ring has charge pulling or pushing in many directions.

**Two refreshers**

- **Adding fields:** electric fields add as arrows (vectors), so you add $x$-parts to $x$-parts and $y$-parts to $y$-parts.
- **Undoing rates:** an integral adds up very many tiny slivers, and for example $\int u^{-2}\,du = -1/u + C$.

**Use this procedure when** the charges are at rest, you know how the charge is spread, and you want the field at a particular point.

Throughout, $k = 8.99\times10^9\ \text{N·m}^2/\text{C}^2$, and **uniform** means that equal-sized pieces of the object carry equal amounts of charge.

---

> [!question] Entry Prediction  
> A thin ring of radius 3.0 cm carries +8.0 nC, spread uniformly. Point P is 4.0 cm from the ring's center along its **axis** (the straight line through the center, at right angles to the ring's flat face).
>
> Every bit of charge is exactly 5.0 cm from P.
>
> 1. Is $E = kQ/(0.050\ \text{m})^2$ correct, too big, or too small?
> 2. What is the field at the ring's center?

> [!check]- Answer & Why
>
> 1. **Too big.** It gives $2.88\times10^4$ N/C, but the true value is $2.30\times10^4$ N/C. The distance is right, but the little field arrows point in different directions, so parts of them cancel.
> 2. **Zero.** Each piece of the ring has a partner directly opposite whose field is equal and opposite. The charge is not zero, but the vector sum is.

---

### Conceptual Why + Worked Examples

#### Start concrete: two beads

Replace the ring with two small beads of +4.0 nC each, at the top and bottom of the ring.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 240" width="100%" style="max-width:420px" role="img">  
<title>Two opposite charge pieces on a ring and their fields at P (svg_diagram)</title>  
<ellipse cx="90" cy="120" rx="22" ry="75" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="40" y1="120" x2="400" y2="120" stroke="currentColor" stroke-dasharray="3 5" opacity="0.5" />  
<circle cx="90" cy="45" r="6" fill="currentColor" />  
<circle cx="90" cy="195" r="6" fill="currentColor" />  
<line x1="90" y1="45" x2="190" y2="120" stroke="currentColor" opacity="0.5" />  
<line x1="90" y1="195" x2="190" y2="120" stroke="currentColor" opacity="0.5" />  
<line x1="190" y1="120" x2="270" y2="180" stroke="currentColor" stroke-width="2" />  
<polygon points="270,180 259.6,177.2 264.4,170.8" fill="currentColor" />  
<line x1="190" y1="120" x2="270" y2="60" stroke="currentColor" stroke-width="2" />  
<polygon points="270,60 264.4,69.2 259.6,62.8" fill="currentColor" />  
<line x1="190" y1="120" x2="348" y2="120" stroke="currentColor" stroke-width="4" />  
<polygon points="350,120 340,115 340,125" fill="currentColor" />  
<circle cx="190" cy="120" r="4" fill="currentColor" />  
<g fill="currentColor" font-size="13">  
<text x="100" y="40">top bead</text>  
<text x="100" y="210">bottom bead</text>  
<text x="180" y="108">P</text>  
<text x="274" y="58">from bottom bead</text>  
<text x="274" y="192">from top bead</text>  
<text x="355" y="115">total</text>  
</g>  
</svg>

Each bead is 5.0 cm from P and makes a field of size

$$
E_1 = \frac{(8.99\times10^9)(4.0\times10^{-9})}{(0.050)^2} = 1.44\times10^4\ \text{N/C}
$$

The arrows are tilted by an angle $\alpha$ from the axis, with $\cos\alpha = 4/5$ and $\sin\alpha = 3/5$.

| Part of the field | Top bead | Bottom bead | Sum |
| --- | --- | --- | --- |
| Along the axis ($E_1\cos\alpha$) | $+1.15\times10^4$ | $+1.15\times10^4$ | $+2.30\times10^4$ |
| Sideways ($E_1\sin\alpha$) | $-0.86\times10^4$ | $+0.86\times10^4$ | $0$ |

This is **symmetry cancellation of components**: matching pieces on opposite sides have parts that are equal and opposite, so those parts add to zero.

You saw this with the dipole. There, *opposite* charges made the parts along the line to P cancel. Here, *like* charges make the parts across that line cancel.

#### Run it: many beads

```python
import math
k = 8.99e9
Q, R, x = 8.0e-9, 0.030, 0.040

for N in (1, 2, 4, 100):
    Ex = Ey = Ez = size_sum = 0.0
    for i in range(N):
        th = 2*math.pi*i/N                      # where the bead sits on the ring
        dx, dy, dz = x, -R*math.cos(th), -R*math.sin(th)   # bead -> P
        r = math.sqrt(dx*dx + dy*dy + dz*dz)
        dE = k*(Q/N)/r**2
        Ex += dE*dx/r
        Ey += dE*dy/r
        Ez += dE*dz/r
        size_sum += dE
    print(N, round(Ex), round(math.hypot(Ey, Ez)), round(size_sum))
```

Output (number of beads, axial field, sideways field, sum of arrow lengths):

```plaintext
1 23014 17261 28768
2 23014 0 28768
4 23014 0 28768
100 23014 0 28768
```

**Misconception refuted: "I can just integrate the sizes $dE$."** The last column does exactly that, and it is 25% too big. Field sizes are not field vectors. **Resolve into components first, then add.**

#### Name the tools

**Charge density** says how much charge sits on each unit of length or area.

| Name | Meaning (uniform case) | Unit | One small piece holds |
| --- | --- | --- | --- |
| Line charge density $\lambda$ ("lambda") | $\lambda = Q/L$, charge per meter | C/m | $dq = \lambda\,ds$ (short length $ds$) |
| Surface charge density $\sigma$ ("sigma") | $\sigma = Q/A$, charge per square meter | C/m² | $dq = \sigma\,dA$ (small area $dA$) |

For the ring above, $\lambda = Q/(2\pi R) = 4.24\times10^{-8}$ C/m.

A **charge element** $dq$ is one slice so small that you may treat it as a point charge. A **field integral** adds the fields of all the slices. It is the sliver-adding (Riemann sum) idea, applied to one component at a time:

$$
E_x = \int dE_x, \qquad \text{size of each slice's field: } dE = \frac{k\,dq}{r^2}
$$

This works because superposition holds for any number of charges, and shrinking the slices makes the point-charge treatment as accurate as you like.

```mermaid
flowchart TD
    A["1. Slice the object and write dq"] --> B["2. Draw dE at P from one typical slice"]
    B --> C["3. Find the partner slice: which components cancel?"]
    C --> D["4. Write the surviving component using ONE changing variable"]
    D --> E["5. Set limits that cover the object exactly once, then integrate"]
    E --> F["6. Check: far away it must look like a point charge"]
```

#### Worked Example A: the ring on its axis

Let P be a distance $x$ from the center of a ring with radius $R$ and total charge $Q$.

| Step | Work | Why |
| --- | --- | --- |
| 1. Slice | $dq = \lambda\,ds = \lambda R\,d\theta$ | A tiny angle $d\theta$ (radians) around the ring covers arc length $R\,d\theta$. |
| 2. Draw | $dE = \dfrac{k\,dq}{x^2+R^2}$ | Pythagoras gives $r^2 = x^2+R^2$. |
| 3. Cancel | Keep only $dE_x = dE\cos\alpha$ | The opposite slice removes the sideways part. |
| 4. One variable | $\cos\alpha = \dfrac{x}{\sqrt{x^2+R^2}}$, so $dE_x = \dfrac{kx\,dq}{(x^2+R^2)^{3/2}}$ | Only $\theta$ changes from slice to slice. $x$ and $R$ stay fixed. |
| 5. Integrate | $E_x = \dfrac{kx}{(x^2+R^2)^{3/2}}\displaystyle\int_0^{2\pi}\lambda R\,d\theta$ | Constants come outside. Limits 0 to $2\pi$ go around once. |

The remaining integral is $\lambda(2\pi R) = Q$, so

$$
\boxed{E_x = \frac{kQx}{(x^2+R^2)^{3/2}}}
$$

**Step 6, check.** At $x=0$ the field is zero. When $x$ is much bigger than $R$, the bottom becomes about $x^3$, leaving $kQ/x^2$. At $x = 10R$, the ring's field is 98.5% of the point-charge value.

#### Worked Example B: a rod seen end-on

"End-on" means P lies on the same straight line as the rod. A rod of length $L = 0.20$ m carries $Q = +6.0$ nC uniformly. P is $d = 0.10$ m beyond the near end.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 120" width="100%" style="max-width:420px" role="img">  
<title>Rod seen end-on, with one slice at distance u from P (svg_diagram)</title>  
<rect x="40" y="40" width="200" height="14" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="134" y="40" width="10" height="14" fill="currentColor" />  
<circle cx="340" cy="47" r="4" fill="currentColor" />  
<line x1="340" y1="47" x2="392" y2="47" stroke="currentColor" stroke-width="2" />  
<polygon points="395,47 385,43 385,51" fill="currentColor" />  
<path d="M240 70 V78 H340 V70" fill="none" stroke="currentColor" />  
<path d="M139 92 V100 H340 V92" fill="none" stroke="currentColor" />  
<g fill="currentColor" font-size="13">  
<text x="125" y="30">slice dq</text>  
<text x="40" y="30">length L</text>  
<text x="336" y="35">P</text>  
<text x="375" y="35">dE</text>  
<text x="286" y="74">d</text>  
<text x="235" y="115">u</text>  
</g>  
</svg>

1. **Slice.** Let $u$ be the distance from a slice to P. A slice of length $du$ holds $dq = \lambda\,du$.
2. **Draw.** $dE = k\lambda\,du/u^2$, pointing away from the rod.
3. **Cancel.** Nothing cancels, because every arrow points the same way. Here, and only because they are aligned, sizes may be added directly.
4. **Limits.** The nearest slice has $u=d$ and the farthest has $u=d+L$.
5. **Integrate.**

$$
E = k\lambda\int_d^{d+L}\frac{du}{u^2} = k\lambda\left(\frac1d - \frac1{d+L}\right) = \frac{kQ}{d(d+L)}
$$

Numbers: $E = \dfrac{(8.99\times10^9)(6.0\times10^{-9})}{(0.10)(0.30)} = 1.80\times10^3$ N/C.

**Misconception refuted: "Spread-out charge acts like a point charge at its center."** The center is 0.20 m from P, and that shortcut gives $1.35\times10^3$ N/C. The true field is 33% larger. Under an inverse-square law, the near half gains more by being close than the far half loses by being distant.

At $d = 2.0$ m, the shortcut and the exact answer differ by only 0.23%. The shortcut is a **far-away approximation**.

#### Worked Example C: a disk, built from rings

A flat disk of radius $R$ has uniform $\sigma$. P is on its axis at distance $x>0$.

**Slice** it into thin rings of radius $r$ and width $dr$. Unrolled, each is nearly a strip of length $2\pi r$ and width $dr$, so

$$
dq = \sigma\,2\pi r\,dr
$$

**Reuse Example A** for each ring, with $Q$ replaced by $dq$. The sideways parts have already cancelled:

$$
E_x = 2\pi k\sigma x\int_0^R \frac{r\,dr}{(x^2+r^2)^{3/2}}
$$

**Antiderivative (supplied):** $-1/\sqrt{x^2+r^2}$. You can test it with a slope over a tiny interval. Take $x=4$ and go from $r=3$ to $3.001$. The slope is $0.0240$, matching the integrand $3/125 = 0.024$.

Subtracting the value at $r=0$ from the value at $r=R$ gives

$$
\boxed{E_x = 2\pi k\sigma\left(1 - \frac{x}{\sqrt{x^2+R^2}}\right)}
$$

**Numbers.** With $Q = 8.0$ nC, $R = 3.0$ cm and $x = 4.0$ cm, we get $\sigma = Q/(\pi R^2) = 2.83\times10^{-6}$ C/m² and $E_x = 3.20\times10^4$ N/C.

Same total charge, same point P, three different fields:

| Arrangement | Field at P (N/C) |
| --- | --- |
| Ring | $2.30\times10^4$ |
| Disk | $3.20\times10^4$ |
| Point charge at center | $4.50\times10^4$ |

**Shape matters** at distances comparable to the object's size.

---

### Faded Example: the half ring

A semicircle of radius $R = 0.10$ m carries $Q=+5.0$ nC uniformly. Find the field at P, the center of the circle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 210" width="100%" style="max-width:400px" role="img">  
<title>Upper half ring with one charge element and its field at the center P (svg_diagram)</title>  
<path d="M100 140 A100 100 0 0 1 300 140" fill="none" stroke="currentColor" stroke-width="3" />  
<line x1="60" y1="140" x2="340" y2="140" stroke="currentColor" stroke-dasharray="3 5" opacity="0.5" />  
<line x1="200" y1="140" x2="264.3" y2="63.4" stroke="currentColor" opacity="0.5" />  
<circle cx="264.3" cy="63.4" r="7" fill="currentColor" />  
<circle cx="200" cy="140" r="4" fill="currentColor" />  
<line x1="200" y1="140" x2="161.4" y2="186" stroke="currentColor" stroke-width="2" />  
<polygon points="161.4,186 170.9,180.9 164.7,175.7" fill="currentColor" />  
<g fill="currentColor" font-size="13">  
<text x="275" y="60">dq</text>  
<text x="220" y="134">θ</text>  
<text x="205" y="157">P</text>  
<text x="142" y="198">dE</text>  
<text x="346" y="144">x</text>  
</g>  
</svg>

> [!question] Fill the blanks
>
> 1. $\lambda = Q/$ ______
> 2. $dq = $ ______ $d\theta$
> 3. Size of one slice's field: $dE = $ ______
> 4. The component that cancels is ______. The surviving component is $dE\times$ ______
> 5. $E = \displaystyle\int_{\_\_}^{\_\_}$ ______ $d\theta = $ ______
> 6. Numerical value and direction: ______

> [!check]- Answer & Why
>
> 1. $\lambda = Q/(\pi R) = 1.59\times10^{-8}$ C/m. A half ring has length $\pi R$, not $2\pi R$.
> 2. $dq = \lambda R\,d\theta$, because arc length is $R\,d\theta$.
> 3. $dE = k\,dq/R^2 = (k\lambda/R)\,d\theta$. Every slice is exactly $R$ from P.
> 4. The **horizontal** part cancels, since the slices at $\theta$ and $\pi-\theta$ are mirror images. The surviving part is $dE\sin\theta$, pointing down.
> 5. $E = \displaystyle\int_0^{\pi}\frac{k\lambda}{R}\sin\theta\,d\theta = \frac{k\lambda}{R}\big[-\cos\theta\big]_0^{\pi} = \frac{2k\lambda}{R}$
> 6. $E = 2.86\times10^3$ N/C, **straight down**, away from the positive arc.
>
> Adding sizes alone would give $kQ/R^2 = 4.50\times10^3$ N/C. The true value is $2/\pi \approx 64\%$ of that.

---

### Boundary Conditions & Failure Modes

**The far-field test.** At distances much larger than the object, a result with net charge $Q\neq0$ must approach $kQ/r^2$. If it does not, look for a wrong $dq$, limit, or component.

| Situation | What breaks | What to do |
| --- | --- | --- |
| Net charge is zero | The far field is not $kQ/r^2$ with a nonzero $Q$. | Expect a faster fall-off, as with a dipole. |
| Density is not uniform | $\lambda$ or $\sigma$ cannot come outside the integral, and cancellation may change. | Keep it inside, and recheck partner slices. |
| Ring with one half $+$, other half $-$ | On the axis, the **axial** part cancels and a sideways part survives. | Decide cancellation from both geometry **and** charge sign. |
| P is off the ring's axis | Partner slices are at different distances, so they no longer cancel neatly. | Keep both components and add numerically. |
| P approaches an ideal thin rod or ring | The formula's field grows without limit. | A real object has thickness, so the thin-line model no longer applies there. |
| Metal rod or disk | Mobile charge rearranges and is generally **not** uniform. | Use these formulas only when uniform density is justified. |

The disk formula above is for $x>0$. On the other side, the field points the opposite way. Right at the disk's surface the direction therefore jumps.

---

### Exit Check (Unassisted Problem & Transfer)

Work both on paper before opening either key.

> [!question] Problem 1: quarter ring  
> A quarter circle of radius 0.20 m lies between the $+x$ and $+y$ axes, centered on the origin. It carries $-3.0$ nC uniformly. Find the size and direction of the field at the origin.

> [!check]- Answer & Why  
> **Density.** The length is $\pi R/2$, so the size of $\lambda$ is $9.55\times10^{-9}$ C/m.
>
> **Direction.** The charge is negative, so each $d\vec E$ points from P **toward** its slice, up and to the right.
>
> **Components.** Neither $x$ nor $y$ cancels:
>
> $$
> E_x = \frac{k|\lambda|}{R}\int_0^{\pi/2}\cos\theta\,d\theta = \frac{k|\lambda|}{R} = 429\ \text{N/C}
> $$
>
>
>
> $$
> E_y = \frac{k|\lambda|}{R}\int_0^{\pi/2}\sin\theta\,d\theta = 429\ \text{N/C}
> $$
>
> **Total.** $E = \sqrt{429^2+429^2} = 607$ N/C, at $45^\circ$ above the $+x$ axis.
>
> **Why.** Mirror partners across the $45^\circ$ line cancel only the part at right angles to that line. The result is less than $k|Q|/R^2 = 674$ N/C, as it should be for arrows that are not all aligned.

> [!question] Problem 2 (transfer): washer  
> A flat ring-shaped plate (a disk with a round hole) has inner radius $a = 0.050$ m, outer radius $b = 0.16$ m, and uniform $\sigma = +2.0\times10^{-6}$ C/m².
>
> 1. Derive the field on its axis at distance $x>0$.
> 2. Evaluate it at $x = 0.12$ m.
> 3. What is the field at the center of the hole? Would "a point charge at the center" predict this?

> [!check]- Answer & Why  
> **1.** Use the same ring slices as the disk, but only the radii that actually hold charge, from $a$ to $b$:
>
> $$
> E_x = 2\pi k\sigma x\int_a^b\frac{r\,dr}{(x^2+r^2)^{3/2}} = 2\pi k\sigma\left(\frac{x}{\sqrt{x^2+a^2}} - \frac{x}{\sqrt{x^2+b^2}}\right)
> $$
>
> This also equals the field of a big disk minus the field of a small disk, which is superposition with the missing charge subtracted.
>
> **2.** The two fractions are $12/13$ and $12/20$. So $E_x = (1.13\times10^5)(0.923 - 0.600) = 3.65\times10^4$ N/C, pointing away from the plate.
>
> **3.** At $x=0$ both terms vanish, so $E=0$. A point charge at the center would predict a field that grows without limit as you approach it, which is completely wrong here. Far away ($x$ much larger than $b$), the washer does look like a point charge with $Q=\sigma\pi(b^2-a^2)$.

---

### Retention Anchors

**Decision triggers**

- "The charge is spread along a length or an arc" means $dq=\lambda\,ds$.
- "The charge is spread over a disk" means ring slices with $dq=\sigma\,2\pi r\,dr$.
- "There is a mirror partner" means check which component it cancels.

**Invariants (always true in this procedure)**

- The $dq$ slices add up to exactly the total $Q$.
- Fields add as vectors.
- Far from an object with nonzero net charge, its field approaches that of a point charge.

**Error traps**

| Trap | Quick repair |
| --- | --- |
| Integrating $dE$ sizes | Draw two partner arrows and resolve them first. |
| Placing all the charge at the center | Ask whether P is far compared with the object's size. |
| Treating a changing distance as constant | Ask what differs from one slice to the next. |
| Using the whole circle's length for an arc | Compute $\lambda$ with the length that holds charge. |

**One-line memory:** *Slice, draw, cancel, integrate, check far away.*
