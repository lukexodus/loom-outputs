## Random Walks and Diffusion: Net Flux Without a Force

### Advance Organizer

**Where you are.** This is the first unit on **passive transport**, meaning movement of substances that needs no energy input from the cell beyond the jiggling that heat already provides.

**The problem it solves.** Oxygen, glucose and signaling molecules get from place to place inside and around cells. Nothing grabs most of them and steers. How do they end up moving in a consistent direction, and over what distances is that fast enough to be useful?

**What you already have**

- **Slopes:** a slope is "rise over run" read from a graph or table.
- **Thermal motion:** temperature reflects the average kinetic energy of molecules, which never sit still above absolute zero.
- **Equilibrium and ΔG:** equilibrium means forward and reverse rates are equal, and the sign of ΔG gives direction but not speed.
- **Code reading:** you can trace a loop and watch values change. Here you will also learn to write one short loop.

**Words used in this unit**

- A **solute** is the dissolved substance (glucose), and the **solvent** is what it is dissolved in (water).
- **Dilute** means solute particles are so spread out that they rarely meet each other.
- **Net** means what is left after subtracting movement one way from movement the other way.

> [!question] Entry Prediction  
> Two neighboring boxes share a boundary. The left box holds 600 dye particles and the right box holds 200. Every second, each particle jumps one box left or right, decided by its own fair coin.
>
> 1. Is a particle in the crowded box more likely to jump toward the emptier box?
> 2. About how many particles cross the shared boundary in each direction during the first second?
> 3. If spreading a certain distance takes 1 minute, would twice the distance take 2 minutes?
>
> Commit to all three answers before opening the box below.

> [!check]- Answer & Why
>
> 1. **No.** Its odds are 50/50, the same as for any particle anywhere. The coin does not know how crowded the box is.
> 2. **About 300 rightward and 100 leftward**, so about 200 net to the right. Each box sends about half of its particles across this boundary, and half of a bigger number is bigger.
> 3. **No, about 4 minutes.** Random steps often undo each other, so distance builds up slowly. You will derive this below.

---

### Concrete-to-Abstract Model

#### Concrete case: eight particles and a coin

Picture a line of numbered boxes with no walls at the ends. Eight particles, A to H, start with six in box 0 and two in box 1. Each **tick** (one time step), every particle flips its own coin:

- **H** means move one box right (+1).
- **T** means move one box left (−1).

A walk built from random steps like this is called a **random walk**. In real water, the "coin" is the unpredictable series of collisions from surrounding water molecules. Spreading that results from many such walks is **diffusion**.

We will watch the boundary between box 0 and box 1. The flips below were chosen to be fairly typical; real coins would give different tables on different runs.

| Particle | Start | Flip 1 | After tick 1 | Flip 2 | After tick 2 |
| --- | --- | --- | --- | --- | --- |
| A | 0 | H | **1** (crossed →) | T | **0** (crossed ←) |
| B | 0 | T | −1 | H | 0 |
| C | 0 | H | **1** (crossed →) | H | 2 |
| D | 0 | T | −1 | T | −2 |
| E | 0 | H | **1** (crossed →) | H | 2 |
| F | 0 | T | −1 | H | 0 |
| G | 1 | T | **0** (crossed ←) | H | **1** (crossed →) |
| H | 1 | H | 2 | T | 1 |

| Tick | Crossed → | Crossed ← | Net | Particles in (box 0 and leftward) / (box 1 and rightward) |
| --- | --- | --- | --- | --- |
| Start |  |  |  | 6 / 2 |
| 1 | 3 | 1 | **+2** | 4 / 4 |
| 2 | 1 | 1 | **0** | 4 / 4 |

At tick 1, more particles went right than left, even though no particle preferred right. There were simply more particles standing on the left side of the boundary, ready to flip H.

#### Structural picture

```mermaid
flowchart TD
    A["Heat: water molecules keep colliding with solute"] --> B["Each solute particle steps left or right, 50/50"]
    B --> C["Each box sends about half its particles each way"]
    C --> D{"Same number on both sides of a boundary?"}
    D -- "No" --> E["More cross from the fuller side: net movement toward the emptier side"]
    E --> F["The difference shrinks"]
    F --> B
    D -- "Yes" --> G["Equal crossings on average: net is zero, motion continues"]
    G --> B
```

