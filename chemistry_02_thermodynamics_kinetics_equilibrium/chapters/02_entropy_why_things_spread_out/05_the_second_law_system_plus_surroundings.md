## The Second Law: System Plus Surroundings

### Advance Organizer

You already know how to find the entropy change of a **system**, the part of the world you choose to study. Entropy measures how many particle-and-energy arrangements fit what you see: $S = k_B \ln W$.

That leaves a puzzle. Liquid water freezes on its own in a freezer, yet ice has **lower** entropy than liquid water. If nature favors more arrangements, how can this happen?

The answer is that you have been counting only part of the world. This unit adds the **surroundings**, everything outside the system that can exchange energy with it.

```mermaid
flowchart LR
    A["Ch 1: energy is conserved"] --> C["This unit: add BOTH entropy changes"]
    B["Ch 2: entropy counts arrangements"] --> C
    C --> D["Which direction can happen on its own?"]
```

**Two quick refreshers**

- **Standard molar entropy $S^\circ$:** the entropy of 1 mol of a substance in its standard state, and $\Delta S^\circ_{rxn}$ is the total for products minus the total for reactants.
- **Enthalpy change $\Delta H$:** the heat exchanged at constant pressure, negative when the system releases heat (exothermic) and positive when it absorbs heat (endothermic).

**One new word.** A process is **spontaneous** if it can proceed on its own, without a continuing push from outside. The word says nothing about speed.

> [!question] Entry Prediction  
> A cup of liquid water sits in a freezer held at −10 °C, and it freezes. Commit to answers before reading on.
>
> 1. Does the entropy of the **water** go up or down?
> 2. Does the entropy of **water plus freezer** go up, go down, or stay the same?

> [!check]- Answer & Why
>
> 1. **Down.** Molecules locked in ice have fewer possible arrangements than molecules moving in a liquid.
> 2. **Up.** Freezing releases heat into the freezer, which gives the freezer's particles more ways to share energy. That gain is larger than the water's loss. You will calculate both below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Heat leaving the system goes somewhere

When water freezes, new attractions lock molecules into place, and energy is released as heat. The first law says this energy is not destroyed. It enters the freezer.

More energy in the freezer means more energy packets to share among its particles, so its entropy rises.

#### Step 2: The same heat matters more when it is cold

Take a tiny model: 3 particles sharing identical energy packets. A "cold" version holds few packets and a "hot" version holds many. Add **one** packet to each.

| Model | Packets, before → after | Arrangements $W$ | Entropy gain, $\Delta S/k_B = \ln(W_{after}/W_{before})$ |
| --- | --- | --- | --- |
| Cold | 1 → 2 | 3 → 6 | $\ln 2 = 0.69$ |
| Hot | 10 → 11 | 66 → 78 | $\ln 1.18 = 0.17$ |

The same packet buys about four times more entropy in the cold model. A cold object has little energy, so one more packet greatly expands its options. A hot object already has many options, so one more changes relatively little.

For **large surroundings that stay at temperature $T$**, this becomes an exact and established relation (the tiny model shows the trend, and does not derive the formula):

$$
\Delta S_{surr} = \frac{q_{surr}}{T}
$$

Here $T$ is in kelvin, and $q_{surr}$ is the heat the surroundings **receive**.

#### Step 3: Rewrite it using the system's enthalpy

Follow the chain:

1. Heat gained by one side is lost by the other: $q_{surr} = -q_{sys}$.
2. At constant pressure: $q_{sys} = \Delta H_{sys}$.
3. Therefore:

$$
\Delta S_{surr} = -\frac{\Delta H_{sys}}{T}
$$

The minus sign records a change of viewpoint. If the system **releases** heat ($\Delta H_{sys} < 0$), the surroundings **gain** entropy.

#### Worked Example: water freezing at −10 °C

