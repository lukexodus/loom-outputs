## Reaction Quotient and Direction

### Advance Organizer

**Where you are.** You know that a closed system can reach **dynamic equilibrium**, where the forward and reverse reactions both continue at equal rates. You also know how to write the equilibrium constant $K$.

**One-sentence refresher (Writing and Transforming K):** for $a\text{A}+b\text{B}\rightleftharpoons c\text{C}+d\text{D}$, the equilibrium concentrations satisfy the expression below, with pure solids and liquids left out because their activity is 1.

$$
K=\frac{[\text C]^c[\text D]^d}{[\text A]^a[\text B]^b}
$$

**The problem this unit solves.** Someone hands you a mixture that may *not* be at equilibrium. Which way will it move?

Two words to set up first:

- **Net change** is the change you can actually measure: what the forward reaction does minus what the reverse reaction undoes.
- A **quotient** is the result of a division.

---

> [!question] Entry Prediction  
> Dinitrogen tetroxide, $\text{N}_2\text{O}_4$, is colorless. Nitrogen dioxide, $\text{NO}_2$, is brown.
>
> $$
> \text{N}_2\text{O}_4(g)\rightleftharpoons 2\,\text{NO}_2(g)\qquad K_c=0.21 \text{ at }100\,^\circ\text{C}
> $$
>
> You fill a sealed flask at 100 °C so that $[\text{N}_2\text{O}_4]=0.50$ M and $[\text{NO}_2]=0.50$ M. Will the brown color **deepen, fade, or stay the same**? Write down your choice and one reason.

> [!check]- Answer & Why  
> **It fades.** Put the current values into the same arithmetic form as $K$:
>
> $$
> \frac{(0.50)^2}{0.50}=0.50
> $$
>
> This is larger than 0.21, so there is too much product relative to what equilibrium allows. $\text{NO}_2$ is consumed on net.
>
> If you chose "stays the same" because the two concentrations are equal, note that equilibrium means equal **rates**, not equal concentrations.

---

### Concrete-to-Abstract Model

#### Step 1: Four flasks, one reaction, one temperature

Take the same reaction at 100 °C and compute $\dfrac{[\text{NO}_2]^2}{[\text{N}_2\text{O}_4]}$ for whatever is in each flask **right now**.

| Flask | $[\text{N}_2\text{O}_4]$ (M) | $[\text{NO}_2]$ (M) | Ratio now | Compared with $K=0.21$ | What happens |
| --- | --- | --- | --- | --- | --- |
| A | 1.00 | 0 | 0 | smaller | browner |
| B | 0.50 | 0.50 | 0.50 | larger | paler |
| C | 0 | 1.00 | grows without limit (dividing by nearly zero) | larger | paler |
| D | 0.84 | 0.42 | 0.21 | equal | no visible change |

That ratio has a name. The **reaction quotient**, $Q$, has the same form as $K$ but uses the concentrations present at any chosen moment.

|  | $Q$ | $K$ |
| --- | --- | --- |
| Values you put in | whatever is there now | equilibrium values only |
| Changes while the reaction runs? | yes | no (fixed temperature) |
| Set by | your particular mixture | the reaction as written, and the temperature |

#### Step 2: Why the comparison works

Treat this reaction as a single elementary step in each direction. Then the two rates are:

$$
\text{rate}_f=k_f[\text N_2\text O_4]\qquad \text{rate}_r=k_r[\text{NO}_2]^2
$$

Divide the reverse rate by the forward rate, and use $K=k_f/k_r$:

$$
\frac{\text{rate}_r}{\text{rate}_f}=\frac{k_r[\text{NO}_2]^2}{k_f[\text N_2\text O_4]}=\frac{Q}{K}
$$

So $Q/K$ tells you which reaction is winning. If $Q>K$, the reverse reaction is faster. If $Q<K$, the forward reaction is faster.

#### Step 3: Watch $Q$ walk toward $K$

Follow flask B with a time-stepping trace. The rate constants are illustrative, chosen so that $k_f/k_r=0.21$: $k_f=0.21\ \text{s}^{-1}$ and $k_r=1.0\ \text{M}^{-1}\text{s}^{-1}$. The time step is 0.2 s.

Update rule, with $\text{net}=\text{rate}_f-\text{rate}_r$:

- new $[\text N_2\text O_4]$ = old $-\ \text{net}\times\Delta t$
- new $[\text{NO}_2]$ = old $+\ 2\times\text{net}\times\Delta t$

