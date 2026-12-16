## Open Systems: Steady State, Flux, and Bottlenecks

### Advance Organizer

**Where this fits.** Your toolkit so far describes a reaction in a sealed flask. Rate is change per unit time. Saturating curves $y = y_{max}\,x/(K+x)$ rise and then plateau (it02). Comparing $Q$ with $K$ tells you which way a reaction will go (it05). A living cell is not a sealed flask. Fuel flows in and waste flows out all the time. This unit adds the **plumbing view** of an open system, one that exchanges matter with its surroundings.

**The problem it solves.** Later chapters cover transport into cells, enzyme kinetics, and long chains of reactions that extract energy from food or light. All of them ask the same two questions:

- Why do levels inside a working cell sit still while material is rushing through?
- If one stage is blocked or slowed, what piles up and what runs dry?

We answer both once, with water tanks, so that later chapters only relabel the tanks.

**Refreshers.**

- *it02:* A response curve that saturates has a half-maximal point at $x = K$ and a ceiling $y_{max}$ that no amount of extra input can pass.
- *it05:* If $Q < K$ the net change runs forward, and $\Delta G = \Delta G^{\circ\prime} + RT\ln Q$ is a plug-in rule for the direction of change. It never tells you the speed.

**Three ideas introduced:** *steady state*, *flux versus concentration*, and *bottleneck*.

> [!question] Entry Prediction  
> A bucket sits under a running tap that delivers 2 L of water per minute. The bucket has a small hole near the bottom. After a while the water level stops changing and stays at 10 L.  
> (a) How much water leaves through the hole each minute?  
> (b) Is the bucket at equilibrium?  
> (c) You now drill the hole twice as wide. Does the level rise, fall, or stay the same, and does it stop changing again?
>
> Commit to answers before reading on.

> [!check]- Answer & Why  
> (a) **2 L/min.** A constant level means the amount in equals the amount out, so the hole must carry away exactly what the tap delivers.  
> (b) **No.** Water is flowing through the bucket continuously, and the tap and drain keep it that way. In an equilibrium, forward and reverse flows cancel and nothing flows through in net terms.  
> (c) The level **falls and settles at a new, lower constant level**. Deeper water pushes out faster, so a wider hole needs less depth to pass 2 L/min. The numbers come next.

### Intuition to Formalism (Concreteness Fading)

#### Step 1 — Concrete: the leaky bucket

**Steady state** means a level stays constant because inflow equals outflow. Nothing is standing still; the bucket is a pass-through.

Two quantities need separating:

- **Concentration (or level)** is amount *per volume*. It answers "how much is sitting here?"
- **Flux** is amount *per time*. It answers "how much is moving through?"

The bucket's hole leaks $0.2 \times$ (level in litres) litres per minute, so deeper water leaks faster. The tap adds 2 L/min. The only bookkeeping rule is: **change in level per minute = inflow − outflow**.

| Level (L) | Outflow (L/min) | Net change (L/min) | What happens next |
| --- | --- | --- | --- |
| 0 | 0.0 | +2.0 | Rises fast |
| 5 | 1.0 | +1.0 | Rises |
| 8 | 1.6 | +0.4 | Rises slowly |
| **10** | **2.0** | **0.0** | **Stays: steady state** |
| 12 | 2.4 | −0.4 | Falls back toward 10 |

Two things to see in the table. First, the steady level is where the outflow column reaches 2.0. Second, the state is **self-correcting**: pushed above 10 it falls, pushed below it rises. Drill the hole twice as wide (leak $= 0.4 \times$ level) and the outflow reaches 2.0 at 5 L, which answers part (c) of the entry prediction.

#### Step 2 — Representational: a three-pool pipeline

Real pathways are chains. Here is a chain with a constant **supply** of 10 µmol/min (µ = micro = $10^{-6}$). Each **pool** is a 1 L tank, so micromoles in the tank equals micromolar concentration (µM) numerically. Each **stage** drains one pool into the next. Material moves one way only.

Each stage follows the saturating curve from it02. Its outflow depends on the level of the pool feeding it:

$$
\text{outflow} = V_{max}\,\frac{L}{K + L}
$$

Here $L$ is the pool's level and $K = 100\ \mu M$ is the half-maximal level, the same for every stage. $V_{max}$ is the stage's ceiling, set by how much catalyst is present. In a cell the stages are reactions sped up by **enzymes** (proteins that speed one specific reaction). Each enzyme molecule handles one substrate molecule at a time and needs a finite time per turnover. When every molecule is busy, extra substrate cannot raise the rate, which is the plateau.

