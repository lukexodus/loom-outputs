## Chapter 4 Synthesis: Reaction Rates and Rate Laws

This chapter answers one question from four angles: how fast does a reaction go, and why? You measure speed as a slope, explain it with collisions, write it as a rate law found by experiment, and follow it through time with integrated laws and half-lives.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  G["ΔG: sets direction only<br/>favored does not mean fast"]
  MR["Measuring rate<br/>species rate ÷ coefficient<br/>tangent slope = instantaneous rate"]
  FALL["Rate falls as reactant is used up<br/>curve bends toward flat"]
  CM["Collision model<br/>encounters × energy gate × orientation gate"]
  CONC["More concentration or more solid surface<br/>more encounters per second"]
  TEMP["Higher temperature<br/>more collisions clear the energy gate"]
  IR["Initial-rate experiments<br/>compare rows by ratios"]
  RL["Rate law: rate = k[A]^m[B]^n<br/>orders come from experiment"]
  K["Rate constant k<br/>same reaction, temperature and route: same k<br/>units reveal overall order"]
  INT["Integrated laws<br/>test [A], ln[A], 1/[A] against t"]
  HL["Half-life pattern<br/>shrinks: zeroth, equal: first, doubles: second"]

  G -. "no derivation either way" .- MR
  MR --> FALL
  FALL -->|"why does it drop?"| CM
  CM --> CONC
  CM --> TEMP
  CONC -->|"how strongly must be measured"| RL
  TEMP -->|"changes the value of"| K
  MR -->|"initial rate = tangent at t = 0"| IR
  IR --> RL
  RL --> K
  RL -->|"integrate over time"| INT
  INT --> HL
  HL -->|"pattern reveals order"| RL
  INT -->|"slope at any moment equals rate law value"| MR
