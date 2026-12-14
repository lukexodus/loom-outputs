## Friction and the Full Energy Ledger

### Advance Organizer

**Goal:** Solve a problem in which something slides on a rough surface, and possibly gets pushed or driven, by keeping a complete energy ledger. The ledger should account for every joule (J, the unit of energy; $1\ \text{J} = 1\ \text{N}\cdot\text{m}$).

**Two quick refreshers:**

- **Friction (ch03.it02):** A sliding object feels kinetic friction $f_k = \mu_k N$, pointing opposite to the sliding. Here $N$ is the normal force and $\mu_k$ is the friction coefficient.
- **Bar charts (ch04.it04):** When only gravity and springs do work, we compare two snapshots with $K_i + U_i = K_f + U_f$. $K$ is kinetic energy and $U$ is stored (potential) energy.

**The problem:** That last equation silently assumes no friction and nobody pushing. Today we add three ledger entries so it works on rough surfaces and with pushers or motors:

1. **Thermal energy** from sliding, $E_{th} = f_k \times (\text{sliding distance})$
2. **External work** across the system boundary
3. **Total energy accounting**, which ties the entries into one balanced equation

**Use this procedure when** a scenario asks for a speed, distance, or height and involves sliding on a rough surface, a push or pull from something outside the objects, or both.

**Defaults used throughout:** $g = 9.8\ \text{m/s}^2$ and no air resistance.

---

> [!question] Entry Prediction  
> A 2.0 kg block slides at 6.0 m/s across a rough horizontal floor and comes to rest. Its kinetic energy goes from $\tfrac12(2.0)(6.0)^2 = 36\ \text{J}$ to $0$. The floor is level, so $U$ never changes.
>
> Try the old equation $K_i + U_i = K_f + U_f$ on this scenario. What goes wrong? Then predict: where did the 36 J go? (a) It was destroyed. (b) It went into the floor as stored push. (c) Something else.

> [!check]- Answer & Why  
> The old equation gives $36 + U = 0 + U$, which says $36 = 0$. That is impossible, so the equation is missing an entry, not wrong about nature.
>
> The 36 J is not destroyed. It becomes thermal energy, meaning the block and floor surfaces end up slightly warmer. You can feel this by rubbing your palms together hard. The *mechanical* energy ($K + U$) dropped, but the *total* energy did not. We now learn how to book the missing entry.

---

### Conceptual Why + Worked Example

#### Why friction "removes" mechanical energy

Treat force and displacement as arrows. The work done by a force is the force arrow projected onto the displacement arrow, $W = \vec F\cdot\vec d$. Kinetic friction points *opposite* to the block's motion, so the angle between the arrows is $180^\circ$ and the projection is negative:

$$
W_{\text{friction on block}} = f_k\, d \cos 180^\circ = -f_k\, d
$$

By the work–energy result, the block's kinetic energy falls by exactly $f_k d$. That is a statement about the block alone. The ledger asks the bigger question: where did that energy end up?

#### The three ledger entries

**1. Thermal energy.** Experiments with sliding and rubbing find that the surfaces warm. We book this as

$$
E_{th} = f_k \times s_{\text{slide}}
$$

where $s_{\text{slide}}$ is the distance the two surfaces slide *past each other*. $E_{th}$ is never negative. It is a bookkeeping entry for warmed surfaces, shared between block and floor in ways that depend on the materials. We never need to split it.

**2. External work.** Choose a **system**, meaning the objects whose energy you track. The **boundary** is the imaginary line around them. Anything outside that line, such as a person pushing, a motor, or a rope pulled by a winch, can transfer energy across it. We call that transfer $W_{ext} = F_\parallel\, d$ (force component along the displacement, times displacement). It is positive if the outside agent adds energy and negative if it takes energy out.

**3. Total accounting.** Put it together:

$$
\boxed{K_i + U_i + W_{ext} = K_f + U_f + E_{th}}
$$

Energy in, plus energy already there, equals energy at the end plus energy that went into heat.

> [!warning] Don't double count  
> Choose the system as **block + surface + Earth (+ spring if present)**. Gravity and spring forces are then handled by $U$, and friction is handled by $E_{th}$. Do **not** also write them as work terms. Only *outside* agents appear in $W_{ext}$.

```mermaid
flowchart LR
  OUT["Outside agent (pusher, motor)"] -->|"W_ext: + adds, - removes"| SYS
  subgraph SYS["System: block + surface + Earth + spring"]
    K["K: motion"]
    U["U: height, spring stretch"]
    TH["E_th: warmed surfaces"]
    K <-->|"gravity, spring"| U
    K -->|"sliding friction (one-way)"| TH
    U -->|"sliding friction (one-way)"| TH
  end
```

#### Anchor: the stopping block, fully booked

