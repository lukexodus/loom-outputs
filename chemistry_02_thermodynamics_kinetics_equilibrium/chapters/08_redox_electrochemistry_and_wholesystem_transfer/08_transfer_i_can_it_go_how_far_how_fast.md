## Transfer I: Can It Go, How Far, How Fast?

### Advance Organizer

**Where this sits.** Over eight chapters you built separate instruments: energy bookkeeping ($\Delta H$), counting arrangements ($\Delta S$), their combined verdict ($\Delta G$), rate laws and mechanisms, equilibrium constants, and the link from voltage to free energy. Each answers a *different* question. Real problems arrive unlabeled: one flask, one equation, no hint about which tool to use. In this first of two transfer units, you meet a system you have never seen and decide which instrument to pick up, and whether you are allowed to use it.

**The problem this unit solves.** The usual failure is not a forgotten formula. It is a correct formula answering the wrong question, or one used where its assumptions are false. The unit teaches two ideas:

1. **Diagnostic order:** ask *direction* (can it go?), then *extent* (how far?), then *speed* (how fast?).
2. **Matching each question to a model and checking that model's conditions** before trusting the number.

**Three refreshers you will lean on**

- *Four sign cases (ch03.it02):* the signs of $\Delta H$ and $\Delta S$ decide whether $\Delta G = \Delta H - T\Delta S$ is negative at all temperatures, none, only low, or only high.
- *Catalysis (ch05.it06):* a catalyst opens a lower-barrier route, speeding forward and reverse reactions equally, without changing $\Delta G$ or $K$.
- *Kinetic versus thermodynamic control (ch06.it08):* when products compete, the fastest-formed one wins if the reaction cannot reverse, and the lowest-$G$ one wins if it can.

**One word to pin down now.** *Spontaneous* means $\Delta G < 0$ under the stated conditions: the products sit lower in Gibbs energy. It says nothing about speed.

### Entry Prediction

> [!question] Entry Prediction  
> A sealed flask holds hydrogen and oxygen gas at room temperature (298 K). Tables give $\Delta G^\circ \approx -457\ \text{kJ}$ for $2\,\text{H}_2(g) + \text{O}_2(g) \rightarrow 2\,\text{H}_2\text{O}(g)$. Commit to a prediction before opening the answer: after one year on the shelf, what do you expect to find, and what does the $-457$ kJ tell you and *not* tell you?

> [!check]- Answer & Why  
> You find essentially unchanged $\text{H}_2$ and $\text{O}_2$.
>
> - The $-457$ kJ is a verdict about the **start and end states**. Water vapor sits far lower in Gibbs energy, so the reaction is spontaneous and $K$ is astronomically large.
> - It says nothing about the **route**. Before any O–H bonds form, H–H and O=O bonds must stretch and begin to break, which costs a large activation energy.
> - The fraction of collisions with enough energy is roughly $e^{-E_a/RT}$. For an illustrative $E_a = 200\ \text{kJ/mol}$ and $T = 298$ K, that is $e^{-80.7} \approx 10^{-35}$.
>
> The reaction is downhill overall but locked behind a hill in the middle.

### Concrete-to-Abstract Model

**Concrete case: three ways to run the same flask.**

1. Leave it alone: nothing visible happens.
2. Strike a spark: violent explosion.
3. Lower in a platinum wire: the gases react at room temperature, and the wire glows.

All three runs start from the same reactants and end at the same water vapor. $\Delta G^\circ$ is a state function (it depends only on endpoints), so it is identical in all three. What differs is the **path**. The spark supplies local heat, which raises the fraction of molecules above the barrier. The platinum supplies a different, lower-barrier route, which is catalysis. The thermodynamic number never moved.

**Representational view: the order of questions.**

```mermaid
flowchart TD
    A["Unseen system: balanced equation, T, pressures and concentrations"] --> B["1 DIRECTION: sign of ΔG = ΔH − TΔS, actual conditions via Q"]
    B --> C["2 EXTENT: K from ΔG° = −RT ln K, then compare Q with K"]
    C --> D["3 SPEED: experimental rate law, mechanism test, Ea and Arrhenius"]
    D --> E["4 REGIME: low barrier and reversible gives thermodynamic control; high barrier or irreversible gives kinetic control"]
    E --> F["State the call, name the shaky parts, name the data that would settle them"]
    B -.-> G["CONDITIONS CHECK: is each formula's assumption true here?"]
    C -.-> G
    D -.-> G
```