```mermaid
flowchart LR
  S["Supply<br/>10 µmol/min"] --> A["Pool A<br/>50 µM"]
  A -->|"Stage 1 · Vmax 30<br/>flux 10"| B["Pool B<br/>100 µM"]
  B -->|"Stage 2 · Vmax 20<br/>flux 10"| C["Pool C<br/>50 µM"]
  C -->|"Stage 3 · Vmax 30<br/>flux 10"| D["Drain"]
```

The diagram shows one flux (10) through every arrow and three different levels (50, 100, 50) in the pools. That is the flux-versus-concentration distinction in one picture.

#### Worked Example 1 — Is this a steady state, and why those levels?

**Step 1: Check by plugging in.** For a pool to be steady, its outflow must equal its inflow of 10.

| Pool | Level $L$ | Outflow $V_{max}L/(K+L)$ | Result |
| --- | --- | --- | --- |
| A | 50 | $30\cdot 50/150$ | 10 |
| B | 100 | $20\cdot 100/200$ | 10 |
| C | 50 | $30\cdot 50/150$ | 10 |

Every pool has inflow 10 and outflow 10, so every net change is 0.

**Step 2: Solve for the level in general.** Set outflow equal to the flux $J$ and rearrange one equation:

$$
J = \frac{V_{max}L}{K+L}\;\Rightarrow\; J(K+L) = V_{max}L\;\Rightarrow\; JK = (V_{max}-J)\,L\;\Rightarrow\; L = \frac{J\,K}{V_{max}-J}
$$

**Step 3: Interpret the denominator.** Stage 2 has the least spare capacity, $V_{max} - J = 20 - 10 = 10$, against 20 for stages 1 and 3. So pool B is the biggest, at $10\cdot 100/10 = 100\ \mu M$. As $V_{max}$ approaches $J$, the level required blows up, because the stage needs a huge pile to push out nearly its maximum.

#### Worked Example 2 — An inhibitor cuts stage 2

An **inhibitor** is something that lowers a stage's capacity, for example a drug that disables some of the catalyst molecules. Cut stage 2 from $V_{max}=20$ to $5$. The supply, stage 1 and stage 3 are unchanged.

**Rule for the trace:** once per minute, compute each flow from the *current* levels, then update every pool as new level = old level + in − out. This one-minute step is coarse but adequate here, because levels change by roughly 15% or less per minute.

**Minute 1 from the old steady state (A = 50, B = 100, C = 50):**

- Stage 1 flux $= 30\cdot 50/150 = 10$. Stage 2 flux $= 5\cdot 100/200 = 2.5$. Stage 3 flux $= 30\cdot 50/150 = 10$.
- A: $+10-10 = 0$. B: $+10-2.5 = +7.5$. C: $+2.5-10 = -7.5$.

Continuing the same rule (levels at the *end* of each minute; the fluxes are the ones used during that minute):

| Minute | A | B | C | Flux B→C (stage 2) | Flux out of C (throughput) |
| --- | --- | --- | --- | --- | --- |
| 0 (before cut) | 50 | 100 | 50 | 10 | 10 |
| 1 | 50.0 | 107.5 | 42.5 | 2.5 | 10.0 |
| 2 | 50.0 | 114.9 | 36.1 | 2.6 | 8.9 |
| 3 | 50.0 | 122.2 | 30.9 | 2.7 | 8.0 |
| 4 | 50.0 | 129.5 | 26.5 | 2.8 | 7.1 |
| 5 | 50.0 | 136.7 | 23.1 | 2.8 | 6.3 |

Your hand values may differ by about 0.1 from rounding. Here is the same trace as code you can audit line by line:

```python
K = 100
vmax = {"S1": 30, "S2": 5, "S3": 30}      # S2 cut from 20 to 5
A, B, C = 50.0, 100.0, 50.0
def out(v, L): return v * L / (K + L)
for minute in range(1, 6):
    f1, f2, f3 = out(vmax["S1"], A), out(vmax["S2"], B), out(vmax["S3"], C)
    A += 10 - f1      # supply 10 in, stage 1 out
    B += f1 - f2
    C += f2 - f3
    print(minute, round(A,1), round(B,1), round(C,1), round(f2,1), round(f3,1))
```

**Reading the table:**

- **B piles up**, because inflow stays at 10 while stage 2 cannot pass even 5.
- **C drains**, because it empties faster than the choked stage 2 refills it. Throughput falls with a lag, since C first spends its stored backlog.
- **A does not change.** The stages are one-way, so a jam downstream cannot push material back upstream.
- **The long-run throughput is bounded below 5.** Stage 2's flux creeps toward its ceiling of 5 only as B grows very large. Eventually C would settle near $L = 5\cdot 100/(30-5) = 20\ \mu M$.

