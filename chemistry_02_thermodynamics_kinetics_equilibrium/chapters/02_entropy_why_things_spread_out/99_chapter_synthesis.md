## Chapter 2 Synthesis: Entropy: Why Things Spread Out

This chapter has one core idea: **count the ways.** Counting arrangements (microstates) tells you which outcomes are likely. Counting for the system and its surroundings together tells you which direction a change can go. Counting says nothing about how fast it happens.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Random motion of particles"] --> B["Reachable microstates are equally likely"]
  B --> C["Multiplicity W of each macrostate"]
  C --> D["Larger W: macrostate is found more often"]
  D --> E["Huge N: near-likeliest macrostates dominate"]
  E --> F["Spreading looks one-way"]
  C --> G["Boltzmann entropy: S = kB ln W"]
  G --> H["Sign of system entropy change: phase, gas moles, mixing, heating, dissolving"]
  H --> I["Table values: products minus reactants"]
  I --> J["Delta S of the system"]
  K["Delta H of the system"] --> L["Delta S surroundings = minus Delta H over T"]
  J --> M["Delta S total = system + surroundings"]
  L --> M
  M --> N{"Total entropy change?"}
  N -- "Above zero" --> O["Allowed direction: spontaneous"]
  N -- "Equal to zero" --> P["Equilibrium: no net change"]
  F --> O
  O --> Q["Says nothing about speed"]
  R["Barriers and opening size"] --> S["How fast: kinetics"]
  Q -.-> S
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Common failure mode |
| --- | --- | --- | --- |
| **Microstate** vs **Macrostate** | A: you need the exact arrangement of every particle (or how many packets each particle holds). | B: you describe something measurable, like "3 particles on the left" or "energy split 2 and 1." | Treating all macrostates as equally likely. Only *microstates* are equally likely, and macrostates differ in how many microstates ($W$) they contain. |
| **Entropy $S$** vs **Energy** | A: you ask how many ways energy or particles can be arranged ($S=k_B\ln W$, in J/K). | B: you ask how much energy there is (J). | Saying "entropy is a form of energy." Energy can stay fixed while $S$ rises. |
| **Entropy** vs **"messiness"** | A: you count microstates. | B: you describe how tidy something looks. | Judging by appearance. An even energy split looks tidy but has the largest $W$. |
| **$\Delta n_{\text{gas}}$** vs **change in total moles** | A: you predict the sign of $\Delta S_{sys}$ for reactions involving gases. | B: you only need to know whether the amounts of substance changed. | Counting liquid and solid moles. Propane combustion has *more* product moles but *fewer* gas moles, so $\Delta S<0$. |
| **$S^\circ$** vs **$\Delta S^\circ_{rxn}$** | A: you need an absolute amount for one substance (elements are not zero). | B: you need the change for a reaction: products minus reactants, with coefficients, and the sign flips if the equation is reversed. | Assuming elements have $S^\circ=0$. Only a perfect crystal at 0 K does. |
| **$\Delta S_{sys}$** vs **$\Delta S_{surr}$** vs **$\Delta S_{total}$** | A: you describe the reacting particles. B: you describe the heat dumped into or taken from the surroundings ($-\Delta H/T$). **Total:** you decide spontaneity. |  | Requiring $\Delta S_{sys}>0$. Freezing has $\Delta S_{sys}<0$ and is still allowed because the surroundings gain more. |
| **Spontaneous** vs **Fast** | A: you ask *whether* a change is allowed ($\Delta S_{total}>0$). | B: you ask *how quickly* it happens (barriers, opening size, kinetics). | Assuming spontaneous means fast. Diamond turning to graphite is allowed but extremely slow. |
| **Equilibrium** vs **"Stopped" or "50/50"** | A: you mean no *net* change, with particles still moving and counts wobbling. | B: you mean nothing is moving (this never happens at equilibrium). | Expecting an even split. Shares depend on available volume or arrangements. |

### Interleaved Practice Set

> [!question] Problem 1: Two blocks sharing energy  
> Block A and Block B each contain 2 particles. Together they share **3 identical energy packets**. Each block has $W=q+1$ ways to hold $q$ packets.
>
> (a) List the four possible splits of packets (A, B) and find the combined $W$ for each.  
> (b) Which splits are most likely, and with what probability?  
> (c) For the (2, 1) split, find $S=k_B\ln W$ and check that $S_A+S_B$ gives the same answer ($k_B=1.381\times10^{-23}$ J/K).

