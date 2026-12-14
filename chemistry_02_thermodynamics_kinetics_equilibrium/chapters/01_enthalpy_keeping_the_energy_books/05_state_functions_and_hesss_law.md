## State Functions and Hess's Law

### Advance Organizer

**Goal:** Compute $\Delta H$ for a reaction nobody has measured by building it from reactions that have been measured.

**Prerequisites (quick refresher):**

- From *System, Surroundings, and the First Law*: heat $q$ and work $w$ are energy in transit, and $\Delta U = q + w$.
- From *Enthalpy and Thermochemical Equations*: $\Delta H$ is the heat exchanged at constant pressure. It flips sign when an equation is reversed and scales with the coefficients.

**Use this procedure when** a target reaction is hard to run cleanly (or never run), but you have $\Delta H$ values for other reactions that contain the same species.

**Defaults assumed throughout:** every reaction is at the same temperature (25 °C) and constant pressure, and values are rounded textbook numbers.

---

> [!question] Entry Prediction  
> Burning 1 mol of carbon completely gives $\text{CO}_2$ and releases 393.5 kJ: $\text{C(s)} + \text{O}_2\text{(g)} \rightarrow \text{CO}_2\text{(g)}$, $\Delta H = -393.5$ kJ. Burning 1 mol of CO to $\text{CO}_2$ releases 283.0 kJ: $\text{CO(g)} + \tfrac{1}{2}\text{O}_2\text{(g)} \rightarrow \text{CO}_2\text{(g)}$, $\Delta H = -283.0$ kJ.
>
> A student wants $\Delta H$ for $\text{C(s)} + \tfrac{1}{2}\text{O}_2\text{(g)} \rightarrow \text{CO(g)}$ and simply adds the two numbers: $-393.5 + (-283.0) = -676.5$ kJ. **Without any new calculation, what is wrong with this answer?**

> [!check]- Answer & Why  
> Making CO is only the *first part* of the journey from carbon to $\text{CO}_2$, and the CO still has 283.0 kJ left to release. So the carbon-to-CO step must release *less* than the full 393.5 kJ, not more. The student added two numbers without asking whether the equations line up. The CO equation has CO on the *reactant* side, but the target needs CO as a *product*. That mismatch calls for a reversal, which flips a sign. Doing this correctly is the whole procedure below.

---

### Conceptual Why + Worked Example

#### Concrete first: a mountain

A hiker starts at a trailhead (1,000 m above sea level) and ends at a summit (2,000 m). Two trails exist: a steep short one (3 km walked) and a winding gentle one (9 km walked).

|  | Steep trail | Winding trail |
| --- | --- | --- |
| Distance walked | 3 km | 9 km |
| Change in elevation | +1,000 m | +1,000 m |

- **Elevation** is a **state function**: a quantity whose value depends only on *where you are now* (the current condition), not on how you got there. Its change depends only on start and end.
- **Distance walked** is a **path function**: its value depends on the *route* taken.

#### The same split exists for energy

A gas in a piston-cylinder goes from state A to state B (same start, same end) by two different routes. The numbers are illustrative, but the pattern is real.

|  | Route I | Route II |
| --- | --- | --- |
| Heat in, $q$ | +80 J | +65 J |
| Work done on gas, $w$ | −30 J | −15 J |
| $\Delta U = q + w$ | **+50 J** | **+50 J** |

The routes differ in how much pressure is used while expanding, so $q$ and $w$ individually change. But their *sum* $\Delta U$ is the same, because internal energy is a state function. This **refutes the first misconception: "heat $q$ is a state function in every process."** Heat is a path function, as the table shows.

#### Why heat *looks* path-independent in chemistry

Enthalpy $H$ is a state function. At constant pressure (with only expansion work), the heat exchanged equals the change in this state function: $q_P = \Delta H$. That is why a reaction's heat at constant pressure does not depend on route. This works only under that restriction. It does not rescue $q$ in general.