Direction and extent come first because both read off the same endpoints ($\Delta G$). Speed comes third because it depends on the path, which thermodynamics cannot see.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 270" role="img" aria-labelledby="kt-title" font-family="sans-serif" font-size="11">  
<title id="kt-title">Free-energy profile with two competing pathways: kinetic versus thermodynamic control (svg_diagram)</title>  
<line x1="40" y1="20" x2="40" y2="240" stroke="currentColor" />  
<line x1="40" y1="240" x2="580" y2="240" stroke="currentColor" />  
<text transform="rotate(-90 14 130)" x="14" y="130" text-anchor="middle" fill="currentColor">free energy G</text>  
<text x="310" y="262" text-anchor="middle" fill="currentColor">reaction progress</text>  
<path d="M 50 130 L 110 130 C 140 130 150 85 185 85 C 220 85 230 165 265 165 L 570 165" fill="none" stroke="currentColor" stroke-width="2" />  
<path d="M 110 130 C 135 130 135 40 175 40 C 215 40 235 215 275 215 L 570 215" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="6 3" />  
<text x="50" y="122" fill="currentColor">Reactants</text>  
<text x="195" y="76" fill="currentColor">low barrier (fast)</text>  
<text x="185" y="32" fill="currentColor">high barrier (slow)</text>  
<text x="300" y="157" fill="currentColor">Product A (solid path): forms fast, higher G</text>  
<text x="300" y="207" fill="currentColor">Product B (dashed path): forms slowly, lowest G</text>  
</svg>

**Reading the diagram.** Path A has the lower hump, so molecules cross it faster, but product A sits higher in $G$. Path B has the higher hump and the deeper valley.

- If A cannot climb back out at your temperature and time scale, you keep A. That is **kinetic control**: the lowest barrier wins.
- If A can climb back out, molecules keep trying and drain into B. That is **thermodynamic control**: the lowest $G$ wins.
- A catalyst lowers humps without moving any valley.

**Abstract invariant.** $\Delta G$ tells you where the system ends up and how far it goes. Barriers tell you whether it arrives on your time scale. Neither answers the other's question, and each model has conditions.

| Question | Quantity that answers it | Conditions to check before trusting it |
| --- | --- | --- |
| **Direction:** can it go? | Sign of $\Delta G = \Delta G^\circ + RT\ln Q$ | Fixed $T$ and $P$; $\Delta H^\circ$ and $\Delta S^\circ$ roughly constant over your temperature range; actual $Q$ versus standard values |
| **Extent:** how far? | $K = e^{-\Delta G^\circ/RT}$, then $Q$ versus $K$ | Same $T$ as the $\Delta G^\circ$ used; the system can reach equilibrium in your time; gases ideal and solutions dilute |
| **Speed:** how fast? | Rate law, $k$, $E_a$ | Rate law from experiment (or from summed elementary steps), never from overall coefficients |
| **Regime:** what will I see? | Barrier sizes and reversibility | Observation time and temperature relative to the barriers |

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: a synthesis you have not seen

**System:** $2\,\text{NO}(g) + \text{O}_2(g) \rightarrow 2\,\text{NO}_2(g)$ at 298 K. Constants: $R = 8.314\ \text{J/(mol·K)}$.

| Species | $\Delta H_f^\circ$ (kJ/mol) | $S^\circ$ (J/mol·K) |
| --- | --- | --- |
| NO(g) | +90.3 | 210.8 |
| O$_2$(g) | 0 | 205.2 |
| NO$_2$(g) | +33.2 | 240.1 |

**Step 1: Direction.**

$\Delta H^\circ = 2(33.2) - [2(90.3) + 0] = -114.2\ \text{kJ}$ (bonds formed outweigh bonds broken, exothermic).