```

Read the map in two loops. The explanation loop is measure the rate, see it fall, ask why (collisions), and write the rate law. The time loop is rate law, integrated law, half-life, and back to the order. Thermodynamics (ΔG) sits off to the side because it never feeds the rate.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **Species rate** vs **reaction rate** | A: you track how fast *one* substance changes ($\Delta[\text{X}]/\Delta t$). It can be negative and differs between species. | B: you want one shared number. Divide the species rate by its coefficient and flip the sign for reactants. | Quoting a species rate as "the" reaction rate, or leaving a negative reaction rate. |
| **Average** vs **instantaneous** vs **initial** rate | Average: a stated time interval (secant). Instantaneous: one moment (tangent). | Initial: the tangent at $t = 0$, used in rate-law experiments. | Comparing an average rate with an instantaneous one, or quoting any rate without naming its interval or moment. |
| **Reaction order** vs **coefficient** | Order (exponent in the rate law): how rate responds to concentration. Found only by experiment. | Coefficient: mole ratios in the balanced equation. Used only to relate species rates. | Copying coefficients into exponents. |
| **Rate** vs **rate constant $k$** | Rate: changes whenever concentrations change. | $k$: stays fixed while only concentrations change (same temperature and route). | Recalculating a "new $k$" after changing only concentrations. |
| **Initial-rate method** vs **integrated/graph method** | Initial-rate: a table of starting concentrations and initial rates, so compare rows by ratios. | Integrated: a table of $t$ and $[A]$ from one run, so test $[A]$, $\ln[A]$, $1/[A]$ for a straight line. | Comparing rows where two concentrations changed. Or using differences, not slopes, when time gaps are unequal. |
| **Zeroth** vs **first** vs **second** order | Zeroth: same *amount* lost per equal time, $k$ in M/time, half-life shrinks. First: same *fraction* lost, $k$ in 1/time, half-life constant. | Second: $1/[A]$ gains the same amount, $k$ in 1/(M·time), half-life doubles. | Assuming every reaction has a constant half-life, or treating two half-lives as "all gone" (first order leaves 25%). |
| **Thermodynamics (ΔG)** vs **kinetics (rate)** | ΔG asks which end state is lower in G (direction). | Rate asks which path is traveled faster (speed). | Reading negative ΔG as "fast," or "no visible change" as "equilibrium." |
| **Collision model** vs **rate law** | Collision model: explains *why* concentration, surface area and temperature matter. | Rate law: gives *how much* concentration matters, from experiment. | Using collision ideas or coefficients to predict exponents. |

### Interleaved Practice Set

> [!question] Problem 1: Speed, direction, and a student's claim  
> For $\text{N}_2 + 3\,\text{H}_2 \rightarrow 2\,\text{NH}_3$, at one moment $\text{NH}_3$ is forming at $+0.60$ M/s.  
> (a) What is the reaction rate, and how fast is $\text{H}_2$ changing?  
> (b) A student says, "ΔG is negative, so this reaction must be fast, and if I see no change in the flask it must be at equilibrium." Evaluate both claims.  
> (c) The flask is heated. In collision-model terms, why can the rate rise?

> [!check]- Answer & Why  
> (a) Reaction rate $= 0.60 \div 2 = 0.30$ M/s. $\text{H}_2$ has coefficient 3 and is a reactant, so $\Delta[\text{H}_2]/\Delta t = -3(0.30) = -0.90$ M/s. The coefficients fix how fast each species changes relative to the others, and dividing by them gives one shared number. Both values apply to the same moment.  
> (b) Both claims are wrong. ΔG controls direction and rate controls speed, and neither is derived from the other, so a negative ΔG can still be very slow. No visible change only means the rate is too slow to notice, which is not the same as equilibrium.  
> (c) Higher temperature raises the average kinetic energy, so a larger share of collisions clears the energy gate. That raises the number of successful collisions per second.

> [!question] Problem 2: Reading an initial-rate table  
> For $\text{A} + \text{B} \rightarrow \text{products}$ at one temperature:
>
| Exp. | $[\text{A}]$ (M) | $[\text{B}]$ (M) | Initial rate (M/s) |
| --- | --- | --- | --- |
| 1 | 0.10 | 0.10 | $2.0 \times 10^{-3}$ |
| 2 | 0.20 | 0.10 | $8.0 \times 10^{-3}$ |
| 3 | 0.20 | 0.30 | $2.4 \times 10^{-2}$ |
>
> (a) Find the orders in A and B, and write the rate law.  
> (b) Find $k$ with units.  
> (c) Predict the initial rate at $[\text{A}] = 0.050$ M and $[\text{B}] = 0.40$ M.  
> (d) A friend says doubling $[\text{A}]$ should only double the rate "because there are twice as many collisions." What does the collision model actually tell you here?

> [!check]- Answer & Why  
> (a) Rows 1 and 2 differ only in A. A doubles and the rate quadruples ($2^m = 4$), so $m = 2$. Rows 2 and 3 differ only in B. B triples and the rate triples ($3^n = 3$), so $n = 1$. Rate $= k[\text{A}]^2[\text{B}]$.  
> (b) Using row 1: $k = \dfrac{2.0\times10^{-3}}{(0.10)^2(0.10)} = 2.0$. The overall order is $p = 3$, so the units are $\text{M}^{1-3}\text{s}^{-1} = \text{M}^{-2}\text{s}^{-1}$. Any row gives the same $k$ because the temperature and route are the same.  
> (c) Rate $= 2.0 \times (0.050)^2 \times 0.40 = 2.0\times10^{-3}$ M/s. Use the same $k$ and change only the concentrations.  
> (d) The collision model says more particles means more encounters per second, so the rate rises with concentration. It does not say by how much. Only experiment gives the order, and here it is 2, not 1.

> [!question] Problem 3: One run, many readings  
> A first-order reaction $\text{A} \rightarrow \text{products}$ gives $[\text{A}] = 0.80$ M at 0 s, 0.40 M at 10 s, 0.20 M at 20 s, and 0.10 M at 30 s.  
> (a) How can you tell the order from the half-lives alone, and what is $k$?  
> (b) How much A remains at 40 s, and what fraction is left after two half-lives?  
> (c) Compare the average rate over 0–10 s with the initial rate. Why do they differ?

> [!check]- Answer & Why  
> (a) Each halving takes 10 s, so the half-life is constant, which means first order. $k = \ln 2 / 10\ \text{s} = 0.069\ \text{s}^{-1}$. The units of 1/time also point to first order.  
> (b) 40 s is four half-lives: $0.80 \to 0.40 \to 0.20 \to 0.10 \to 0.05$ M. After two half-lives, 25% remains (not zero).  
> (c) Average rate (0–10 s) $= 0.40/10 = 0.040$ M/s (secant slope). Initial rate $= k[\text{A}]_0 = 0.069 \times 0.80 \approx 0.055$ M/s (tangent at $t=0$). The initial rate is larger because the curve bends toward flat as reactant is used up. With fewer particles, there are fewer encounters, so the rate drops through the interval. A quoted rate must name its interval or moment.

> [!question] Problem 4: Unequal time gaps  
> A reaction gives $[\text{A}] = 1.00$ M at 0 s, 0.80 M at 10 s, and 0.40 M at 30 s.  
> (a) Test whether this is zeroth order, and find $k$ with units.  
> (b) When would A run out if the pattern continues?  
> (c) Why shouldn't you just compare the *differences* in $[\text{A}]$ between readings?

> [!check]- Answer & Why  
> (a) Compare slopes, $\Delta[\text{A}]/\Delta t$. From 0 to 10 s: $-0.20/10 = -0.020$ M/s. From 10 to 30 s: $-0.40/20 = -0.020$ M/s. The slopes match, so $[\text{A}]$ versus $t$ is a straight line, which is zeroth order. $k = 0.020$ M/s, and M/time units also signal zeroth order. The same *amount* is lost per equal time.  
> (b) $1.00 / 0.020 = 50$ s.  
> (c) The gaps (10 s and 20 s) are unequal, so the second drop is naturally bigger (0.40 vs 0.20) even with a constant rate. Dividing by the time gap, which gives the slope, is the fair comparison.

### Novel Transfer Challenge

> [!question] The fading flavor  
> A drink maker studies a flavor molecule, Q, that slowly breaks down in bottled drinks: $\text{Q} \rightarrow \text{products}$. At 25 °C, two initial-rate experiments give:
>
| $[\text{Q}]_0$ (M) | Initial rate (M/s) |
| --- | --- |
| 0.20 | $1.0 \times 10^{-4}$ |
| 0.40 | $4.0 \times 10^{-4}$ |
>
> (a) Find the order, the rate law, and $k$ with units.  
> (b) A bottle starts at 0.20 M. How long until $[\text{Q}]$ falls to 0.10 M, and how long from 0.10 M to 0.050 M? What does the pattern tell you?  
> (c) The company's chemist says, "ΔG for this breakdown is negative, so every bottle will be flavorless within an hour." Respond.  
> (d) If bottles are stored warmer, which quantity changes, and which stays the same?

> [!check]- Answer & Why  
> (a) Doubling $[\text{Q}]$ quadruples the rate, so $2^m = 4$ and $m = 2$. Rate $= k[\text{Q}]^2$, and $k = \dfrac{1.0\times10^{-4}}{(0.20)^2} = 2.5\times10^{-3}\ \text{M}^{-1}\text{s}^{-1}$. For overall order 2, the units are $\text{M}^{1-2}\text{s}^{-1} = \text{M}^{-1}\text{s}^{-1}$, which matches the second-order pattern. Check with the other row: $2.5\times10^{-3} \times (0.40)^2 = 4.0\times10^{-4}$ ✓.  
> (b) For second order, $t_{1/2} = \dfrac{1}{k[\text{Q}]_0}$. From 0.20 M: $\dfrac{1}{(2.5\times10^{-3})(0.20)} = 2000$ s. From 0.10 M: $\dfrac{1}{(2.5\times10^{-3})(0.10)} = 4000$ s. The half-life doubles, which is the second-order signature. Equivalently, $1/[\text{Q}]$ rises from 5 to 10 to 20 $\text{M}^{-1}$, gaining at the slope $+k$. The total time to reach 0.050 M is 6000 s.  
> (c) The chemist has confused direction with speed. Negative ΔG says the breakdown is favored, but the rate law and $k$ say how fast it happens, and here the data show a half-life of over half an hour that keeps growing as Q is used up. Neither quantity can be derived from the other.  
> (d) Warmer storage raises the average kinetic energy, so more collisions clear the energy gate and $k$ gets larger. Assuming the reaction takes the same route, the order stays 2 and the form of the rate law is unchanged. Only the value of $k$ differs, so the 25 °C value can no longer be used.
