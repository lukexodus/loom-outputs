## Dynamic Equilibrium

### Advance Organizer

**Where this fits.** In Chapter 4 you measured how fast concentrations change. In Chapter 5 you explained rates through mechanisms, including a fast reversible step where "forward rate equals reverse rate." Chapter 6 asks what a reversible reaction does when left alone. It is the first unit of Chemical Equilibrium and Reaction Control.

**The problem it solves.** Many reactions run in both directions, with A turning into B and B turning back into A. If both happen, where does the mixture end up, and why does it stop changing? This unit answers using only tools you already have: rate laws and a step-by-step update rule.

**Quick refreshers (one sentence each):**

- *Fast pre-equilibrium (ch05.it05):* you set the forward rate of a reversible step equal to its reverse rate to eliminate an intermediate. This unit explains where that condition comes from.
- *Concentration over time and half-life (ch04.it04):* a first-order process shrinks by the same fraction in equal time intervals, so it has a constant half-life.
- *Tracing an update rule by hand:* we repeat "new value = old value + change" row by row, as you would when reading a loop in code.

**Scope note.** Writing this ratio for reactions with other coefficients, and using it to predict direction, comes in later units. This unit stays with the simplest case, one reversible elementary step A ⇌ B. The contrast between "fastest product" and "most stable product" also belongs to a later unit. Here we only note that speed of arrival and final composition are controlled by different things.

---

> [!question] Entry Prediction  
> A sealed building has two rooms, A and B, joined by a door. 100 people start in room A. Every second, each person in A has a 20% chance of walking through to B, and each person in B has a 10% chance of walking back to A. Nobody enters or leaves the building. After a very long time, which describes the building best?  
> (a) Everyone ends up in B.  
> (b) 50 people in each room.  
> (c) The room counts stop changing at an uneven split, while people keep crossing the door.  
> (d) The room counts stop changing at an uneven split, and nobody crosses the door anymore.
>
> Commit to an answer before reading on.

> [!check]- Answer & Why  
> **(c).** The door is easier to go through in one direction (20% versus 10%), so the split is uneven (roughly one-third in A, two-thirds in B). The traffic never stops, because each person keeps making the same random choice every second. The counts freeze only because the number crossing A→B per second equals the number crossing B→A. (a) fails because people in B keep walking back. (b) fails because the two doors are not equally easy. (d) confuses "counts constant" with "nobody moving."

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: the two rooms

Traffic through the door is the number of people in the room times the chance each one crosses. Follow the first two seconds.

| Second | In A | In B | A→B crossers | B→A crossers | New A | New B |
| --- | --- | --- | --- | --- | --- | --- |
| 0 → 1 | 100 | 0 | 20% × 100 = 20 | 10% × 0 = 0 | 80 | 20 |
| 1 → 2 | 80 | 20 | 20% × 80 = 16 | 10% × 20 = 2 | 66 | 34 |

As room A empties, its outflow shrinks, and as room B fills, its return flow grows. The two flows must eventually meet. At that point 0.20 × A = 0.10 × B, which gives B = 2 × A. With 100 people total, that means A ≈ 33.3 and B ≈ 66.7, with about 6.67 people crossing each way every second.

#### Stage 2 — Representational: the same story as chemistry

Replace people with molecules, rooms with two isomers (molecules with the same atoms arranged differently), and "chance per second" with rate constants. We treat A ⇌ B as one elementary step, so the rate law follows molecularity (the number of particles colliding or changing in the step):

- Forward: A → B, rate $r_f = k_f[A]$, with $k_f = 0.20\ \text{s}^{-1}$.
- Reverse: B → A, rate $r_r = k_r[B]$, with $k_r = 0.10\ \text{s}^{-1}$.
- Net forward rate: $r_f - r_r$ (positive means A is turning into B overall).

We use millimolar units (mM = 0.001 mol/L) and start with 100 mM A and 0 mM B in a sealed flask. We update every $\Delta t = 1$ s. This is a coarse approximation of smooth change. Smaller steps would change the digits but not the story.