$\Delta S^\circ = 2(240.1) - [2(210.8) + 205.2] = -146.6\ \text{J/K}$. This sign was predictable before computing: 3 mol of gas become 2.

- **Sign case:** $\Delta H < 0$, $\Delta S < 0$, so the reaction is favorable at low $T$ and unfavorable at high $T$.
- **Crossover:** $T = \Delta H/\Delta S = (-114{,}200)/(-146.6) \approx 779\ \text{K}$.
- **At 298 K:** $\Delta G^\circ = -114.2 - (298)(-0.1466) = -70.5\ \text{kJ}$. Note the unit conversion: $\Delta S$ must be in kJ/K (0.1466) to pair with kJ.

*Why:* the energy term dominates until $T$ is high enough that the entropy penalty $-T\Delta S$ overtakes it.

**Step 2: Extent.**

$\ln K = \dfrac{70{,}500}{(8.314)(298)} = 28.5$, so $K \approx 2\times10^{12}$ at 298 K. Equilibrium lies almost entirely on the $\text{NO}_2$ side.

For another temperature, reuse the same formula with the new $T$:

- At 600 K: $\Delta G^\circ = -114.2 + 600(0.1466) = -26.2\ \text{kJ}$, so $K \approx 190$.
- At 1000 K: $\Delta G^\circ = +32.4\ \text{kJ}$, so $K \approx 0.020$.

This matches Le Châtelier as $Q$ versus $K$ (ch06.it05). Heat an exothermic reaction and $K$ shrinks, so an old equilibrium mixture now has $Q > K$ and shifts toward reactants.

*Conditions check:* the 600 K and 1000 K values assume $\Delta H^\circ$ and $\Delta S^\circ$ stay at their 298 K values, and that the gases are ideal at 1 bar standard state.

**Step 3: Speed.** Illustrative initial-rate data (method of initial rates, ch04.it03), rate measured as $-\Delta[\text{O}_2]/\Delta t$:

| Exp | $[\text{NO}]$ (M) | $[\text{O}_2]$ (M) | Rate (M/s) |
| --- | --- | --- | --- |
| 1 | 0.0010 | 0.0010 | $7.0\times10^{-6}$ |
| 2 | 0.0020 | 0.0010 | $2.8\times10^{-5}$ |
| 3 | 0.0010 | 0.0020 | $1.4\times10^{-5}$ |

Exp 1→2 doubles $[\text{NO}]$ and quadruples the rate, so the order in NO is 2. Exp 1→3 doubles $[\text{O}_2]$ and doubles the rate, so the order in $\text{O}_2$ is 1.

$$
\text{rate} = k[\text{NO}]^2[\text{O}_2], \quad k = \frac{7.0\times10^{-6}}{(1.0\times10^{-3})^2(1.0\times10^{-3})} = 7.0\times10^{3}\ \text{M}^{-2}\text{s}^{-1}
$$

The units of $k$ match overall order 3.

**Mechanism test** (ch05.it04). A three-molecule collision in one step is very unlikely, so propose two steps:

1. $2\,\text{NO} \rightleftharpoons \text{N}_2\text{O}_2$ (fast, reversible)
2. $\text{N}_2\text{O}_2 + \text{O}_2 \rightarrow 2\,\text{NO}_2$ (slow, rate-determining)

Adding the steps cancels the intermediate $\text{N}_2\text{O}_2$ and returns the overall equation. The slow step gives rate $= k_2[\text{N}_2\text{O}_2][\text{O}_2]$. An intermediate cannot appear in a final rate law, so use the pre-equilibrium condition (forward rate = reverse rate): $k_f[\text{NO}]^2 = k_r[\text{N}_2\text{O}_2]$, so $[\text{N}_2\text{O}_2] = K_1[\text{NO}]^2$. Then:

$$
\text{rate} = k_2K_1[\text{NO}]^2[\text{O}_2]
$$

This matches the data. A match means the mechanism *survives* the test, not that it is proven.

**Step 4: Regime and verdict.**