| Time (s) | $[\text N_2\text O_4]$ | $[\text{NO}_2]$ | $\text{rate}_f$ (M/s) | $\text{rate}_r$ (M/s) | $Q$ |
| --- | --- | --- | --- | --- | --- |
| 0.0 | 0.500 | 0.500 | 0.105 | 0.250 | 0.50 |
| 0.2 | 0.529 | 0.442 | 0.111 | 0.195 | 0.37 |
| 0.4 | 0.546 | 0.408 | 0.115 | 0.167 | 0.31 |
| 0.6 | 0.556 | 0.388 | 0.117 | 0.150 | 0.27 |
| much later | 0.576 | 0.348 | 0.121 | 0.121 | 0.21 |

The gap between the rates shrinks as $Q$ nears $K$, so the net change slows and dies out. Both reactions are still running at the end.

#### Step 4: The invariant

```mermaid
flowchart TD
    S["Current mixture: compute Q"] --> C{"Compare Q with K"}
    C -->|"Q less than K"| F["Net forward reaction"]
    C -->|"Q greater than K"| R["Net reverse reaction"]
    C -->|"Q equals K"| E["Equilibrium: no net change"]
    F --> U["Products rise, reactants fall, so Q rises"]
    R --> D["Products fall, reactants rise, so Q falls"]
    U --> S
    D --> S
```

**A mixture moves in the direction that carries $Q$ toward $K$.** The rate argument above used an elementary reaction, but the rule also holds for reactions with many steps.

#### Step 5: Direction is not speed

For $2\text H_2(g)+\text O_2(g)\rightleftharpoons 2\text H_2\text O(g)$ at 25 °C, $K$ is enormous (roughly $10^{80}$). A mixture of hydrogen and oxygen has $Q$ far below $K$, so the direction is forward. Yet it can sit for years with no measurable change, because very few collisions get over the activation energy barrier. A spark sets it off violently.

| Question | What answers it |
| --- | --- |
| **Which way** can the mixture go? | $Q$ compared with $K$ |
| **How fast** does it get there? | rate law, activation energy, temperature |

Neither answer can be read from the other. A huge $K$ does not mean a fast reaction.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Problem.** At 430 °C, $\text H_2(g)+\text I_2(g)\rightleftharpoons 2\,\text{HI}(g)$ has $K_c=54$. A 2.0 L vessel holds 0.40 mol $\text H_2$, 0.40 mol $\text I_2$ and 4.0 mol HI. Which way does it move?

**1. Convert to concentrations.** *Why:* $K_c$ is defined with molarity, so $Q$ must be too.

$$
[\text H_2]=0.20\text{ M}\quad[\text I_2]=0.20\text{ M}\quad[\text{HI}]=2.0\text{ M}
$$

**2. Write $Q$ from the balanced equation.** *Why:* each coefficient becomes an exponent.

$$
Q=\frac{[\text{HI}]^2}{[\text H_2][\text I_2]}=\frac{(2.0)^2}{(0.20)(0.20)}=100
$$

**3. Compare.** $100>54$, so $Q>K$.

**4. Translate into chemistry.** *Why:* "reverse" only means something relative to the written equation. Here HI breaks down, and $\text H_2$ and $\text I_2$ form.

**The trap.** If you forget to square [HI], you get $2.0/0.040=50$. That is below 54 and predicts the **opposite** direction.

**Consistency check.** Write the reaction backwards: $2\text{HI}\rightleftharpoons \text H_2+\text I_2$. Now $K'=1/54=0.0185$ and $Q'=1/100=0.010$. Since $Q'<K'$, this equation runs forward, which again means HI breaks down. Rewriting an equation never changes what the molecules do.

#### Faded example

> [!question] Your turn  
> At 400 °C, $\text N_2(g)+3\,\text H_2(g)\rightleftharpoons 2\,\text{NH}_3(g)$ has $K_c=0.50$. A 2.0 L vessel holds 2.0 mol $\text N_2$, 4.0 mol $\text H_2$ and 1.0 mol $\text{NH}_3$.
>
> 1. *(done)* $[\text N_2]=1.0$ M, $[\text H_2]=2.0$ M, $[\text{NH}_3]=0.50$ M
> 2. $Q=$ ______
> 3. Direction, and which substance builds up: ______

