## Chapter 6 Synthesis: Chemical Equilibrium and Reaction Control

The chapter reduces to two separate questions. **Where is the system heading?** is answered by $K$, $Q$ and $\Delta G$. **How fast will it get there?** is answered by rate constants and barriers.

*Labels:* **[Established]** is a standard result. **[Model]** marks illustrative numbers. **[Approximation]** marks a shortcut with a validity limit.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    R["Rates depend on concentrations"] --> DE["Dynamic equilibrium<br/>forward rate = reverse rate"]
    DE -->|"one elementary step: K = kf / kr"| K["K for a written equation<br/>at one temperature"]
    K -->|"same form, current values"| Q["Reaction quotient Q"]
    K <--> DGS["ΔG° = -RT ln K"]
    Q --> CMP{"Compare Q with K"}
    K --> CMP
    DG["ΔG = RT ln of Q over K"] --- CMP
    CMP -->|"Q below K"| FWD["Net forward"]
    CMP -->|"Q above K"| REV["Net reverse"]
    CMP -->|"Q equals K"| DE
    FWD --> ICE["ICE table<br/>how far it shifts"]
    REV --> ICE
    ICE --> EQ["Equilibrium composition"]
    DIST["Add, remove, compress, dilute"] -->|"moves Q"| Q
    TEMP["Temperature change"] -->|"moves K, direction set by ΔH°"| K
    TEMP -->|"changes rate constants"| SPEED["Time needed to equilibrate"]
    CAT["Catalyst"] -->|"speeds both directions"| SPEED
    SPEED --> REGIME{"Can the products revert<br/>within the experiment time?"}
    REGIME -->|"No"| KIN["Kinetic control<br/>barriers decide the ratio"]
    REGIME -->|"Yes"| THERM["Thermodynamic control<br/>K values decide the ratio"]
    K --> THERM
