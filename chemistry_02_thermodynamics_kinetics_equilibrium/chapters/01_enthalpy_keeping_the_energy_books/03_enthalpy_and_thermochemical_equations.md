## Enthalpy and Thermochemical Equations

### Advance Organizer

**Where you are.** You can name a **system** (the part you are studying) and its **surroundings** (everything else), and you can measure heat with a calorimeter. This unit turns one heat measurement into a label on a balanced equation that you can reuse for any amount.

**Two refreshers**

- **Calorimetry:** you measure the temperature change of the surroundings, calculate $q = mc\Delta T$, and flip the sign: $q_{\text{reaction}} = -q_{\text{surroundings}}$.
- **Balanced equations:** coefficients are mole ratios, and the **limiting reactant** (the one that runs out first) sets how much reaction can happen.

**Sign reminder.** $q > 0$ means heat flows *into* the system. $q < 0$ means heat flows *out*.

**Problem solved here.** A camping stove burns methane. How much heat do you get from 8 g of it, without running a new experiment?

> [!question] Entry Prediction  
> Burning 1 mol of methane releases 890 kJ (kilojoules, thousands of joules):  
> $\text{CH}_4 + 2\,\text{O}_2 \rightarrow \text{CO}_2 + 2\,\text{H}_2\text{O}$
>
> Commit to an answer and a reason for each.
>
> 1. You double every coefficient. What heat goes with the new equation?
> 2. You could somehow run the reaction backward. Is heat released or absorbed, and how much?
> 3. Methane and air sit mixed at room temperature with no spark or flame. Do you get the heat?

> [!check]- Answer & Why
>
> 1. **1780 kJ released.** The doubled equation describes twice as much methane burning.
> 2. **890 kJ absorbed.** Otherwise a forward-and-back round trip would create or destroy energy.
> 3. **Not in any noticeable way.** Releasing heat overall does not mean the reaction can start by itself. It needs an initial push.

---

### Concrete-to-Abstract Model

#### Grounded case: methane under a sliding lid

Put 1 mol of methane (16 g) and 2 mol of oxygen in a cylinder with a **piston**, a lid that slides freely. The outside air pushes on the lid with a steady pressure, so the gas inside stays at **constant pressure**.

Ignite it, then let everything cool back to the starting temperature, 25 °C. The surroundings have gained 890 kJ, so for the system $q = -890$ kJ.

While this happens the lid also moves, so some energy crosses the boundary as **expansion work**, $w = -P\Delta V$. ($\Delta$ means "final minus initial.")

#### Naming the heat: enthalpy

Start with the first law, where $U$ is internal energy (the total kinetic and potential energy of the particles):

$$
\Delta U = q + w
$$

At constant pressure, with expansion work as the only work, $w = -P\Delta V$. Write $q_p$ for heat at constant pressure:

$$
q_p = \Delta U + P\Delta V
$$

Chemists bundle this combination into one quantity called **enthalpy**, $H$:

$$
H = U + PV
$$

At constant pressure, $\Delta H = \Delta U + P\Delta V$, so

$$
\boxed{\Delta H = q_p}
$$

In words: **the enthalpy change is the heat exchanged at constant pressure, when no other kind of work is done.** Open beakers, stoves and your body all work at roughly constant pressure, which is why $\Delta H$ is so useful.

#### The thermochemical equation

A **thermochemical equation** is a balanced equation with phase labels and its $\Delta H$:

$$
\text{CH}_4(g) + 2\,\text{O}_2(g) \rightarrow \text{CO}_2(g) + 2\,\text{H}_2\text{O}(l) \qquad \Delta H = -890\ \text{kJ}
$$

Read it as one complete "batch": when 1 mol $\text{CH}_4$ reacts with 2 mol $\text{O}_2$ to give these products, the system's enthalpy falls by 890 kJ. One batch is called **one mole of reaction**.

Phase labels are part of the statement. If the water leaves as gas instead of liquid, $\Delta H$ is about $-802$ kJ, because some energy stays with the water vapor.

#### Two directions on an energy-level diagram

