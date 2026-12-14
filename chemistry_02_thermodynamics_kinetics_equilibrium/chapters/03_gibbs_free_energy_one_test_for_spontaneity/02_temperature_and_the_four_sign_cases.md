## Temperature and the Four Sign Cases

### Advance Organizer

**Where you are:** You have one test for the favored direction of a change. This unit asks **at which temperatures** a change passes that test.

**Refreshers**

- **Gibbs free energy:** At constant temperature and pressure, $\Delta G = \Delta H - T\Delta S$, and a change is favored when $\Delta G < 0$.
- **Straight lines:** In $y = mx + b$, $m$ is the slope (change in $y$ per change in $x$) and $b$ is the value of $y$ at $x = 0$.

**Words used here**

| Term | Plain meaning |
| --- | --- |
| Spontaneous, or favored | The change can proceed in this direction without a continual outside push. It does **not** mean fast. |
| $\Delta H > 0$ (endothermic) | The system takes in heat. |
| $\Delta S > 0$ | The system's own entropy increases. |
| $T$ | Temperature, always in kelvin here. |

> [!question] Entry Prediction  
> Melting ice absorbs heat ($\Delta H = +6.01\ \text{kJ/mol}$) and raises the entropy of the water ($\Delta S = +22.0\ \text{J/(mol·K)}$).
>
> Is melting (a) never favored, because it absorbs heat, (b) always favored, because entropy rises, or (c) dependent on temperature? Write one sentence giving your cause.

> [!check]- Answer & Why  
> **(c).** Absorbing heat lowers the entropy of the surroundings, while melting raises the entropy of the water. Temperature decides which effect is larger. Choice (a) looks only at heat, and choice (b) looks only at the system.

### Concrete-to-Abstract Model

#### Concrete: one ice cube, three temperatures

First put both quantities in the same energy unit:

$$
\Delta S = 22.0\ \frac{\text{J}}{\text{mol·K}} \times \frac{1\ \text{kJ}}{1000\ \text{J}} = 0.0220\ \frac{\text{kJ}}{\text{mol·K}}
$$

Then compute $\Delta G = \Delta H - T\Delta S$ for the change ice → liquid water.

| $T$ (K) | $\Delta H$ (kJ/mol) | $T\Delta S$ (kJ/mol) | $\Delta G$ (kJ/mol) | Verdict |
| --- | --- | --- | --- | --- |
| 263 (freezer) | +6.01 | 5.79 | +0.22 | Melting not favored; freezing is |
| 273 | +6.01 | 6.01 | about 0 | Neither direction favored |
| 298 (room) | +6.01 | 6.56 | −0.55 | Melting favored |

**Why temperature matters:** The surroundings' entropy change is $\Delta S_{surr} = -\Delta H/T$. The same heat removed from warmer surroundings costs them less entropy.

- At 298 K: $\Delta S_{total} = 22.0 - 6010/298 = +1.8\ \text{J/(mol·K)}$, so melting is favored.
- At 263 K: $\Delta S_{total} = 22.0 - 6010/263 = -0.9\ \text{J/(mol·K)}$, so melting is not favored.

This table assumes $\Delta H$ and $\Delta S$ stay the same from 263 to 298 K. That is an approximation.

#### Representational: the table is a straight line

Rearrange the Gibbs equation so it lines up with $y = mx + b$:

$$
\underbrace{\Delta G}_{y} = \underbrace{(-\Delta S)}_{m}\,\underbrace{T}_{x} + \underbrace{\Delta H}_{b}
$$

So a graph of $\Delta G$ against $T$ has **slope $-\Delta S$** and **intercept $\Delta H$**, as long as both stay constant.

Check it with two rows of the table:

$$
\text{slope} = \frac{-0.55 - 0.22}{298 - 263} = -0.022\ \frac{\text{kJ}}{\text{mol·K}} = -\Delta S
$$

The **crossover temperature** is where the line reaches $\Delta G = 0$:

$$
0 = \Delta H - T\Delta S \quad\Rightarrow\quad T_{cross} = \frac{\Delta H}{\Delta S}
$$

For ice, $T_{cross} = 6010/22.0 = 273\ \text{K}$, which is the melting point.

At this point the two phases can coexist with no net favored direction. This balance is called **equilibrium**.

