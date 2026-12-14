## Chapter 1 Synthesis: Enthalpy: Keeping the Energy Books

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["System, surroundings, boundary<br/>signs from the system's viewpoint"] --> B["First law: dU = q + w<br/>w = -P_ext dV"]
    B --> C["Constant pressure, expansion work only<br/>dH = q_p"]
    C --> D["Thermochemical equation<br/>balanced, phases, dH per batch"]
    D --> E["Calorimetry<br/>q_rxn = -q_surr, q = m c dT"]
    E --> F["Divide by moles of limiting reactant<br/>kJ per mol of reaction"]
    F --> D
    D --> G["dH is a state function<br/>depends only on start and end"]
    G --> H["Hess's law<br/>reverse: flip sign, scale: multiply, add: add"]
    G --> I["Formation enthalpies<br/>products minus reactants"]
    H --> I
    J["Bond enthalpies<br/>broken minus formed, gas-phase estimate"] --> D
    I --> D
    D -. "says how much energy, not how fast" .-> K["Barrier: controls speed, not dH"]
    D -. "heat release alone does not settle direction" .-> L["Next chapter: why things spread out"]
```

**How to read it:** The first law gives you the sign convention. Constant pressure turns heat into $\Delta H$. Because $\Delta H$ is a state function, you can get it three ways (measure it, assemble it from other reactions, or look it up or estimate it from tables). All three routes end at the same thermochemical equation.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Typical failure mode |
| --- | --- | --- | --- |
| **$q$ vs $\Delta H$** | $q$: you are tracking energy that crossed the boundary in one specific process. It depends on the path. | $\Delta H$: you want the state-function change, equal to $q_p$ at constant pressure with only expansion work. | Treating $q$ as a state function in every process. Equating $q$ with $\Delta H$ when there is electrical work or the vessel is rigid. |
| **$\Delta U$ vs $\Delta H$** | $\Delta U = q + w$: any process. In a rigid vessel, $w=0$ and $q=\Delta U$. | $\Delta H = q_p$: constant pressure, expansion work only. | Calling the heat in a sealed rigid vessel $\Delta H$. Forgetting that $\Delta H = \Delta U + P\Delta V$ when the system does expansion work. |
| **$q_{\text{water}}$ vs $q_{\text{rxn}}$** | $q_{\text{water}} = mc\Delta T$: it is what the thermometer tells you. | $q_{\text{rxn}} = -q_{\text{water}}$: it is what the question asks for. | Reporting the water's sign as the reaction's. Using only the solute's mass as $m$. |
| **Per mole of reaction vs heat for this sample** | $\Delta H$ in kJ/mol: a reusable value tied to the balanced equation. | $q$ in kJ: the heat for the actual amount that reacted. | Dividing by a leftover reactant. Forgetting to multiply $\Delta H$ by the number of batches. |
| **Bond enthalpies vs formation enthalpies** | Bond enthalpies: only gas-phase bond energies are available and an estimate is fine. $\Delta H \approx \sum E_{\text{broken}} - \sum E_{\text{formed}}$. | $\Delta H_f^\circ$ table: values are available and you need accuracy. $\Delta H = \sum \Delta H_f^\circ(\text{products}) - \sum \Delta H_f^\circ(\text{reactants})$. | Using the wrong subtraction order (the two formulas run in opposite directions). Using bond values for liquids. Losing a sign when subtracting a negative. |
| **Hess's law vs formation enthalpies** | Hess's law: you have a set of related reactions with their $\Delta H$ values. | Formation enthalpies: you have a table of $\Delta H_f^\circ$. This is Hess's law with formation equations as the steps. | Cancelling species of different phases. Reversing an equation without flipping its sign. |
| **$\Delta H$ vs barrier** | $\Delta H$: the energy difference between products and reactants. | Barrier: how fast the reaction proceeds. | Reading a large negative $\Delta H$ as "fast" or "complete". |

### Interleaved Practice Set

> [!question] **Problem 1: Cup, mole, and sign**  
> 50.0 mL of 1.00 M HCl at 21.0 °C is poured into 75.0 mL of 1.00 M NaOH, also at 21.0 °C, in an insulated cup. The highest temperature reached is 26.3 °C. Assume the solution density is 1.00 g/mL, $c = 4.18\ \text{J/(g·°C)}$, and no heat goes to the cup.  
> (a) Which reactant is limiting?  
> (b) Find $\Delta H$ in kJ per mole of reaction.  
> (c) A classmate reports $+55$ kJ/mol. What went wrong, and what is the value for the reverse reaction?

> [!check]- Answer & Why  
> **(a)** HCl: $0.0500\ \text{L} \times 1.00\ \text{M} = 0.0500$ mol, against 0.0750 mol NaOH. HCl runs out first, so it sets $n_{\text{rxn}}$.
>
> **(b)** Use the mass of the *whole* solution, $m = 125$ g. $\Delta T = 26.3 - 21.0 = +5.3\ °\text{C}$ (final minus initial).  
> $q_{\text{water}} = 125 \times 4.18 \times 5.3 \approx 2.77$ kJ. The water warmed, so the reaction released heat: $q_{\text{rxn}} = -2.77$ kJ.  
> $\Delta H = -2.77\ \text{kJ} / 0.0500\ \text{mol} \approx$ **−55 kJ/mol**.
>
> **(c)** The classmate reported the *water's* sign as the reaction's. The water gained energy, but the reaction lost it. Reversing the reaction flips the sign, so the reverse is about **+55 kJ/mol**. A second common slip is dividing by 0.0750 mol (the leftover reactant), which gives about −37 kJ/mol.

> [!question] **Problem 2: Table, phase, and sample size**  
> Use $\Delta H_f^\circ$ in kJ/mol: $\text{C}_2\text{H}_5\text{OH(l)} = -277.7$, $\text{CO}_2\text{(g)} = -393.5$, $\text{H}_2\text{O(l)} = -285.8$, $\text{H}_2\text{O(g)} = -241.8$.  
> (a) Find $\Delta H$ for $\text{C}_2\text{H}_5\text{OH(l)} + 3\,\text{O}_2\text{(g)} \to 2\,\text{CO}_2\text{(g)} + 3\,\text{H}_2\text{O(l)}$.  
> (b) How much heat is released burning 23.0 g of ethanol (molar mass 46.07 g/mol) at constant pressure?  
> (c) A student used the $\text{H}_2\text{O(g)}$ value by mistake. By how much is their answer off, and why?

> [!check]- Answer & Why  
> **(a)** Products minus reactants. $\text{O}_2\text{(g)}$ is a reference-form element, so its $\Delta H_f^\circ = 0$.  
> $[2(-393.5) + 3(-285.8)] - [-277.7 + 0] = -1644.4 + 277.7 =$ **−1366.7 kJ per mole of reaction**.
>
> **(b)** $23.0 / 46.07 \approx 0.499$ mol, which is 0.499 batches (the coefficient of ethanol is 1). $q_p = \Delta H \approx 0.499 \times (-1366.7) \approx$ **−682 kJ**, so about 682 kJ is released to the surroundings.
>
> **(c)** The gas value gives $-1234.7$ kJ/mol, which is 132 kJ/mol too small in magnitude ($3 \times 44.0$). The $\text{H}_2\text{O(g)}$ and $\text{H}_2\text{O(l)}$ values differ, so the phases must match the equation exactly.

> [!question] **Problem 3: Two routes to the same number**  
> Estimate $\Delta H$ for $\text{H}_2\text{(g)} + \text{Cl}_2\text{(g)} \to 2\,\text{HCl(g)}$ using bond enthalpies (H–H 436, Cl–Cl 243, H–Cl 431 kJ/mol). Then check it against $\Delta H_f^\circ(\text{HCl(g)}) = -92.3$ kJ/mol. A student says: "More energy is released in forming bonds than was put in, so the reaction creates energy." Respond to that claim.

> [!check]- Answer & Why  
> **Bond estimate:** broken minus formed.  
> $(436 + 243) - 2(431) = 679 - 862 =$ **−183 kJ**. The formed sum is larger, so the reaction is exothermic.
>
> **Formation check:** products minus reactants. $2(-92.3) - 0 - 0 = -184.6$ kJ. The two routes agree to within about 1%, which is typical for small gas-phase molecules. The bond route is an estimate from average values, so exact agreement is not expected.
>
> **The claim is wrong.** Energy is not created. The system's stored potential energy dropped as the particles settled into deeper bond "valleys", and that energy moved to the surroundings as heat. $U$ of the system went down, and the total is conserved.

> [!question] **Problem 4: Piston, units, and two energy changes**  
> A gas absorbs 600 J of heat while expanding against a constant 1.50 atm external pressure, from 2.00 L to 5.00 L. Assume the process is at constant pressure with only expansion work. Find $w$, $\Delta U$, and $\Delta H$. Which one equals the heat, and why?

> [!check]- Answer & Why  
> **Work:** $w = -P_{ext}\Delta V = -(1.50)(3.00) = -4.50\ \text{L·atm} \times 101.325 \approx$ **−456 J**. The sign is negative because the gas pushed the wall out and lost energy.
>
> **Internal energy:** $\Delta U = q + w = +600 - 456 \approx$ **+144 J**. The sign of $q$ is positive because energy *entered* the system.
>
> **Enthalpy:** at constant pressure with only expansion work, $\Delta H = q_p =$ **+600 J**.
>
> Only $\Delta H$ equals the heat here, because part of the 600 J left again as work. The two are linked: $\Delta H = \Delta U + P\Delta V = 144 + 456 = 600$ J.

### Novel Transfer Challenge

> [!question] **Diamond to graphite, a change nobody can watch**  
> Direct measurement of $\text{C(diamond)} \to \text{C(graphite)}$ is impractical because it is extremely slow at ordinary conditions. You are given combustion data, both at constant pressure:  
> $\text{C(graphite)} + \text{O}_2\text{(g)} \to \text{CO}_2\text{(g)}$, $\Delta H = -393.5$ kJ  
> $\text{C(diamond)} + \text{O}_2\text{(g)} \to \text{CO}_2\text{(g)}$, $\Delta H = -395.4$ kJ
>
> (a) Find $\Delta H$ for $\text{C(diamond)} \to \text{C(graphite)}$.  
> (b) Graphite is the reference form of carbon. What is $\Delta H_f^\circ$ of diamond?  
> (c) A classmate says: "Diamond is higher in enthalpy than graphite, so diamonds should turn into graphite quickly. They don't, so the data must be wrong." Evaluate this.  
> (d) How much heat accompanies converting 1.00 g of diamond to graphite (molar mass 12.011 g/mol)? Why is Hess's law a better route than trying to measure this directly?

> [!check]- Answer & Why  
> **(a)** Keep the diamond combustion as written, then reverse the graphite combustion and flip its sign:  
> $\text{C(diamond)} + \text{O}_2 \to \text{CO}_2$ ($-395.4$)  
> $\text{CO}_2 \to \text{C(graphite)} + \text{O}_2$ ($+393.5$)  
> The $\text{CO}_2$ and $\text{O}_2$ cancel (same species, same phase), and the net equation is atom-balanced. $\Delta H = -395.4 + 393.5 =$ **−1.9 kJ/mol**.
>
> **(b)** Formation of diamond from graphite is the reverse of the step in (a): $\Delta H_f^\circ(\text{diamond}) =$ **+1.9 kJ/mol**. Graphite is the reference form, so its value is 0.
>
> **(c)** The data are fine. $\Delta H$ describes the energy gap between the start and end states, not the speed. A large barrier (breaking strong carbon-carbon bonds before new ones form) makes the change extraordinarily slow even though diamond sits slightly higher in enthalpy. It is also a hint that $\Delta H$ alone does not settle which way a change goes, which is where the next chapter picks up.
>
> **(d)** $1.00 / 12.011 \approx 0.0833$ mol, so $q \approx 0.0833 \times (-1.9) \approx$ **−0.16 kJ released**. This is about 200 times smaller than either combustion heat. A direct calorimetry measurement would be swamped by errors, and the process barely proceeds anyway. Hess's law gets the same quantity as the difference of two large, well-measured numbers, and it works because $\Delta H$ depends only on the start and end states, not on the route.