> [!check]- Answer & Why
>
> **(a)** Use $W=W_AW_B$, because the choices in each block are independent:
>
| Split (A, B) | $W_A$ | $W_B$ | $W=W_AW_B$ |
| --- | --- | --- | --- |
| (3, 0) | 4 | 1 | 4 |
| (2, 1) | 3 | 2 | 6 |
| (1, 2) | 2 | 3 | 6 |
| (0, 3) | 1 | 4 | 4 |
>
> The total is $4+6+6+4=20$ microstates, all equally likely.
>
> **(b)** The (2, 1) and (1, 2) splits have the largest $W$. Together they have probability $12/20=60\%$. All three packets sitting in A has probability $4/20=20\%$. The microstates are equally likely, but the macrostates are not, because they contain different numbers of microstates.
>
> **(c)** $S=k_B\ln 6=(1.381\times10^{-23})(1.792)\approx2.47\times10^{-23}$ J/K. Separately, $S_A=k_B\ln3\approx1.52\times10^{-23}$ and $S_B=k_B\ln2\approx0.96\times10^{-23}$. Their sum is $2.47\times10^{-23}$ J/K, the same answer. This works because $\ln(W_AW_B)=\ln W_A+\ln W_B$.
>
> **Boundary:** these blocks are tiny, so the likeliest splits only win 60% of the time. In large systems the likeliest splits dominate overwhelmingly, which is why energy flow looks one-way.

> [!question] Problem 2: Sign first, then the full verdict  
> For $2\,\text{SO}_2(g)+\text{O}_2(g)\rightarrow2\,\text{SO}_3(g)$ at 298 K, you are given $S^\circ$ in J/(mol·K): SO₂(g) 248.2, O₂(g) 205.1, SO₃(g) 256.8. The reaction has $\Delta H=-197.8$ kJ.
>
> (a) Predict the sign of $\Delta S_{sys}$ using gas moles.  
> (b) Calculate $\Delta S^\circ_{rxn}$.  
> (c) Calculate $\Delta S_{surr}$ and $\Delta S_{total}$.  
> (d) Is the reaction allowed? Does that tell you it is fast?

> [!check]- Answer & Why
>
> **(a)** Gas moles go from 3 to 2, so $\Delta n_{\text{gas}}=-1$. Predict $\Delta S_{sys}<0$.
>
> **(b)** Products minus reactants, with coefficients:  
> $\Delta S^\circ_{rxn}=2(256.8)-[2(248.2)+205.1]=513.6-701.5=-187.9$ J/K. This matches the prediction.
>
> **(c)** Convert kJ to J first: $\Delta S_{surr}=-\dfrac{-197{,}800\ \text{J}}{298\ \text{K}}=+663.8$ J/K. Then $\Delta S_{total}=-187.9+663.8=+475.9$ J/K.
>
> **(d)** $\Delta S_{total}>0$, so the reaction is allowed (spontaneous), even though the system's entropy falls. The released heat raises the surroundings' entropy by far more. This says nothing about speed. Industrially this reaction needs a catalyst, because the uncatalyzed route is slow.

> [!question] Problem 3: Sign predictions and a challenged claim  
> Predict whether $\Delta S_{sys}$ is positive, negative, or uncertain for each change, with a one-line reason:
>
> (a) $\text{C}_3\text{H}_8(g)+5\,\text{O}_2(g)\rightarrow3\,\text{CO}_2(g)+4\,\text{H}_2\text{O}(l)$  
> (b) $\text{H}_2\text{O}(l)\rightarrow\text{H}_2\text{O}(g)$  
> (c) $\text{N}_2(g)+\text{O}_2(g)\rightarrow2\,\text{NO}(g)$
>
> Then respond to a friend who says: "Reaction (a) has negative entropy change, so it can't happen."

> [!check]- Answer & Why
>
> **(a) Negative.** Gas moles fall from 6 to 3 ($\Delta n_{\text{gas}}=-3$). Total product moles (7) exceed reactant moles (6), but only gas moles count, because the liquid water has little positional freedom.
>
> **(b) Positive, and large.** Liquid to gas is the biggest freedom jump in the phase ordering $S_{\text{solid}}<S_{\text{liquid}}<S_{\text{gas}}$.
>
> **(c) Uncertain.** $\Delta n_{\text{gas}}=0$, so the shortcut weakens. You would need table values.
>
> **Reply to your friend:** A negative $\Delta S_{sys}$ describes only the system. Combustion is strongly exothermic, so $\Delta S_{surr}=-\Delta H/T$ is large and positive. Only $\Delta S_{total}$ decides whether the reaction is allowed. (Whether it *happens* quickly is a separate question: propane needs a spark.)

