## Catalysis

### Advance Organizer

You have two separate tools for judging a reaction.

| Question | Tool | Where you built it |
| --- | --- | --- |
| Is this direction allowed? | $\Delta G = \Delta H - T\Delta S$ | Gibbs energy |
| How fast does it go? | Barrier height $E_a$, in $k = Ae^{-E_a/RT}$ | Barriers and mechanisms |

**The problem this unit solves:** a bottle of hydrogen peroxide (H₂O₂) can sit for months, even though breaking down into water and oxygen is strongly downhill in $G$. Add the right substance and it foams within seconds. What did that substance change, and what was it unable to change?

A **catalyst** is a substance that speeds up a reaction and is not used up overall.

**Refreshers**

- **Arrhenius:** at a fixed temperature and with the same $A$, a lower $E_a$ gives a larger rate constant $k$.
- **Rate-determining step:** in a multistep route, a step much slower than the others sets the overall rate.

> [!question] Entry Prediction  
> Breaking down 1 mol of dissolved H₂O₂ has $\Delta H \approx -95$ kJ and $E_a \approx 75$ kJ/mol. Adding iodide ions (I⁻) provides a route with $E_a \approx 57$ kJ/mol.
>
> Write down your guesses:
>
> 1. Does $\Delta H$ change?
> 2. How much I⁻ is left at the end?
> 3. Can I⁻ appear in the rate law?

> [!check]- Answer & Why
>
> 1. **No.** The starting substances and final products are the same, and $\Delta H$ depends only on those.
> 2. **The same amount you added** (in the ideal case). I⁻ is used in one step and returned in a later one.
> 3. **Yes.** A catalyst takes part in the steps, so its concentration can affect the rate even though it is missing from the overall equation.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: an experiment you can run or picture

**Safety:** use only 3% pharmacy peroxide, wear eye protection, keep the glasses open, and do not drink anything.

1. Stir dry yeast into warm (not hot) water.
2. Boil half of this mixture for several minutes, then let it cool to the same temperature as the other half.
3. Put equal amounts of 3% H₂O₂ into two tall glasses.
4. Add unboiled yeast to one and boiled yeast to the other.

Yeast contains **catalase**, an **enzyme** (a large biological molecule, usually a protein, that acts as a catalyst).

> [!question] Predict before you read on  
> Which glass foams, and why was it important to cool the boiled yeast first?

> [!check]- Answer & Why  
> The unboiled yeast glass foams strongly as O₂ gas is released. The boiled yeast glass shows little or no foam, because boiling destroyed the enzyme's working shape. Cooling first keeps temperature the same in both glasses, so a difference in foaming cannot be blamed on it.

#### 2. Representational: follow the catalyst through the steps

Iodide is a simpler catalyst than an enzyme, so we can track every particle. Its accepted textbook mechanism is:

- Step 1 (slow): H₂O₂ + I⁻ → H₂O + IO⁻
- Step 2 (fast): H₂O₂ + IO⁻ → H₂O + O₂ + I⁻

**Worked trace.** Start with one I⁻ and two H₂O₂ particles.

| Moment | H₂O₂ | I⁻ | IO⁻ | H₂O | O₂ |
| --- | --- | --- | --- | --- | --- |
| Start | 2 | 1 | 0 | 0 | 0 |
| After step 1 | 1 | **0** | 1 | 1 | 0 |
| After step 2 | 0 | **1** | 0 | 2 | 1 |

Adding the steps and cancelling what appears on both sides gives 2H₂O₂ → 2H₂O + O₂.

```mermaid
flowchart LR
    A["I⁻ (catalyst, ready)"] -->|"Step 1: takes H2O2, releases H2O"| B["IO⁻ (intermediate)"]
    B -->|"Step 2: takes H2O2, releases H2O and O2"| A
```

The loop is the key idea: the catalyst is **consumed, then regenerated**, so it can go around again.

