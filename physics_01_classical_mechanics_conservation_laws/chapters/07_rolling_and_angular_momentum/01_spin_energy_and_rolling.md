## Spin Energy and Rolling

### Advance Organizer

**Where you are.** Chapter 7 begins here. You can already track energy with bar charts, find where an object's mass balances, and describe how hard an object is to spin. This unit combines those skills.

**The problem this unit solves.** A ball rolling down a ramp is moving forward *and* turning. Both motions need energy. Your energy bar chart from before has one kinetic bar. A rolling object needs that bar split in two, and the split decides who wins a race.

**Four quick refreshers (one sentence each):**

- **Friction** (ch03.it02): static friction adjusts up to $\mu_s N$ to stop surfaces sliding, and kinetic friction $\mu_k N$ opposes sliding that is already happening.
- **Energy bar charts** (ch04.it04): total energy before equals total energy after, $K_i + U_i = K_f + U_f$, when nothing leaks out.
- **Centre of mass** (ch05.it05): the mass-weighted average position of an object, which moves as if all the mass sat there.
- **Moment of inertia** (ch06.it04): $I = \sum m r^2$ measures how hard an object is to spin, and mass far from the axis counts more.

**New terms, pre-trained.** *Rolling without slipping* ("no-slip") means the spot of the wheel touching the ground never skids along it. *Spin energy* is the kinetic energy an object has because it turns, apart from any motion of its centre.

> [!question] Entry Prediction  
> A thin hoop (a bicycle rim) and a solid disc (a coin-shaped slab) are released from rest at the top of the same ramp, side by side. The hoop is heavier and bigger than the disc. Both roll without slipping.
>
> Before any algebra, commit to one answer: (a) the hoop wins, (b) the disc wins, or (c) they tie. Then say in one sentence what you think decides it.

> [!check]- Answer & Why  
> **(b) The disc wins, whatever the masses and radii are.** Both objects convert the same amount of height energy per unit of mass, but the hoop has all its mass at the rim. Rim mass moves fastest when spinning, so the hoop stores more of its energy as spin and has less left for forward motion. Mass and radius cancel out of the race (you will see this in the worked example). Only the *shape* of the mass distribution matters.

---

### Concrete-to-Abstract Model

#### Step 1: Why a rolling wheel has $v = R\omega$

Picture a roll of tape on a table. As it turns through an angle $\theta$ (in radians), the tape unwinds a length equal to the arc, $R\theta$. The roll's centre moves forward by exactly that much:

$$
\Delta x_{\text{centre}} = R\,\Delta\theta \quad\Longrightarrow\quad v = R\omega
$$

Dividing both sides by $\Delta t$ gives the **no-slip constraint**. Forward speed and spin rate are locked together, so a rolling object has one unknown speed, not two.

#### Step 2: See it in velocity arrows

Each point on a rolling wheel has two velocities that add tip-to-tail. The whole wheel moves forward at $v$. The wheel also spins, and the spin velocity of a rim point has size $R\omega = v$, pointing along the rim.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 270" role="img" aria-label="Velocities of three points on a wheel rolling right without slipping">  
<title>Velocities of three points on a wheel rolling right without slipping (svg_diagram)</title>  
<line x1="20" y1="215" x2="420" y2="215" stroke="currentColor" stroke-width="2" />  
<circle cx="160" cy="145" r="70" fill="none" stroke="currentColor" stroke-width="2" />  
<path d="M130,125 A32,32 0 0 1 190,125" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
<text x="153" y="100" font-size="14" fill="currentColor">ω</text>  
<circle cx="160" cy="145" r="3" fill="currentColor" />  
<line x1="160" y1="145" x2="235" y2="145" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="242" y="150" font-size="14" fill="currentColor">v (centre)</text>  
<circle cx="160" cy="75" r="3" fill="currentColor" />  
<line x1="160" y1="75" x2="310" y2="75" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="318" y="80" font-size="14" fill="currentColor">2v (top)</text>  
<circle cx="160" cy="215" r="5" fill="currentColor" />  
<text x="172" y="240" font-size="14" fill="currentColor">contact point: velocity 0</text>  
</svg>

- **Top:** forward $v$ plus forward spin $v$ gives $2v$.
- **Centre:** only the forward $v$ (the spin velocity of the centre is zero, since it sits on the axis).
- **Contact point:** forward $v$ plus *backward* spin $v$ gives **zero**. For that instant, the patch touching the ground is at rest relative to the ground.

