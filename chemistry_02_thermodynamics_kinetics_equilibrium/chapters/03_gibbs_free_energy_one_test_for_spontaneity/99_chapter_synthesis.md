## Chapter 3 Synthesis: Gibbs Free Energy: One Test for Spontaneity

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Second law: total entropy rises in a spontaneous change"] --> C["Surroundings entropy change = -ΔH / T"]
    B["Energy conservation: surroundings gain the heat the system loses"] --> C
    C --> D["ΔG = -T × total entropy change<br/>(constant T and P)"]
    D --> E["ΔG = ΔH - TΔS<br/>(system values only)"]
    E --> F{"Sign of actual ΔG?"}
    F -->|"negative"| G["Forward change favored"]
    F -->|"positive"| H["Reverse change favored"]
    F -->|"zero"| I["No net direction"]
    E --> J["Temperature sets the weight of TΔS"]
    J --> K["Crossover T = ΔH / ΔS<br/>(when ΔH and ΔS share a sign)"]
    E --> L["ΔG°: every species in its standard state, at a stated T"]
    L -->|"real mixture may differ"| F
    G --> M["Maximum non-expansion work = -ΔG"]
    H --> N["Needs work input or coupling"]
    N --> O["Coupling: add ΔG values,<br/>linked by a shared intermediate"]
    O -->|"total must be negative"| G
    F -.->|"says nothing about"| P["Speed: a kinetics question"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| $\Delta S_{sys}$ vs $\Delta S_{total}$ | Plugging into $\Delta G = \Delta H - T\Delta S$ | Stating the second law | Putting total entropy into the Gibbs equation, which counts the surroundings twice |
| $\Delta H < 0$ vs $\Delta G < 0$ | Asking whether heat is released | Asking which direction is favored | "Exothermic, so spontaneous" |
| $\Delta G$ vs $\Delta G^\circ$ | Judging the actual mixture in front of you | All species are in standard states, or you are comparing reference values | Declaring a reaction impossible because $\Delta G^\circ > 0$ |
| $\sum n\Delta G_f^\circ$ vs $\Delta H^\circ - T\Delta S^\circ$ | You want $\Delta G^\circ$ at the table's temperature (usually 298 K) | You want an estimate at another temperature | Using 298 K formation values for a hot furnace |
| $\Delta H$ vs $\Delta G$ as an energy budget | Finding heat flow at constant P, with no non-expansion work | Finding the maximum non-expansion work | Expecting all of $\Delta H$ to come out as electricity |
| Crossover temperature vs "temperature where it gets going" | Finding where the favored direction flips | Asking when the rate becomes noticeable (not answerable with $\Delta G$) | Reading $\Delta H/\Delta S$ as an ignition temperature |
| Coupling vs simply adding two equations | A shared species is made in one step and used in the other | Doing bookkeeping only | Claiming a nearby favorable reaction can drive any unfavorable one |
| Thermodynamic vs kinetic control | Stability decides the outcome | Speed decides the outcome | "Negative $\Delta G$ means fast and complete" |

### Interleaved Practice Set

Before calculating, decide what each question is asking about: **direction, temperature, mixture, work, or speed**.

> [!question] Problem 1: The cold pack  
> Dissolving ammonium nitrate in water has $\Delta H^\circ = +25.7$ kJ/mol and $\Delta S^\circ = +108.7$ J/(mol·K).
>
> (a) The pack gets cold. Is dissolving still favored at 298 K under standard conditions?  
> (b) Find $\Delta S_{surr}$ and $\Delta S_{total}$, and check them against your $\Delta G^\circ$.  
> (c) A student calculates $T_{cross} \approx 236$ K and says, "Below this, the salt will come back out of solution." What is wrong with trusting that number?

> [!check]- Answer & Why  
> **(a)** $\Delta G^\circ = 25.7 - (298)(0.1087) = -6.7$ kJ/mol. It is favored, even though it is endothermic.
>
> **(b)** $\Delta S_{surr} = -25{,}700/298 = -86.2$ J/(mol·K).  
> $\Delta S_{total} = 108.7 - 86.2 = +22.5$ J/(mol·K).  
> Check: $-T\Delta S_{total} = -(298)(22.5) = -6.7$ kJ/mol. ✓
>
> The surroundings lose entropy, but the system gains more.
>
> **(c)** A water-based mixture would have frozen before reaching 236 K. A phase change alters $\Delta H$ and $\Delta S$, so the original straight line no longer applies there.

> [!question] Problem 2: The "impossible" factory  
> For $\text{CO(g)} + 2\text{H}_2\text{(g)} \rightarrow \text{CH}_3\text{OH(g)}$, $\Delta H^\circ = -90.2$ kJ and $\Delta S^\circ = -219$ J/K.
>
> A factory makes methanol this way at 500 K and 50–100 bar, using a catalyst. A classmate calculates $\Delta G^\circ$ at 500 K and says the factory cannot work. Respond, and explain why the factory does not simply run at room temperature.

> [!check]- Answer & Why  
> $\Delta G^\circ_{500} \approx -90.2 - (500)(-0.219) = +19.3$ kJ. The classmate's estimate is reasonable, but the conclusion is not.
>
> - $\Delta G^\circ$ describes each gas at **1 bar**. The factory runs a very different mixture, at high pressure with methanol removed, where the actual $\Delta G$ can be negative.
> - At room temperature, $\Delta G^\circ$ is about $-25$ kJ, so direction is favorable. The problem is **speed**: the reaction is too slow to be useful.
> - The higher temperature buys rate at the cost of a less favorable $\Delta G$. High pressure helps win back the direction.
>
> The crossover, about 410 K, applies only to gases at 1 bar.

> [!question] Problem 3: Copper from its ore  
> Use these $\Delta G_f^\circ$ values at 298 K: $\text{Cu}_2\text{S(s)} = -86.2$ kJ/mol and $\text{SO}_2\text{(g)} = -300.1$ kJ/mol.
>
> (a) Find $\Delta G^\circ$ for $\text{Cu}_2\text{S} \rightarrow 2\text{Cu} + \text{S}$.  
> (b) Couple it with $\text{S} + \text{O}_2 \rightarrow \text{SO}_2$. What is the total?  
> (c) Would burning methane in a separate, sealed chamber next door couple to step (a) in the same way?  
> (d) The total is negative. Why doesn't copper ore in a museum turn into copper metal before your eyes?

> [!check]- Answer & Why  
> **(a)** Elements in their standard states have $\Delta G_f^\circ = 0$. So $\Delta G^\circ = 0 - (-86.2) = +86.2$ kJ.
>
> **(b)** Step 2 is $-300.1$ kJ. The total for $\text{Cu}_2\text{S} + \text{O}_2 \rightarrow 2\text{Cu} + \text{SO}_2$ is $86.2 - 300.1 = -213.9$ kJ.
>
> **(c)** No. The two share no chemical species. The flame can *heat* the ore, which changes its temperature, but that is not chemical coupling. Sulfur is the link in (b).
>
> **(d)** $\Delta G^\circ$ gives direction, not speed. At room temperature this reaction is extremely slow.

> [!question] Problem 4: The fuel cell sales pitch  
> For $2\text{H}_2\text{(g)} + \text{O}_2\text{(g)} \rightarrow 2\text{H}_2\text{O(l)}$ at 298 K, $\Delta H^\circ = -571.6$ kJ and $\Delta G^\circ = -474.3$ kJ.
>
> A company claims its cell, running at 298 K with standard-state chemicals, delivers 500 kJ of electrical work per reaction as written. "That's less than 571.6, so energy is conserved." Do you believe it? Also predict whether the work ceiling rises or falls on mild heating, with water still liquid.

> [!check]- Answer & Why  
> **No.** The ceiling is $-\Delta G = 474.3$ kJ, not $-\Delta H$. Energy conservation is not the only law that must be obeyed.
>
> The system loses entropy: $\Delta S^\circ = (\Delta H^\circ - \Delta G^\circ)/T = -326$ J/K. So at least $571.6 - 474.3 = 97.3$ kJ must leave as heat to satisfy the second law. A real cell releases more heat and does less work.
>
> **On heating:** since $\Delta S^\circ < 0$, $\Delta G^\circ$ becomes less negative, so the ceiling **falls**. At 350 K it is roughly $-571.6 + (350)(0.326) = -457$ kJ, or 457 kJ of work.

### Novel Transfer Challenge

> [!question] A heat battery made from lime  
> Engineers want to store summer solar heat for winter using this reaction:
>
> $\text{Ca(OH)}_2\text{(s)} \rightarrow \text{CaO(s)} + \text{H}_2\text{O(g)}$, with $\Delta H^\circ = +109$ kJ and $\Delta S^\circ = +144$ J/K
>
> Heating the solid "charges" the battery. Adding water vapor back releases the heat. Assume $\Delta H^\circ$ and $\Delta S^\circ$ stay constant.
>
> (a) Above what temperature is charging favored with steam at 1 bar?  
> (b) What is $\Delta G^\circ$ for the **discharge** reaction at 298 K? What must the engineers do to store the energy for months?  
> (c) Their solar collector only reaches 700 K. Is the project dead?  
> (d) Could discharge deliver heat at 850 K with steam at 1 bar?  
> (e) Which important design question can none of these numbers answer?

> [!check]- Answer & Why  
> **(a)** Both signs are positive, so charging is favored at high temperature. $T_{cross} = 109/0.144 \approx 760$ K.
>
> **(b)** For charging, $\Delta G^\circ_{298} = 109 - (298)(0.144) = +66$ kJ. Reversing the reaction flips the sign, so discharge is $-66$ kJ.  
> Discharge is favored, so they must **keep CaO sealed away from water**. With no water supplied, the reaction cannot proceed. Humid air has far less than 1 bar of steam, but discharge is still favored there.
>
> **(c)** Not necessarily. At 700 K, $\Delta G^\circ = 109 - (700)(0.144) = +8$ kJ. That value assumes 1 bar of steam. **Removing steam** with a pump or dry gas flow changes the composition and can make the actual $\Delta G$ negative.
>
> **(d)** No. Above about 760 K at 1 bar, the discharge direction is unfavorable, and CaO will not take up the steam. (A higher steam pressure would change this.)
>
> **(e)** **How fast** it charges and discharges. That decides the power output, and it depends on kinetics and on how quickly heat and steam move through the solid.
>
> **Why this matters:** one equation told you the charging temperature, the storage requirement, a way around a weak heat source, and the limit on output temperature. It did not tell you the rate.
