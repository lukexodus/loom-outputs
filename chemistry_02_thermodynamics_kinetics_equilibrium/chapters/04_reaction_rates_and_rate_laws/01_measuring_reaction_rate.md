## Measuring Reaction Rate

### Advance Organizer

**Where you are.** Chapters 1–3 gave you tools that answer *which way* and *how much*: ΔH (heat), ΔS (disorder), and ΔG (the direction test, ΔG < 0). Chapter 4 asks a different question: **how fast**. The study of reaction speed is called **kinetics**.

**Problem solved.** "The reaction is fast" or "slow" is vague. Before you can explain what makes a reaction faster, you need one honest number for speed that you can measure and compare.

**Prerequisite refreshers (one line each):**

- *Coefficients are mole ratios* (ch00.it03): in $2\,\text{A} \to \text{B}$, two moles of A are used up for each mole of B made.
- *Concentration* (ch00.it05): molarity, $[\text{X}]$, is moles of X per liter, in units of M (mol/L).
- *Slope* (ch00.it07): on a graph of $y$ versus $x$, the slope is $\Delta y / \Delta x$, the change in $y$ per change in $x$.

**A warning from chapter 3.** ΔG < 0 tells you a reaction *can* go. It says nothing about how long that takes. Speed is a separate measurement, and this unit builds it.

> [!question] Entry Prediction  
> A sealed rigid flask holds gas that decomposes: $2\,\text{N}_2\text{O}_5 \to 4\,\text{NO}_2 + \text{O}_2$. At one moment, $\text{N}_2\text{O}_5$ is disappearing at $2.0 \times 10^{-3}$ M/s. Predict: (a) how fast does $\text{NO}_2$ appear, and how fast does $\text{O}_2$ appear? (b) Will $\text{N}_2\text{O}_5$ keep disappearing at $2.0 \times 10^{-3}$ M/s for the whole experiment?
>
> > [!check]- Answer & Why  
> > (a) $\text{NO}_2$ appears at $4.0 \times 10^{-3}$ M/s and $\text{O}_2$ at $1.0 \times 10^{-3}$ M/s. The coefficients are mole ratios, so every 2 mol of $\text{N}_2\text{O}_5$ lost makes 4 mol $\text{NO}_2$ (twice as many) and 1 mol $\text{O}_2$ (half as many). In the same time interval, the concentrations change in those same ratios.  
> > (b) No. As $\text{N}_2\text{O}_5$ is used up, the disappearance slows. You will see the data prove this below.

### Concrete-to-Abstract Model

**Concrete case.** A rigid sealed flask (volume cannot change) at a fixed temperature starts with only $\text{N}_2\text{O}_5$. We record concentrations over time. *(Illustrative numbers, scaled for clean arithmetic.)*

| Time $t$ (s) | $[\text{N}_2\text{O}_5]$ (M) | $[\text{NO}_2]$ (M) | $[\text{O}_2]$ (M) |
| --- | --- | --- | --- |
| 0 | 1.00 | 0.00 | 0.000 |
| 100 | 0.78 | 0.44 | 0.110 |
| 200 | 0.61 | 0.78 | 0.195 |
| 300 | 0.47 | 1.06 | 0.265 |
| 400 | 0.37 | 1.26 | 0.315 |

**Representational step: rate of change, species by species.** The *average rate of change* of a species over an interval is $\Delta[\text{X}]/\Delta t$. This is exactly the slope idea from ch00.it07, with concentration on the $y$-axis and time on the $x$-axis.

| Species | 0–100 s: $\Delta[\text{X}]/\Delta t$ | ÷ coefficient | 300–400 s: $\Delta[\text{X}]/\Delta t$ | ÷ coefficient |
| --- | --- | --- | --- | --- |
| $\text{N}_2\text{O}_5$ (coeff. 2) | $-2.2\times10^{-3}$ M/s | $1.1\times10^{-3}$ | $-1.0\times10^{-3}$ M/s | $5.0\times10^{-4}$ |
| $\text{NO}_2$ (coeff. 4) | $+4.4\times10^{-3}$ M/s | $1.1\times10^{-3}$ | $+2.0\times10^{-3}$ M/s | $5.0\times10^{-4}$ |
| $\text{O}_2$ (coeff. 1) | $+1.1\times10^{-3}$ M/s | $1.1\times10^{-3}$ | $+5.0\times10^{-4}$ M/s | $5.0\times10^{-4}$ |