Keep that last fact in mind. It settles the friction question later in this unit.

---

#### Step 3: The energy of spinning

Start with a hoop of mass $M$ and radius $R$ spinning on a fixed axle. Every bit of the hoop sits at the rim, so every bit moves at speed $R\omega$ (the rim relation you already know):

$$
K = \tfrac12 M (R\omega)^2 = \tfrac12 (MR^2)\,\omega^2 = \tfrac12 I\omega^2
$$

For any shape, slice it into small pieces of mass $m_i$ at distance $r_i$ from the axis. Each piece moves at $r_i\omega$, so

$$
K_{\text{spin}} = \sum \tfrac12 m_i (r_i\omega)^2 = \tfrac12 \Big(\sum m_i r_i^2\Big)\omega^2 = \tfrac12 I\omega^2
$$

This is **rotational kinetic energy**. It has the same form as $\tfrac12 mv^2$, with $I$ standing in for mass and $\omega$ for speed.

#### Step 4: Rolling energy is two accounts

A rolling object's pieces move with the centre *and* turn about it. Write each piece's velocity as (centre velocity) + (spin velocity relative to the centre) and square it. The cross term is proportional to $\sum m_i \vec u_i$, where $\vec u_i$ is each piece's velocity relative to the centre. That sum is zero because the centre of mass is, by definition, the mass-weighted average position. What remains is clean:

$$
K_{\text{total}} = \underbrace{\tfrac12 M v_{\text{cm}}^2}_{\text{translation}} + \underbrace{\tfrac12 I\omega^2}_{\text{spin}}
$$

With $I = cMR^2$ and $\omega = v/R$, the spin term becomes $\tfrac12 cMv^2$, and the radius vanishes:

$$
K_{\text{total}} = \tfrac12 M v^2\,(1 + c)
$$

The shape number $c$ comes from where the mass sits. Taking these from your moment-of-inertia unit:

| Shape (uniform, about its centre axis) | $c$ in $I = cMR^2$ | Where the mass sits |
| --- | --- | --- |
| Sliding block (no spin) | 0 | not spinning at all |
| Solid sphere | 2/5 | mass near the middle |
| Solid disc | 1/2 | mass spread evenly |
| Thin hoop | 1 | all mass at the rim |

```mermaid
flowchart TD
  A["Top of ramp: energy stored as Mgh"] -->|"no thermal leak while rolling"| B["Bottom: K_total = Mgh"]
  B --> C["Translation account: ½ M v²"]
  B --> D["Spin account: ½ I ω²"]
  E["No-slip: v = Rω"] -->|"ties spin rate to speed"| D
  F["Shape number c: I = cMR²"] -->|"sets the spin share c/(1+c)"| D
```

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the hoop–disc–sphere race

**Problem.** A hoop, a solid disc, a solid sphere, and a frictionless sliding block start from rest at height $h = 0.50$ m on a ramp. The rolling objects do not slip. Find each one's speed at the bottom, and decide who wins.

**Step 1: Choose the system and snapshots.** The system is one object plus Earth. Snapshot i is at rest at the top, and snapshot f is at the bottom with speed $v$. *Why:* the ramp's normal force does no work, because it is perpendicular to the motion.

**Step 2: Account for friction.** The ball needs static friction to turn, but friction acts at the contact point, which is momentarily at rest (Step 2 above). A force at a point that does not move does zero work. *Why this matters:* no thermal bar appears on the chart.

**Step 3: Write the energy chart.** Bars are rounded to 12 blocks:

| Object | Start: $U = Mgh$ | End: translation $\tfrac12Mv^2$ | End: spin $\tfrac12I\omega^2$ |
| --- | --- | --- | --- |
| Block | ████████████ | ████████████ | none |
| Sphere | ████████████ | █████████ | ███ |
| Disc | ████████████ | ████████ | ████ |
| Hoop | ████████████ | ██████ | ██████ |

**Step 4: Write the equation and solve.**

$$
Mgh = \tfrac12Mv^2 + \tfrac12(cMR^2)\Big(\tfrac{v}{R}\Big)^2 = \tfrac12Mv^2(1+c)
\quad\Longrightarrow\quad v = \sqrt{\frac{2gh}{1+c}}
$$

*Why the cancellation matters:* $M$ and $R$ both vanished. Mass and radius cannot affect the race, but $c$ can.