**Worked Example 1: the update rule, with reasons.**

*Step 1: compute both rates from the current concentrations.* Rates depend on how many molecules are available to react, so we compute them first. At $t=0$, $r_f = 0.20 \times 100 = 20$ mM/s and $r_r = 0.10 \times 0 = 0$.

*Step 2: take the difference.* Net = 20 − 0 = 20 mM/s forward. Only the difference changes the concentrations, because each forward event removes one A and adds one B, and each reverse event does the opposite.

*Step 3: update both concentrations.* This is a closed flask, so atoms and molecules of this type are conserved. A loses what B gains: A = 100 − 20 = 80 and B = 0 + 20 = 20.

*Step 4: repeat with the new numbers.* At $t=1$: $r_f = 16$, $r_r = 2$, net = 14, so A = 66 and B = 34.

| t (s) | [A] | [B] | $r_f = 0.2[A]$ | $r_r = 0.1[B]$ | Net ($r_f - r_r$) |
| --- | --- | --- | --- | --- | --- |
| 0 | 100.00 | 0.00 | 20.00 | 0.00 | 20.00 |
| 1 | 80.00 | 20.00 | 16.00 | 2.00 | 14.00 |
| 2 | 66.00 | 34.00 | 13.20 | 3.40 | 9.80 |
| 3 | 56.20 | 43.80 | 11.24 | 4.38 | 6.86 |
| 4 | 49.34 | 50.66 | 9.87 | 5.07 | 4.80 |
| 5 | 44.54 | 55.46 | 8.91 | 5.55 | 3.36 |

The pattern is that $r_f$ falls, $r_r$ rises, and the net rate shrinks toward zero.

```mermaid
flowchart LR
  A["A  (33.3 mM at equilibrium)"] -- "forward: kf[A] = 6.67 mM/s" --> B["B  (66.7 mM at equilibrium)"]
  B -- "reverse: kr[B] = 6.67 mM/s" --> A
```

The graph below shows [A] over time from two different starting points.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 310" width="100%" style="max-width:520px" role="img" aria-label="Concentration of A versus time from two starting points, both approaching 33.3 mM (svg_diagram)">  
<title>[A] versus time from two starting points converging on the same value (svg_diagram)</title>  
<line x1="50" y1="260" x2="450" y2="260" stroke="currentColor" stroke-width="1.5" />  
<line x1="50" y1="20" x2="50" y2="260" stroke="currentColor" stroke-width="1.5" />  
<text x="50" y="276" font-size="12" text-anchor="middle" fill="currentColor">0</text>  
<text x="250" y="276" font-size="12" text-anchor="middle" fill="currentColor">5</text>  
<text x="450" y="276" font-size="12" text-anchor="middle" fill="currentColor">10</text>  
<text x="44" y="264" font-size="12" text-anchor="end" fill="currentColor">0</text>  
<text x="44" y="144" font-size="12" text-anchor="end" fill="currentColor">50</text>  
<text x="44" y="24" font-size="12" text-anchor="end" fill="currentColor">100</text>  
<text x="250" y="296" font-size="13" text-anchor="middle" fill="currentColor">time (s)</text>  
<text x="14" y="140" font-size="13" text-anchor="middle" fill="currentColor" transform="rotate(-90 14 140)">[A] (mM)</text>  
<line x1="50" y1="180" x2="450" y2="180" stroke="currentColor" stroke-width="1" stroke-dasharray="6 4" />  
<text x="60" y="174" font-size="12" fill="currentColor">[A] at equilibrium = 33.3 (r_f = r_r)</text>  
<polyline fill="none" stroke="`#1f77b4`" stroke-width="2.5" points="50,20 90,68 130,101.6 170,125.1 210,141.6 250,153.1 290,161.2 330,166.8 370,170.8 410,173.6 450,175.5" />  
<polyline fill="none" stroke="`#d62728`" stroke-width="2.5" points="50,260 90,236 130,219.2 170,207.4 210,199.2 250,193.4 290,189.4 330,186.6 370,184.6 410,183.2 450,182.3" />  
<text x="300" y="148" font-size="12" fill="`#1f77b4`">start: all A</text>  
<text x="300" y="208" font-size="12" fill="`#d62728`">start: all B</text>  
</svg>