Reactant concentrations fall, so their $\Delta[\text{X}]$ is negative. A speed should be positive, so reactants get a minus sign when we divide by their coefficient. That is why the first row reads $-\tfrac{1}{2}(-2.2\times10^{-3}) = +1.1\times10^{-3}$.

```mermaid
flowchart LR
  A["N2O5 falls at 2.2e-3 M/s"] -->|"divide by 2"| R(("ONE reaction rate: 1.1e-3 M/s"))
  B["NO2 rises at 4.4e-3 M/s"] -->|"divide by 4"| R
  C["O2 rises at 1.1e-3 M/s"] -->|"divide by 1"| R
```

**Abstract invariant.** For $a\,\text{A} + b\,\text{B} \to c\,\text{C} + d\,\text{D}$ at constant volume:

$$
\text{rate} = -\frac{1}{a}\frac{\Delta[\text{A}]}{\Delta t} = -\frac{1}{b}\frac{\Delta[\text{B}]}{\Delta t} = \frac{1}{c}\frac{\Delta[\text{C}]}{\Delta t} = \frac{1}{d}\frac{\Delta[\text{D}]}{\Delta t}
$$

Dividing by the coefficient is called **coefficient normalization**. It turns three different-looking species speeds into one reaction rate. The units are M/s (mol L⁻¹ s⁻¹).