#### From counting to Fick's first law

Put $n_L$ particles in the box left of a boundary and $n_R$ in the box right of it. On average, per tick:

$$
\text{net rightward crossings} = \frac{n_L}{2} - \frac{n_R}{2} = \frac{n_L - n_R}{2}
$$

To turn this into a law about real solutions, we need three definitions.

- **Concentration** $c$ is amount per volume. A handy unit fact: $1\ \text{mM} = 1\ \text{mol/m}^3$.
- **Flux** $J$ is the *net* amount crossing **each square meter of boundary each second**. This refines "amount per time" by also dividing by area.
- **Concentration gradient** is how steeply $c$ changes with position: the slope $\Delta c / \Delta x$, where $\Delta$ means "change in" (right value minus left value).

Now let each box have width $\Delta x$ and boundary area $A$, and let a tick last a time $\tau$ (the Greek letter "tau"). A box then holds $n = c \times A \times \Delta x$ particles. Divide the net crossings by area and time:

$$
J = \frac{n_L - n_R}{2A\tau} = \frac{\Delta x}{2\tau}(c_L - c_R)
$$

Since $\Delta c = c_R - c_L$, multiplying and dividing by $\Delta x$ gives **Fick's first law**:

$$
J = -D \times \frac{\Delta c}{\Delta x}, \qquad D = \frac{\Delta x^2}{2\tau}
$$

- $D$, the **diffusion coefficient**, measures how fast a particular particle spreads in a particular solvent at a particular temperature. Its units are m²/s.
- The **minus sign** says net movement goes downhill in concentration. A positive $J$ means rightward and a negative $J$ means leftward.

**The invariant:** every individual step is unbiased, yet the *difference in numbers* produces a net flux proportional to the slope.

#### Why distance grows so slowly

Start a particle at 0 and measure in steps. After 2 flips there are four equally likely outcomes:

| Flips | Final position $x$ | $x^2$ |
| --- | --- | --- |
| HH | +2 | 4 |
| HT | 0 | 0 |
| TH | 0 | 0 |
| TT | −2 | 4 |
| **Average** | **0** | **2** |

The average position is 0 because left and right cancel. Squaring removes the signs, so the average of $x^2$ measures spread, and after 2 ticks it equals 2.

This works for any number of ticks. From position $x$, the next flip gives $(x+1)^2$ or $(x-1)^2$. Their average is $x^2 + 1$. So **each tick adds 1 to the average squared distance**, and after $N$ ticks it equals $N$. The typical distance (the square root of that average) is therefore $\sqrt{N}$ steps.

To get a typical distance $L$, you need $\sqrt{N}\,\Delta x = L$, so $N = L^2/\Delta x^2$ ticks. The time is $N\tau$, which gives

$$
t \approx \frac{L^2}{2D}
$$

So time grows with the **square** of distance: $t$ scales as $L^2/D$.

#### Link back to entropy and ΔG

Count the ways to split our 8 labeled particles between two halves of a closed container:

| Split (left / right) | Number of arrangements |
| --- | --- |
| 8 / 0 | 1 |
| 6 / 2 | 28 |
| 4 / 4 | 70 |

Random flips wander among arrangements without aiming for any. Even splits have the most arrangements, so that is where the system is usually found. This is the entropy increase from your ΔG ledger.

For a dilute, uncharged solute moving from 5 mM to 1 mM in water, $\Delta G^{\circ\prime} = 0$ (same substance on both sides), so at 298 K:

$$
\Delta G = RT\ln\frac{1}{5} \approx -4.0\ \text{kJ/mol}
$$

The negative sign gives the **direction**. $D$ and the distance set the **speed**. ΔG describes the whole collection; it is not a push felt by each particle.

---

### Worked -> Faded Practice + Misconception Repair

#### Practice 1: trace a tick

The table above is your worked example. The method is: apply each flip, mark only the particles that change sides of the watched boundary, then subtract.