- **Thermodynamics:** at 298 K the reaction is spontaneous with an enormous $K$.
- **Kinetics:** the rate scales with $[\text{NO}]^2$. Diluting NO 100-fold slows the reaction $10^4$-fold, so dilute NO can linger even though equilibrium strongly favors $\text{NO}_2$. This is **kinetic control** of what you observe.
- **Temperature twist:** the observed $k = k_2K_1$, and $K_1$ shrinks as $T$ rises because forming the weak N–N attraction is exothermic. This can outweigh the speed-up of $k_2$, and experiments show this reaction's rate constant falls slightly as $T$ rises. The simple rule "hotter means faster" fails because the rate constant is a product, one factor of which is an equilibrium constant.

**Unreliable calls and the data that would settle them:**

- The 1000 K result depends on constant $\Delta H^\circ$ and $\Delta S^\circ$; heat-capacity data would settle it.
- The mechanism is only consistent, not proven; detecting $\text{N}_2\text{O}_2$ spectroscopically, or measuring $k$ across temperatures, would test it.

#### Faded Step A: test a rival mechanism

> [!question] Faded Step A  
> A rival proposal for the same overall reaction: Step 1: $2\,\text{NO} \rightarrow \text{N}_2\text{O}_2$ (**slow**). Step 2: $\text{N}_2\text{O}_2 + \text{O}_2 \rightarrow 2\,\text{NO}_2$ (**fast**).  
> (a) Do the steps sum to the overall equation? (b) Write the rate law this mechanism predicts. (c) Does it fit the data above?

> [!check]- Answer & Why  
> (a) Yes: $\text{N}_2\text{O}_2$ cancels and the overall equation returns. Summing correctly is necessary but never sufficient.
>
> (b) The slow step controls the rate, and an elementary step's rate law follows its molecularity: rate $= k_1[\text{NO}]^2$. Step 2 is fast, so it only consumes $\text{N}_2\text{O}_2$ after the bottleneck.
>
> (c) No. Experiment 3 shows doubling $[\text{O}_2]$ doubles the rate, but this mechanism has no $\text{O}_2$ in its rate law. One clear mismatch rejects the mechanism.

#### Faded Step B: change the temperature

> [!question] Faded Step B  
> Complete the Step 1 and 2 pattern at 1000 K: $\Delta G^\circ = -114.2\ \text{kJ} - (1000\ \text{K})(\underline{\quad}\ \text{kJ/K}) = \underline{\quad}\ \text{kJ}$. Then find $K$ and decide which way standard-state reactants shift.

> [!check]- Answer & Why  
> $\Delta G^\circ = -114.2 - (1000)(-0.1466) = +32.4\ \text{kJ}$.
>
> $\ln K = -32{,}400/(8.314 \times 1000) = -3.90$, so $K \approx 0.020$. At standard-state pressures, $Q = 1 > K$, so the system shifts toward $\text{NO}$ and $\text{O}_2$.
>
> This is consistent with 1000 K lying above the 779 K crossover, where the $-T\Delta S$ term has overtaken $\Delta H$. [Inference] The sign is probably robust because 1000 K is well past the crossover, but the exact $K$ is only as good as the assumption that $\Delta H^\circ$ and $\Delta S^\circ$ stay constant.

#### Misconception Repair

**Misconception 1: "Thermodynamics alone predicts what you will observe."**

- *Why it is tempting:* a very negative $\Delta G^\circ$ feels like a command.
- *Why it fails:* $\Delta G$ compares endpoints. Observation also depends on barriers and on reversibility. The $\text{H}_2/\text{O}_2$ flask and dilute NO are both downhill and stuck.
- *When thermodynamics does win:* when barriers are low and steps are reversible, the system explores freely and settles at the lowest $G$.
- *Catalysts:* they cut barriers, so you reach the equilibrium that already existed faster. They never move $K$.

**Misconception 2: "A formula applies whether or not its conditions hold."** Three traps:

- $\Delta G^\circ = \Delta H^\circ - T\Delta S^\circ$ with 298 K data used at 1000 K assumes constant $\Delta H^\circ$ and $\Delta S^\circ$.
- $K = e^{-\Delta G^\circ/RT}$ describes the endpoint where $Q = K$. It does not describe a flask that has not got there yet.
- Writing a rate law from the overall coefficients assumes a one-step reaction.