#### 3. Representational: the energy profile

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 320" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Energy profiles with and without iodide (svg_diagram)</title>  
<text x="10" y="18" fill="currentColor" font-weight="bold">Energy profile (svg_diagram), kJ per mol H₂O₂</text>  
<line x1="40" y1="295" x2="40" y2="35" stroke="currentColor" />  
<text x="20" y="200" fill="currentColor" transform="rotate(-90 20 200)">energy</text>  
<line x1="40" y1="295" x2="640" y2="295" stroke="currentColor" />  
<text x="280" y="314" fill="currentColor">reaction progress</text>  
<line x1="130" y1="150" x2="620" y2="150" stroke="currentColor" stroke-dasharray="2 5" opacity="0.6" />  
<path d="M60,150 L130,150 C220,150 240,60 320,60 C420,60 430,264 520,264 L590,264" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<path d="M130,150 C200,150 230,82 270,82 C300,82 300,132 325,132 C345,132 350,108 370,108 C405,108 450,264 520,264" fill="none" stroke="`#2f80ed`" stroke-width="3" stroke-dasharray="8 5" />  
<line x1="440" y1="40" x2="475" y2="40" stroke="`#d9534f`" stroke-width="3" />  
<text x="482" y="44" fill="currentColor">no catalyst: Ea ≈ 75</text>  
<line x1="440" y1="62" x2="475" y2="62" stroke="`#2f80ed`" stroke-width="3" stroke-dasharray="8 5" />  
<text x="482" y="66" fill="currentColor">with I⁻: Ea ≈ 57</text>  
<text x="55" y="170" fill="currentColor">reactants</text>  
<text x="525" y="284" fill="currentColor">products</text>  
<text x="300" y="152" fill="currentColor">IO⁻</text>  
<line x1="610" y1="150" x2="610" y2="264" stroke="currentColor" stroke-width="2" />  
<path d="M605,255 L610,264 L615,255" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="620" y="202" fill="currentColor">ΔH ≈ −95</text>  
<text x="620" y="220" fill="currentColor">(both)</text>  
</svg>

*The heights between the two humps are schematic.* The catalyzed route has **two humps**, one per step, with the intermediate in the dip between them. The first hump is higher, matching the slow step. Both routes start and end at the same levels.

#### 4. Worked Example: how much faster, and in which direction?

**Given:** $T = 298$ K. Assume $A$ is the same for both routes, which makes this a rough estimate.

**Step 1. Compare the rate constants.** Dividing one Arrhenius equation by the other cancels $A$:

$$
\frac{k_{cat}}{k_{uncat}} = e^{(E_{a,uncat}-E_{a,cat})/RT}
$$

**Step 2. Match the units.** $RT = 8.314 \times 298 = 2478$ J/mol $= 2.478$ kJ/mol.

**Step 3. Substitute.** $(75-57)/2.478 = 7.26$, and $e^{7.26} \approx 1.4 \times 10^3$. The rate constant is about 1400 times larger.

*Why so large for a modest drop?* The barrier sits in an exponent, so a lower barrier greatly increases the fraction of collisions with enough energy.

**Step 4. Check the reverse direction.** $E_{a,rev} = E_{a,fwd} - \Delta H$.

| Route | Forward $E_a$ | Reverse $E_a$ | Forward minus reverse |
| --- | --- | --- | --- |
| No catalyst | 75 | $75 + 95 = 170$ | $-95$ |
| With I⁻ | 57 | $57 + 95 = 152$ | $-95$ |

Both barriers drop by 18 kJ/mol. A catalyzed route is open in **both directions**, while the gap between start and finish stays fixed.

#### 5. Faded Example: a new catalytic cycle

In the upper atmosphere, chlorine atoms affect ozone (O₃):

- Step 1: Cl + O₃ → ClO + O₂
- Step 2: ClO + O → Cl + O₂

> [!question] Complete the analysis
>
> 1. Overall equation: cancel ______ and ______.
> 2. The catalyst is ______ because it appears first as a ______ and later as a ______.
> 3. The intermediate is ______.
> 4. The direct reaction has $E_a \approx 17$ kJ/mol, and step 1 has $E_a \approx 2$ kJ/mol. The overall $\Delta H \approx -392$ kJ. With Cl present, $\Delta H =$ ______.

> [!check]- Answer & Why
>
> 1. Cancel **Cl** and **ClO**, leaving O₃ + O → 2O₂.
> 2. **Cl** is the catalyst: first a **reactant**, later a **product**. It is returned, so one Cl atom can destroy many O₃ molecules.
> 3. **ClO**: it is made first and used up afterward.
> 4. **Still $-392$ kJ.** The route changed, but the starting substances and final products did not.

#### 6. The abstract rule

| Species | First appearance in the steps | Later | In overall equation? |
| --- | --- | --- | --- |
| **Catalyst** | Reactant (used) | Product (returned) | No |
| **Intermediate** | Product (made) | Reactant (used) | No |