> [!question] Faded step: run tick 3  
> Positions after tick 2: A 0, B 0, C 2, D −2, E 2, F 0, G 1, H 1.  
> Flips for tick 3: A **H**, B **H**, C **T**, D **H**, E **H**, F **T**, G **T**, H **H**.
>
> Find the net crossing between box 0 and box 1 and the new left/right totals. Does anything look surprising?

> [!check]- Answer & Why  
> New positions: A 1, B 1, C 1, D −1, E 3, F −1, G 0, H 2.
>
> A and B cross rightward and G crosses leftward, so the net is **+1**. The totals are now **3 left / 5 right**.
>
> The totals went from even to uneven. Nothing forbids this, because each flip is random. Flux across this boundary depends on the two boxes touching it (3 in box 0 and 2 in box 1 before the tick), not on the half totals. With only 8 particles, chance swings are large. With around $10^{20}$ particles, the swings are tiny compared with the total and the flux looks smooth.

#### Practice 2: apply flux = −D × slope

The graph shows glucose (uncharged) in a still, open layer of water at one instant. Use $D = 6\times10^{-10}\ \text{m}^2/\text{s}$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" width="100%" role="img" aria-label="(svg_diagram) Glucose concentration against position in three segments">  
<title>(svg_diagram) Glucose concentration profile</title>  
<text x="240" y="20" text-anchor="middle" font-size="14" fill="currentColor">Concentration profile (svg_diagram)</text>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M60 40 V220 H430" />  
<path d="M55 190 H60 M55 130 H60 M55 70 H60 M180 220 V225 M300 220 V225 M420 220 V225" />  
</g>  
<g stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" opacity="0.4">  
<path d="M180 40 V220 M300 40 V220" />  
</g>  
<polyline points="60,70 180,190 300,190 420,130" fill="none" stroke="currentColor" stroke-width="3" />  
<g font-size="12" fill="currentColor" text-anchor="middle">  
<text x="45" y="194">1</text>  
<text x="45" y="134">3</text>  
<text x="45" y="74">5</text>  
<text x="60" y="238">0</text>  
<text x="180" y="238">20</text>  
<text x="300" y="238">40</text>  
<text x="420" y="238">60</text>  
<text x="240" y="258">position x (µm)</text>  
<text x="120" y="55">I</text>  
<text x="240" y="55">II</text>  
<text x="360" y="55">III</text>  
<text x="30" y="30">c (mM)</text>  
</g>  
</svg>

**Worked example: segment I**

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Read the change in $c$ | $\Delta c = 1 - 5 = -4\ \text{mol/m}^3$ | Always right minus left, so the sign carries direction |
| 2. Convert distance | $\Delta x = 20\ \text{µm} = 2\times10^{-5}\ \text{m}$ | Units must match those of $D$ |
| 3. Take the slope | $\Delta c/\Delta x = -2\times10^{5}\ \text{mol/m}^4$ | Steepness, not height, controls flux |
| 4. Apply Fick | $J = -(6\times10^{-10})(-2\times10^{5}) = +1.2\times10^{-4}\ \text{mol m}^{-2}\text{s}^{-1}$ | The two minus signs give a positive value: rightward |

> [!question] Faded step: segments II and III
>
> 1. Find $J$ in segment II.
> 2. Find $J$ in segment III: $\Delta c = \_\_\_$, slope $= \_\_\_$, $J = \_\_\_$, direction $= \_\_\_$.
> 3. What happens next to the concentration in the middle region?

> [!check]- Answer & Why
>
> 1. **$J = 0$** because the slope is zero. There is still 1 mM glucose there and it is still moving, but equal numbers cross each way.
> 2. $\Delta c = 3 - 1 = +2$ mol/m³, slope $= +1\times10^{5}$ mol/m⁴, and $J = -6\times10^{-5}$ mol m⁻² s⁻¹, so the movement is **leftward**.
> 3. It **rises**. Glucose flows in from segment I on the left and from segment III on the right. The corners of the graph, where the slope changes, are where concentrations start changing first.

#### Practice 3: estimate diffusion time