**Three kinds of rate, one idea.** An *average rate* is a slope between two points on the curve, the straight line through them (a *secant*). An *instantaneous rate* is the slope at a single moment, the straight line that just touches the curve there (a *tangent*). The **initial rate** is the instantaneous rate at $t = 0$, before any product has built up.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 290" role="img" aria-label="N2O5 concentration versus time with a secant and two tangents (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">  
<title>Concentration of N2O5 versus time: secant, tangent, initial tangent (svg_diagram)</title>  
<line x1="60" y1="250" x2="450" y2="250" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="20" x2="60" y2="250" stroke="currentColor" stroke-width="1.5" />  
<g fill="currentColor" text-anchor="middle"><text x="60" y="266">0</text><text x="155" y="266">100</text><text x="250" y="266">200</text><text x="345" y="266">300</text><text x="440" y="266">400</text><text x="250" y="284">time t (s)</text></g>  
<g fill="currentColor" text-anchor="end"><text x="52" y="254">0</text><text x="52" y="144">0.5</text><text x="52" y="34">1.0</text></g>  
<text x="14" y="140" fill="currentColor" transform="rotate(-90 14 140)" text-anchor="middle">[N2O5] (M)</text>  
<line x1="60" y1="30" x2="440" y2="250" stroke="`#9467bd`" stroke-width="2" />  
<line x1="60" y1="49.8" x2="440" y2="184" stroke="`#2ca02c`" stroke-width="2" />  
<line x1="60" y1="30" x2="155" y2="78.4" stroke="`#d62728`" stroke-width="2.5" stroke-dasharray="5 3" />  
<polyline points="60,30 155,78.4 250,115.8 345,146.6 440,168.6" fill="none" stroke="`#1f77b4`" stroke-width="2.5" />  
<g fill="`#1f77b4`"><circle cx="60" cy="30" r="3.5" /><circle cx="155" cy="78.4" r="3.5" /><circle cx="250" cy="115.8" r="3.5" /><circle cx="345" cy="146.6" r="3.5" /><circle cx="440" cy="168.6" r="3.5" /></g>  
<g><line x1="275" y1="44" x2="300" y2="44" stroke="`#1f77b4`" stroke-width="2.5" /><text x="306" y="48" fill="currentColor">measured data</text>  
<line x1="275" y1="62" x2="300" y2="62" stroke="`#d62728`" stroke-width="2.5" stroke-dasharray="5 3" /><text x="306" y="66" fill="currentColor">secant 0–100 s: average</text>  
<line x1="275" y1="80" x2="300" y2="80" stroke="`#2ca02c`" stroke-width="2" /><text x="306" y="84" fill="currentColor">tangent at 200 s: instantaneous</text>  
<line x1="275" y1="98" x2="300" y2="98" stroke="`#9467bd`" stroke-width="2" /><text x="306" y="102" fill="currentColor">tangent at 0 s: initial</text></g>  
</svg>

The curve bends toward flat, so the slope is steepest at $t = 0$ and gets shallower later. That bend is the whole story of the next section.

### Worked → Faded Practice + Misconception Repair

**Worked Example 1: average reaction rate over 100–200 s, from $\text{N}_2\text{O}_5$.**

1. **Find the change.** $\Delta[\text{N}_2\text{O}_5] = 0.61 - 0.78 = -0.17$ M. *Why:* "change" is always final minus initial, so a falling reactant is negative.
2. **Divide by elapsed time.** $\Delta t = 200 - 100 = 100$ s, so $\Delta[\text{N}_2\text{O}_5]/\Delta t = -1.7\times10^{-3}$ M/s. *Why:* rate means change *per* time, which is the slope.
3. **Normalize.** The coefficient is 2, and the species is a reactant, so rate $= -\tfrac{1}{2}(-1.7\times10^{-3}) = 8.5\times10^{-4}$ M/s. *Why:* 2 mol of $\text{N}_2\text{O}_5$ vanish per one "turn" of the reaction as written, so dividing by 2 counts turns of the reaction per liter per second.

**Worked Example 2: instantaneous and initial rates from the tangents in the diagram.**

- *Tangent at 200 s* passes through about (0 s, 0.91 M) and (400 s, 0.30 M). Slope $= (0.30 - 0.91)/400 \approx -1.5\times10^{-3}$ M/s, so rate $\approx 7.6\times10^{-4}$ M/s.
- *Tangent at 0 s* passes through (0 s, 1.00 M) and (400 s, 0.00 M). Slope $= -2.5\times10^{-3}$ M/s, so the **initial rate** is $1.25\times10^{-3}$ M/s.

The initial rate ($1.25\times10^{-3}$) exceeds the 0–100 s average ($1.1\times10^{-3}$) because the average includes part of the slowdown.

> [!question] Faded Step 1  
> Use $\text{NO}_2$ to find the average reaction rate over 200–300 s, then confirm with $\text{N}_2\text{O}_5$ (0.61 → 0.47 M). The numbers should agree. Fill in: $\Delta[\text{NO}_2] = \underline{\;\;}$, raw rate $= \underline{\;\;}$, divided by the coefficient $= \underline{\;\;}$.
>
> > [!check]- Answer & Why  
> > $\Delta[\text{NO}_2] = 1.06 - 0.78 = +0.28$ M, raw rate $= +2.8\times10^{-3}$ M/s, and dividing by 4 gives $7.0\times10^{-4}$ M/s. Check with $\text{N}_2\text{O}_5$: $\Delta = -0.14$ M, raw rate $-1.4\times10^{-3}$ M/s, and $-\tfrac{1}{2}(-1.4\times10^{-3}) = 7.0\times10^{-4}$ M/s. They agree because both species are tied together by the same balanced equation. Products get a plus sign and no extra minus.

> [!question] Faded Step 2  
> Which is faster, the average reaction rate over 0–100 s or over 300–400 s? Answer in terms of the *steepness* of the curve, not just the numbers.
>
> > [!check]- Answer & Why  
> > 0–100 s is faster ($1.1\times10^{-3}$ versus $5.0\times10^{-4}$ M/s). The curve is steeper at the start, so its slope is larger in magnitude. Reactant is plentiful early on and scarcer later, and the measured speed follows that decline. (The next unit explains *why* in terms of particles.)

**Misconception 1: "The rate stays constant from start to finish."** Refuted by the data. The reaction rate fell from $1.1\times10^{-3}$ to $5.0\times10^{-4}$ M/s within 400 s, and the tangent slopes show it dropping smoothly. A constant rate would be a straight line, and this curve bends. Any single rate must therefore name its interval or moment: "average over 0–100 s," "instantaneous at 200 s," or "initial."

**Misconception 2: "All species change equally fast regardless of coefficients."** Refuted by the table. In the same 100 s, $\text{NO}_2$ rose 4.4×10⁻³ M/s while $\text{O}_2$ rose 1.1×10⁻³ M/s, a fourfold difference that exactly matches the coefficients 4 and 1. What *is* equal across species is the *normalized* number, the one reaction rate.

**Boundary conditions.** The one-rate picture holds when:

- **Volume is constant.** Concentration is moles ÷ volume, so if the flask expanded, concentrations would fall even with no reaction. (For gases in a rigid flask, $[\text{X}] = P_{\text{X}}/RT$ from the ideal gas law, so partial pressure can stand in for concentration.)
- **No substance outside the balanced equation piles up.** If a temporary middleman substance builds up appreciably, the species stop tracking the coefficient ratios. A later unit covers such middlemen. Until then, assume none.

**Contrast with thermodynamics.** Speed and spontaneity are separate questions:

| Question | Tool | What it tells you |
| --- | --- | --- |
| Does it go, and where does it end up? | ΔG (thermodynamics) | direction and final balance |
| How quickly does it get there? | rate (kinetics) | speed along the way |

A reaction can have ΔG < 0 and still be so slow that nothing visibly happens. Later in this chapter you will see that **kinetic control** (the fastest path wins) and **thermodynamic control** (the most stable result wins) can give different outcomes.

### Exit Check (Production & Transfer)

> [!question] Exit 1: Causal Explanation  
> A student measures, over the same 100 s in the same flask, $\text{NO}_2$ rising at $4.4\times10^{-3}$ M/s and $\text{O}_2$ rising at $1.1\times10^{-3}$ M/s. They claim, "The numbers disagree, so the reaction has no single rate." Explain what is wrong and state the single number they should report.
>
> > [!check]- Answer & Why  
> > The two numbers describe *species* changing, not the *reaction* progressing. The balanced equation forms 4 mol $\text{NO}_2$ for each 1 mol $\text{O}_2$, so $\text{NO}_2$ concentration must change four times as fast. Dividing each by its coefficient gives $4.4\times10^{-3}/4 = 1.1\times10^{-3}$ and $1.1\times10^{-3}/1 = 1.1\times10^{-3}$. The single reaction rate is $1.1\times10^{-3}$ M/s (average over that interval).

> [!question] Exit 2: Novel Application  
> In a rigid vessel, $\text{N}_2 + 3\,\text{H}_2 \to 2\,\text{NH}_3$. At one instant, $\text{H}_2$ is disappearing at 0.060 M/s. Find (a) the reaction rate, (b) the rate at which $\text{N}_2$ disappears, and (c) the rate at which $\text{NH}_3$ appears.
>
> > [!check]- Answer & Why  
> > (a) Reaction rate $= -\tfrac{1}{3}(-0.060) = 0.020$ M/s. (b) $\text{N}_2$ has coefficient 1, so it disappears at 0.020 M/s. (c) $\text{NH}_3$ has coefficient 2, so it appears at $2 \times 0.020 = 0.040$ M/s. Work from the reaction rate outward: multiply by each coefficient to get a species speed. Reactants disappear and products appear.

> [!question] Exit 3: Boundary and Transfer  
> Diamond turning into graphite has a slightly negative ΔG at room temperature, yet diamonds sit unchanged for ages. A classmate says, "If ΔG < 0, the rate must be large." Use this unit's ideas to correct them. Then say how you would put a number on that rate if you *could* measure it.
>
> > [!check]- Answer & Why  
> > ΔG < 0 says the change is spontaneous in direction and final outcome, and it says nothing about speed. Spontaneity and rate are separate properties, so the rate here is essentially zero on human timescales. To measure it, track the amount of graphite (or remaining diamond) per volume over a long time. Then take the slope of that concentration-versus-time record, an average rate over the interval or the initial rate near $t = 0$. The same rate definition applies however slow the reaction is.

### Retention Anchors

**Core primitives**

- Rate of change of a species $= \Delta[\text{X}]/\Delta t$, the slope of a concentration-versus-time graph. Units: M/s.
- Reaction rate $=$ species rate $\div$ its coefficient, with a minus sign for reactants so the result is positive.
- Average rate $=$ secant slope; instantaneous rate $=$ tangent slope; initial rate $=$ tangent slope at $t = 0$.

**Causal edges**

- Coefficients (mole ratios) fix how fast each species changes *relative to the others*, so dividing by coefficients yields one shared number.
- The concentration–time curve bends toward flat as reactant is used up, so the rate changes with time and is never "the" single speed.
- ΔG controls *direction*, rate controls *speed*, and neither is derived from the other.

**Boundary conditions**

- Requires constant volume (or concentrations corrected for volume change).
- Requires no significant buildup of a substance that is absent from the balanced equation.
- Any quoted rate must name its interval or moment.

**Next Steps:** ch04.it02 (The Collision Model) asks *why* the rate drops as reactants are used up.