#### Faded Example 1 — Speed up an *upstream* stage

Back at baseline (no inhibitor), double stage 1's capacity from 30 to 60. You complete the reasoning.

> [!question] Faded Step A  
> Using $L = JK/(V_{max}-J)$ with $J = 10$ and $K = 100$:  
> (1) What is the new steady level of pool A?  
> (2) What is the new throughput?  
> (3) Do the levels of B and C change?

> [!check]- Answer & Why  
> (1) $L_A = 10\cdot 100/(60-10) = 20\ \mu M$, down from 50. A stage with more spare capacity needs a smaller pile to pass the same flux.  
> (2) **Throughput stays 10.** The supply delivers 10 and every stage can already pass 10, so the supply sets the flux. Faster stage 1 just means A holds less.  
> (3) **No.** B and C only see an inflow of 10 and their own capacities, both unchanged.

#### Faded Example 2 — Cut the *last* stage instead

Return to baseline and cut stage 3 from 30 to 8, leaving stage 2 at 20.

> [!question] Faded Step B  
> (1) Which pool accumulates?  
> (2) What happens to the levels of A and B?  
> (3) Roughly what bound does the long-run throughput have?

> [!check]- Answer & Why  
> (1) **Pool C**, the pool feeding the cut stage. Its inflow is still 10, but stage 3 can pass less than 8.  
> (2) **A stays at 50 and B stays at 100.** Stages 1 and 2 only depend on the level of their own source pool, and nothing flows backward, so a jam downstream is invisible upstream.  
> (3) Below 8, creeping toward 8 as C grows large. The ceiling of the slowest stage caps the whole chain whenever the supply exceeds it.

#### Step 3 — Abstract: the invariant rules

1. **Bookkeeping:** for each pool, change per time = inflow − outflow.
2. **Steady state:** all levels constant ⟺ inflow = outflow at every pool. In a one-way chain with no side branches this forces the **same flux $J$ through every stage**.
3. **Level of a pool at steady state:** $L = JK/(V_{max}-J)$. It rises steeply as the stage's spare capacity $V_{max}-J$ shrinks.
4. **Bottleneck:** if the supply exceeds the smallest $V_{max}$ in a one-way chain, no steady state exists at that flux. The pool *before* that stage accumulates, throughput is capped below that smallest $V_{max}$, pools after it fall, and pools before it are unaffected. If instead every $V_{max}$ exceeds the supply, the supply sets the flux. In both cases, roughly: $\text{throughput} \approx \min(\text{supply},\ \text{smallest } V_{max})$.

### First-Principles Mechanism & Misconceptions

#### Why the steady state holds, and why a bottleneck breaks it

A steady state is stable only because outflow *rises with level* on the sloping part of the saturating curve. A pool that drifts high drains faster, and one that drifts low drains more slowly. This negative feedback is automatic and needs no controller.

It stops working at the plateau. Once every catalyst molecule is busy, more substrate cannot raise the outflow, so when supply exceeds the ceiling the level climbs without a stabilizing correction. (In a real tank or cell, the pile would eventually hit a physical limit or trigger regulation, which later chapters treat. Here we stop the trace before that.)

#### Where the $\Delta G$ ledger fits (spiral link to it04–it05)

The steady state in the pipeline is *not* equilibrium, and the ledger shows it. Take stage 2 as the reaction B ⇌ C with $K = 1000$, so $\Delta G^{\circ\prime} = -RT\ln K$. Use $RT \approx 2.5$ kJ/mol, so $\Delta G^{\circ\prime} = -2.5\times 6.91 \approx -17.3$ kJ/mol. At baseline steady state, $Q = [C]/[B] = 50/100 = 0.5$:

$$
\Delta G = -17.3 + 2.5\ln(0.5) \approx -17.3 - 1.7 = -19.0\ \text{kJ/mol}
$$

Since reverse rate / forward rate $= Q/K = 0.5/1000$, the forward direction runs 2000 times faster than the reverse. That is what justifies treating the stage as one-way. The supply and drain keep $Q$ pinned far below $K$.

#### Misconception 1: "A constant concentration means equilibrium"

The tempting belief: levels that do not change must be at rest, with nothing really happening.