**Step 5: Put in numbers.** Here $gh = 9.8 \times 0.50 = 4.9\ \text{m}^2/\text{s}^2$.

| Object | $c$ | $v = \sqrt{2(4.9)/(1+c)}$ | Spin share $c/(1+c)$ |
| --- | --- | --- | --- |
| Block | 0 | 3.13 m/s | 0 |
| Sphere | 0.4 | 2.65 m/s | 29% |
| Disc | 0.5 | 2.56 m/s | 33% |
| Hoop | 1 | 2.21 m/s | 50% |

**Step 6: Convert speed to finishing order.** Each object starts from rest and speeds up steadily, so $v^2 = 2ad$ over the same ramp length. A bigger final $v$ means a bigger $a$ and an earlier finish. The order is **block, sphere, disc, hoop**. The "predict before calculating" rule: *the more mass sits far from the axis, the bigger $c$, and the slower the object.*

**Step 7: Check the limits.** At $c = 0$ the formula gives $\sqrt{2gh}$, the plain sliding result. Units: $\sqrt{(\text{m/s}^2)(\text{m})}$ = m/s. ✓

---

#### Faded example 1

> [!question] Faded Step: Rolling Down a Longer Ramp  
> A solid sphere ($c = 2/5$) of radius 0.10 m rolls without slipping from rest down a ramp of height $h = 1.2$ m.
>
> 1. Write the energy equation with the unknown $v$ (Steps 1–4 are done for you: one system, no thermal term, $v = R\omega$).
> 2. Solve for $v$.
> 3. Find $\omega$.
> 4. What fraction of the energy at the bottom is spin?

> [!check]- Answer & Why
>
> 1. $Mgh = \tfrac12Mv^2(1 + \tfrac25)$, so $gh = 0.7\,v^2$.
> 2. $v = \sqrt{\dfrac{9.8 \times 1.2}{0.7}} = \sqrt{16.8} \approx 4.10$ m/s. Radius and mass never entered.
> 3. $\omega = v/R = 4.10 / 0.10 \approx 41$ rad/s. The no-slip constraint is what lets you recover $\omega$.
> 4. Spin share $= c/(1+c) = 0.4/1.4 = 2/7 \approx 29\%$, so about 71% is translation. The fraction does not depend on $h$ or $M$.

#### Misconception repair 1: "All shapes rolling down the same height arrive equally fast"

**Why it feels right.** In free fall, mass and shape do not matter, and Galileo's lesson is that everything lands together. It is tempting to carry that over to ramps.

**Why it fails.** Free fall has one place for energy to go (forward motion). A rolling object has two. The hoop's table row shows 50% of its energy locked in spin, while the sphere puts only 29% there. Same height, same total energy, but the hoop has less left for speed: 2.21 m/s against 2.65 m/s. You can try this at home with a can of soup and a can of ice cream rolling down a tilted board.

#### Misconception repair 2: "Friction in pure rolling drains energy"

**Why it feels right.** Friction is the thing that "drains" energy when you slide a box across the floor.

**Why it fails here.** Friction removes energy only by working *at a point that moves*. Kinetic friction does work against sliding and produces heat equal to $f_k \times$ sliding distance. In pure rolling the contact point has zero velocity, so no sliding distance is accumulated and no heat is made. Friction still *exists*, and it does something useful:

- it slows the centre's gain in translational energy by $f\,d$ (where $d$ is the distance the centre travels);
- it feeds the spin account by exactly the same $f\,d$.

You can check that the amounts match. Torque about the centre gives $fR = I\alpha = cMR^2(a/R)$, so $f = cMa$. Then $f\,d = cM\,(a d) = cM\cdot\tfrac{v^2}{2} = \tfrac12 I\omega^2$, which is the spin energy gained. Friction **moves** energy between accounts without destroying any.

#### Boundary: when the model stops working

| Situation | What changes |
| --- | --- |
| Steep ramp or slick surface | Needed friction exceeds $\mu_s N$, so the object **skids**: $v \ne R\omega$, kinetic friction produces heat, and the clean formula $\sqrt{2gh/(1+c)}$ no longer applies. |
| Moving or deforming surface | Contact point is not at rest relative to the ground, so friction can do work. |
| Check for staying in no-slip | Friction needed $f = Mg\sin\theta\,\dfrac{c}{1+c}$ must be $\le \mu_s Mg\cos\theta$, so we need $\mu_s \ge \tan\theta\,\dfrac{c}{1+c}$. For a hoop that is $\mu_s \ge \tfrac12\tan\theta$. |