```

### Side-by-Side Discrimination Table

| Confusable pair | How to choose | Failure mode |
| --- | --- | --- |
| $Q$ vs $K$ | $Q$ describes the mixture now. $K$ describes it at equilibrium. | Putting initial concentrations into "$K$" |
| $k$ vs $K$ | Use $k$ for speed and $K$ for extent. | "Large $K$, so it is fast" |
| $\Delta G$ vs $\Delta G^\circ$ | $\Delta G$ gives direction for this mixture. $\Delta G^\circ$ gives the value of $K$. | Setting $\Delta G^\circ = 0$ at equilibrium |
| Equilibrium vs steady state | Equilibrium has matched forward and reverse rates. A flow system can be steady without this. | Calling any constant reading "equilibrium" |
| Equilibrium vs metastable | Check $Q$ against $K$, or add a catalyst. | "Nothing changes, so $Q = K$" |
| Kinetic vs thermodynamic control | Compare the experiment time with the reversal half-life. | "The most stable product always wins" |
| Coefficient exponents vs rate-law exponents | $K$ uses the balanced equation. Rate laws need experiment or a mechanism. | Writing a rate law from an overall equation |

**What each disturbance does** **[Established]**, for ideal gases and dilute solutions:

| Disturbance | $Q$ jumps? | $K$ changes? | Net result |
| --- | --- | --- | --- |
| Add a dissolved or gaseous reactant | Yes, down | No | Forward |
| Compress, with $\Delta n \neq 0$ | Yes | No | Toward fewer gas particles |
| Inert gas, constant volume | No | No | No shift |
| Inert gas, constant pressure | Yes, if $\Delta n \neq 0$ | No | Toward more gas particles |
| Add more of a solid already present | No | No | No shift |
| Heat or cool (constant volume, in concentration terms) | Not at that instant | Yes, if $\Delta H^\circ \neq 0$ | Heating favors the endothermic direction |
| Add a catalyst | No | No | Faster approach, same destination |

### Interleaved Practice Set

Before calculating, decide which tool each part needs.

> [!question] Problem 1: Flip, scale, then solve  
> **[Model]** At a fixed temperature, $\tfrac12\text{H}_2(g) + \tfrac12\text{I}_2(g) \rightleftharpoons \text{HI}(g)$ has $K = 7.0$.  
> A flask starts with $[\text{H}_2] = [\text{I}_2] = 0.40$ M and $[\text{HI}] = 0.10$ M.
>
> 1. Find $K$ for $\text{H}_2 + \text{I}_2 \rightleftharpoons 2\text{HI}$.
> 2. Which way does the net reaction run?
> 3. Find the equilibrium concentrations.
> 4. The volume is then halved. What happens to the concentrations and to the rates?

> [!check]- Answer & Why
>
> 1. Doubling the equation squares the constant: $K = 7.0^2 = 49$.
> 2. $Q = \dfrac{(0.10)^2}{(0.40)(0.40)} = 0.0625 < 49$, so the net reaction runs **forward**.
> 3. The E row is $0.40 - x,\ 0.40 - x,\ 0.10 + 2x$. Both sides are perfect squares:
>
>    $$
>    \frac{0.10 + 2x}{0.40 - x} = 7.0 \;\Rightarrow\; x = 0.30
>    $$
>
>    So $[\text{H}_2] = [\text{I}_2] = 0.10$ M and $[\text{HI}] = 0.70$ M.  
>    Check: $0.70^2/0.10^2 = 49$.
> 4. All concentrations double, to 0.20, 0.20 and 1.40 M. Since $\Delta n = 0$, $Q$ stays at 49 and there is **no shift**. Forward and reverse rates both rise, and they remain equal to each other.

> [!question] Problem 2: A positive $\Delta G^\circ$  
> **[Model]** In water at 298 K, $\text{A} \rightleftharpoons \text{B} + \text{C}$ has $\Delta G^\circ = +28.5$ kJ/mol (1 M standard state).
>
> 1. A classmate says nothing will form from 0.10 M A. Find the equilibrium $[\text{B}]$.
> 2. A second flask has $[\text{A}] = 0.10$ M and $[\text{B}] = [\text{C}] = 0.010$ M. Find the sign and size of $\Delta G$.
> 3. The equilibrium mixture from part 1 is diluted tenfold. Does the *fraction* of A that has dissociated rise or fall?

> [!check]- Answer & Why
>
> 1. Each 5.7 kJ/mol is one power of ten, so $28.5$ kJ/mol gives $K \approx 10^{-5}$. Then $x^2/(0.10 - x) = 10^{-5}$.  
>    **[Approximation]** $x \approx 1.0\times10^{-3}$ M. This is 1.0% of 0.10, so it passes the 5% check. Some product does form.
> 2. $Q = (0.010)^2/0.10 = 10^{-3}$, which is 100 times $K$.
>
>
>    $$
>    \Delta G = RT\ln(Q/K) = (2.48)\ln(100) \approx +11.4 \text{ kJ/mol}
>    $$
>
>    The net reaction runs in reverse.
> 3. Dilution by 10 makes $Q = K/10$, so the net reaction runs forward. The total A available is now 0.010 M, giving $x \approx 3.1\times10^{-4}$ M. The fraction dissociated **rises** from about 1.0% to about 3.1%. The concentration of B still ends lower than before dilution.

> [!question] Problem 3: Too slow at 400 K  
> **[Model]** $\text{X}(g) \rightleftharpoons \text{Y}(g)$ is one elementary step with $\Delta H^\circ = -40$ kJ/mol. At 400 K, $k_f = 0.020\ \text{s}^{-1}$ and $k_r = 0.0050\ \text{s}^{-1}$. The starting material is 1.0 M X.  
> An engineer wants Y faster and suggests heating to 500 K. A colleague suggests a catalyst that multiplies both rate constants by 100 at 400 K. Compare the final yields and the speeds.

> [!check]- Answer & Why  
> At 400 K, $K = k_f/k_r = 4.0$, so $[\text{Y}] = 4.0/5.0 = 0.80$ M.
>
> **Heating** (van 't Hoff, assuming constant $\Delta H^\circ$):
>
> $$
> \ln\frac{K_2}{4.0} = -\frac{-40000}{8.314}\left(\frac{1}{500} - \frac{1}{400}\right) = -2.41
> $$
>
> $K_2 \approx 0.36$, so $[\text{Y}] = 0.36/1.36 \approx 0.27$ M. It is faster, but the yield collapses because the reaction is exothermic.
>
> **Catalyst:** $K$ stays 4.0, so $[\text{Y}]$ stays 0.80 M. The approach half-life is $\ln 2/(k_f + k_r)$, which falls from about 28 s to about 0.28 s.
>
> The catalyst is the better choice. The *ratio* of rate constants sets the yield, and their *sum* sets the speed.

> [!question] Problem 4: A solid with two gases  
> **[Model]** $\text{NH}_4\text{HS}(s) \rightleftharpoons \text{NH}_3(g) + \text{H}_2\text{S}(g)$ has $K_p = 0.090$ (pressures in bar). Excess solid sits in an evacuated rigid vessel.
>
> 1. Find the equilibrium pressures.
> 2. $\text{NH}_3$ is injected, raising its pressure by 0.25 bar. Find the new equilibrium pressures.
> 3. How much of the added $\text{NH}_3$ did the shift remove?
> 4. More solid is then added. What happens?

> [!check]- Answer & Why
>
> 1. The solid is left out, so $p^2 = 0.090$ and each gas is **0.30 bar**.
> 2. Just after injection, $Q = (0.55)(0.30) = 0.165 > K$, so the net reaction runs in reverse:
>
>    $$
>    (0.55 - x)(0.30 - x) = 0.090 \;\Rightarrow\; x = 0.10
>    $$
>
>    $p_{\text{NH}_3} = 0.45$ bar and $p_{\text{H}_2\text{S}} = 0.20$ bar. The other root is rejected because it gives negative pressures.
> 3. It removed 0.10 of the 0.25 bar, or **40%**. The disturbance is only partly offset.
> 4. Nothing shifts, apart from a negligible change in gas volume. The solid's activity is still 1.

### Novel Transfer Challenge

> [!question] The two-color time label  
> **[Model]** A designer makes a label from a colorless dye **A**. It can turn into a red form **P** or a blue form **T**, each by one reversible elementary step at 298 K:
>
| Step | $k_f$ (s⁻¹) | $k_r$ (s⁻¹) |
| --- | --- | --- |
| A ⇌ P | 1.0 | 0.10 |
| A ⇌ T | 0.010 | $1.0\times10^{-5}$ |
>
> The label starts as 1.0 M A. At 10 s it reads $[\text{A}] = 0.09$, $[\text{P}] = 0.89$ and $[\text{T}] = 0.02$ M.
>
> 1. The color barely changes over the next few seconds. Is the label at equilibrium?
> 2. What color is it after 10 hours? Give the composition.
> 3. Roughly how long does red take to give way to blue?
> 4. Find $G^\circ_\text{T} - G^\circ_\text{P}$.
> 5. A catalyst speeds up **only** the A ⇌ T step, by 1000 times. What changes and what does not?
> 6. How could the designer make the red stage last longer?

> [!check]- Answer & Why
>
> 1. **No.** For A ⇌ T, $Q = 0.02/0.09 \approx 0.22$, while $K_T = 0.010/10^{-5} = 1000$. A and P have nearly equilibrated with each other ($K_P = 10$), but T is still forming slowly.
> 2. **Blue.** At full equilibrium $[\text{A}]:[\text{P}]:[\text{T}] = 1:10:1000$. With 1.0 M total, that is about 0.001, 0.010 and 0.989 M.
> 3. **[Approximation]** A and P act as one pool, with about $1/11$ of it present as A. The pool drains to T at about $0.010/11 = 9.1\times10^{-4}\ \text{s}^{-1}$. The half-life is $\ln 2$ divided by this, about **760 s** (13 minutes).
> 4. $-RT\ln(K_T/K_P) = -(2.48)\ln(100) \approx$ **−11.4 kJ/mol**. Blue is lower in $G^\circ$.
> 5. The T step now has $k_f = 10$ and $k_r = 0.010\ \text{s}^{-1}$. T forms ten times faster than P, so blue is favored both early and late, and there is little red stage. $K_T$, $K_P$ and the final composition are unchanged.
> 6. Slow the A ⇌ T step relative to the A ⇌ P step, for example with an inhibitor specific to the T route. Storing the label colder would also stretch the red stage by slowing the reactions, although it shifts the $K$ values somewhat too. A catalyst for the P route alone would not help much, because A and P already equilibrate quickly and the drain to T would continue.
>
> **The synthesis:** red is a temporary product of kinetic control, and blue is the thermodynamic destination. The useful "timer" is the gap between the two time scales.