**Given**, per mole of water frozen: $\Delta H_{sys} = -6.01$ kJ and $\Delta S_{sys} = -22.0$ J/K. We treat both as constant near 0 °C.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Choose the system | 1 mol of water; the freezer is the surroundings | Signs depend on this choice |
| 2. Convert units | $T = -10 + 273.15 = 263.15$ K; $\Delta H = -6010$ J | The formula needs kelvin, and entropy is in J/K |
| 3. Surroundings | $\Delta S_{surr} = -(-6010)/263.15 = +22.84$ J/K | Released heat spreads into the freezer |
| 4. Add | $\Delta S_{total} = -22.0 + 22.84 = +0.84$ J/K | Both parts of the world count |
| 5. Judge | Total is positive, so freezing **is spontaneous** | More total arrangements after than before |

#### Faded Example: water at +10 °C

> [!question] Your turn  
> Use the same $\Delta H_{sys}$ and $\Delta S_{sys}$. Fill in the blanks for freezing at +10 °C.
>
> 1. $T =$ ____ K
> 2. $\Delta S_{surr} =$ ____ J/K
> 3. $\Delta S_{total} =$ ____ J/K
> 4. Which process is spontaneous, freezing or melting? Why?

> [!check]- Answer & Why
>
> 1. $T = 283.15$ K
> 2. $\Delta S_{surr} = +6010/283.15 = +21.23$ J/K
> 3. $\Delta S_{total} = -22.0 + 21.23 = -0.77$ J/K
> 4. **Melting.** Reversing a process flips the sign of every change, so melting has $\Delta S_{total} = +0.77$ J/K. At the warmer temperature, the freezer-side gain (now really a warm room) is too small to pay for the water's loss.

#### The pattern

Only $T$ changed much in the table below, and it changed the verdict.

| Temperature | $\Delta S_{sys}$ (J/K) | $\Delta S_{surr}$ (J/K) | $\Delta S_{total}$ (J/K) | What happens |
| --- | --- | --- | --- | --- |
| −10 °C | −22.0 | +22.84 | **+0.84** | Freezing can occur |
| 0 °C | −22.0 | +22.00 | **0.00** | Balance: ice and water coexist |
| +10 °C | −22.0 | +21.23 | **−0.77** | Melting can occur |

#### The abstract rule

$$
\Delta S_{total} = \Delta S_{sys} + \Delta S_{surr}
$$

**Second law:** every spontaneous process increases the total entropy of system plus surroundings.

| Result for the process as written | Meaning |
| --- | --- |
| $\Delta S_{total} > 0$ | Spontaneous in the forward direction |
| $\Delta S_{total} = 0$ | **Equilibrium**: neither direction is favored |
| $\Delta S_{total} < 0$ | Not spontaneous forward; the reverse is spontaneous |

---

### First-Principles Mechanism & Misconceptions

#### Why the total decides

Entropies add because multiplicities multiply: $W_{total} = W_{sys} \times W_{surr}$. The world can lose arrangements on one side and still gain overall, if the other side multiplies by a larger factor.

A total of +0.84 J/K looks tiny, but $k_B$ is about $1.38 \times 10^{-23}$ J/K. So $W_{total}$ grows by a factor of $e^{\Delta S_{total}/k_B}$, roughly $e^{6 \times 10^{22}}$. With that many more arrangements on one side, the reverse change is never seen in practice.

#### Misconception 1

> [!question] Predict  
> "A spontaneous process must raise the system's own entropy." True or false? Test it on magnesium burning: a gas and a solid become a solid.

> [!check]- Refute & Repair  
> **False.** For $2Mg(s) + O_2(g) \rightarrow 2MgO(s)$, a mole of gas disappears and $\Delta S_{sys}$ is negative, yet magnesium burns vigorously. The large heat release raises the surroundings' entropy far more.
>
> **Repair:** the second law's test applies to $\Delta S_{total}$, never to $\Delta S_{sys}$ alone (unless no energy or matter can cross the boundary, so the surroundings are unaffected).

#### Misconception 2

> [!question] Predict  
> "Water freezing lowers entropy, so it breaks the second law." What is missing from this argument?