System: block + floor. Snapshots: *initial* (6.0 m/s) and *final* (at rest). No outside pusher, so $W_{ext} = 0$.

- $f_k = \mu_k N$. On a level floor, $N = mg$, so with $\mu_k = 0.30$: $f_k = 0.30 \times 2.0 \times 9.8 = 5.88\ \text{N}$.
- Ledger: $36 + 0 + 0 = 0 + 0 + 5.88\,s$, so $s = 36/5.88 = 6.12\ \text{m}$.

**Cross-check with Newton's second law ($\Sigma F = ma$):** $a = 5.88/2.0 = 2.94\ \text{m/s}^2$ (slowing), and $v^2 = 2as$ gives $s = 36/(2\times2.94) = 6.12\ \text{m}$. ✓ Two independent methods agree, and the ledger shows where all 36 J went.

> [!tip] Refuting the two misconceptions  
> **"Friction destroys energy."** No. The 36 J reappears as $E_{th}$, with warmer surfaces as evidence.  
> **"Energy is conserved only without friction."** No. The *total* always balances. Only the *mechanical* share ($K + U$) shrinks.

---

#### Full Worked Example: a pushed crate on a rough ramp

A 10 kg crate starts at rest at the bottom of a $30^\circ$ ramp that is 4.0 m long (measured along the slope). $\mu_k = 0.20$. A worker pushes with a constant 80 N force parallel to the slope. Find the crate's speed at the top.

**Step 1: System and snapshots.** The system is crate + ramp + Earth. *Initial:* at rest at the bottom. *Final:* at the top, moving. The worker is outside the boundary, so the worker's push is $W_{ext}$.  
*Why:* naming the boundary first tells us which forces become ledger entries and which stay as $U$.

**Step 2: Height gained.** Take the bottom as $U = 0$. $h = 4.0\sin30^\circ = 2.0\ \text{m}$, so $U_f = mgh = 10 \times 9.8 \times 2.0 = 196\ \text{J}$.  
*Why:* only height matters for gravity's stored energy, so we need the vertical part of the 4.0 m.

**Step 3: External work.** The push is parallel to the motion, so $W_{ext} = 80 \times 4.0 = 320\ \text{J}$.  
*Why:* the projection of force onto displacement is the whole force when the arrows align.

**Step 4: Thermal energy.** First, the normal force. It balances only the part of weight pressing *into* the slope: $N = mg\cos30^\circ = 98 \times 0.866 = 84.9\ \text{N}$. Then $f_k = 0.20 \times 84.9 = 16.97\ \text{N}$, and $E_{th} = 16.97 \times 4.0 = 67.9\ \text{J}$.  
*Why:* the crate slides 4.0 m relative to the ramp, so $s_{\text{slide}} = 4.0\ \text{m}$.

> [!warning] Normal force is not mg here  
> Using $N = mg = 98\ \text{N}$ would give $E_{th} = 78.4\ \text{J}$, which is about 15% too large. On a slope, $N = mg\cos\theta$.

**Step 5: Ledger.** $0 + 0 + 320 = K_f + 196 + 67.9$, so $K_f = 56.1\ \text{J}$.

**Step 6: Solve.** $\tfrac12(10)v^2 = 56.1$, so $v^2 = 11.22$ and $v = 3.35\ \text{m/s}$.

**Step 7: Cross-check with forces along the slope.** $\Sigma F = 80 - mg\sin30^\circ - f_k = 80 - 49 - 16.97 = 14.03\ \text{N}$, so $a = 1.403\ \text{m/s}^2$. Then $v^2 = 2(1.403)(4.0) = 11.22$. ✓

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 270" role="img" aria-label="(svg_diagram) Energy ledger for the pushed crate: 320 J in equals 196 J potential plus 67.9 J thermal plus 56.1 J kinetic">  
 <title>(svg_diagram) Energy ledger for the pushed crate</title>  
 <line x1="30" y1="220" x2="530" y2="220" stroke="currentColor" stroke-width="1.5" />  
 <rect x="70" y="60" width="90" height="160" fill="`#cfe3f7`" stroke="`#1f4e79`" stroke-width="1.5" />  
 <text x="115" y="145" text-anchor="middle" font-size="14" fill="#000">W_ext</text>  
 <text x="115" y="50" text-anchor="middle" font-size="14" fill="currentColor">320 J in</text>  
 <text x="245" y="150" text-anchor="middle" font-size="30" fill="currentColor">=</text>  
 <rect x="330" y="122" width="90" height="98" fill="`#d9ead3`" stroke="`#38761d`" stroke-width="1.5" />  
 <rect x="330" y="88" width="90" height="34" fill="`#f4cccc`" stroke="`#990000`" stroke-width="1.5" />  
 <rect x="330" y="60" width="90" height="28" fill="`#fff2cc`" stroke="`#7f6000`" stroke-width="1.5" />  
 <text x="430" y="76" font-size="14" fill="currentColor">K_f = 56.1 J</text>  
 <text x="430" y="109" font-size="14" fill="currentColor">E_th = 67.9 J</text>  
 <text x="430" y="175" font-size="14" fill="currentColor">U_f = 196 J</text>  
 <text x="115" y="245" text-anchor="middle" font-size="13" fill="currentColor">Energy put in</text>  
 <text x="375" y="245" text-anchor="middle" font-size="13" fill="currentColor">Where it ended up</text>  