> [!question] Check: coefficients versus experiment  
> For $2\,\text{N}_2\text{O}_5 \rightarrow 4\,\text{NO}_2 + \text{O}_2$, a student writes rate $= k[\text{N}_2\text{O}_5]^2$ from the coefficient. Experiments show the rate doubles when $[\text{N}_2\text{O}_5]$ doubles. What is wrong with the student's rate law?

> [!check]- Answer & Why  
> The experiment gives first order, rate $= k[\text{N}_2\text{O}_5]$. Coefficients in the overall equation count atoms and moles. They do not record how many molecules collide in the slow step, so the rate law must come from experiment or from a mechanism tested against experiment.

### Exit Check (Production & Transfer)

> [!question] Exit 1: causal explanation  
> A classmate says, "$\Delta G^\circ$ for burning this fuel is hugely negative, so the unburned fuel in the tank must be reacting right now at a noticeable rate, and a catalyst would make the reaction more complete." Write a 3–4 sentence correction. Name which quantity controls the extent, which controls the speed, and what a catalyst changes.

> [!check]- Answer & Why  
> $\Delta G^\circ$ sets the direction and extent: it fixes $K$ through $\Delta G^\circ = -RT\ln K$, so a hugely negative value means equilibrium lies far on the product side. Speed is set by the barrier and the rate law, quantities $\Delta G$ cannot see, so the fuel can be **metastable** (downhill but trapped). A catalyst lowers the barrier for forward and reverse reactions equally, so it speeds the approach to equilibrium but leaves $\Delta G$ and $K$ unchanged. It cannot make the reaction "more complete".

> [!question] Exit 2: unseen decomposition  
> $2\,\text{H}_2\text{O}_2(l) \rightarrow 2\,\text{H}_2\text{O}(l) + \text{O}_2(g)$ at 298 K. Data: $\text{H}_2\text{O}_2(l)$: $\Delta H_f^\circ = -187.8$ kJ/mol, $S^\circ = 109.6$ J/(mol·K); $\text{H}_2\text{O}(l)$: $-285.8$, $69.9$; $\text{O}_2(g)$: $0$, $205.2$.  
> (a) Find $\Delta H^\circ$, $\Delta S^\circ$, the sign case, and $\Delta G^\circ$, and state the extent.  
> (b) A bottle of $\text{H}_2\text{O}_2$ keeps for months. Adding a little iodide ion makes it fizz. Illustrative initial rates: doubling $[\text{H}_2\text{O}_2]$ doubles the rate, and doubling $[\text{I}^-]$ doubles the rate. Write the rate law.  
> (c) Test this mechanism: Step 1 (slow): $\text{H}_2\text{O}_2 + \text{I}^- \rightarrow \text{H}_2\text{O} + \text{IO}^-$. Step 2 (fast): $\text{H}_2\text{O}_2 + \text{IO}^- \rightarrow \text{H}_2\text{O} + \text{O}_2 + \text{I}^-$. Which species is an intermediate and which is a catalyst?  
> (d) Which regime governs what you see in the bottle, and what would you still need to measure to predict the speed at another temperature?

> [!check]- Answer & Why  
> (a) $\Delta H^\circ = 2(-285.8) - 2(-187.8) = -196.0$ kJ. $\Delta S^\circ = [2(69.9) + 205.2] - 2(109.6) = +125.8$ J/K, which was predictable because a gas forms from liquids. With $\Delta H < 0$ and $\Delta S > 0$, $\Delta G$ is negative at **every** temperature. $\Delta G^\circ = -196.0 - (298)(0.1258) = -233.5$ kJ. Then $\ln K = 233{,}500/(8.314 \times 298) = 94.2$, so $K \sim 10^{41}$ and the reaction runs essentially to completion.
>
> (b) Rate $= k[\text{H}_2\text{O}_2][\text{I}^-]$, first order in each.
>
> (c) The slow step gives rate $= k_1[\text{H}_2\text{O}_2][\text{I}^-]$, which matches (b). The steps sum to $2\,\text{H}_2\text{O}_2 \rightarrow 2\,\text{H}_2\text{O} + \text{O}_2$, as required. $\text{IO}^-$ is an intermediate (made then consumed). $\text{I}^-$ is the catalyst (consumed in step 1 and regenerated in step 2).
>
> (d) The bottle is under **kinetic control**: downhill by a huge margin but held back by a barrier, so it is metastable. Iodide opens a lower-barrier route without changing $\Delta G$ or $K$. To predict the speed at another temperature you would need $k$ measured at several temperatures (a plot of $\ln k$ versus $1/T$ gives $-E_a/R$). Thermodynamics cannot supply it. The spontaneity call is robust because a $-233$ kJ value cannot plausibly flip sign under the approximations used.