> [!check]- Refute & Repair  
> **The surroundings are missing.** At −10 °C the water loses 22.0 J/K while the freezer gains 22.84 J/K. The total rises, exactly as the law requires.
>
> **Repair:** local order is allowed whenever enough entropy is produced elsewhere.

#### Misconception 3: what equilibrium looks like

> [!question] Predict  
> Ice and water sit together at 0 °C with no heat entering or leaving the pair. Have the molecules stopped changing phase? Must the mixture be half ice?

> [!check]- Refute & Repair  
> **No to both.** Molecules keep joining and leaving the ice surface. The two directions proceed at matching pace, so the amounts you see stay steady.
>
> The mixture can be 5% ice or 95% ice. Freezing or melting a little more gives $\Delta S_{total} = 0$ in either case.
>
> **Repair:** equilibrium means no **net** change. It does not mean no motion or equal amounts.

#### Allowed is not the same as fast

The second law tells you which direction is **possible**. It does not tell you how long it takes.

- **Thermodynamic control:** what you observe is the outcome favored by total entropy, because the system had a workable route and enough time to get there.
- **Kinetic control:** what you observe is set by which change can happen quickly enough, even if another state would give higher total entropy.

| Case | $\Delta S_{total}$ for the change | What you observe | Lesson |
| --- | --- | --- | --- |
| Diamond → graphite, 25 °C | About +9.7 J/K per mol: allowed | Diamond persists | Rearranging the strong bonds is extraordinarily slow |
| Very clean water at −10 °C → ice | +0.84 J/K per mol: allowed | It can stay liquid for a long time | It may need a seed crystal or disturbance to start |
| Liquid water → hydrogen and oxygen gas, 25 °C | Negative: not allowed | No decomposition on its own | Waiting longer does not help |

#### Where the formula applies, and where it breaks

$\Delta S_{surr} = -\Delta H_{sys}/T$ requires:

- **Large surroundings** whose temperature $T$ stays constant. A small insulated box would warm up as the water froze.
- **Constant pressure**, so that $q_{sys} = \Delta H_{sys}$.
- **No work other than expansion work.** If a battery does electrical work on the system, heat no longer equals $\Delta H$.

Our water numbers also assume $\Delta H$ and $\Delta S_{sys}$ do not change with temperature. This is an approximation. Both are somewhat smaller in size at −10 °C, but the total stays close to +0.8 J/K.

---

### Contrasting Cases

All three are at 298 K. Values are per reaction as written, using standard-state data.

|  | A: Magnesium burns | B: Ammonium nitrate dissolves | C: Water splits (non-example) |
| --- | --- | --- | --- |
| Equation | $2Mg(s) + O_2(g) \rightarrow 2MgO(s)$ | $NH_4NO_3(s) \rightarrow NH_4^+(aq) + NO_3^-(aq)$ | $2H_2O(l) \rightarrow 2H_2(g) + O_2(g)$ |
| $\Delta H^\circ$ (kJ) | −1203 | +25.7 | +571.6 |
| $\Delta S^\circ_{sys}$ (J/K) | −217 | +108.7 | +326.7 |

> [!question] Predict, then calculate  
> Which processes are spontaneous? Guess first, then find $\Delta S_{surr}$ and $\Delta S_{total}$ for each.

> [!check]- Answer & Why
>
|  | A | B | C |
| --- | --- | --- | --- |
| $\Delta S_{surr}$ (J/K) | +4035 | −86.2 | −1917 |
| $\Delta S_{total}$ (J/K) | **+3818** | **+22.5** | **−1590** |
| Spontaneous? | Yes | Yes | No |
>
> - **A:** the system becomes more ordered, but the surroundings gain far more.
> - **B:** the surroundings lose entropy (the solution draws in heat and feels cold), but the spreading of ions gains more.
> - **C:** the system's entropy rises a lot, yet the heat that must be taken from the surroundings costs much more.
>
> Compare A with C: **the sign of $\Delta S_{sys}$ alone would give the wrong verdict both times.**

---

### Exit Check (Unassisted Production)

Close the material above and write your answers before opening each key.