</svg>

The left bar equals the right bar, so every joule is accounted for.

---

### Faded Example

A 3.0 kg box is released from rest at the top of a $30^\circ$ ramp that is 5.0 m long. $\mu_k = 0.25$ on both the ramp and the horizontal floor at the bottom (the box transitions smoothly onto the floor). Nobody pushes the box.

> [!question] Part (a): speed at the bottom of the ramp  
> **Step 1.** System: box + ramp + Earth. $W_{ext} = $ ___ (why?).  
> **Step 2.** Take the bottom as $U = 0$. $h = 5.0\sin30^\circ = $ ___ m, so $U_i = mgh = $ ___ J.  
> **Step 3.** $N = mg\cos30^\circ = $ ___ N, so $f_k = $ ___ N, and $E_{th} = f_k \times $ ___ $=$ ___ J.  
> **Step 4.** Ledger: $0 + U_i + W_{ext} = K_f + 0 + E_{th}$, so $K_f = $ ___ J, and $v = $ ___ m/s.

> [!check]- Answer & Why (a)  
> **Step 1:** $W_{ext} = 0$, because nothing outside the system pushes. Gravity and friction are already handled by $U$ and $E_{th}$.  
> **Step 2:** $h = 2.5\ \text{m}$, and $U_i = 3.0 \times 9.8 \times 2.5 = 73.5\ \text{J}$.  
> **Step 3:** $N = 29.4 \times 0.866 = 25.46\ \text{N}$ (not 29.4), $f_k = 6.37\ \text{N}$, and $E_{th} = 6.37 \times 5.0 = 31.8\ \text{J}$.  
> **Step 4:** $K_f = 73.5 - 31.8 = 41.7\ \text{J}$. Then $v^2 = 2(41.7)/3.0 = 27.8$, so $v \approx 5.27\ \text{m/s}$.
>
> *Why:* Of the 73.5 J of stored energy that was released, about 43% (31.8 J) became heat, and the rest became motion. Cross-check: $a = g(\sin30^\circ - \mu_k\cos30^\circ) = 9.8(0.5 - 0.2165) = 2.78\ \text{m/s}^2$, and $v^2 = 2(2.78)(5.0) = 27.8$. ✓

> [!question] Part (b): how far does the box slide along the floor before stopping?  
> Start with the box at the bottom, moving at 5.27 m/s. Write the new snapshots yourself: initial *K* = ___ J, final *K* = ___ J. On the floor, $N = $ ___ N, so $f_k = $ ___ N. Then $s = $ ___ m.

> [!check]- Answer & Why (b)  
> Initial $K = 41.7\ \text{J}$ (carried over from part (a)), and final $K = 0$. On the level floor $N = mg = 29.4\ \text{N}$, so $f_k = 0.25 \times 29.4 = 7.35\ \text{N}$ (larger than on the ramp, because $N$ is larger without the tilt). The ledger gives $41.7 = 7.35\,s$, so $s \approx 5.67\ \text{m}$.
>
> *Why:* The 73.5 J of stored energy ended up entirely as heat: 31.8 J on the ramp and 41.7 J on the floor, a total of 73.5 J. ✓ Starting from rest at height, with no outside pusher, all the initial energy has to end up as heat once the box stops.

---

### Boundary Conditions & Failure Modes

The thermal entry $E_{th} = f_k \times s_{\text{slide}}$ is a model, and it has limits.

| Situation | Does $f_k \times s$ give the thermal energy? | Why |
| --- | --- | --- |
| Block sliding on a fixed surface, constant $f_k$ | **Yes** | The standard case. |
| Surfaces in contact but **not slipping** | **No thermal term** | Static friction can push on an object, but the contact point does not slide, so this contact generates no $E_{th}$. |
| Block on a *moving* surface (like a conveyor belt) | Use **relative** sliding distance | Heat depends on how far the surfaces slide *past each other*, not on the distance measured from the ground. |
| Drag that depends on speed (air, water) | **No** | The formula needs a constant $f_k$. Speed-dependent drag needs a different approach, such as stepping through time. |
| Path goes out and back | Use **total path length** | $s_{\text{slide}}$ adds up all the sliding, not just net displacement. |

