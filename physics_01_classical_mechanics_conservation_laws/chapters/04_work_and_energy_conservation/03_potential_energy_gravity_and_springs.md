## Potential Energy: Gravity and Springs

### Advance Organizer

**Where this fits.** In the previous unit you learned that the net work on an object equals its change in kinetic energy, $W_{net} = \Delta K$. That is a bookkeeping rule for motion. This unit asks a new question: when gravity or a spring does work on an object, can that work be *stored* and later recovered, instead of being spent and gone?

**The problem it solves.** Computing work normally requires knowing the whole path and how the force changes along it. For two special forces, gravity near Earth and an ideal spring, the work depends only on where the motion starts and ends. That lets you replace the path with one number attached to the *arrangement* of things, called **potential energy** (energy stored in an arrangement of objects, written $U$). The next unit will combine $U$ with kinetic energy to follow a whole motion. Here you only build and understand $U$.

**Units reminder.** The unit of energy is the joule: $1\ \text{J} = 1\ \text{N·m} = 1\ \text{kg·m}^2/\text{s}^2$.

**Three ideas to build:**

1. **Path-independent (conservative) work:** work that depends only on start and end positions.
2. **Gravitational $mgh$** with a zero level you choose.
3. **Spring $\tfrac12 kx^2$,** found as the area of a triangle.

---

> [!question] Entry Prediction  
> You raise a 2.0 kg crate by 1.5 m, slowly and steadily, in two ways:  
> **(A)** straight up by hand;  
> **(B)** pushing it up a frictionless ramp tilted 30° above horizontal. The ramp is 3.0 m long, so it also ends up 1.5 m higher.
>
> Gravity does negative work in both cases, because it pulls down while the crate moves up. Commit to a prediction: is gravity's work (A) bigger in size, (B) bigger in size, or (C) the same? Write your guess and a one-line reason before opening the answer.

> [!check]- Answer & Why  
> **(C) the same: −29.4 J in both cases.** In (B) the path is twice as long, but gravity only pulls *straight down*, so only the *vertical* part of the motion matters. The extra length of the ramp is mostly sideways travel, where gravity does no work. Both routes climb the same 1.5 m, so gravity's work is the same. The calculation is just below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete 1: lifting a book straight up

**Worked Example 1.** A 2.0 kg book is lifted slowly from the floor to a shelf 1.5 m up. How much work does gravity do?

1. **Choose a sign convention:** up is positive. Gravity's force is $-mg$ (weight, from the established $mg$), where $mg = (2.0)(9.8) = 19.6$ N, pointing down. *Why:* one convention for the whole trip keeps signs honest.
2. **Displacement** is $+1.5$ m (up).
3. **Work = force along the displacement × displacement:** $W_g = (-19.6\ \text{N})(+1.5\ \text{m}) = -29.4\ \text{J}$. *Why:* the force points opposite the motion, so the work is negative. Gravity is "taking" energy from the lifter's effort.

Now flip the viewpoint. Your lift put 29.4 J of work into the book–Earth pair. If you let go, gravity can give that back. We record this by defining the **change in potential energy** as minus the work the force did:

$$
\Delta U = -W_{\text{by the force}}
$$

Here $\Delta U = -(-29.4) = +29.4$ J. The minus sign matters: when the force does negative work (you pushed against it), stored energy goes *up*.

#### Concrete 2: the ramp (the entry prediction)

**Worked Example 2.** The same crate-type load, 2.0 kg, goes up a frictionless 30° ramp of length 3.0 m. Use work as a dot product (force × displacement × cosine of the angle between them).

1. Gravity points down. The displacement points up along the ramp, 30° above horizontal. The angle between "straight down" and "up the ramp" is $90° + 30° = 120°$. *Why:* straight down is 90° from horizontal, and the ramp direction sits another 30° beyond that.
2. $W_g = (19.6)(3.0)\cos 120° = (19.6)(3.0)(-0.5) = -29.4\ \text{J}$.