#### Abstract: four possible sign pairs

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 345" width="100%" role="img">  
<title>Delta G versus temperature for the four sign cases (svg_diagram)</title>  
<rect x="0" y="0" width="540" height="345" fill="`#ffffff`" />  
<text x="270" y="18" font-size="14" text-anchor="middle" fill="`#111111`">ΔG versus T: four sign cases (svg_diagram)</text>  
<line x1="60" y1="30" x2="60" y2="305" stroke="`#111111`" stroke-width="1.5" />  
<line x1="60" y1="160" x2="430" y2="160" stroke="`#111111`" stroke-width="1.5" />  
<text x="24" y="40" font-size="13" fill="`#111111`">ΔG</text>  
<text x="42" y="165" font-size="13" fill="`#111111`">0</text>  
<text x="436" y="165" font-size="13" fill="`#111111`">T (K)</text>  
<text x="70" y="44" font-size="12" fill="`#555555`">ΔG &gt; 0: not favored</text>  
<text x="70" y="318" font-size="12" fill="`#555555`">ΔG &lt; 0: favored</text>  
<line x1="60" y1="180" x2="420" y2="285" stroke="`#1b7f3b`" stroke-width="2.5" />  
<text x="426" y="289" font-size="12" fill="`#1b7f3b`">1: ΔH−, ΔS+</text>  
<line x1="60" y1="140" x2="420" y2="45" stroke="`#b42318`" stroke-width="2.5" stroke-dasharray="10 4" />  
<text x="426" y="49" font-size="12" fill="`#b42318`">2: ΔH+, ΔS−</text>  
<line x1="60" y1="90" x2="420" y2="250" stroke="`#1d4ed8`" stroke-width="2.5" stroke-dasharray="3 3" />  
<text x="426" y="254" font-size="12" fill="`#1d4ed8`">3: ΔH+, ΔS+</text>  
<line x1="60" y1="240" x2="420" y2="120" stroke="`#8a4b00`" stroke-width="2.5" stroke-dasharray="12 3 3 3" />  
<text x="426" y="124" font-size="12" fill="`#8a4b00`">4: ΔH−, ΔS−</text>  
<circle cx="217.5" cy="160" r="4.5" fill="`#1d4ed8`" />  
<circle cx="300" cy="160" r="4.5" fill="`#8a4b00`" />  
</svg>

| Case | $\Delta H$ | $\Delta S$ | Favored when | Crossover? |
| --- | --- | --- | --- | --- |
| 1 | − | + | All temperatures | No |
| 2 | + | − | No temperature | No |
| 3 | + | + | High $T$: above $\Delta H/\Delta S$ | Yes |
| 4 | − | − | Low $T$: below $\Delta H/\Delta S$ | Yes |

**Why high or low?** The size of $T\Delta S$ grows as $T$ rises. At low $T$ the sign of $\Delta H$ dominates. At high $T$ the entropy term dominates.

**Why only two cases cross:** Kelvin temperatures cannot be negative. $\Delta H/\Delta S$ is positive only when the two signs match.

```mermaid
flowchart TD
    A["Find the signs of ΔH and ΔS"] --> B{"Same sign?"}
    B -- "No" --> C{"Is ΔH negative?"}
    C -- "Yes" --> D["Favored at all T"]
    C -- "No" --> E["Favored at no T"]
    B -- "Yes" --> F["Compute T cross = ΔH / ΔS in matching units"]
    F --> G{"Is ΔS positive?"}
    G -- "Yes" --> H["Favored above T cross"]
    G -- "No" --> I["Favored below T cross"]
```

**The rule to keep:** signs first tell you the *shape* of the answer; numbers then tell you *where* the boundary is.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: breaking down limestone

At what temperatures is $\text{CaCO}_3(s) \rightarrow \text{CaO}(s) + \text{CO}_2(g)$ favored, with the $\text{CO}_2$ at 1 bar?

| Substance | $\Delta H_f^\circ$ (kJ/mol) | $S^\circ$ (J/(mol·K)) |
| --- | --- | --- |
| $\text{CaCO}_3(s)$ | −1206.9 | 92.9 |
| $\text{CaO}(s)$ | −635.1 | 39.7 |
| $\text{CO}_2(g)$ | −393.5 | 213.7 |