#### Hess's law

> **Hess's law:** If a reaction can be written as the sum of other reactions, its $\Delta H$ is the sum of their $\Delta H$ values.

Why it must be true: take route 1 from reactants to products, then return by route 2 backwards. If the two routes had different $\Delta H$, each loop would end where it began yet gain or lose energy, which violates conservation of energy (the same principle as in Physics 01).

The map below shows the route for our entry problem. Each arrow is a measured or wanted $\Delta H$. Both ways from START to END must give the same total.

```mermaid
flowchart TD
  A["START: C(s) + O2(g)"]
  B["MIDDLE: CO(g) + 1/2 O2(g)"]
  C["END: CO2(g)"]
  A -->|"Direct burn: -393.5 kJ"| C
  A -->|"Target step: delta H = ?"| B
  B -->|"Burn CO: -283.0 kJ"| C
```

Reading the map: direct route = target step + burn-CO step, so target $= -393.5 - (-283.0)$.

#### Three manipulation rules

| Operation on an equation | Effect on $\Delta H$ | Why |
| --- | --- | --- |
| **Reverse** it | Flip the sign | Going back up the hill gives back what going down released |
| **Scale** by a factor $n$ (can be a fraction) | Multiply $\Delta H$ by $n$ | $\Delta H$ is per the coefficients as written |
| **Add** equations | Add the $\Delta H$ values | Hess's law |

When equations are added, a species on the left of one equation and the right of another **cancels** (is removed from both sides) only if it matches *exactly*, including phase.

#### Worked Example

**Find $\Delta H$ for the target:** $\text{C(s)} + \tfrac{1}{2}\text{O}_2\text{(g)} \rightarrow \text{CO(g)}$

**Given:**

- (1) $\text{C(s)} + \text{O}_2\text{(g)} \rightarrow \text{CO}_2\text{(g)}$, $\Delta H_1 = -393.5$ kJ
- (2) $\text{CO(g)} + \tfrac{1}{2}\text{O}_2\text{(g)} \rightarrow \text{CO}_2\text{(g)}$, $\Delta H_2 = -283.0$ kJ

**Step 1: Find where each target species sits.** C(s) is a reactant in the target and a reactant in (1), so keep (1) as written. CO(g) is a *product* in the target but a *reactant* in (2), so (2) must be reversed.

**Step 2: Apply the operations.**

- Keep (1): $\Delta H = -393.5$ kJ.
- Reverse (2): $\text{CO}_2\text{(g)} \rightarrow \text{CO(g)} + \tfrac{1}{2}\text{O}_2\text{(g)}$, $\Delta H = +283.0$ kJ. The sign flips because we now climb back up what the CO burn went down.
- Scaling: the target has 1 C and 1 CO, matching the coefficients, so no scaling is needed.

**Step 3: Add and cancel.**

- Left side total: $\text{C} + \text{O}_2 + \text{CO}_2$
- Right side total: $\text{CO}_2 + \text{CO} + \tfrac{1}{2}\text{O}_2$
- $\text{CO}_2$ appears on both sides, so cancel it. $\text{O}_2$ has 1 on the left and $\tfrac{1}{2}$ on the right, leaving $\tfrac{1}{2}\text{O}_2$ on the left.
- Net: $\text{C(s)} + \tfrac{1}{2}\text{O}_2\text{(g)} \rightarrow \text{CO(g)}$ ✓ matches the target.

**Step 4: Add the enthalpies.**

$$
\Delta H = (-393.5) + (+283.0) = -110.5 \text{ kJ}
$$

**Step 5: Sanity check.** −110.5 kJ is less negative than −393.5 kJ, just as the entry prediction required, because CO still holds energy it can release.

**Refuting the second misconception ("the steps must be the real mechanism"):** $\text{CO}_2$ is an intermediate bookkeeping entry that cancels. Burning carbon does not have to pass through $\text{CO}_2 \rightarrow \text{CO}$, and that reversed step probably never happens. The route is an accounting device. It works because only the start and end states matter.