**Worked example:** how long does glucose typically take to spread 1 µm in water?

$$
t \approx \frac{L^2}{2D} = \frac{(10^{-6})^2}{2(6\times10^{-10})} \approx 8\times10^{-4}\ \text{s}
$$

That is under a millisecond. These are order-of-magnitude estimates of a typical spread, not an arrival time that every particle obeys.

> [!question] Faded step: 1 mm  
> $L$ grows by a factor of ___, so $t$ grows by a factor of ___. The new time is about ___ seconds, or ___ minutes.

> [!check]- Answer & Why  
> $L$ grows by $10^3$, so $t$ grows by $(10^3)^2 = 10^6$. The time is about **800 s, or 14 minutes**.
>
> The factor is squared because random steps keep backtracking. Diffusion is quick across a bacterium and slow across visible distances.

#### Practice 4: the update loop

Here is the whole coin-flip rule as code. The setup comes first, followed by the **five-line update loop**.

```python
import random
x = [0]*6 + [1]*2      # positions: six particles at 0, two at 1
steps = 3

for t in range(steps):                  # 1: repeat for each tick
    for i in range(len(x)):             # 2: visit each particle
        flip = random.choice(["H","T"]) # 3: its own fair coin
        if flip == "H": x[i] += 1       # 4: heads, move right
        else:           x[i] -= 1       # 5: tails, move left
```

`len(x)` is the number of particles, `x[i]` is the position of particle number `i` (counting from 0), and `+= 1` means "add 1 to it." The logic reads as **every tick → every particle → flip → move**.

> [!question] Faded step: fill the blanks
>
> 
>
```python
for t in range(steps):
    for i in range(______):
        flip = ______________________
        if flip == "H": ____________
        else:           ____________
```

> [!check]- Answer & Why
>
> 
>
```python
for t in range(steps):
    for i in range(len(x)):
        flip = random.choice(["H","T"])
        if flip == "H": x[i] += 1
        else:           x[i] -= 1
```
>
> The coin is flipped **inside** the particle loop, so each particle gets its own. If you flipped once per tick outside that loop, all particles would move together and the group would slide as a block without spreading.

#### Misconception repair

**Misconception 1: "Molecules move downhill because something pulls them, or because they want equal concentrations."**

Look at lines 3 to 5 of the loop. They never check how many particles are in any box, or where any other particle is. A particle surrounded by many others and a particle on its own get the same 50/50 coin. Net flux appears only when you **count the whole group**. "Down the gradient" describes the statistical result, not an intention or an attraction.

**Misconception 2: "At equilibrium, the particles stop moving."**

Tick 2 showed zero net flux while particle A crossed one way and G crossed the other. In a closed container at equilibrium, concentration is uniform on average, so crossings balance at every boundary. Motion continues at the same temperature. **Only the net flux is zero.**

#### When the model applies and when it breaks

| Assumption | What breaks it |
| --- | --- |
| **Dilute** | In crowded solutions, solute particles interfere with each other, and simple Fick's law with a fixed $D$ becomes inaccurate |
| **Uncharged** | Ions also respond to voltage ($\Delta G = zF\Delta\psi$), so concentration slope alone can give the wrong size or even the wrong direction |
| **Unobstructed** | Membranes and crowded cell interiors hinder movement, so the value of $D$ in plain water does not apply |
| **No bulk flow** | Stirring or flowing fluid carries solute along, adding movement that Fick's law does not count |

---

### Exit Check (Production & Transfer)

Answer on paper without scrolling up.

> [!question] 1. Trace and explain  
> Particles P, Q, R, S start in box 2, and U, V start in box 3. Flips: P H, Q H, R T, S H, U T, V H.
>
> Find the net crossing between boxes 2 and 3. Then explain to a classmate why there is a net direction, and why the observed number need not equal the average prediction.

> [!check]- Answer & Why  
> New positions: P 3, Q 3, R 1, S 3, U 2, V 4. Three cross rightward (P, Q, S) and one leftward (U), so the net is **+2**.
>
> Every particle has the same 50/50 odds. Box 2 holds more particles, so on average it sends more across. The average prediction is $(4-2)/2 = +1$. This run gave +2 because a few coin flips vary a lot around their average.