**Step 1: Predict the signs.** A gas is made from a solid, so expect $\Delta S > 0$. A stable solid is being pulled apart, so expect $\Delta H > 0$. *Why first:* this predicts case 3 and gives you a check on the arithmetic.

**Step 2: Compute products minus reactants.**

$$
\Delta H = (-635.1 - 393.5) - (-1206.9) = +178.3\ \text{kJ/mol}
$$

$$
\Delta S = (39.7 + 213.7) - 92.9 = +160.5\ \text{J/(mol·K)}
$$

**Step 3: Match units.** $\Delta S = 0.1605\ \text{kJ/(mol·K)}$. *Why:* you can only subtract or divide energies meaningfully when their units agree.

**Step 4: Find the boundary.**

$$
T_{cross} = \frac{178.3}{0.1605} = 1.11 \times 10^3\ \text{K}
$$

**Step 5: Test each side.**

- At 298 K: $\Delta G = 178.3 - 298(0.1605) = +130.5\ \text{kJ/mol}$, not favored.
- At 1500 K: $\Delta G = 178.3 - 1500(0.1605) = -62.5\ \text{kJ/mol}$, favored.

**Conclusion:** Decomposition is favored above about 1110 K. The measured value is roughly 1170 K, partly because $\Delta H$ and $\Delta S$ drift over such a wide temperature range. Treat the crossover as an estimate.

#### Faded example: your turn

> [!question] Complete steps 2 to 5  
> For $2\,\text{SO}_2(g) + \text{O}_2(g) \rightarrow 2\,\text{SO}_3(g)$, with each gas at 1 bar:
>
> - $\Delta H = -197.8\ \text{kJ}$ for the reaction as written
> - $S^\circ$ in J/(mol·K): $\text{SO}_2$ = 248.2, $\text{O}_2$ = 205.2, $\text{SO}_3$ = 256.8
>
> **Step 1 (done):** Three moles of gas become two, so expect $\Delta S < 0$. With $\Delta H < 0$, this is case 4.
>
> **You do:** (2) compute $\Delta S$, (3) match units, (4) find $T_{cross}$, (5) decide which side is favored and test one temperature.

> [!check]- Answer & Why  
> $\Delta S = 2(256.8) - [2(248.2) + 205.2] = -188.0\ \text{J/K} = -0.1880\ \text{kJ/K}$. Coefficients count because entropy adds up over every mole.
>
> $T_{cross} = (-197.8)/(-0.1880) = 1052\ \text{K}$. The two negatives give a positive temperature.
>
> Favored **below** 1052 K. At 298 K, $\Delta G = -197.8 + 298(0.1880) = -141.8\ \text{kJ}$. Heating makes the unfavorable entropy term larger until it outweighs the favorable enthalpy term.

#### Misconception repair

**"An endothermic change can never be spontaneous."**  
Ice melting at 298 K is a counterexample. So is ammonium nitrate dissolving in water, the process used in instant cold packs: $\Delta H \approx +25.7\ \text{kJ/mol}$ and $\Delta S \approx +108.7\ \text{J/(mol·K)}$ give $\Delta G \approx -6.7\ \text{kJ/mol}$ at 298 K. It gets cold *and* proceeds on its own. The test is $\Delta G$, not $\Delta H$ alone.

**"I can put the table numbers straight into the formula."**  
For limestone, $178.3/160.5 = 1.11\ \text{K}$. That would mean limestone falls apart just above absolute zero. $\Delta H$ is usually listed in **kJ** and $\Delta S$ in **J/K**, so convert one before combining them.

**"At the crossover everything stops, and the mixture is half and half."**  
At 273 K, an insulated glass can hold mostly ice or mostly water. Molecules keep leaving and joining the ice, with no net change. $\Delta G = 0$ says neither direction is favored. It does not fix the amounts at 50:50.

#### Favored is not the same as fast

For diamond → graphite at 1 bar, $\Delta H = -1.9\ \text{kJ/mol}$ and $\Delta S = +3.3\ \text{J/(mol·K)}$. This is case 1, and at 298 K:

$$
\Delta G = -1.9 - 298(0.0033) = -2.9\ \text{kJ/mol}
$$

Graphite is favored, yet diamonds persist. Rearranging the strongly bonded carbon atoms is immeasurably slow at room temperature. $\Delta G$ compares only the start and end states, so it carries no information about how long the trip takes.