> [!question] 1. Mechanism recall  
> Explain in your own words why $\Delta S_{surr}$ has (a) a minus sign and (b) $T$ in the denominator.

> [!check]- Answer & Why  
> (a) Heat released by the system is received by the surroundings, so $q_{surr} = -q_{sys} = -\Delta H_{sys}$ at constant pressure.
>
> (b) A given amount of heat opens proportionally more new arrangements in cold surroundings, which hold little energy, than in hot ones.

> [!question] 2. Discrimination  
> Limestone decomposes: $CaCO_3(s) \rightarrow CaO(s) + CO_2(g)$, with $\Delta H = +178.3$ kJ and $\Delta S_{sys} = +160$ J/K. A student says, "A gas forms, so entropy rises, so it is spontaneous." Judge this at 298 K and at 1200 K. Treat $\Delta H$ and $\Delta S_{sys}$ as constant.

> [!check]- Answer & Why  
> At 298 K: $\Delta S_{surr} = -178300/298 = -598$ J/K, so $\Delta S_{total} = -438$ J/K. **Not spontaneous.**
>
> At 1200 K: $\Delta S_{surr} = -178300/1200 = -149$ J/K, so $\Delta S_{total} = +11$ J/K. **Spontaneous.**
>
> The student counted only the system. Heating shrinks the entropy cost of pulling heat from the surroundings, which is why lime kilns run hot. These figures describe CO₂ at its standard pressure.

> [!question] 3. Novel transfer  
> A reusable hand warmer holds liquid sodium acetate trihydrate. It stays liquid for weeks at 25 °C. Clicking a metal disc inside makes it crystallize and warm up. Per mole crystallized, use these rounded values: $\Delta H = -36$ kJ and $\Delta S_{sys} = -109$ J/K.
>
> 1. Was crystallization allowed at 25 °C **before** the click?
> 2. What did the click change?
> 3. Why does heating the pack to 70 °C or above reset it?

> [!check]- Answer & Why
>
> 1. **Yes.** $\Delta S_{total} = -109 + 36000/298 = +12$ J/K.
> 2. It provided a way for crystals to **start**. It did not make the process allowed, because it already was. The long wait was kinetic control.
> 3. At 343 K, $\Delta S_{total} = -109 + 36000/343 = -4$ J/K for crystallization. The reverse, melting, has +4 J/K and is spontaneous.

> [!question] 4. Spiral link: energy and entropy together  
> 36.0 g of liquid water freezes in a large freezer at −10 °C (molar mass 18.0 g/mol; use the water data from the worked example). Find the heat released, the three entropy changes, and say which quantity is conserved: energy, entropy, both, or neither.

> [!check]- Answer & Why  
> $n = 36.0/18.0 = 2.00$ mol. Heat released $= 2.00 \times 6.01 = 12.0$ kJ.
>
> - $\Delta S_{sys} = 2.00 \times (-22.0) = -44.0$ J/K
> - $\Delta S_{surr} = +12020/263.15 = +45.7$ J/K
> - $\Delta S_{total} = +1.7$ J/K
>
> **Energy is conserved:** the water loses what the freezer gains. **Total entropy is not conserved:** it increases. Enthalpy and entropy changes both scale with the amount of substance.

---

### Retention Anchors

**Primitives**

- $\Delta S_{total} = \Delta S_{sys} + \Delta S_{surr}$
- $\Delta S_{surr} = -\Delta H_{sys}/T$ (large surroundings, constant $T$ and pressure, expansion work only)
- Spontaneous: $\Delta S_{total} > 0$. Equilibrium: $\Delta S_{total} = 0$.

**Causal edges**

- System releases heat → surroundings gain energy → surroundings' entropy rises
- Lower $T$ → larger entropy change in the surroundings per joule
- Allowed direction → says nothing about speed

**Refuted misconceptions**

- ✗ "The system's entropy must rise." → Only the total must.
- ✗ "Freezing breaks the second law." → The surroundings pay for it.
- ✗ "Spontaneous means fast." → Diamond is a counterexample.
- ✗ "Equilibrium means stopped, or 50/50." → It means no net change.