| Route | Path length | Height gained | Gravity's work |
| --- | --- | --- | --- |
| (A) straight up | 1.5 m | 1.5 m | −29.4 J |
| (B) 30° ramp | 3.0 m | $3.0 \sin 30° = 1.5$ m | −29.4 J |

Both routes agree. Next, the reason.

---

#### Representational: why only height matters

Any path, however winding, can be approximated by many tiny straight pieces (summing thin strips, as with area under a graph). Take a staircase path as the simplest case:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 240" role="img" aria-label="Staircase path with vertical rises h1, h2, h3 summing to total height h (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Staircase path: only vertical pieces matter for gravity (svg_diagram)</title>  
<polyline points="40,200 100,200 100,160 160,160 160,120 220,120 220,60 280,60" fill="none" stroke="currentColor" stroke-width="2.5" />  
<line x1="40" y1="200" x2="40" y2="215" stroke="currentColor" stroke-width="1" />  
<line x1="300" y1="200" x2="300" y2="60" stroke="currentColor" stroke-width="1.5" />  
<line x1="280" y1="200" x2="300" y2="200" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3" />  
<line x1="280" y1="60" x2="300" y2="60" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3" />  
<text x="108" y="184">h₁</text>  
<text x="168" y="144">h₂</text>  
<text x="228" y="96">h₃</text>  
<text x="306" y="135">h = h₁+h₂+h₃</text>  
<text x="48" y="217">flat pieces: gravity does no work</text>  
<text x="40" y="30">start (bottom) → end (top); gravity pulls down</text>  
</svg>

For each vertical piece of rise $h_k$, gravity's work is $-mg\,h_k$. For each flat piece, gravity is perpendicular to the motion ($\cos 90° = 0$), so its work is zero. Adding the pieces:

$$
W_g = -mg\,h_1 - mg\,h_2 - mg\,h_3 = -mg\,(h_1+h_2+h_3) = -mg\,h
$$

Nothing about the horizontal layout survives. A curved path is just a staircase with infinitely thin steps, so the result holds for any path.

---

#### Abstract: the rules

**Path-independent (conservative) work.** A force whose work between two points depends only on those points, not on the route, is called **conservative**. Gravity near Earth and an ideal spring both qualify. A quick test: if the force does *zero total work on any round trip back to the start*, it is conservative.

**Gravitational potential energy.** With $h$ measured upward from a chosen zero level:

$$
\Delta U_g = +mg\,\Delta h \qquad\Longrightarrow\qquad U_g = mgh
$$

Dimension check: $\text{kg}\cdot(\text{m/s}^2)\cdot\text{m} = \text{kg·m}^2/\text{s}^2 = \text{J}$ ✓.

#### You choose the zero

Only *differences* in $U$ ever matter, because the work (and so $\Delta U$) depends on $\Delta h$. So you may put $h=0$ wherever is convenient. For the 2.0 kg book ($mg = 19.6$ N):

| Zero level placed at | Book on shelf, $U$ | Book on floor, $U$ | Difference (shelf − floor) |
| --- | --- | --- | --- |
| the floor | $+29.4$ J | $0$ | 29.4 J |
| a table top 0.75 m up | $+14.7$ J | $-14.7$ J | 29.4 J |
| the shelf itself | $0$ | $-29.4$ J | 29.4 J |

The labels change, but the difference never does, and the difference is what produces physical effects.

---

#### Spring: concrete → picture → rule

From the previous units: an ideal spring pulls back with restoring force $F = -kx$, where $x$ is the displacement from its natural (relaxed) length and $k$ is the stiffness in N/m (the slope of the $F$–$x$ graph).

**Worked Example 3.** A spring with $k = 200$ N/m is stretched slowly from $x=0$ to $x = 0.10$ m. How much work does the spring do?

1. The spring's force *changes* as it stretches: 0 N at the start, $200 \times 0.10 = 20$ N at the end. So we cannot use "force × displacement" with one force value. Work for a variable force is the area under the $F$–$x$ graph.
2. We use the size of the force, $kx$. The spring's force points opposite the displacement, so its work is negative.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 240" role="img" aria-label="Spring force magnitude versus stretch; shaded triangle has area one half k x squared (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Spring force vs stretch: triangle area = ½kx² (svg_diagram)</title>  
<line x1="50" y1="200" x2="330" y2="200" stroke="currentColor" stroke-width="1.5" />  
<line x1="50" y1="200" x2="50" y2="20" stroke="currentColor" stroke-width="1.5" />  
<polygon points="50,200 270,200 270,60" fill="currentColor" fill-opacity="0.2" stroke="currentColor" stroke-width="2" />  
<line x1="270" y1="200" x2="270" y2="206" stroke="currentColor" stroke-width="1.5" />  
<text x="266" y="222">x</text>  
<text x="190" y="236">stretch (m)</text>  
<text x="8" y="30">F (N)</text>  
<text x="278" y="132">kx</text>  
<text x="170" y="186" text-anchor="middle">area = ½ · x · kx</text>  
<text x="56" y="52">slope = k</text>  
</svg>

3. **Triangle area** $= \tfrac12 \times \text{base} \times \text{height} = \tfrac12 (x)(kx) = \tfrac12 kx^2$. Numbers: $\tfrac12(0.10)(20) = 1.0$ J.
4. So the spring does $W = -1.0$ J, and $\Delta U = +1.0$ J. Using the rule $\Delta U = -W$:

$$
U_s = \tfrac12 k x^2 \quad(\text{zero at natural length})
$$

Dimension check: $(\text{N/m})\cdot\text{m}^2 = \text{N·m} = \text{J}$ ✓. Between two stretches $x_1$ and $x_2$: $\Delta U_s = \tfrac12 k (x_2^2 - x_1^2)$. The square-law scaling is striking: doubling the stretch makes the stored energy **four** times larger. Compression stores energy by the same formula, because $x^2$ is positive whether $x$ is positive or negative.

---

#### Faded Example 1 (gravity)

> [!question] Faded Example 1  
> A 3.0 kg bag is raised 0.80 m from a table top. Take the table top as zero height. Fill in the blanks:
>
> 1. Weight $mg = (3.0)(9.8) = \_\_\_$ N.
> 2. $\Delta h = \_\_\_$ m, so $\Delta U_g = mg\,\Delta h = \_\_\_$ J.
> 3. What would $U_g$ of the bag be if the zero were instead placed on the floor 0.90 m *below* the table top, and the bag is now at the raised position?

> [!check]- Answer & Why
>
> 1. $mg = 29.4$ N.
> 2. $\Delta h = +0.80$ m, so $\Delta U_g = (29.4)(0.80) = 23.5 \approx 24$ J. Stored energy rises because you lifted against gravity.
> 3. The raised bag is $0.90 + 0.80 = 1.70$ m above the new zero, so $U_g = (29.4)(1.70) \approx 50$ J. The value differs from before, but the change from lifting is still 24 J. The zero is a bookkeeping choice, not physics.

#### Faded Example 2 (spring)

> [!question] Faded Example 2  
> A spring with $k = 500$ N/m is *compressed* by 0.040 m. (a) Find $U_s$. (b) Find the change in $U_s$ if it is then pulled from that compression to a *stretch* of 0.040 m. (c) Sketch which $F$–$x$ shape (a triangle on which side of the axis?) applies to a compression.

> [!check]- Answer & Why  
> (a) $U_s = \tfrac12 (500)(0.040)^2 = \tfrac12 (500)(0.0016) = 0.40$ J.  
> (b) $\Delta U_s = 0$. Stretch and compression of equal size give the same $x^2$, so the spring stores the same energy.  
> (c) For compression, $x<0$ and the spring pushes in the $+x$ direction, so the force-versus-position graph lies on the opposite side of both axes, but it is still a triangle of the same area. Area, and so stored energy, is positive either way.

---

### First-Principles Mechanism & Misconceptions

**The causal chain.** Gravity (or the spring) pulls with a force that depends only on *position*. Position-only forces do work you can add up piece by piece, and for gravity and the spring the sum depends only on the end positions. When work depends only on end positions, you can *name* an amount of energy for each arrangement, so the work of any trip is just a difference of those amounts. That named amount is $U$.

**Boundary conditions (when this model works and when it breaks):**

- $mgh$ assumes **uniform $g$**: fine for heights tiny compared with Earth's 6.4 × 10⁶ m radius. For a satellite's altitude it breaks, because gravity weakens with distance.
- $\tfrac12 kx^2$ assumes an **ideal spring**, meaning $F = -kx$ holds. A spring stretched past its elastic limit no longer follows the straight-line graph.
- **Friction has no potential energy.** Its work depends on the path, so no "stored amount" exists. (Contrasting cases show this.)

#### Misconception 1: "Potential energy belongs to one object"

> [!question] Predict  
> A 2.0 kg rock is lifted 1.5 m in deep space, far from any planet. How much $U_g$ did the rock "gain"? Predict before opening.

> [!check]- Refute & Repair  
> **Refute:** None. With no Earth (or other large mass) nearby, there is no gravitational pull, so no work is done against it and nothing is stored. If $U_g$ were a property of the rock alone, the rock would have it anywhere.  
> **Repair:** $U_g$ belongs to the **Earth–rock pair**, as stored energy in their *separation*. Saying "the rock's potential energy" is shorthand for the pair. The same holds for a spring: the stored energy lives in the stretched-spring configuration, not in an attached block alone.

#### Misconception 2: "Potential energy can't be negative"

> [!question] Predict  
> A book sits on the floor. The zero level is set on the shelf above it. Is the book's $U_g$ positive, zero, or negative?

> [!check]- Refute & Repair  
> **Refute:** It is **negative**. With the zero on the shelf, the book is at $h = -1.5$ m, so $U_g = (19.6)(-1.5) = -29.4$ J.  
> **Repair:** The sign of $U$ only says "below or above my chosen zero." Negative $U$ is perfectly ordinary. The physically meaningful quantity is the *change*, $\Delta U$, which does not depend on where you set the zero.

---

### Contrasting Cases

| Case | Force | Route detail | Work by that force | Same endpoints, different route → same work? |
| --- | --- | --- | --- | --- |
| **A.** Book lifted straight up 1.5 m | gravity ($mg = 19.6$ N) | 1.5 m path | −29.4 J | ✅ yes |
| **B.** Crate up 30° ramp, 3.0 m | gravity ($mg = 19.6$ N) | 3.0 m path, same 1.5 m rise | −29.4 J | ✅ yes |
| **C.** Spring stretched 0 → 0.10 m ($k=200$ N/m) | spring | any back-and-forth path ending at 0.10 m | −1.0 J net | ✅ yes |
| **Non-example.** Block dragged on a table, $\mu_k=0.30$, $m=2.0$ kg | kinetic friction ($0.30 \times 19.6 = 5.88$ N) | straight 2.0 m vs. detour of 3.0 m between the same two points | −11.8 J vs −17.6 J | ❌ **no** |

In the non-example, friction always opposes the motion, so its work is $-5.88 \times (\text{distance slid})$. The longer detour costs more. Check the round-trip test: slide the block 2.0 m and back, and friction does $-11.8 - 11.8 = -23.5$ J, not zero. A force that does *negative work on every loop* cannot be "stored and returned," so friction has **no potential energy**. Speed-dependent drag fails the same way, since it always opposes the motion.

**What the cases share:** gravity and the spring depend on *where* things are. Friction depends on *how you got there*.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why the work gravity does on an object depends only on the start and end heights, even if the path is curvy. Then state how $\Delta U$ is defined from work.

> [!check]- Answer & Why  
> Break the path into tiny straight pieces. Gravity points straight down, so it does work $-mg \times (\text{vertical rise})$ on each piece and zero on sideways pieces. Adding the rises gives the total height change $h$, so $W_g = -mg\,h$ regardless of route. Then $\Delta U = -W_{\text{by the force}}$, so lifting 1.5 m gives $+mg\,\Delta h$.

> [!question] 2. Discrimination  
> Which of these forces has a potential energy you can define? (a) gravity on a ball near Earth's surface, (b) an ideal spring's force, (c) kinetic friction of a sliding crate, (d) air drag on a falling ball (grows with speed). For each, give the deciding reason.

> [!check]- Answer & Why  
> (a) Yes and (b) yes: both depend only on position, and their round-trip work is zero. (c) No and (d) no: both always oppose the motion, so a round trip gives negative work, and the work depends on the path length, not just the endpoints.

> [!question] 3. Novel transfer  
> A 70 kg hiker climbs a winding trail from 1200 m to 1500 m elevation. (a) Find $\Delta U_g$. (b) With sea level as zero, what is $U_g$ at the start? (c) A strip chart of a spring test shows force reaching 30 N when stretched 0.15 m, along a straight-line graph from zero. Find $k$ and the stored energy $U_s$ at that stretch, using the *triangle area* directly.

> [!check]- Answer & Why  
> (a) $\Delta h = 300$ m, so $\Delta U_g = (70)(9.8)(300) = 2.06 \times 10^5 \approx 2.1 \times 10^5$ J. The winding doesn't matter, only the 300 m of climb.  
> (b) $U_g = (70)(9.8)(1200) = 8.2 \times 10^5$ J.  
> (c) $k$ = slope = $30/0.15 = 200$ N/m. Area $= \tfrac12 (0.15)(30) = 2.25$ J. Check with the formula: $\tfrac12(200)(0.15)^2 = 2.25$ J ✓. The uniform-$g$ assumption is fine over 300 m.

> [!question] 4. Spiral link (Hooke's law and work as a dot product)  
> A 5.0 kg sled is pulled 4.0 m up a frictionless 20° slope. (a) Using work as a dot product, find gravity's work along the slope. (b) Verify with $\Delta U = mg\,\Delta h$. (c) Which part of the Hooke's-law graph from ch03 told you the spring's $k$ in problem 3?

> [!check]- Answer & Why  
> (a) The angle between gravity and the displacement is $90° + 20° = 110°$. $W_g = (49)(4.0)\cos 110° = (49)(4.0)(-0.342) = -67$ J.  
> (b) $\Delta h = 4.0 \sin 20° = 1.37$ m, so $\Delta U = (49)(1.37) = 67$ J, which equals $-W_g$ ✓.  
> (c) The *slope* of the $F$–$x$ graph, which is $k$. The *area* under it is the work, which is what this unit used.

---

### Retention Anchors

**Lean primitives**

- $\Delta U = -W_{\text{by the force}}$; potential energy is defined only for forces with path-independent (conservative) work.
- Gravity near Earth: $U_g = mgh$, with $h$ from a zero level you choose.
- Spring: $U_s = \tfrac12 kx^2$ from the area of the triangle under $F = kx$, with $x$ measured from natural length.
- Energy unit: joule, $1\ \text{J} = 1\ \text{N·m}$.

**Causal edges**

- Force depends only on position → work depends only on endpoints → we can name a stored amount $U$ for each arrangement.
- Gravity pulls straight down → only vertical rise matters → $W_g = -mg\,h$.
- Spring force grows linearly with stretch → $F$–$x$ area is a triangle → $U_s \propto x^2$ (double the stretch, quadruple the energy).

**Refuted misconceptions**

- ❌ "Potential energy belongs to one object." ✅ It belongs to the *pair* (or configuration); no Earth, no gravitational $U$.
- ❌ "$U$ can't be negative." ✅ The zero is your choice; only $\Delta U$ is physical.
- ❌ "Every force has a potential energy." ✅ Friction and drag depend on path, so they have none.

**Boundaries:** $mgh$ needs uniform $g$ (near Earth); $\tfrac12 kx^2$ needs an ideal Hooke's-law spring.