|  | Thermodynamic control | Kinetic control |
| --- | --- | --- |
| What decides what you see | Which state is favored | Which changes happen fast enough |
| Requires | Enough time and a workable route to reach balance | A favored change that is slow, or one product forming faster than another |
| Carbon at room conditions | Would end as graphite | Diamond stays diamond |

**"Nothing is visibly changing, so it is at equilibrium."** Diamond shows why this is wrong. Its $\Delta G$ for turning into graphite is not zero. It is out of balance but changing too slowly to notice.

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] A. Explain the cause  
> A change has $\Delta H < 0$ and $\Delta S < 0$. Explain why heating it far enough stops it being favored. Refer to both the system and the surroundings.

> [!check]- Answer & Why  
> The system loses entropy. The released heat raises the entropy of the surroundings by $-\Delta H/T$. As $T$ rises, that gain shrinks because the same heat makes less difference to warmer surroundings. Above $\Delta H/\Delta S$, the gain no longer covers the system's loss, so $\Delta S_{total} < 0$ and $\Delta G > 0$.

> [!question] B. New system  
> Solid sulfur has two crystal forms. For rhombic → monoclinic, $\Delta H = +0.40\ \text{kJ/mol}$ and $\Delta S = +1.09\ \text{J/(mol·K)}$.
>
> 1. From the signs alone, when is monoclinic favored?
> 2. Find the crossover temperature.
> 3. Calculate $\Delta G$ at 298 K and 380 K and name the favored form.
> 4. Freshly made monoclinic crystals at 298 K still look unchanged an hour later. Does that prove they are the favored form?

> [!check]- Answer & Why
>
> 1. Both signs are positive (case 3), so monoclinic is favored at high temperature.
> 2. $T_{cross} = 400\ \text{J/mol} \div 1.09\ \text{J/(mol·K)} = 367\ \text{K}$.
> 3. At 298 K, $\Delta G = 0.40 - 298(0.00109) = +0.08\ \text{kJ/mol}$, so rhombic is favored. At 380 K, $\Delta G = 0.40 - 380(0.00109) = -0.01\ \text{kJ/mol}$, so monoclinic is favored.
> 4. No. $\Delta G > 0$ for rhombic → monoclinic means the reverse change is favored. An unchanged appearance can simply mean the change is slow.

> [!question] C. Find the limits
>
> 1. A classmate has $\Delta H = +30\ \text{kJ}$ and $\Delta S = -50\ \text{J/K}$ and reports a crossover of 600 K. What is wrong?
> 2. Sulfur melts below 400 K. Can you use your line from part B to judge rhombic versus monoclinic sulfur at 450 K?

> [!check]- Answer & Why
>
> 1. $\Delta H/\Delta S = 30{,}000/(-50) = -600\ \text{K}$. The minus sign was dropped. A negative kelvin temperature is impossible, so there is no crossover: with $\Delta H > 0$ and $\Delta S < 0$, the change is favored at no temperature.
> 2. Not as a description of what you would find. At 450 K the sulfur is liquid, so comparing two solid forms no longer describes the sample. A change to liquid needs its own $\Delta H$ and $\Delta S$.

### Retention Anchors

**Core primitives**

- $\Delta G = \Delta H - T\Delta S$
- On a graph of $\Delta G$ against $T$: slope $= -\Delta S$, intercept $= \Delta H$
- $T_{cross} = \Delta H/\Delta S$, with matching energy units

**Causal edges**

- Higher $T$ → larger size of $T\Delta S$ → entropy has more influence
- $\Delta H$ and $\Delta S$ both positive → favored above the crossover
- Both negative → favored below the crossover
- Opposite signs → favored always ($\Delta H < 0$) or never ($\Delta H > 0$)

**Boundary conditions**

- The $\Delta G < 0$ test applies at constant temperature and pressure.
- The straight line assumes constant $\Delta H$ and $\Delta S$. This is often reasonable over small ranges and weaker over large ones.
- A phase change in any reactant or product changes $\Delta H$ and $\Delta S$, so the line takes a new slope there.
- "All temperatures" and "no temperature" mean within the range where those values describe the system.
- A crossover found with table values for gases refers to gases at 1 bar.
- $\Delta G$ gives the favored direction, never the speed.