> [!question] Problem 4: Two connected flasks  
> Two flasks of equal volume are joined by a valve. All the gas starts in the left flask, then the valve is opened.
>
> (a) With only **4** particles, what is the probability that all 4 are on the left at some later moment? What is the probability of a 2–2 split?  
> (b) With **100** particles, what is the probability that all are on the left?  
> (c) If you open the valve only a crack instead of fully, what changes: where the gas settles or how fast it gets there?  
> (d) If the right flask were *twice* the volume of the left, would the gas settle at 50/50?

> [!check]- Answer & Why
>
> **(a)** Total microstates $=2^4=16$. All on the left is 1 microstate: $P=1/16=6.25\%$. A 2–2 split has $W=6$, so $P=6/16=37.5\%$.
>
> **(b)** $P=1/2^{100}\approx8\times10^{-31}$. For a mole of gas ($N\approx6\times10^{23}$) it is far smaller still. The un-spreading is allowed but overwhelmingly improbable, and no force forbids it.
>
> **(c)** Only the **speed** changes. A small opening or barrier slows the approach, but the available arrangements set where the gas settles. This is the kinetic vs thermodynamic distinction.
>
> **(d)** No. Each particle can be anywhere in the combined volume, so on average about 1/3 sit on the left and 2/3 on the right. Particles keep moving and the counts wobble around those shares. Equilibrium means no net change, not motionless and not always 50/50.

### Novel Transfer Challenge

> [!question] The instant cold pack  
> An instant cold pack contains solid ammonium nitrate that dissolves when you break an inner water pouch. The pack gets noticeably **colder**. For the dissolving process $\text{NH}_4\text{NO}_3(s)\rightarrow\text{NH}_4^+(aq)+\text{NO}_3^-(aq)$ at 298 K, assume $\Delta H=+25.7$ kJ/mol and $\Delta S^\circ_{sys}=+108.7$ J/(mol·K).
>
> (a) Explain, in microstate language, why a positive $\Delta S_{sys}$ makes sense here, and name the factor that could make the sign uncertain.  
> (b) The water and pack get colder, so heat flows *into* the system. Calculate $\Delta S_{surr}$ and $\Delta S_{total}$. Is the process allowed?  
> (c) A classmate says, "Absorbing heat lowers the surroundings' entropy, so this should be impossible." What is wrong with that reasoning? How large would $\Delta S_{sys}$ need to be for the process to stop being allowed at 298 K?  
> (d) Does your answer tell you the pack will cool within seconds?

> [!check]- Answer & Why
>
> **(a)** In the solid, ions are locked in fixed positions (few microstates). In solution they move freely among many positions, so the number of positional arrangements $W$ jumps and $\Delta S_{sys}>0$ is expected. Dissolving is a competition, though: ions can organize the surrounding water molecules, which lowers entropy. For some salts this ordering matters, so the sign can be uncertain without table data. Here the data show freedom wins.
>
> **(b)** Convert to joules: $\Delta S_{surr}=-\dfrac{+25{,}700\ \text{J}}{298\ \text{K}}=-86.2$ J/(mol·K). Then $\Delta S_{total}=+108.7-86.2=+22.5$ J/(mol·K). This is positive, so the process is allowed.
>
> **(c)** Your classmate is right that $\Delta S_{surr}<0$ but wrong to conclude the process is impossible, because only the **total** must increase. The system's gain in freedom (+108.7) outweighs the surroundings' loss (−86.2). The process would stop being allowed if $\Delta S_{sys}$ fell below about **+86.2 J/(mol·K)**, since then $\Delta S_{total}$ would drop to zero or below. (Exactly at 86.2 it would sit at equilibrium.)
>
> **(d)** No. $\Delta S_{total}>0$ only says the direction is allowed. How fast the solid dissolves depends on contact with water, surface area, and stirring, which is kinetics. In practice the pack cools quickly because the dissolving is fast, but this calculation does not show that.