#### Stage 3 — Abstract: the invariant rule

For a closed system at constant temperature and one reversible elementary step A ⇌ B:

$$
r_f = k_f[A], \qquad r_r = k_r[B], \qquad \text{net rate} = r_f - r_r
$$

**Dynamic equilibrium** is the state where $r_f = r_r$. Both reactions continue, and the concentrations stay constant because they offset each other. Setting the rates equal gives:

$$
k_f[A] = k_r[B] \;\Longrightarrow\; \frac{[B]}{[A]} = \frac{k_f}{k_r} = K
$$

Here $K$ is the name for this ratio of rate constants. It is a single number at a given temperature, and in this one-step case it equals the ratio of concentrations at equilibrium. Check with our numbers: $K = 0.20/0.10 = 2$, and the rooms gave $66.7/33.3 = 2$. Writing $K$ for reactions with other coefficients is the job of the next unit.

---

**Faded Example 1 (start from the other side).** Start with 0 mM A and 100 mM B, using the same $k_f = 0.20$ and $k_r = 0.10\ \text{s}^{-1}$. At $t=1$ the concentrations are A = 10 and B = 90. Fill in the $t=1$ rates and the $t=2$ concentrations.

> [!question]  
> At $t=1$: compute $r_f$, $r_r$, and the net rate. Then give [A] and [B] at $t=2$. Which direction is the reaction moving overall?

> [!check]- Answer & Why  
> $r_f = 0.20 \times 10 = 2.0$ mM/s and $r_r = 0.10 \times 90 = 9.0$ mM/s. The net forward rate is 2.0 − 9.0 = −7.0 mM/s, so the reaction moves backward, B → A. The update is A = 10 + 7 = 17 and B = 90 − 7 = 83. The sign matters because the same rule works from either start. When the net rate is negative, the update simply runs the other way. Check: A + B = 100 still, since the flask is closed.

**Faded Example 2 (use the ratio shortcut).** Now take a different reaction with $k_f = 0.05\ \text{s}^{-1}$ and $k_r = 0.20\ \text{s}^{-1}$, starting from 100 mM A.

> [!question]  
> (i) Compute $K = k_f/k_r$. (ii) Using $[B]/[A] = K$ and A + B = 100, find the equilibrium [A] and [B]. (iii) Verify that $r_f = r_r$ there.

> [!check]- Answer & Why  
> (i) $K = 0.05/0.20 = 0.25$. (ii) $[B] = 0.25[A]$, so $[A] + 0.25[A] = 100$, giving $[A] = 80$ and $[B] = 20$. (iii) $r_f = 0.05 \times 80 = 4.0$ mM/s and $r_r = 0.20 \times 20 = 4.0$ mM/s, so the rates are equal. Here the reverse reaction is the faster one per molecule, so the mixture settles with mostly A. The closed flask gives the extra equation A + B = 100, which is why you can solve for both values.

---

### First-Principles Mechanism & Misconceptions

#### Why the approach slows, and why it stops

Each molecule behaves the same way at every moment. A molecule of A has some chance per second of becoming B, set by $k_f$, and a molecule of B has some chance of becoming A, set by $k_r$. Nothing in that rule looks at the other molecules, so no molecule "knows" the flask has reached balance. Counts stop changing only because the total number of molecules flipping each way becomes equal.

The slowdown has a clean reason. Because A + B = T (a constant total in a closed flask), write $[B] = T - [A]$:

$$
\text{net} = k_f[A] - k_r(T - [A]) = (k_f + k_r)[A] - k_r T
$$