> [!question] Boundary check  
> (a) A block slides 2.0 m to the right across a rough floor, then is pushed so it slides 2.0 m back to its starting point. Its net displacement is 0. Is $E_{th}$ zero? (b) A box rides on the bed of a truck without slipping while the truck speeds up. Static friction pushes the box forward. Does that contact produce thermal energy?

> [!check]- Answer & Why  
> (a) **No, $E_{th}$ is not zero.** The block slid 4.0 m in total, so $E_{th} = f_k \times 4.0$. Friction does not return energy on the way back, because it always opposes the current motion. That is why we call it path-dependent: the thermal bill grows with the total sliding.
>
> (b) **No.** The box and truck bed do not slide past each other, so $s_{\text{slide}} = 0$ for that contact. Static friction does move energy into the box's $K$, but that is $W_{ext}$ from the truck, not a heat entry.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A 4.0 kg crate starts at rest on a level floor with $\mu_k = 0.40$. A person pushes it with a constant horizontal 30 N force for 5.0 m. Using the ledger, find the crate's speed at the end of the push. Then confirm your answer with $\Sigma F = ma$.

> [!check]- Answer & Why  
> System: crate + floor. Level floor, so $U$ doesn't change, and the person is outside, so $W_{ext} = 30 \times 5.0 = 150\ \text{J}$. $N = mg = 39.2\ \text{N}$, so $f_k = 0.40 \times 39.2 = 15.68\ \text{N}$ and $E_{th} = 15.68 \times 5.0 = 78.4\ \text{J}$.
>
> Ledger: $0 + 0 + 150 = K_f + 0 + 78.4$, so $K_f = 71.6\ \text{J}$. Then $v^2 = 2(71.6)/4.0 = 35.8$, so $v \approx 5.98\ \text{m/s}$.
>
> Check: $\Sigma F = 30 - 15.68 = 14.32\ \text{N}$, so $a = 3.58\ \text{m/s}^2$ and $v^2 = 2(3.58)(5.0) = 35.8$. ✓
>
> *Why:* The person put in 150 J. About half (78.4 J) became heat, and the rest (71.6 J) became motion.

> [!question] Transfer: a new setting  
> A 0.50 kg block slides along a rough horizontal track with $\mu_k = 0.20$ and runs into a horizontal spring (stiffness $k = 200\ \text{N/m}$, relaxed length at the point of contact). The block compresses the spring by 0.10 m and stops momentarily. The track is rough for the entire 0.10 m of compression. Recall that a spring stores $U = \tfrac12 kx^2$. Find the block's speed at the moment it touched the spring.

> [!check]- Answer & Why  
> System: block + track + spring. No outside agent, so $W_{ext} = 0$. Snapshots: *initial* at first touch (spring relaxed, so $U_i = 0$, $K_i$ unknown), and *final* at maximum compression ($K_f = 0$, $U_f = \tfrac12(200)(0.10)^2 = 1.0\ \text{J}$).
>
> Friction: $f_k = 0.20 \times 0.50 \times 9.8 = 0.98\ \text{N}$, and $E_{th} = 0.98 \times 0.10 = 0.098\ \text{J}$.
>
> Ledger: $K_i + 0 + 0 = 0 + 1.0 + 0.098$, so $K_i = 1.098\ \text{J}$. Then $v^2 = 2(1.098)/0.50 = 4.39$, so $v \approx 2.10\ \text{m/s}$.
>
> *Why:* Without friction the answer would be $v = \sqrt{2(1.0)/0.50} = 2.0\ \text{m/s}$. The extra 0.10 m/s makes up for the energy lost to heat. Same procedure, new context: system, snapshots, then the three ledger entries.

---

### Retention Anchors

**Decision triggers**

- Rough surface with sliding → add $E_{th} = f_k \times s_{\text{slide}}$ on the *right* side of the ledger.
- Pusher, motor, or rope from outside the system → add $W_{ext}$ on the *left* side.
- Smooth surface and no outside agent → the ledger collapses to $K_i + U_i = K_f + U_f$.

**Invariants**

- Total energy is always conserved. Only the *mechanical* share ($K + U$) can shrink.
- $E_{th} \ge 0$. Heat can't be negative.
- Every entry is in joules. A quick unit check ($\text{N} \cdot \text{m} = \text{J}$) catches mistakes.
- A ledger answer should match what $\Sigma F = ma$ gives. If they disagree, one of them has an error.

**Common error traps**

- Using $N = mg$ on a slope (it's $mg\cos\theta$).
- Counting friction as *both* work and heat.
- Forgetting that the thermal term uses *sliding* distance, not net displacement.
- Treating a push as a "stored force" in the crate. A force isn't stored. Work is energy transferred across the boundary, and it shows up in $K$, $U$, or $E_{th}$.

**Next:** ch04.it06 asks how *fast* energy is being delivered and how much of it ends up useful.