---

### Faded Example

**Target:** $2\,\text{SO}_2\text{(g)} + \text{O}_2\text{(g)} \rightarrow 2\,\text{SO}_3\text{(g)}$

**Given:**

- (A) $\text{S(s)} + \text{O}_2\text{(g)} \rightarrow \text{SO}_2\text{(g)}$, $\Delta H_A = -296.8$ kJ
- (B) $\text{S(s)} + \tfrac{3}{2}\text{O}_2\text{(g)} \rightarrow \text{SO}_3\text{(g)}$, $\Delta H_B = -395.7$ kJ

**Step 1 (done for you):** $\text{SO}_2$ is a *reactant* with coefficient 2 in the target, but a *product* with coefficient 1 in (A). So reverse (A) and double it: $2\,\text{SO}_2\text{(g)} \rightarrow 2\,\text{S(s)} + 2\,\text{O}_2\text{(g)}$, $\Delta H = +593.6$ kJ.

> [!question] Your steps  
> **Step 2:** $\text{SO}_3$ is a product with coefficient 2 in the target but 1 in (B). By what factor do you scale (B)? Write the scaled equation and its $\Delta H$.  
> **Step 3:** Add your two modified equations. List what cancels and write the net equation.  
> **Step 4:** Add the $\Delta H$ values.  
> **Step 5:** Check atom balance on your net equation.

> [!check]- Answer & Why  
> **Step 2:** Multiply (B) by 2: $2\,\text{S(s)} + 3\,\text{O}_2\text{(g)} \rightarrow 2\,\text{SO}_3\text{(g)}$, $\Delta H = 2(-395.7) = -791.4$ kJ.  
> **Step 3:** Left total: $2\,\text{SO}_2 + 2\,\text{S} + 3\,\text{O}_2$. Right total: $2\,\text{S} + 2\,\text{O}_2 + 2\,\text{SO}_3$. Cancel $2\,\text{S}$ and $2\,\text{O}_2$, leaving $2\,\text{SO}_2\text{(g)} + \text{O}_2\text{(g)} \rightarrow 2\,\text{SO}_3\text{(g)}$.  
> **Step 4:** $+593.6 + (-791.4) = -197.8$ kJ.  
> **Step 5:** Left: 2 S, 4 + 2 = 6 O. Right: 2 S, 6 O. ✓ Balanced.
>
> **Why:** Solid sulfur appears on opposite sides in the two modified equations, so it cancels. It is a bookkeeping intermediate, not necessarily a real stage of the reaction.

---

### Boundary Conditions & Failure Modes

Hess's law is strict bookkeeping, so it fails when the bookkeeping fails.

**1. Species and phases must match exactly to cancel.** Liquid and gaseous water are different states:

| Equation | $\Delta H$ |
| --- | --- |
| $\text{H}_2\text{O(l)} \rightarrow \text{H}_2\text{O(g)}$ | +44.0 kJ per mole |

Cancelling $\text{H}_2\text{O(l)}$ against $\text{H}_2\text{O(g)}$ silently drops that 44 kJ.

**2. All equations must share the same conditions.** $\Delta H$ values depend on temperature and pressure. Mixing a value from 25 °C with one from 100 °C breaks the cycle.

**3. The heat you measure equals $\Delta H$ only at constant pressure.** In a sealed rigid container the measured heat equals $\Delta U$ instead. Hess's law for $\Delta H$ still holds, but a rigid-container measurement is not a $\Delta H$ value.

**4. Hess's law is silent on speed and on which route actually happens.** It tells you how much energy differs between a start state and an end state. It does not tell you whether a reaction is fast or slow.