> [!question] Exit 3: electrochemical transfer  
> A cell runs $\text{Cu}(s) + 2\,\text{Ag}^+(aq) \rightarrow \text{Cu}^{2+}(aq) + 2\,\text{Ag}(s)$ with $E^\circ(\text{Ag}^+/\text{Ag}) = +0.80$ V and $E^\circ(\text{Cu}^{2+}/\text{Cu}) = +0.34$ V. Use $F = 96{,}485$ C/mol.  
> (a) Find $E^\circ_{cell}$, $\Delta G^\circ$, and $K$ at 298 K.  
> (b) The equation is doubled. What happens to $E^\circ$, $\Delta G^\circ$, and $K$?  
> (c) Does $E^\circ_{cell}$ tell you how large a current the cell delivers? State one condition on using $E^\circ$ itself.

> [!check]- Answer & Why  
> (a) $E^\circ_{cell} = E^\circ_{cathode} - E^\circ_{anode} = 0.80 - 0.34 = +0.46$ V (silver is reduced at the cathode, copper is oxidized at the anode). With $n = 2$: $\Delta G^\circ = -nFE^\circ = -(2)(96{,}485)(0.46) \approx -88.8$ kJ, and $\ln K = 88{,}766/(8.314 \times 298) = 35.8$, so $K \approx 3.6\times10^{15}$.
>
> (b) $E^\circ$ stays at 0.46 V because potential is energy per unit charge, so it does not scale with coefficients. With $n = 4$, $\Delta G^\circ$ doubles to about $-177.5$ kJ and $K$ is squared, about $1.3\times10^{31}$.
>
> (c) No. $E^\circ$ is a direction-and-extent quantity ($\Delta G$ in electrical units). The current is charge per time, set by electron-transfer rates at the electrodes and the circuit's resistance. The condition on $E^\circ$ is standard state: 1 M ions at 298 K. At other concentrations you would use the Nernst equation with $Q$.

### Retention Anchors

**Core primitives**

- $\Delta G = \Delta H - T\Delta S$; $\Delta G^\circ = -RT\ln K$; $\Delta G^\circ = -nFE^\circ$
- Rate law $= k[\text{A}]^m[\text{B}]^n$, from experiment; $k = Ae^{-E_a/RT}$
- Mechanism: elementary steps sum to the overall equation, the slow step sets the rate, and a pre-equilibrium eliminates the intermediate

**Causal edges**

- Endpoints (state functions) determine direction and extent; the path and its barriers determine speed.
- A catalyst changes only the path, never $\Delta G$ or $K$.
- If a step can reverse, time and temperature let the system settle at the lowest $G$ (thermodynamic control). If it cannot reverse, the lowest barrier wins (kinetic control).
- An observed rate constant can be a product containing an equilibrium constant, so temperature can act on it in surprising ways.

**Boundary conditions**

- Constant $\Delta H^\circ$ and $\Delta S^\circ$ is required to extrapolate away from 298 K.
- $K$ describes where the system ends up, not whether it arrives on your time scale.
- Rate laws come from experiment or a tested mechanism, never from coefficients.
- A mechanism that fits the data is not thereby proven.
- $E^\circ$ values assume standard concentrations and carry no information about current.

**The diagnostic habit:** direction, then extent, then speed, then regime. End every prediction by naming which calls are shaky and which data would settle them. Transfer II will carry this habit into combined acid–base and redox systems.