An **energy-level diagram** draws enthalpy as height.

**Figure 1: Exothermic and endothermic levels (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" width="100%" role="img" font-family="sans-serif" font-size="14" fill="currentColor">  
<title>Exothermic and endothermic energy-level diagrams (svg_diagram)</title>  
<line x1="24" y1="260" x2="24" y2="35" stroke="currentColor" stroke-width="1.5" />  
<polygon points="24,25 19,37 29,37" />  
<text x="12" y="165" transform="rotate(-90 12 165)">enthalpy H</text>  
<text x="80" y="24" font-weight="bold">Exothermic (heat out)</text>  
<line x1="60" y1="80" x2="290" y2="80" stroke="currentColor" stroke-width="3" />  
<text x="70" y="68">CH₄(g) + 2 O₂(g)</text>  
<line x1="60" y1="230" x2="290" y2="230" stroke="currentColor" stroke-width="3" />  
<text x="70" y="252">CO₂(g) + 2 H₂O(l)</text>  
<line x1="130" y1="82" x2="130" y2="218" stroke="currentColor" stroke-width="2" />  
<polygon points="130,229 124,216 136,216" />  
<text x="144" y="160">ΔH = −890 kJ</text>  
<text x="400" y="24" font-weight="bold">Endothermic (heat in)</text>  
<line x1="370" y1="230" x2="610" y2="230" stroke="currentColor" stroke-width="3" />  
<text x="380" y="252">CaCO₃(s)</text>  
<line x1="370" y1="130" x2="610" y2="130" stroke="currentColor" stroke-width="3" />  
<text x="380" y="118">CaO(s) + CO₂(g)</text>  
<line x1="440" y1="228" x2="440" y2="142" stroke="currentColor" stroke-width="2" />  
<polygon points="440,131 434,144 446,144" />  
<text x="454" y="185">ΔH = +178 kJ</text>  
<text x="255" y="282" font-size="12">heights not to scale</text>  
</svg>

| Type | Sign of $\Delta H$ | Products sit | Surroundings |
| --- | --- | --- | --- |
| **Exothermic** | negative | lower than reactants | warm up |
| **Endothermic** | positive | higher than reactants | cool down, or must keep supplying heat |

#### The invariant: scale it and flip it

**Scaling.** Run the methane batch twice, in two identical cylinders. Each releases 890 kJ, for 1780 kJ in total. So multiplying all coefficients by a number multiplies $\Delta H$ by the same number.

**Reversing.** The enthalpy of a sample depends only on what it is now: which substances, how much, which phases, and at what temperature and pressure. Run a reaction forward, then backward to the exact starting condition. The total change in $H$ must be zero, so

$$
\Delta H_{\text{reverse}} = -\Delta H_{\text{forward}}
$$

**Any amount.** Count how many batches actually happen:

$$
n_{\text{rxn}} = \frac{\text{moles of substance X that react or form}}{\text{coefficient of X}}, \qquad q_p = n_{\text{rxn}} \times \Delta H
$$

**Figure 2: From an amount to heat**

```mermaid
flowchart LR
    A["Given amounts<br/>(grams or moles)"] -->|"convert"| B["Moles of each<br/>reactant"]
    B -->|"divide each by<br/>its coefficient"| C["Smallest result<br/>= n_rxn"]
    C -->|"multiply by ΔH"| D["q at constant P<br/>(keep the sign)"]
```

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: the camping stove

**Question.** 8.0 g of $\text{CH}_4$ burns with 48 g of $\text{O}_2$ at constant pressure. Find $q$.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Moles | $\text{CH}_4$: $8.0/16.04 = 0.499$ mol. $\text{O}_2$: $48/32.00 = 1.50$ mol | Equations count particles, not grams |
| 2. Batches possible | $\text{CH}_4$: $0.499/1 = 0.499$. $\text{O}_2$: $1.50/2 = 0.750$ | Each batch uses 1 $\text{CH}_4$ and 2 $\text{O}_2$ |
| 3. Limit | $n_{\text{rxn}} = 0.499$ | Methane runs out first |
| 4. Heat | $q = 0.499 \times (-890) = -444$ kJ | Each batch carries the same $\Delta H$ |

**Answer:** about $4.4 \times 10^2$ kJ is **released**. If water captured all of it, that could warm about 1.3 kg from 20 °C to 100 °C.

#### Worked example 2: reverse, then scale

**Question.** Given $2\,\text{H}_2(g) + \text{O}_2(g) \rightarrow 2\,\text{H}_2\text{O}(l)$ with $\Delta H = -572$ kJ, find $\Delta H$ for breaking 9.01 g of liquid water into its elements.

1. **Reverse,** because water must be on the reactant side: $2\,\text{H}_2\text{O}(l) \rightarrow 2\,\text{H}_2(g) + \text{O}_2(g)$, $\Delta H = +572$ kJ.
2. **Convert:** $9.01/18.02 = 0.500$ mol water.
3. **Count batches:** $0.500/2 = 0.250$. The coefficient of water is 2, so skipping this division doubles your answer.
4. **Scale:** $0.250 \times (+572) = +143$ kJ.

#### Faded example 1

> [!question] Your turn: finish steps 2 and 3  
> $\text{CaCO}_3(s) \rightarrow \text{CaO}(s) + \text{CO}_2(g)$, $\Delta H = +178$ kJ.  
> Find $q$ when 14.0 g of $\text{CaO}$ (56.08 g/mol) reacts with excess $\text{CO}_2$ to form $\text{CaCO}_3$.
>
> 1. Reverse: $\text{CaO}(s) + \text{CO}_2(g) \rightarrow \text{CaCO}_3(s)$, $\Delta H = -178$ kJ.
> 2. $n_{\text{rxn}} = $ ______
> 3. $q = $ ______

> [!check]- Answer & Why  
> $n_{\text{rxn}} = (14.0/56.08)/1 = 0.250$. Then $q = 0.250 \times (-178) = -44.4$ kJ.  
> Heat is **released** because this is the reverse of an endothermic reaction: the system steps back down the same height.

#### Faded example 2

> [!question] Now with less support  
> Using $2\,\text{H}_2 + \text{O}_2 \rightarrow 2\,\text{H}_2\text{O}(l)$, $\Delta H = -572$ kJ, find $q$ for a mixture of 5.00 mol $\text{H}_2$ and 2.00 mol $\text{O}_2$.

> [!check]- Answer & Why  
> Batches allowed: $\text{H}_2$ gives $5.00/2 = 2.50$, and $\text{O}_2$ gives $2.00/1 = 2.00$. Oxygen limits.  
> $q = 2.00 \times (-572) = -1.14 \times 10^3$ kJ.  
> Using hydrogen would count heat from a reaction that cannot happen, since no oxygen is left.

#### Misconception 1: "Doubling the coefficients leaves ΔH unchanged"

**Why it tempts:** "890 kJ per mole of methane" really does stay the same however much you burn.

**Repair:** separate two quantities.

- **Heat per mole of methane** is 890 kJ/mol in both versions of the equation.
- **$\Delta H$ of the written equation** covers one whole batch. $2\,\text{CH}_4 + 4\,\text{O}_2 \rightarrow 2\,\text{CO}_2 + 4\,\text{H}_2\text{O}$ burns 2 mol of methane, so $\Delta H = -1780$ kJ.

#### Misconception 2: "Exothermic reactions need no energy to get started"

A methane and air mixture can sit unchanged for years, yet one spark sets it off. Before products can form, the particles must pass through a higher-energy arrangement. That climb is a **start-up barrier** (later called *activation energy*).

**Figure 3: Barrier versus net change (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 285" width="100%" role="img" font-family="sans-serif" font-size="14" fill="currentColor">  
<title>Start-up barrier compared with net enthalpy change (svg_diagram)</title>  
<line x1="40" y1="140" x2="150" y2="140" stroke="currentColor" stroke-width="3" />  
<path d="M150,140 C210,140 220,40 270,40 C320,40 330,240 390,240" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="390" y1="240" x2="520" y2="240" stroke="currentColor" stroke-width="3" />  
<line x1="150" y1="140" x2="490" y2="140" stroke="currentColor" stroke-width="1" stroke-dasharray="6 5" />  
<line x1="270" y1="138" x2="270" y2="52" stroke="currentColor" stroke-width="2" />  
<polygon points="270,41 264,54 276,54" />  
<text x="325" y="62">start-up barrier:</text>  
<text x="325" y="80">paid in, then returned</text>  
<line x1="450" y1="142" x2="450" y2="228" stroke="currentColor" stroke-width="2" />  
<polygon points="450,239 444,226 456,226" />  
<text x="462" y="195">net ΔH</text>  
<text x="40" y="128">CH₄ + 2 O₂</text>  
<text x="400" y="263">CO₂ + 2 H₂O</text>  
<text x="240" y="280" font-size="12">progress of reaction →</text>  
</svg>

The spark lifts a few molecules over the barrier. Their released heat then lifts their neighbors, and the flame sustains itself. $\Delta H$ compares only the start and end levels, so **barrier height does not change $\Delta H$**.

This gives two separate questions:

| Question | Field | What answers it |
| --- | --- | --- |
| How much heat, start to finish? | **Thermodynamics** | $\Delta H$ |
| How fast does it get there? | **Kinetics** | barriers, among other things |

When what you observe is decided by which change is *fast enough* to happen, it is under **kinetic control**. The unlit mixture is held back this way. When it is decided by which end state is *most stable*, given an open route and enough time, it is under **thermodynamic control**. $\Delta H$ alone cannot determine stability. Ice melting in a warm room is endothermic, yet it happens on its own.

#### Boundary conditions: where the model needs care

**1. Rigid sealed container.** The volume cannot change, so $w = 0$ and $q_V = \Delta U$, **not** $\Delta H$. A *bomb calorimeter* (a sealed steel vessel) works this way.

For methane at 25 °C and 1 bar, 1 mol of gas fills about 24.8 L ($PV = nRT$). Under the piston, 3 mol of gas becomes 1 mol of gas plus a little liquid, so $\Delta V \approx -49.6$ L. The surroundings push the lid in:

$$
w = -P\Delta V = -(100\ \text{kPa})(-49.6\ \text{L}) = +4.96\ \text{kJ}
$$

$$
\Delta U = q_p + w = -890 + 5 = -885\ \text{kJ}
$$

The bomb calorimeter would record about 885 kJ released. The gap is small here but real.

**2. Other kinds of work.** If the system also does electrical work, as a battery does, then $q \neq \Delta H$ even at constant pressure. Likewise, splitting water with electricity supplies much of the $+143$ kJ as electrical work rather than heat.

**3. Only what actually reacts counts.** Consider $\text{N}_2(g) + 3\,\text{H}_2(g) \rightarrow 2\,\text{NH}_3(g)$, $\Delta H = -92$ kJ. Mixing 1 mol $\text{N}_2$ with 3 mol $\text{H}_2$ does not guarantee 92 kJ.

This reaction can level off with all three gases still present, a condition called **equilibrium**. The reaction has not shut down: forward and reverse changes continue at matching rates, so the amounts stay steady. If only 0.40 mol of $\text{NH}_3$ has formed (starting with none), $n_{\text{rxn}} = 0.20$ and $q \approx -18$ kJ.

---

### Exit Check (Production & Transfer)

Work all four without looking back.

> [!question] 1. Explain the cause  
> The same reaction is run once under a sliding piston and once in a sealed rigid vessel, starting and ending at 25 °C. The volume of gas shrinks under the piston. Explain why the two heats differ, and which one equals $\Delta H$.

> [!check]- Answer & Why  
> Under the piston, the surroundings do work on the system as the lid moves in. That energy also leaves as heat, so more heat is released than in the rigid vessel. The rigid vessel allows no expansion work, so its heat equals $\Delta U$. The piston heat equals $\Delta H$, provided no other work is done.

> [!question] 2. Build the equation from data  
> At constant pressure, burning 4.86 g of Mg (24.31 g/mol) in excess oxygen releases 120.3 kJ. Write the thermochemical equation for $2\,\text{Mg}(s) + \text{O}_2(g) \rightarrow 2\,\text{MgO}(s)$.

> [!check]- Answer & Why  
> Moles of Mg $= 4.86/24.31 = 0.200$, so $n_{\text{rxn}} = 0.200/2 = 0.100$.  
> $\Delta H = q_p/n_{\text{rxn}} = -120.3/0.100 = -1.20 \times 10^3$ kJ.  
> $2\,\text{Mg}(s) + \text{O}_2(g) \rightarrow 2\,\text{MgO}(s)$, $\Delta H = -1.20 \times 10^3$ kJ.  
> The sign is negative because the system released heat.

> [!question] 3. New system: a cold pack  
> $\text{NH}_4\text{NO}_3(s) \rightarrow \text{NH}_4^+(aq) + \text{NO}_3^-(aq)$, $\Delta H = +25.7$ kJ.  
> You dissolve 20.0 g of the salt (80.05 g/mol) in 100.0 g of water at 25.0 °C. Predict the final temperature. Assume the 120.0 g of solution has $c = 4.18$ J/(g·K) and no heat enters from outside. Then say why the pack feels cold.

> [!check]- Answer & Why  
> $n_{\text{rxn}} = 20.0/80.05 = 0.250$, so $q_{\text{reaction}} = 0.250 \times 25.7 = +6.42$ kJ.  
> $q_{\text{surroundings}} = -6420$ J.  
> $\Delta T = -6420/(120.0 \times 4.18) = -12.8$ K, so the final temperature is about **12.2 °C**.  
> Dissolving is endothermic and draws energy from the water. The cold solution then draws heat from your skin.

> [!question] 4. Transfer and critique  
> Given $2\,\text{SO}_2(g) + \text{O}_2(g) \rightarrow 2\,\text{SO}_3(g)$, $\Delta H = -198$ kJ:  
> (a) Find $\Delta H$ for $\text{SO}_3(g) \rightarrow \text{SO}_2(g) + \tfrac{1}{2}\text{O}_2(g)$. (Fractional coefficients count moles, so they are allowed.)  
> (b) Find the enthalpy change when 16.0 g of $\text{SO}_3$ (80.07 g/mol) decomposes.  
> (c) A classmate says, "The forward reaction is exothermic, so any $\text{SO}_2$ and $\text{O}_2$ mixture must quickly turn completely into $\text{SO}_3$." Find the errors.

> [!check]- Answer & Why  
> (a) Reverse the equation and halve it: $\Delta H = +198/2 = +99$ kJ.  
> (b) $n_{\text{rxn}} = 16.0/80.07 = 0.200$, so $\Delta H = 0.200 \times 99 = +19.8$ kJ (absorbed at constant pressure).  
> (c) There are two errors. "Quickly" is a kinetic claim, and $\Delta H$ says nothing about barrier height or speed. "Completely" also does not follow, because a reaction can reach equilibrium with reactants still present.

---

### Retention Anchors

**Core primitives**

- $\Delta H = q_p$: heat at constant pressure, with only expansion work.
- Exothermic means $\Delta H < 0$ and products lower. Endothermic means $\Delta H > 0$ and products higher.
- A thermochemical equation is a balanced equation, phases, and the $\Delta H$ for one batch.

**Causal edges**

- More batches → proportionally more enthalpy change.
- Reverse the reaction → flip the sign, because a round trip must net zero.
- Limiting reactant → sets $n_{\text{rxn}}$ → sets the heat, if the reaction goes as far as that reactant allows.
- Barrier → affects speed, **not** $\Delta H$.

**Boundaries**

- Rigid sealed vessel: the heat is $\Delta U$.
- Electrical or other non-expansion work: $q \neq \Delta H$.
- Incomplete reaction: count only what actually converts.
- $\Delta H$ alone does not tell you whether, how fast, or how far a reaction goes.

**Next:** you have used $\Delta H$ as a given number. The next unit asks where inside the molecules that reaction heat comes from.