> [!question] 2. Write the loop from a blank page  
> A list `x` holds particle positions and `steps` holds the number of ticks. Write the five-line update loop. Then predict what would change if heads occurred 70% of the time.

> [!check]- Answer & Why
>
> 
>
```python
for t in range(steps):
    for i in range(len(x)):
        flip = random.choice(["H","T"])
        if flip == "H": x[i] += 1
        else:           x[i] -= 1
```
>
> Check four things: a tick loop, a particle loop inside it, a new flip for each particle, and opposite moves for H and T.
>
> With 70% heads, each particle would be **biased** rightward, so the whole cloud would drift right even with no concentration difference. That is a different situation from pure diffusion, where net flux comes from numbers alone.

> [!question] 3. Predict the effect of a perturbation  
> An uncharged solute has $D = 1\times10^{-9}$ m²/s. Its concentration falls steadily from 2.0 mM to 0.5 mM across 50 µm of still water, and both ends are held at those values.
>
> a. Calculate $J$.  
> b. Predict $J$ if both end concentrations are doubled.  
> c. Predict $J$ if a thickening agent halves $D$. What happens to the diffusion time?  
> d. Predict $J$ and the diffusion time if the distance is doubled (original $D$ and concentrations).

> [!check]- Answer & Why  
> a. Slope $= (0.5 - 2.0)/(5\times10^{-5}) = -3\times10^{4}$ mol/m⁴, so $J = +3\times10^{-5}$ mol m⁻² s⁻¹ toward the 0.5 mM end.
>
> b. **$6\times10^{-5}$.** The concentration *difference* doubles from 1.5 to 3.0 mM, so the slope doubles. Diffusion time is unchanged, because each particle walks the same way it did before.
>
> c. **$1.5\times10^{-5}$**, and diffusion time **doubles**, since $J \propto D$ and $t \propto 1/D$.
>
> d. $J$ **halves** to $1.5\times10^{-5}$ because the same difference is spread over twice the distance. Diffusion time becomes **4 times** longer because $t \propto L^2$. Flux and travel time answer different questions, so they scale differently.

> [!question] 4. Transfer to a living system  
> A flat organism 0.1 mm thick gets enough oxygen by diffusion. Take $L = 0.1$ mm as the distance and $D = 2\times10^{-9}$ m²/s. Estimate the diffusion time. Then estimate it for a 1 cm distance, and explain what this implies for large bodies.

> [!check]- Answer & Why  
> For 0.1 mm: $t \approx (10^{-4})^2 / (4\times10^{-9}) = 2.5$ s.
>
> For 1 cm, the distance is 100 times larger, so the time is $10^4$ times larger: about **25,000 s, or 7 hours**.
>
> Diffusion alone is far too slow to supply oxygen deep into a large, active body. [Inference] Such a body needs thin exchange surfaces, short final distances, and some way of carrying material in bulk over the long stretches. This estimate also ignores oxygen being consumed along the way, which would make deep supply even harder.

---

### Retention Anchors

**Core primitives**

- **Random walk:** each particle takes unbiased steps driven by thermal collisions.
- **Flux** $J$: net amount crossing unit area per unit time.
- **Fick's first law:** $J = -D \times (\Delta c/\Delta x)$.
- **Diffusion time:** $t \approx L^2/(2D)$ along one direction.

**Causal edges**

- Heat → random collisions → unbiased steps.
- More particles on one side → more crossings from that side → net flux down the gradient.
- Net flux → smaller differences → smaller net flux.
- Steeper slope or larger $D$ → larger flux.
- 10× the distance → 100× the time, so 1 µm to 1 mm means $10^6$× the time.

**Boundary conditions**

- Fick's law in this form assumes **dilute, uncharged** solutes in an **unobstructed** medium with no bulk flow.
- It predicts average behavior, so very small particle counts fluctuate visibly.
- Zero net flux does **not** mean zero motion.

**One sentence to rebuild everything:** no particle knows where the crowd is, but the crowded side has more particles flipping coins.