At equilibrium the net is zero, so $[A]_{eq} = \dfrac{k_r T}{k_f + k_r}$. Substituting back:

$$
\text{net} = (k_f + k_r)\big([A] - [A]_{eq}\big)
$$

The net rate is proportional to how far [A] is from its destination, which is exactly the shape of a first-order decay from ch04.it04. Check with the table: the gap $[A] - 33.33$ goes 66.7, 46.7, 32.7, 22.9. Each step multiplies it by $1 - (0.2+0.1)(1) = 0.70$. With a step of 1 s, a gap that shrinks by 0.70 per step takes about 2 steps to halve, since $0.70^2 \approx 0.49$.

Two separate things are now visible in the equations:

- **Where it ends up** is set by the *ratio* $k_f/k_r$.
- **How fast it gets there** is set by the *sum* $k_f + k_r$.

A pair of rate constants ten times larger, with the same ratio, would end at the same mixture but much sooner.

#### Misconception 1: "At equilibrium the reaction has stopped"

> [!question]  
> **Predict.** In the flask with $k_f = 0.20$ and $k_r = 0.10$, concentrations have been steady at A = 33.3 and B = 66.7 for hours. If the reaction truly stopped, what would $r_f$ and $r_r$ be? Compute what they actually are.

> [!check]- Answer & Why  
> If everything had stopped, both rates would be 0. The rate laws say otherwise: $r_f = 0.20 \times 33.3 = 6.67$ mM/s and $r_r = 0.10 \times 66.7 = 6.67$ mM/s. The rates are nonzero, and only their difference is zero. Every rate law in this course says rate = k × concentration, and neither concentration is zero.

**Refute.** What stops is the *net* change. A sealed flask looks frozen because each second about 6.67 mM of A converts to B while 6.67 mM of B converts back. If you could tag the atoms of a few B molecules, tagged atoms would gradually show up in A molecules, which is what isotope-exchange experiments find. A reaction that had stopped could not pass the tag along.

**Repair.** Use the phrase "no *net* change" in place of "no change." Equilibrium is a balance of two ongoing processes, so the flask is dynamic and only looks static.

#### Misconception 2: "At equilibrium reactant and product concentrations are equal"

> [!question]  
> **Predict.** For $k_f = 0.20$ and $k_r = 0.10$, are [A] and [B] equal at equilibrium? For what relationship between $k_f$ and $k_r$ would they be?

> [!check]- Answer & Why  
> They are not equal, since $[B]/[A] = 2$. They would be equal only if $[B]/[A] = 1$, which needs $k_f = k_r$. What is equal at equilibrium is the *rates* ($r_f = r_r$), not the concentrations. Equal rates with unequal concentrations is possible because each species has its own rate constant.

**Refute.** The condition is $k_f[A] = k_r[B]$. Concentrations are equal only when the multipliers are equal. In Faded Example 2, B is only a quarter of A at equilibrium (20 versus 80), and nothing is wrong with that.

**Repair.** Equal rates are the condition, and the concentration ratio comes out as $K$. Equal concentrations happen only in the special case $K = 1$. You will also see in the Contrasting Cases below that a 50/50 mixture is not an equilibrium for this system.

#### Boundary conditions: when this model applies and when it breaks

- **Closed system.** Nothing enters or leaves, so the total is fixed and the approach can finish. A flow system with feed and drain can hold steady without being at equilibrium (see Case 5).
- **Constant temperature.** $k_f$ and $k_r$ depend on temperature through the Arrhenius equation, so they are constants only at one temperature.
- **One elementary step.** $K = k_f/k_r$ uses rate laws that follow molecularity, which holds for an elementary step. For an overall reaction made of several steps, the same balance applies step by step, but you cannot read the rate laws from the overall equation.
- **Step size.** In the hand trace, if $(k_f + k_r)\Delta t > 1$, one step overshoots the destination. Keep steps small compared with $1/(k_f + k_r)$.