The last row is the assume-stick-then-test procedure from friction, applied to rolling.

---

### Exit Check (Production & Transfer)

> [!question] Exit 1: Causal Explanation  
> Two hoops, one of mass 1 kg and radius 0.1 m, the other of mass 5 kg and radius 0.5 m, roll side by side down the same ramp. A friend says the heavy one must win because it "has more energy to spend." Explain in your own words why the race is a tie, and what you would change about the objects to make one of them win.

> [!check]- Answer & Why  
> Each object's total energy $Mgh$ and its energy needs, $\tfrac12Mv^2(1+c)$, both scale with $M$, so mass cancels. Radius cancels too: spin energy is $\tfrac12 cMR^2(v/R)^2 = \tfrac12 cMv^2$. Both hoops have $c = 1$, so both have $v = \sqrt{gh}$ and tie. The heavy one has more energy, but it also has more to move, and the two effects match. To make a winner, change the **shape** so $c$ differs, for example swap one hoop for a solid disc ($c = 0.5$). A smaller $c$ means a smaller spin share and a faster object.

> [!question] Exit 2: Novel Application (Rolling *Up*)  
> A solid sphere ($c = 2/5$) rolls without slipping along a flat floor at 2.0 m/s and then up a ramp, still without slipping. How high above the floor does it get before it stops momentarily? A rule of thumb is "an object moving at $v$ can rise $v^2/2g$." Does that give the right answer here, and why or why not?

> [!check]- Answer & Why  
> At the start, all energy is kinetic with both parts: $K = \tfrac12Mv^2(1+c)$. At the top the sphere is momentarily at rest and *not spinning* ($v = 0 \Rightarrow \omega = 0$ by no-slip), so all of it is $Mgh$:
>
> $$
> h = \frac{v^2(1+c)}{2g} = \frac{(2.0)^2(1.4)}{2(9.8)} \approx 0.29\ \text{m}
> $$
>
> The shortcut $v^2/2g = 0.204$ m is **too low**, because it forgot the spin energy that also gets converted into height. For a sliding block ($c = 0$) the shortcut would be right.

> [!question] Exit 3: Boundary Judgment  
> A solid sphere is slid (not rolled) onto a very rough floor with speed 4.0 m/s and zero spin. For the first moments, is $v = R\omega$ true? Is energy conserved? Name the process that eventually brings the sphere to rolling, and say what happens to the energy that is lost.

> [!check]- Answer & Why  
> No to both. At the start $\omega = 0$ but $v = 4.0$ m/s, so $v \ne R\omega$: the contact point slides forward relative to the floor. The floor therefore exerts kinetic friction. It slows the centre and spins the sphere up until $v = R\omega$. During this skidding the contact point *moves* relative to the floor, so friction does work there and turns mechanical energy into thermal energy equal to $f_k \times$ sliding distance. Once $v = R\omega$ is reached, sliding stops, the contact point is at rest, and the energy leak ends. The no-slip energy model only applies *after* this point.

---

### Retention Anchors

**Core primitives**

- No-slip: $v = R\omega$ (centre speed equals spin speed times radius).
- Spin energy: $K_{\text{spin}} = \tfrac12 I\omega^2$, from summing $\tfrac12 m_i(r_i\omega)^2$.
- Rolling kinetic energy = translation + spin: $\tfrac12Mv_{\text{cm}}^2 + \tfrac12I\omega^2$.
- With $I = cMR^2$: $K_{\text{total}} = \tfrac12Mv^2(1+c)$ and, from rest, $v = \sqrt{2gh/(1+c)}$.

**Causal edges**

- More mass far from the axis → larger $c$ → larger spin share $c/(1+c)$ → less energy left for speed → slower finish.
- Mass and radius cancel; only the shape number $c$ matters.
- Contact point at rest → friction does no work in pure rolling → no thermal term on the chart.
- Friction moves energy from the translation account to the spin account by equal amounts.

**Boundary conditions**

- No-slip rolling needs $\mu_s \ge \tan\theta\,\dfrac{c}{1+c}$ on a ramp. Steeper or slicker means skidding.
- Skidding breaks $v = R\omega$ and dissipates energy as $f_k \times$ sliding distance.
- The "static friction does no work" claim holds only on a **fixed surface** where the contact point is truly at rest.