**Invariant:** a catalyst provides an **alternative pathway with a lower effective activation energy**. This changes $k$, and so the rate. It does not change the endpoints, so $\Delta H$, $\Delta S$, and $\Delta G$ stay the same.

#### 7. Why surfaces and enzymes level off

Some catalysts work by holding reactants at particular spots:

- A **surface catalyst** is a solid, such as platinum. Gas or dissolved particles stick to it (**adsorb**), react, and leave.
- An enzyme holds its reactant, called the **substrate**, in a pocket called the **active site**.

Picture 3 checkout counters. With one customer waiting now and then, more customers means more sales per minute. With a long queue, all counters are busy, and a longer queue adds nothing.

Now write this as a mechanism, with E for enzyme and S for substrate:

- E + S ⇌ ES (fast in both directions, rate constants $k_f$ and $k_r$)
- ES → E + P (slow, rate constant $k_2$)

**Worked derivation**

1. The slow step sets the rate: $\text{rate} = k_2[ES]$. ES is an intermediate, so we need to replace it.
2. Pre-equilibrium condition for the fast step: $k_f[E][S] = k_r[ES]$.
3. The enzyme is regenerated, so its total is fixed: $E_{tot} = [E] + [ES]$.
4. Substitute $[E] = E_{tot} - [ES]$ and solve, writing $c = k_r/k_f$:

$$
[ES] = \frac{E_{tot}[S]}{c+[S]}
$$

5. Therefore:

$$
\text{rate} = \frac{V_{max}[S]}{c+[S]}, \qquad V_{max} = k_2E_{tot}
$$

$V_{max}$ is the ceiling rate, reached as nearly every active site is occupied.

**Trace it** with $V_{max} = 10$ µmol/(L·s) and $c = 2$ mmol/L:

| [S] (mmol/L) | 0.2 | 0.4 | 2 | 20 | 40 |
| --- | --- | --- | --- | --- | --- |
| Rate | 0.91 | 1.67 | 5.00 | 9.09 | 9.52 |

- At **low** [S], doubling [S] nearly doubles the rate (close to first order).
- At [S] $= c$, the rate is half of $V_{max}$.
- At **high** [S], doubling [S] barely matters (close to zeroth order).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Saturation curves with all sites and half the sites working (svg_diagram)</title>  
<text x="10" y="18" fill="currentColor" font-weight="bold">Saturation (svg_diagram)</text>  
<line x1="60" y1="220" x2="570" y2="220" stroke="currentColor" />  
<line x1="60" y1="220" x2="60" y2="30" stroke="currentColor" />  
<line x1="60" y1="40" x2="560" y2="40" stroke="currentColor" stroke-dasharray="3 5" opacity="0.6" />  
<line x1="60" y1="130" x2="560" y2="130" stroke="currentColor" stroke-dasharray="3 5" opacity="0.6" />  
<text x="22" y="44" fill="currentColor">10</text>  
<text x="30" y="134" fill="currentColor">5</text>  
<text x="30" y="224" fill="currentColor">0</text>  
<polyline points="60,220 72.5,184 85,160 110,130 135,112 160,100 210,85 260,76 360,66 460,60 560,56" fill="none" stroke="`#2f80ed`" stroke-width="3" />  
<polyline points="60,220 72.5,202 85,190 110,175 135,166 160,160 210,153 260,148 360,143 460,140 560,138" fill="none" stroke="`#d9534f`" stroke-width="3" stroke-dasharray="8 5" />  
<text x="360" y="88" fill="currentColor">all sites working (solid)</text>  
<text x="360" y="166" fill="currentColor">half the sites lost (dashed)</text>  
<text x="55" y="238" fill="currentColor">0</text>  
<text x="303" y="238" fill="currentColor">10</text>  
<text x="550" y="238" fill="currentColor">20</text>  
<text x="260" y="260" fill="currentColor">[S] in mmol/L</text>  
</svg>

---

### First-Principles Mechanism & Misconceptions

#### Why a catalyst can lower the barrier

A catalyst forms temporary attractions or bonds with reactants. This can:

- **weaken a bond** that has to break,
- **hold particles close** and in a suitable orientation, or
- **split one hard change into easier steps.**

The first and third can lower $E_a$. Holding particles in a good orientation mainly affects $A$. Real catalysts can change both.