|  | Question it answers | Tool |
| --- | --- | --- |
| **Thermodynamic control** (later chapters) | Which end state is lower in energy? | Energy bookkeeping, as in this unit |
| **Kinetic control** (later chapters) | Which route is *quicker*? | Rates and mechanisms |

For example, diamond has a slightly higher enthalpy than graphite, yet a diamond ring does not visibly turn to graphite. The energy bookkeeping says where the energy would end up, not how fast anything gets there.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (Unassisted)  
> Find $\Delta H$ for $\text{H}_2\text{(g)} + \tfrac{1}{2}\text{O}_2\text{(g)} \rightarrow \text{H}_2\text{O(g)}$ from:
>
> - (1) $2\,\text{H}_2\text{(g)} + \text{O}_2\text{(g)} \rightarrow 2\,\text{H}_2\text{O(l)}$, $\Delta H = -571.6$ kJ
> - (2) $\text{H}_2\text{O(l)} \rightarrow \text{H}_2\text{O(g)}$, $\Delta H = +44.0$ kJ

> [!check]- Answer & Why  
> Scale (1) by $\tfrac{1}{2}$: $\text{H}_2 + \tfrac{1}{2}\text{O}_2 \rightarrow \text{H}_2\text{O(l)}$, $\Delta H = -285.8$ kJ. Keep (2) as written, since $\text{H}_2\text{O(l)}$ is a product of the first step and a reactant of the second, so it cancels. Net: $\text{H}_2 + \tfrac{1}{2}\text{O}_2 \rightarrow \text{H}_2\text{O(g)}$.
>
> $$
> \Delta H = -285.8 + 44.0 = -241.8 \text{ kJ}
> $$
>
> **Why:** Making gas releases less energy than making liquid, because 44.0 kJ goes into the liquid-to-gas step. Using −285.8 kJ alone would describe liquid water, not the target.

> [!question] Problem 2 (Transfer)  
> A reaction $\text{W} \rightarrow \text{Z}$ has a measured direct $\Delta H = -42$ kJ. A chemist proposes a three-step route: $\text{W} \rightarrow \text{X}$ ($+15$ kJ), $\text{X} \rightarrow \text{Y}$ ($-30$ kJ), $\text{Y} \rightarrow \text{Z}$ (unknown). A colleague measures the last step as $-25$ kJ and says, "Different routes can have different heats, so no problem." Is the colleague right? What should the last step be?

> [!check]- Answer & Why  
> The colleague is wrong. All routes from W to Z at constant pressure and matching conditions must total the same $\Delta H$:
>
> $$
> 15 + (-30) + x = -42 \quad\Rightarrow\quad x = -27 \text{ kJ}
> $$
>
> A measured −25 kJ means something is off (a measurement error, mismatched phases or temperatures, or a species that doesn't actually cancel). It does *not* mean the route matters. The route may be purely hypothetical.

---

### Retention Anchors

**Decision triggers**

- A target is hard to run directly, but other reactions share its species → assemble it from those reactions.
- A species is on the wrong side compared to the target → **reverse** that equation and flip the sign.
- A coefficient differs from the target → **scale** the equation and multiply $\Delta H$ by the same factor.

**Invariants**

- $\Delta H$ is a change in a state function, so it depends only on start and end.
- Reverse → flip sign. Scale → multiply. Add equations → add $\Delta H$.
- Always check atom balance on the net equation.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "Heat $q$ is a state function in every process" | $q$ and $w$ are path-dependent. Only $q_P = \Delta H$ (constant pressure) and $q + w = \Delta U$ are path-independent. |
| "The steps must be the real mechanism" | The steps are bookkeeping. Intermediates cancel and may never exist. |
| Cancelling $\text{H}_2\text{O(l)}$ with $\text{H}_2\text{O(g)}$ | Phases must match exactly. |
| Reversing without flipping the sign (or scaling only the equation) | Every operation on the equation applies to $\Delta H$. |
| "ΔH tells me how fast it goes" | $\Delta H$ describes energy between states, not speed. |