> [!check]- Answer & Why
>
> $$
> Q=\frac{(0.50)^2}{(1.0)(2.0)^3}=\frac{0.25}{8.0}=0.031
> $$
>
> $Q<K$, so the net reaction is **forward** and $\text{NH}_3$ builds up. The system needs a larger numerator and a smaller denominator to reach 0.50.
>
> If you got 0.0078, you used moles instead of molarity. The direction happens to match here, but the value is wrong, and in other cases this mistake can flip the answer.

#### Misconception repair

**Myth 1: "If I start with different amounts, $K$ changes."**  
**Myth 2: "One value of $K$ means there is one set of equilibrium concentrations."**

Take flasks A, B and C from earlier, wait until each stops changing, and measure.

| Flask | Start: $[\text N_2\text O_4]$, $[\text{NO}_2]$ | End: $[\text N_2\text O_4]$, $[\text{NO}_2]$ | $Q$ at the end |
| --- | --- | --- | --- |
| A | 1.00, 0 | 0.796, 0.409 | 0.21 |
| B | 0.50, 0.50 | 0.576, 0.348 | 0.21 |
| C | 0, 1.00 | 0.362, 0.276 | 0.21 |

The end concentrations differ in all three flasks, while the ratio is the same. $K$ fixes a **relationship** between concentrations, not the concentrations themselves. In the graph below, every point on the curve is a valid equilibrium.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" width="100%" role="img" aria-label="Equilibrium curve with three starting mixtures (svg_diagram)" fill="currentColor" font-family="sans-serif" font-size="13">  
 <title>Three starting mixtures reach three points on one equilibrium curve (svg_diagram)</title>  
 <text x="60" y="18" font-weight="bold">One K, many equilibrium points (svg_diagram)</text>  
 <path d="M60 40 L60 340 L480 340" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <text x="56" y="356">0</text>  
 <text x="250" y="356">0.5</text>  
 <text x="450" y="356">1.0</text>  
 <text x="34" y="194">0.5</text>  
 <text x="34" y="44">1.0</text>  
 <path d="M60 190 h-4 M60 40 h-4 M260 340 v4 M460 340 v4" stroke="currentColor" />  
 <text x="230" y="378">[N₂O₄] (M)</text>  
 <text transform="translate(18 235) rotate(-90)">[NO₂] (M)</text>  
 <polyline points="60,340 68,320.6 80,309.3 100,296.5 140,278.5 204.8,257.3 260,242.8 290.4,235.7 340,225 378.4,217.3 420,209.6 460,202.5" fill="none" stroke="currentColor" stroke-width="3" />  
 <text x="470" y="200">equilibrium curve</text>  
 <text x="470" y="217">(Q = K)</text>  
 <path d="M460 340 L378.4 217.3 M260 190 L290.4 235.6 M60 40 L204.8 257.2" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 4" />  
 <polygon points="378.4,217.3 388.1,222.8 379.7,228.4" />  
 <polygon points="290.4,235.6 280.6,230.1 289,224.5" />  
 <polygon points="204.8,257.2 195,251.7 203.4,246.1" />  
 <circle cx="460" cy="340" r="5" />  
 <circle cx="260" cy="190" r="5" />  
 <circle cx="60" cy="40" r="5" />  
 <text x="468" y="332">A start</text>  
 <text x="248" y="180">B start</text>  
 <text x="72" y="44">C start</text>  
 <text x="270" y="100">above the curve: Q &gt; K, net reverse</text>  
 <text x="140" y="322">below the curve: Q &lt; K, net forward</text>  
</svg>

> [!question] Quick check  
> At 100 °C, a fourth flask is at equilibrium with $[\text{NO}_2]=0.10$ M. What is $[\text N_2\text O_4]$?

> [!check]- Answer & Why  
> Rearrange $K=[\text{NO}_2]^2/[\text N_2\text O_4]$:
>
> $$
> [\text N_2\text O_4]=\frac{(0.10)^2}{0.21}=0.048\text{ M}
> $$
>
> You could repeat this for any chosen $[\text{NO}_2]$ and get another equilibrium point. That is why one $K$ describes a whole curve.

---

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Explain the cause  
> For $\text N_2\text O_4\rightleftharpoons 2\text{NO}_2$, explain using **rates** why a mixture with $Q>K$ moves in reverse, and why the net change eventually stops.