A good catalyst must also **let go** of the product. If the product stays stuck, the site cannot be reused.

#### Misconception 1: "A catalyst takes no part in the reaction"

> [!question] Predict  
> If that were true, what would doubling [I⁻] do to the rate of H₂O₂ breakdown?

> [!check]- Answer & Why  
> **Refute:** the claim predicts no change. In fact the rate doubles, because the slow step is H₂O₂ + I⁻, giving $\text{rate} = k[H_2O_2][I^-]$.
>
> **Repair:** a catalyst **takes part and is returned**. "Not used up overall" is different from "not involved".

#### Misconception 2: "A catalyst changes $\Delta H$ or $\Delta G$"

> [!question] Predict  
> Suppose a catalyzed route released 120 kJ per mole, while the uncatalyzed route released 95 kJ between the same substances. What would happen if you went forward by the first route and back by the second?

> [!check]- Answer & Why  
> **Refute:** you would gain 120 kJ, spend 95 kJ, and return to your starting substances with 25 kJ created from nothing. That violates conservation of energy.
>
> **Repair:** $H$, $S$, and $G$ are **state functions**. Between the same states at the same conditions, their changes are the same by any route. A catalyst therefore cannot turn $\Delta G > 0$ into $\Delta G < 0$.

#### Kinetic control versus thermodynamic control

- **Thermodynamic control:** the products are decided by which outcome is lowest in $G$. This requires routes that let the products keep converting until the more stable ones dominate.
- **Kinetic control:** the products are decided by which route is **fastest**, and they do not get converted to the more stable alternative in the time available.

Ammonia can react with oxygen in two downhill ways ($\Delta G^\circ$ at 298 K, water as gas):

| Reaction | $\Delta G^\circ$ (kJ) | Observed |
| --- | --- | --- |
| 4NH₃ + 3O₂ → 2N₂ + 6H₂O | about $-1306$ | Main result of ordinary burning in oxygen |
| 4NH₃ + 5O₂ → 4NO + 6H₂O | about $-956$ | Main result over a hot platinum-rhodium catalyst with brief contact |

The reactor runs far hotter than 298 K, but both reactions remain downhill.

> [!question] Refute it  
> "The most downhill product always forms." What does the catalyst row show, and did the catalyst change either $\Delta G^\circ$?

> [!check]- Answer & Why  
> The claim is false. The catalyst speeds the route to NO much more than the route to N₂, and the gas leaves before much NO can break down. This is **kinetic control**. Neither $\Delta G^\circ$ changed. The catalyst changed which allowed outcome arrives first.

#### Boundary conditions: where the simple picture breaks

| Situation | What happens | Why |
| --- | --- | --- |
| High [S] | Rate levels off | Nearly all sites are occupied |
| **Poisoning** | Ceiling drops | A substance sticks tightly to sites and blocks them, as lead does to car exhaust catalysts |
| **Denaturation** | Enzyme activity falls or stops | Heat or unsuitable pH disrupts the attractions that hold its working shape |
| Heating an enzyme | Faster at first, then slower | Arrhenius speed-up competes with denaturation |

"Regenerated" therefore does not mean "lasts forever". Side processes can damage or block a real catalyst.

The derivation above also assumes far more substrate than enzyme, and a second step much slower than the back reaction of the first. Without the second assumption, simple enzymes often keep the same curve shape, but the constant $c$ has a different meaning.

---

### Contrasting Cases

| Case | Catalyst? | Lower-barrier new route? | Returned? | Key feature |
| --- | --- | --- | --- | --- |
| I⁻ dissolved with H₂O₂ | Yes | Yes | Yes | Same phase as the reactant |
| Platinum in H₂ + O₂ | Yes | Yes | Yes | Solid surface; the gases can react rapidly at room temperature |
| Catalase with H₂O₂ | Yes | Yes (about 8 kJ/mol, textbook value) | Yes | Active site; can be denatured |
| **Non-example:** heating H₂O₂ | No | No | Not a substance | More molecules cross the barriers already there |
| **Non-example:** IO⁻ | No | It is part of the route | Made, then used | Intermediate |
| **Non-example:** a fuel's O₂ supply | No | No | No | A reactant, used up overall |

Catalase, platinum, and iodide differ in what they are made of. What they share is an alternative route and regeneration.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening its key.

> [!question] 1. Mechanism recall  
> Explain in a causal chain why a catalyst changes the rate but not $\Delta G$.