> [!question] Predict  
> Close the supply tap and the drain on the same pipeline, then wait until the levels stop changing again. Compare that new constant state to the baseline steady state. Which has the larger $C/B$ ratio, and which has net flux?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute:** Both states have constant levels, but they are opposite. At baseline steady state $C/B = 0.5$, the net flux is 10 µmol/min, and $\Delta G \approx -19$ kJ/mol. When sealed, the chain relaxes until $Q = K$, so $C/B = 1000$, the net flux is 0, and $\Delta G = 0$. Constant levels alone cannot tell you which state you are in.  
> **Repair:** Ask two questions. Is there a net flux through the pool? Is $Q$ far from $K$? A steady state is a *maintained* departure from equilibrium and costs a continuous supply and drain. Equilibrium costs nothing and does no work.

#### Misconception 2: "Speeding up any stage speeds up the chain"

The tempting belief: more capacity anywhere means more output, as if the stages were independent workers.

> [!question] Predict  
> In the inhibited pipeline (stage 2 $V_{max}=5$), which single change raises long-run throughput the most: (i) double stage 1 to 60, (ii) double stage 3 to 60, or (iii) restore stage 2 to 20?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute:** Only (iii) helps. Changes (i) and (ii) leave the ceiling of 5 in place. Faded Example 1 showed the same effect: a faster stage 1 changed a level, not the throughput.  
> **Repair:** In a one-way chain the stages are in *series*, like lanes merging into one. Flux is capped by the narrowest lane. Faster stages elsewhere only change their own levels. Speeding up the bottleneck helps until it stops being the narrowest.

#### Boundary: when the slowest-step rule fails

The rule needs **one-way stages**. A stage close to equilibrium behaves differently. Its net flux is forward minus reverse:

$$
\text{net} = k_f[B] - k_r[C] = k_f[B]\left(1-\frac{Q}{K}\right)
$$

Take $K = 2$ with a forward capacity of 1000 µmol/min. To pass a net 10 µmol/min it needs $1000(1-Q/K)=10$, so $Q = 0.99K$, which is almost exactly equilibrium and $\Delta G \approx 2.5\ln 0.99 \approx -0.03$ kJ/mol. This stage passes whatever its neighbours demand while its levels adjust to hold $C/B \approx K$. It sets a *ratio*, not the flux, so it cannot be the bottleneck. A "slow" stage in this sense would be one with small forward capacity and a big gap from equilibrium.

Also remember that $\Delta G$'s sign sets direction and never speed. Stage 2 stays strongly downhill ($\Delta G \approx -19$ kJ/mol) and is still the bottleneck, because its capacity is small.

### Contrasting Cases

| Case | Level constant? | Net flux? | Needs ongoing supply/drain? | What sets the level? | Bottleneck rule applies? |
| --- | --- | --- | --- | --- | --- |
| **Bucket with tap and hole** (steady state) | Yes | Yes, 2 L/min | Yes | Where leak = tap | Only if the tap exceeds the hole's capacity |
| **Airport queue:** check-in (fast), security (slow), boarding (fast), with a steady stream of arrivals | Queue before security grows | Yes, security's rate | Yes | The queue forms *before* the slowest stage | Yes: security caps the flux, the queue builds, boarding sits idle |
| **Pipeline with stage 2 cut** (Worked Example 2) | B rises, C falls | Yes, capped below 5 | Yes | No steady state at the old flux | Yes |
| **Non-example: sealed tube of reaction mixture** | Yes, once settled | **No**, $Q = K$ | No | The ratio $K$ | No: there is no flux to limit |
| **Near-equilibrium reversible step** ($Q \approx 0.99K$) | Yes | Yes, small relative to its forward and reverse flows | Yes | The ratio $K$ | No: it adjusts levels, neighbours set the flux |

**What to notice.** The sealed tube and the bucket both have constant levels, but only the bucket has flux, so constant level is not the discriminating test. The airport and the pipeline show the same pattern: material piles up *before* the narrowest stage and the later stages starve. The last row is the boundary of the whole model.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, state what must be true for a pool's level to stay constant, and give two tests that separate a steady state from an equilibrium.

> [!check]- Answer & Why  
> The pool's inflow must equal its outflow, so net change per time is zero. In a one-way chain this gives the same flux through every stage. To separate steady state from equilibrium: (1) check for net flux through the pool (steady state has it, equilibrium has none), and (2) compare $Q$ with $K$ (steady state keeps $Q$ far below $K$ by supply and drain, so $\Delta G < 0$; equilibrium has $Q = K$ and $\Delta G = 0$). Constant level alone cannot discriminate.