---

### Contrasting Cases

All cases use $k_f = 0.20$, $k_r = 0.10$ ($K = 2$) unless stated, with total 100 mM.

| Case | Start | Final [A], [B] | $r_f$, $r_r$ at the end | Equilibrium? |
| --- | --- | --- | --- | --- |
| 1 | All A | 33.3, 66.7 | 6.67, 6.67 | Yes |
| 2 | All B | 33.3, 66.7 | 6.67, 6.67 | Yes (same state, approached from the other side) |
| 3 | 50 A, 50 B | 33.3, 66.7 | 6.67, 6.67 | Yes. Equal concentrations at the start, but net rate = 10 − 5 = +5 mM/s, so it moves away from 50/50 |
| 4 | All A, with $k_f = k_r = 0.10$ | 50.0, 50.0 | 5.0, 5.0 | Yes. This is the one case where equal concentrations occur ($K = 1$) |
| 5 (non-example) | A continuously fed in, mixture continuously drained | [A] = 50, [B] = 10, steady | 10, 1 | **No.** Constant concentrations, but $r_f \neq r_r$ |

**What the cases show.**

- Cases 1 to 3 reach the same state from three different starts, because the destination depends on the rate constants and the total, not on the starting split.
- Case 3 shows that equal concentrations are not the equilibrium condition, since the 50/50 mixture keeps changing.
- Case 4 shows the one situation where equal concentrations do coincide with equilibrium.
- Case 5 shows that "concentrations constant" is not enough to identify equilibrium.

```mermaid
flowchart LR
  F["Feed: fresh A in"] --> M
  subgraph M["Reactor: [A] = 50, [B] = 10 (constant)"]
    direction LR
    A["A"] -- "kf[A] = 10 mM/s" --> B["B"]
    B -- "kr[B] = 1 mM/s" --> A
  end
  M --> D["Drain: mixture out"]
```

In Case 5 the reactor holds steady only because the feed replaces the net 9 mM/s of A that converts and the drain removes B. Close the feed and drain and the contents would drift toward $[B]/[A] = 2$, so the steady state is not equilibrium. The test is $r_f = r_r$ in a closed system at constant temperature.

---

### Exit Check (Unassisted Production)

> [!question]  
> **1. Mechanism recall.** In your own words, explain why the concentrations in a sealed flask stop changing while molecules keep reacting. Use the words "forward rate," "reverse rate," and "net."

> [!check]- Answer & Why  
> Each molecule of A keeps some chance of becoming B, and each molecule of B keeps some chance of becoming A. As A is used up, the forward rate $k_f[A]$ falls. As B builds up, the reverse rate $k_r[B]$ rises. When the two are equal, the net rate is zero, so concentrations stop changing, but individual molecules keep converting in both directions. This also explains why it works from either starting side: the same balance point is reached whether you begin with A or with B.

> [!question]  
> **2. Discrimination.** For $k_f = 0.20$ and $k_r = 0.10\ \text{s}^{-1}$, decide which of these is a dynamic equilibrium, and justify each:  
> (i) A sealed flask at constant temperature with [A] = 33.3 and [B] = 66.7, both unchanging.  
> (ii) A sealed flask at constant temperature with [A] = [B] = 50.  
> (iii) An open stirred tank with [A] = 20 and [B] = 40 constant because pumps add A and remove B.

> [!check]- Answer & Why  
> (i) **Yes.** $r_f = 6.67 = r_r$ in a closed system. (ii) **No.** $r_f = 10$ and $r_r = 5$, so the net is 5 mM/s forward and the mixture will keep changing. Equal concentrations do not mean equal rates. (iii) **No.** $r_f = 0.20 \times 20 = 4$ and $r_r = 0.10 \times 40 = 4$, which looks balanced, but the tank is open. Because $[B]/[A] = 2 = K$ here, the numbers match an equilibrium mixture. This is a trap in the opposite direction from Case 5: a match with the equilibrium ratio does not make a flowing tank an equilibrium system, because feed and drain still define the state. The honest answer is that the rate balance can coincide with equilibrium numbers, but the definition requires a closed system. So (iii) is not a dynamic equilibrium of a closed system.