> [!check]- Answer & Why  
> Catalyst takes part in new steps → the route has a lower effective barrier → a larger fraction of collisions can cross it → larger $k$ → faster rate.
>
> The catalyst is regenerated, so the initial and final substances are unchanged → $G$ is a state function → $\Delta G$ is unchanged.

> [!question] 2. Discrimination
>
> 1. Ce⁴⁺ + Mn²⁺ → Ce³⁺ + Mn³⁺ (slow)
> 2. Ce⁴⁺ + Mn³⁺ → Ce³⁺ + Mn⁴⁺ (fast)
> 3. Tl⁺ + Mn⁴⁺ → Tl³⁺ + Mn²⁺ (fast)
>
> Give the overall equation, the catalyst, the intermediates, and the rate law.

> [!check]- Answer & Why
>
> - **Overall:** 2Ce⁴⁺ + Tl⁺ → 2Ce³⁺ + Tl³⁺
> - **Catalyst:** Mn²⁺, used in step 1 and returned in step 3
> - **Intermediates:** Mn³⁺ and Mn⁴⁺, each made and then used
> - **Rate law:** $\text{rate} = k[Ce^{4+}][Mn^{2+}]$, from the slow elementary step
>
> Tl⁺ is absent from the rate law because it reacts after the slow step.

> [!question] 3. Novel transfer  
> An enzyme gives these rates:
>
| [S] (mmol/L) | 0.1 | 0.2 | 50 | 100 |
| --- | --- | --- | --- | --- |
| Rate (µmol/(L·s)) | 0.95 | 1.82 | 19.2 | 19.6 |
>
> (a) Estimate the reaction order in S at low and at high [S].  
> (b) A poison permanently disables 25% of the enzyme. Predict the rate at [S] = 100.  
> (c) Will adding much more substrate restore the old ceiling?

> [!check]- Answer & Why  
> (a) At low [S], doubling multiplies the rate by about 1.9, so the order is **near 1**. At high [S], doubling multiplies it by about 1.02, so the order is **near 0**.
>
> (b) $V_{max} = k_2E_{tot}$ is proportional to the amount of working enzyme, so $19.6 \times 0.75 = 14.7$ µmol/(L·s).
>
> (c) **No.** The missing sites cannot process substrate. More S only helps fill the sites that still work.

> [!question] 4. Spiral link: direction, barriers, and mechanism  
> A reaction has $\Delta H^\circ = +50$ kJ/mol, $\Delta S^\circ = +100$ J/(mol·K), and forward $E_a = 120$ kJ/mol. A catalyst lowers this to 80 kJ/mol. Treat $\Delta H^\circ$ and $\Delta S^\circ$ as constant with temperature.
>
> Find both reverse barriers, $\Delta G^\circ$ at 298 K, and the crossover temperature. What did the catalyst change?

> [!check]- Answer & Why
>
> - **Reverse barriers:** $120 - 50 = 70$ kJ/mol without the catalyst, and $80 - 50 = 30$ kJ/mol with it.
> - **Gibbs energy:** $\Delta G^\circ = 50 - 298(0.100) = +20.2$ kJ/mol, so the forward direction is not spontaneous under standard conditions at 298 K.
> - **Crossover:** $T = 50/0.100 = 500$ K, with or without the catalyst.
>
> The catalyst lowered both barriers by 40 kJ/mol and changed the mechanism and rates. It did not change $\Delta H^\circ$, $\Delta S^\circ$, $\Delta G^\circ$, or the crossover temperature.

---

### Retention Anchors

**Lean primitives**

- **Catalyst:** used in a step, regenerated later.
- **Intermediate:** made in a step, used later.
- **Saturation:** a limited number of sites sets a ceiling rate.
- **Kinetic control:** the faster route decides the product.

**Causal edges**

- New route → lower effective $E_a$ → larger $k$ → faster reaction
- Same endpoints → same $\Delta H$, $\Delta S$, $\Delta G$
- High [S] → sites nearly full → rate near $V_{max}$
- Poisoning or denaturation → fewer working sites → lower $V_{max}$

**Refuted misconceptions**

- ~~A catalyst takes no part.~~ It takes part and is returned.
- ~~A catalyst changes $\Delta H$ or $\Delta G$.~~ It changes the route between the same states.
- ~~The most downhill product always forms.~~ A faster route can decide what you get.