> [!question] 2. Discrimination  
> Label each scenario as *equilibrium*, *steady state*, *bottleneck pile-up*, or *near-equilibrium step*:  
> (i) A bathtub with tap and drain each moving 8 L/min and a constant level.  
> (ii) A sealed vial whose concentrations stopped changing and whose reaction has $\Delta G = 0$.  
> (iii) A pool whose inflow is 5 µmol/min while the stage after it has $V_{max} = 3$ µmol/min, and its level keeps rising.  
> (iv) A step in a chain carrying net flux, running at $Q = 0.99K$.

> [!check]- Answer & Why  
> (i) **Steady state**: constant level with net flux. (ii) **Equilibrium**: no net flux and $\Delta G = 0$. (iii) **Bottleneck pile-up**: inflow exceeds the ceiling of 3, so the pool before the limiting stage grows. (iv) **Near-equilibrium step**: tiny departure from $K$ carries the flux, so it adjusts levels instead of limiting flow.

> [!question] 3. Novel transfer  
> A three-stage one-way chain has $K = 50\ \mu M$ in every stage, a supply of 6 µmol/min, and $V_{max}$ values of 12 (stage 1), 9 (stage 2), and 7.5 (stage 3). Pools A, B, C are the pools feeding stages 1, 2, 3 respectively.  
> (a) Find the steady-state level of each pool.  
> (b) Which pool is largest, and why?  
> (c) An inhibitor cuts stage 1 to $V_{max} = 4.5$. Which pool accumulates, what happens to B and C in the long run, and what bounds throughput?

> [!check]- Answer & Why  
> (a) $L = JK/(V_{max}-J) = 300/(V_{max}-6)$: A $= 300/6 = 50$, B $= 300/3 = 100$, C $= 300/1.5 = 200\ \mu M$. Check C: $7.5\cdot 200/250 = 6$ ✓.  
> (b) **C**, because stage 3 has the least spare capacity ($7.5 - 6 = 1.5$). It is the largest pool because of its capacity margin, not because it is last in the chain.  
> (c) Pool **A** accumulates, since the stage that drains it now has a ceiling of 4.5 below the supply of 6. Throughput is bounded below 4.5. In the long run B and C receive about 4.5 µmol/min, so B $\to 50\cdot4.5/(9-4.5) = 50$ and C $\to 50\cdot 4.5/(7.5-4.5) = 75\ \mu M$. Both pools *fall*, because less flux needs smaller piles. B and C approach those values only as A grows very large.

> [!question] 4. Spiral link to the $\Delta G$ ledger  
> A one-way step has $\Delta G^{\circ\prime} = -10$ kJ/mol and runs at $Q = 0.02$ (use $RT \approx 2.5$ kJ/mol, $\ln 0.02 \approx -3.9$).  
> (a) Compute $\Delta G$ and state the direction.  
> (b) Does the result say how fast the step runs?  
> (c) If supply and drain were shut off and the system left alone, where would $Q$ and $\Delta G$ end up?

> [!check]- Answer & Why  
> (a) $\Delta G = -10 + 2.5\times(-3.9) \approx -19.8$ kJ/mol. Negative, so the net direction is forward. (b) **No.** The sign of $\Delta G$ sets direction, never speed. The speed depends on the stage's capacity $V_{max}$ and the level of its feeding pool. A strongly downhill step can still be the bottleneck. (c) $Q$ would climb to $K$, where $\ln K = 10/2.5 = 4$, so $K \approx 55$. $\Delta G$ would reach 0 and net flux would stop. That is equilibrium, the opposite of the maintained steady state.

### Retention Anchors

**Primitives**

- Steady state = level constant because inflow = outflow. It is a pass-through, not a rest.
- Flux = amount per time. Concentration = amount per volume. The same flux can pass through pools with very different levels.
- Bottleneck = the one-way stage with the smallest ceiling when supply exceeds it.

**Causal edges**

- Outflow rises with level on the sloping part of the curve, so a steady state self-corrects.
- At the plateau, outflow cannot rise, so supply above the ceiling makes the pool before that stage pile up.
- Level at steady state: $L = JK/(V_{max}-J)$. Less spare capacity means a bigger pile.
- A jam downstream empties the pools after it and leaves the pools before it unchanged (one-way).
- Steady state keeps $Q \ll K$, so $\Delta G < 0$. Equilibrium has $Q = K$ and $\Delta G = 0$.

**Refuted misconceptions**

- *Constant concentration ≠ equilibrium.* Check for net flux and compare $Q$ with $K$.
- *Speeding up any stage does not speed up the chain.* Only the bottleneck's ceiling matters.

**Boundaries**

- The slowest-step rule needs one-way stages. Near-equilibrium reversible steps adjust levels (ratio set by $K$) and do not limit flow.
- Piles are not unlimited in real tanks or cells. Regulation that responds to them comes later.