> [!question]  
> **3. Novel transfer.** A sealed flask at constant temperature holds 0.80 M of B and no A. The elementary step A ⇌ B has $k_f = 0.30\ \text{s}^{-1}$ (A → B) and $k_r = 0.10\ \text{s}^{-1}$ (B → A). (a) Which way does the reaction move first? (b) What are $[A]$ and $[B]$ at equilibrium? (c) What are $r_f$ and $r_r$ there?

> [!check]- Answer & Why  
> (a) Only B is present, so $r_f = 0$ and $r_r > 0$, so the reaction moves B → A. (b) $K = k_f/k_r = 0.30/0.10 = 3$, so $[B] = 3[A]$. The total is 0.80 M, so $[A] + 3[A] = 0.80$ gives $[A] = 0.20$ M and $[B] = 0.60$ M. (c) $r_f = 0.30 \times 0.20 = 0.060$ M/s and $r_r = 0.10 \times 0.60 = 0.060$ M/s. The rates match, which confirms the answer. The starting side does not matter for the destination, only the total and the ratio.

> [!question]  
> **4. Spiral link (ch04.it04 and ch05.it05).** (a) In the main trace, the gap $[A] - [A]_{eq}$ shrank by a factor of 0.70 each second. Using ideas from the half-life unit, about how many 1-second steps does it take for the gap to halve, and what is that gap-halving behavior called in kinetics? (b) In ch05.it05 you wrote "forward rate = reverse rate" for a fast reversible step. What is that statement saying in this unit's terms, and what condition must hold for it to be true?

> [!check]- Answer & Why  
> (a) $0.70^2 = 0.49$, so about 2 steps. A gap that shrinks by a fixed fraction per equal time step is a first-order decay, with a constant half-life, which matches ch04.it04. The effective rate constant is $k_f + k_r$, not $k_f$ alone. (b) It says the step has reached dynamic equilibrium, where $r_f = r_r$ and the net change in the intermediate is zero. This is only valid once the step has had time to reach that balance, which is why the pre-equilibrium approach requires the reversible step to be fast compared with the step that follows it. It also requires the step to be able to run both ways without anything leaving the system.

---

### Retention Anchors

**Lean primitives**

- Closed system at constant T, one elementary step A ⇌ B: $r_f = k_f[A]$, $r_r = k_r[B]$, net $= r_f - r_r$.
- Dynamic equilibrium means $r_f = r_r$. Both reactions continue, and only the net change is zero.
- $K = k_f/k_r = [B]/[A]$ at equilibrium for this one-step case.
- Update rule: compute both rates, take the difference, shift concentrations by net × Δt, repeat.

**Causal edges**

- A depletes, so $r_f$ falls. B accumulates, so $r_r$ rises. The two converge, so net → 0.
- Net rate ∝ distance from equilibrium, so the approach is first-order, with speed set by $k_f + k_r$.
- The *ratio* $k_f/k_r$ sets the destination. The *sum* $k_f + k_r$ sets how fast it arrives.
- A closed system fixes the total, so the same destination is reached from either starting side.

**Refuted misconceptions**

- "Equilibrium means the reaction stopped." It did not. Both rates are nonzero and equal, so only the net change is zero.
- "Equilibrium means equal concentrations." It does not. Equal *rates* are the condition, and equal concentrations occur only when $K = 1$.

**Boundary reminders**

- A flowing system can hold steady with $r_f \neq r_r$, so steady is not the same as equilibrium.
- $k_f$ and $k_r$ are constant only at fixed temperature.
- $K = k_f/k_r$ is established here only for one elementary step. Other reactions come next in ch06.it02.