> [!check]- Answer & Why  
> Since $\text{rate}_r/\text{rate}_f=Q/K$, having $Q>K$ means the reverse reaction is faster, so $\text{NO}_2$ is used up and $\text N_2\text O_4$ forms.
>
> Lower $[\text{NO}_2]$ slows the reverse reaction, and higher $[\text N_2\text O_4]$ speeds the forward one. The rates approach each other. When they are equal, $Q=K$ and there is no net change, although both reactions continue.

> [!question] 2. A new system  
> At 1000 K, $2\,\text{SO}_2(g)+\text O_2(g)\rightleftharpoons 2\,\text{SO}_3(g)$ has $K_c=280$. A mixture has $[\text{SO}_2]=0.10$ M, $[\text O_2]=0.20$ M and $[\text{SO}_3]=0.50$ M.
>
> A classmate says: "$\text{SO}_3$ has the highest concentration, so the reaction must run in reverse." Decide the direction and judge the reasoning.

> [!check]- Answer & Why
>
> $$
> Q=\frac{(0.50)^2}{(0.10)^2(0.20)}=125
> $$
>
> $Q<K$, so the net reaction is **forward** and even more $\text{SO}_3$ forms. The reasoning fails because direction depends on the whole ratio, with exponents, measured against $K$. Which concentration is largest does not decide it.

> [!question] 3. Transfer: when solids are involved
>
> $$
> \text{CaCO}_3(s)\rightleftharpoons\text{CaO}(s)+\text{CO}_2(g)\qquad K_p=P_{\text{CO}_2}=0.25
> $$
>
> Pressure is in bar, and $K_p$ is an illustrative value for 1073 K. Each setup uses a rigid 10.0 L vessel at that temperature. Use $R=0.08314$ L·bar/(mol·K) and a molar mass of 100.1 g/mol for $\text{CaCO}_3$. Ignore the volume of the solids.
>
> For each setup, give the direction, the final $\text{CO}_2$ pressure, and whether equilibrium is reached.
>
> - **(a)** 10.0 g of $\text{CaCO}_3$ in an empty (evacuated) vessel
> - **(b)** 1.00 g of $\text{CaCO}_3$ in an evacuated vessel
> - **(c)** $\text{CaCO}_3$ and $\text{CO}_2$ at 1.00 bar, with no $\text{CaO}$
>
> Then answer: how long does (a) take?

> [!check]- Answer & Why  
> First find how much $\text{CO}_2$ is needed to reach 0.25 bar:
>
> $$
> n=\frac{PV}{RT}=\frac{(0.25)(10.0)}{(0.08314)(1073)}=0.028\text{ mol}
> $$
>
> **(a)** $Q=0$ at the start, so the direction is forward. There is 0.100 mol of $\text{CaCO}_3$, more than the 0.028 mol required. **Equilibrium is reached** at 0.25 bar, with about 0.072 mol of solid left.
>
> **(b)** The direction is forward, but there is only 0.0100 mol of $\text{CaCO}_3$. It all decomposes, giving
>
> $$
> P=\frac{(0.0100)(0.08314)(1073)}{10.0}=0.089\text{ bar}
> $$
>
> $Q=0.089$ is still below $K$. **Equilibrium is not reached**, because the reactant solid ran out.
>
> **(c)** $Q=1.00>K$, so the favorable direction is reverse. Reverse needs $\text{CaO}$, and there is none. The pressure **stays at 1.00 bar** and equilibrium is not reached.
>
> **Why solids are special:** the amount of solid does not appear in $Q$, but the solid must still **exist** for the reaction to use it.
>
> **Time:** $Q$ and $K$ cannot tell you. You would need rate information.

---

### Retention Anchors

**Core primitives**

- $Q$ has the form of $K$, evaluated with the current values.
- $K$ is the value of $Q$ at equilibrium, for a given equation and temperature.

**Causal edges**

- $Q<K$ → forward is faster → products build up → $Q$ rises.
- $Q>K$ → reverse is faster → reactants build up → $Q$ falls.
- $Q=K$ → rates are equal → no net change.

**Procedure**

1. Balance the equation.
2. Write $Q$, with exponents, leaving out pure solids and liquids.
3. Insert current concentrations or pressures, matching the type of $K$.
4. Compare, then say which substances build up.

**Boundary conditions**

- $Q$ versus $K$ gives **direction**, never **speed**.
- It does not give the final concentrations. Finding where the mixture lands is the next step in this chapter.
- $Q$ and $K$ must refer to the same written equation, and $K$ must be for the mixture's temperature.
- With solids, equilibrium is reached only if some of **each** solid in the equation remains.
