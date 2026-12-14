## Free Energy Meets Equilibrium

### Advance Organizer

**Where this sits.** In Chapter 3 you built Gibbs free energy $G = H - TS$ and a direction test: a change is spontaneous when $\Delta G < 0$. In this chapter you built a second direction test: compare the reaction quotient $Q$ (a ratio of products to reactants, measured *right now*) with the equilibrium constant $K$ (the same ratio once nothing changes any more). This unit shows that the two tests are one idea written two ways.

**Quick refreshers (one line each):**

- **$\Delta G^\circ$ (ch03.it03):** the free-energy change when every species sits at its *standard state* (gases at 1 bar, solutes at 1 M). It is a fixed reference value for a reaction at a stated temperature, not a description of a live mixture.
- **$Q$ versus $K$ (ch06.it03):** if $Q < K$ the reaction runs forward, if $Q > K$ it runs backward, and if $Q = K$ nothing changes on average.
- **Logarithms (ch00.it06):** $\ln$ undoes $e^{\ (\ )}$, so $\ln K = y$ means $K = e^{y}$. Also, $\ln(a/b) = \ln a - \ln b$, and $\ln$ of a number below 1 is negative.

**The problem this unit solves.** Two questions seem to compete:

1. $\Delta G^\circ$ is positive. Does that mean the reaction does not go?
2. A mixture is at equilibrium. Is its $\Delta G$ zero or not?

**Three ideas introduced here:**

1. $\Delta G = \Delta G^\circ + RT\ln Q$, which gives the free-energy change for the mixture actually in the flask.
2. $\Delta G^\circ = -RT\ln K$, which converts between the reference value and the equilibrium constant.
3. Equilibrium is the *lowest point* of $G$ along the path from reactants to products.

Here $R = 8.314\ \text{J/(mol·K)}$ and $T$ is in kelvin. All numbers below use $T = 298\ \text{K}$, so $RT = 2477.6\ \text{J/mol} \approx 2.48\ \text{kJ/mol}$.

> [!question] Entry Prediction  
> The gas-phase reaction $\text{N}_2\text{O}_4(g) \rightleftharpoons 2\,\text{NO}_2(g)$ has $\Delta G^\circ = +4.8\ \text{kJ/mol}$ at 298 K. (From formation tables: $2(51.3) - 97.8 = +4.8$, with table values rounded.)
>
> You fill a flask with *only* N₂O₄ at 1 bar total pressure and hold it at 298 K. Predict:  
> (a) Does any NO₂ form at all?  
> (b) If yes, roughly what fraction of the N₂O₄ ends up converted: about 0%, about 20%, about 50%, or about 100%?
>
> Commit to your answers before opening the key.

> [!check]- Answer & Why  
> (a) Yes. (b) About 20% (the exact value computed below is about 19%).
>
> A positive $\Delta G^\circ$ only says that *if every gas were at 1 bar*, the reaction would run backward. Your flask starts with zero NO₂, which is nowhere near that reference mixture, so the sign of $\Delta G^\circ$ does not decide the direction here. The mixture sets the direction, and a mixture with almost no product is pushed hard toward making some. The reaction stops making NO₂ at a small but definitely nonzero amount.

### Concrete-to-Abstract Model

#### Step 1 — Concrete: walk the reaction one slice at a time

Put N₂O₄ in a cylinder with a piston that holds total pressure at 1 bar, at 298 K. Let $x$ be the moles of N₂O₄ that have converted. The flask holds $1 - x$ mol N₂O₄ and $2x$ mol NO₂, so the total is $1 + x$ mol. Each partial pressure is that gas's mole fraction times 1 bar.

Each gas carries its own free energy per mole. For an ideal gas it is its standard value plus a correction that grows with its pressure: $G_i = G_i^\circ + RT\ln(P_i/1\ \text{bar})$. A thinly spread gas has higher multiplicity (more ways to arrange itself), hence more entropy, hence lower $G$ through $G = H - TS$.

Adding up the mixture's total $G$ at several values of $x$ (relative to pure N₂O₄ $= 0$) gives:

| $x$ (mol converted) | $P_{\text{N}_2\text{O}_4}$ (bar) | $P_{\text{NO}_2}$ (bar) | $Q$ | $G$ of mixture (kJ) | $\Delta G$ at this mixture (kJ/mol) |
| --- | --- | --- | --- | --- | --- |
| 0 | 1.000 | 0 | 0 | 0 | $-\infty$ |
| 0.05 | 0.905 | 0.095 | 0.010 | −0.58 | −6.6 |
| 0.10 | 0.818 | 0.182 | 0.040 | −0.81 | −3.2 |
| **0.19** | **0.686** | **0.314** | **0.144** | **−0.94 (lowest)** | **0.0** |
| 0.30 | 0.538 | 0.462 | 0.396 | −0.78 | +2.5 |
| 0.50 | 0.333 | 0.667 | 1.33 | +0.03 | +5.5 |
| 1.00 | 0 | 2 bar-equiv. (pure NO₂) | ∞ | +4.80 | $+\infty$ |

Read the pattern before reading on. $G$ falls, bottoms out near $x = 0.19$, then climbs. The last column changes sign exactly at the bottom. At the end where everything is NO₂, $G$ sits $4.8$ kJ above the start, which is the $\Delta G^\circ$ you were given.

#### Step 2 — Representational: the free-energy valley

(svg_diagram) *The curve below plots the table: free energy of the mixture against progress of the reaction.*

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 340" role="img" aria-label="(svg_diagram) Free energy of an N2O4/NO2 mixture versus reaction progress, with a minimum at equilibrium" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>(svg_diagram) Gibbs free energy of an N2O4/NO2 mixture versus reaction progress</title>  
<line x1="70" y1="300" x2="610" y2="300" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="20" x2="70" y2="300" stroke="currentColor" stroke-width="1.5" />  
<text x="340" y="332" text-anchor="middle" fill="currentColor">progress x (mol N₂O₄ converted to 2 NO₂)</text>  
<text x="18" y="160" fill="currentColor" transform="rotate(-90 18 160)" text-anchor="middle">G of mixture (kJ), pure N₂O₄ = 0</text>  
<line x1="70" y1="240" x2="590" y2="240" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" />  
<text x="76" y="232" fill="currentColor">start: pure N₂O₄ (G = 0)</text>  
<polyline points="70,240 80,253 96,263 122,272 167,277 226,271 278,258 330,239 395,207 460,167 538,106 590,48" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linejoin="round" />  
<circle cx="167" cy="277" r="5" fill="currentColor" />  
<line x1="167" y1="277" x2="167" y2="300" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" />  
<text x="167" y="316" text-anchor="middle" fill="currentColor">0.19</text>  
<text x="70" y="316" text-anchor="middle" fill="currentColor">0</text>  
<text x="590" y="316" text-anchor="middle" fill="currentColor">1</text>  
<text x="190" y="296" fill="currentColor">equilibrium: slope = 0, Q = K</text>  
<text x="86" y="178" fill="currentColor">left of bottom:</text>  
<text x="86" y="194" fill="currentColor">slope &lt; 0, ΔG &lt; 0</text>  
<text x="86" y="210" fill="currentColor">Q &lt; K → goes forward</text>  
<text x="330" y="150" fill="currentColor">right of bottom:</text>  
<text x="330" y="166" fill="currentColor">slope &gt; 0, ΔG &gt; 0</text>  
<text x="330" y="182" fill="currentColor">Q &gt; K → goes backward</text>  
<line x1="600" y1="240" x2="600" y2="48" stroke="currentColor" stroke-width="1.5" />  
<text x="604" y="150" fill="currentColor">ΔG° =</text>  
<text x="604" y="166" fill="currentColor">+4.8 kJ</text>  
</svg>

**What the picture encodes.** The *slope* of this curve at any composition is $\Delta G$ for that composition. (Slope is change in $y$ per change in $x$.) Check it against the table: from $x = 0.05$ to $0.10$, $G$ rises from $-0.58$ to $-0.81$... that is a drop of $0.23$ over $0.05$, a slope of about $-4.6$ kJ/mol. A direct calculation at the midpoint $x = 0.075$ (where $Q = 0.0226$) gives $\Delta G = -4.6$ kJ/mol, so the two agree.

The picture resembles a ball rolling to the bottom of a valley, with one caution. A ball settles because friction removes its energy. A reacting mixture settles because the likeliest macrostate dominates at large numbers, so $\Delta G < 0$ means the total entropy of system plus surroundings is rising, and at the bottom it is as high as it can get. You will not find a "force" pulling the mixture down.

#### Step 3 — Abstract: the three relations

**Relation 1: the live mixture.**

$$
\Delta G = \Delta G^\circ + RT\ln Q
$$

$\Delta G^\circ$ is the free-energy change at the reference mixture ($Q = 1$, all gases at 1 bar, since $\ln 1 = 0$). The $RT\ln Q$ term corrects that reference value for how crowded or sparse the real species are.

**Relation 2: the bottom of the valley.** At equilibrium the slope is zero, so $\Delta G = 0$ and $Q = K$:

$$
0 = \Delta G^\circ + RT\ln K \quad\Longrightarrow\quad \Delta G^\circ = -RT\ln K
$$

**Relation 3: merging them.** Substituting Relation 2 into Relation 1:

$$
\Delta G = RT\ln\frac{Q}{K}
$$

Now the two direction tests are visibly the same test. $Q < K$ makes $\ln(Q/K)$ negative, so $\Delta G < 0$ and the reaction goes forward. $Q > K$ makes $\Delta G > 0$ and the reaction goes backward. $Q = K$ makes $\Delta G = 0$.

**Invariant to remember:** $\Delta G^\circ$ never changes for a given reaction at a given temperature, while $\Delta G$ changes every moment as composition changes. $\Delta G^\circ$ fixes $K$, and $K$ is where $\Delta G$ crosses zero.

#### A conversion table (298 K only)

Since $RT\ln 10 = 5.705$ kJ/mol, every $5.7$ kJ/mol of $\Delta G^\circ$ moves $K$ by a factor of 10.

| $\Delta G^\circ$ (kJ/mol) | $K = e^{-\Delta G^\circ/RT}$ | What it means |
| --- | --- | --- |
| −20.0 | $3.2\times10^{3}$ | strongly product-favored |
| −5.7 | 10 | product-favored |
| 0 | 1 | balanced |
| +4.8 | 0.144 | mostly reactant; the N₂O₄ case |
| +11.4 | $1.0\times10^{-2}$ | small product fraction |
| +20.0 | $3.1\times10^{-4}$ | very little product, but not zero |

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: ΔG for a real mixture

**Problem.** In the N₂O₄/NO₂ cylinder at 298 K, the partial pressures are $P_{\text{N}_2\text{O}_4} = 0.90$ bar and $P_{\text{NO}_2} = 0.10$ bar. Find $\Delta G$ and the direction.

**Step 1: Build $Q$.** Use products over reactants, each raised to its coefficient, with pressures in bar: $Q = \dfrac{(0.10)^2}{0.90} = 0.0111$.  
*Why:* the coefficient 2 on NO₂ becomes a square, exactly as in $K$.

**Step 2: Take the log.** $\ln(0.0111) = -4.50$.  
*Why:* $Q$ is far below 1, so its log is a sizable negative number.

**Step 3: Scale by $RT$.** $RT\ln Q = (2477.6\ \text{J/mol})(-4.50) = -11{,}150\ \text{J/mol} = -11.15\ \text{kJ/mol}$.  
*Why:* keep J and kJ straight. $\Delta G^\circ$ is in kJ, so convert before adding.

**Step 4: Add the reference value.** $\Delta G = +4.8 + (-11.15) = -6.3\ \text{kJ/mol}$.

**Step 5: Cross-check with $Q$ versus $K$.** $Q = 0.0111 < K = 0.144$, so forward, which agrees with $\Delta G < 0$. Relation 3 confirms it: $RT\ln(Q/K) = 2477.6\times\ln(0.0770) = -6.35$ kJ/mol.

**Conclusion.** A reaction with a *positive* $\Delta G^\circ$ has a *negative* $\Delta G$ here, so it runs forward.

#### Faded Example 1: your turn for one mixture

Same reaction, same temperature, new mixture: $P_{\text{N}_2\text{O}_4} = 0.60$ bar and $P_{\text{NO}_2} = 0.40$ bar.

**Step 1.** $Q = \dfrac{(0.40)^2}{0.60} = \underline{\quad}$  
**Step 2.** $\ln Q = \underline{\quad}$  
**Step 3.** $RT\ln Q = \underline{\quad}$ kJ/mol  
**Step 4.** $\Delta G = \underline{\quad}$ kJ/mol  
**Step 5.** Direction, and a check against $K = 0.144$: $\underline{\quad}$

> [!question] Faded Step  
> Fill in all five blanks, then say which way this mixture reacts and why.

> [!check]- Answer & Why  
> Step 1: $Q = 0.16/0.60 = 0.267$. Step 2: $\ln Q = -1.32$. Step 3: $(2.4776)(-1.32) = -3.3$ kJ/mol. Step 4: $\Delta G = 4.8 - 3.3 = +1.5$ kJ/mol. Step 5: $\Delta G > 0$, so it runs *backward*, making N₂O₄. The check agrees: $Q = 0.267 > K = 0.144$.
>
> *Why this matters:* this mixture has more NO₂ than the equilibrium mixture, so converting NO₂ back toward N₂O₄ moves it down the valley.

#### Worked Example 2: from K to ΔG°

**Problem.** A hypothetical reaction $\text{A}(g) \rightleftharpoons \text{B}(g)$ has $K = 50$ at 298 K. Find $\Delta G^\circ$ and the equilibrium makeup.

**Step 1.** $\Delta G^\circ = -RT\ln K = -(2477.6)(\ln 50) = -(2477.6)(3.912) = -9{,}690\ \text{J/mol} \approx -9.7\ \text{kJ/mol}$.  
*Why:* $K > 1$ means $\ln K > 0$, so the leading minus sign makes $\Delta G^\circ$ negative. A large $K$ and a negative $\Delta G^\circ$ always go together.

**Step 2.** Equal moles of gas on both sides, so $K = P_B/P_A = 50$ and the fraction of B is $50/51 \approx 98\%$.

#### Faded Example 2: your turn

A hypothetical reaction $\text{C}(g) \rightleftharpoons \text{D}(g)$ has $K = 2.0\times10^{-3}$ at 298 K. Find $\Delta G^\circ$, state its sign, and find the equilibrium percentage of D.

> [!question] Faded Step  
> Compute $\Delta G^\circ = -RT\ln K$ in kJ/mol, then the fraction of D at equilibrium.

> [!check]- Answer & Why  
> $\ln(2.0\times10^{-3}) = -6.21$, so $\Delta G^\circ = -(2477.6)(-6.21) = +15{,}400\ \text{J/mol} = +15.4$ kJ/mol. The sign is positive because $K < 1$. Since the moles of gas are equal, $P_D/P_C = 0.0020$, and the D fraction is $0.0020/1.0020 \approx 0.20\%$.
>
> *Why:* the double negative is the point. A tiny $K$ gives a large negative $\ln K$, and the extra minus sign flips it to a positive $\Delta G^\circ$.

#### Misconception Repair

**Misconception 1: "$\Delta G^\circ = 0$ at equilibrium."**  
This is wrong because it confuses two different quantities. Look at the N₂O₄ table: $\Delta G^\circ$ is $+4.8$ kJ/mol in every row, including the equilibrium row, because it is a property of the reaction and temperature, not of the mixture. What reaches zero at equilibrium is $\Delta G$ (the slope), where $Q = K$. $\Delta G^\circ$ is zero only in the special case $K = 1$.

**Misconception 2: "A positive $\Delta G^\circ$ means no product forms."**  
This is wrong because $\Delta G^\circ$ sets *how far* the valley bottom sits from the reactants, not whether it sits at the reactants. Here $\Delta G^\circ = +4.8$ kJ/mol, and the bottom is at $x = 0.19$, so about 19% of the N₂O₄ converts, and a flask with $\Delta G^\circ = +15.4$ still holds 0.2% product. Whenever $K > 0$, the bottom of the valley is *not* at pure reactants, because starting with zero product makes $\ln Q$ hugely negative.

#### Where this model stops

- **Snapshot, not a movie.** $\Delta G$ describes the composition at one instant. It gives the direction and the endpoint but not the time course.
- **Direction, not speed.** A negative $\Delta G$ says nothing about how fast the mixture slides down. Speed depends on the activation-energy barrier from earlier chapters. The two questions are separate, and later in this chapter you will compare how they combine. For now, treat "which way and how far" and "how fast" as independent.
- **Ideal approximations.** The formulas treat gases as ideal and solutes as dilute, using pressures in bar and concentrations in molarity in place of true activities. At high pressure or high concentration they drift off.
- **One temperature.** Every $\Delta G^\circ$, $K$, and $RT$ here belongs to 298 K, and each conversion in this unit assumes that stated temperature.
- **Per reaction as written.** Doubling the equation doubles $\Delta G^\circ$ and squares $K$.

### Exit Check (Production & Transfer)

> [!question] Exit Item 1: Causal explanation  
> In your own words, explain why a reaction with $\Delta G^\circ > 0$ still starts forming product from pure reactant, and why it stops at an *interior* composition rather than running all the way to products or staying at pure reactant.

> [!check]- Answer & Why  
> With no product present, $Q$ is zero, so $\ln Q \to -\infty$ and $\Delta G = \Delta G^\circ + RT\ln Q$ is strongly negative regardless of how large $\Delta G^\circ$ is. The mixture slides downhill by making product. As product builds, $Q$ rises and $RT\ln Q$ climbs until it cancels $\Delta G^\circ$, giving $\Delta G = 0$ at $Q = K$.
>
> That point is the bottom of the free-energy valley. Past it, making more product raises $G$, so the net drift reverses. Thinly spreading a species lowers $G$ (more multiplicity), and that sparse-species effect is what drags the minimum away from the pure end.

> [!question] Exit Item 2: Novel application  
> A hypothetical gas reaction $\text{X}(g) \rightleftharpoons \text{Y}(g)$ has $\Delta G^\circ = +11.4$ kJ/mol at 298 K.  
> (a) Find $K$.  
> (b) At equilibrium, what percentage of the gas is Y?  
> (c) A mixture has $Q = 1.0\times10^{-4}$. Find $\Delta G$ and the direction.

> [!check]- Answer & Why  
> (a) $K = e^{-11400/2477.6} = e^{-4.60} \approx 1.0\times10^{-2}$. (The conversion table gives the same result: $11.4/5.705 = 2$, so $K = 10^{-2}$.)
>
> (b) With equal gas moles, $P_Y/P_X = 0.010$, so Y is $0.010/1.010 \approx 1\%$. Positive $\Delta G^\circ$ gives a small but nonzero product fraction.
>
> (c) $\Delta G = RT\ln(Q/K) = 2.4776\times\ln(10^{-4}/10^{-2}) = 2.4776\times(-4.605) = -11.4$ kJ/mol. It is negative, so the mixture goes *forward*. This agrees with $Q = 10^{-4} < K = 10^{-2}$.

> [!question] Exit Item 3: Negative ΔG° but a backward reaction  
> For $\text{A}(g) \rightleftharpoons \text{B}(g)$ with $K = 50$ ($\Delta G^\circ = -9.7$ kJ/mol), a mixture has $P_B/P_A = 200$. Find $\Delta G$ and the direction. Then explain why a negative $\Delta G^\circ$ does not guarantee forward motion.

> [!check]- Answer & Why  
> $Q = 200$, so $\Delta G = RT\ln(Q/K) = 2.4776\times\ln(200/50) = 2.4776\times1.386 = +3.4$ kJ/mol. This is positive, so the reaction runs *backward* (B converts to A).
>
> A negative $\Delta G^\circ$ only describes the reference mixture $Q = 1$. This mixture holds far more B than the equilibrium ratio, so it sits on the far side of the valley bottom and must roll back.

> [!question] Exit Item 4: Boundary check  
> A student computes $\Delta G < 0$ for a reaction in a closed flask, yet sees no change after a week. Does that contradict the equation $\Delta G = RT\ln(Q/K)$? What does the equation leave out?

> [!check]- Answer & Why  
> No contradiction. $\Delta G < 0$ says that the mixture *can* lower its free energy and in which direction. It says nothing about the barrier (activation energy) the molecules must climb to get started, which controls the time. A large barrier can make a downhill reaction too slow to observe. The equation predicts direction and endpoint only.

### Retention Anchors

**Core primitives**

- $\Delta G = \Delta G^\circ + RT\ln Q$ (the live mixture).
- $\Delta G^\circ = -RT\ln K$, so $K = e^{-\Delta G^\circ/RT}$ (reference value to constant).
- $\Delta G = RT\ln(Q/K)$ (the two direction tests are the same test).
- At 298 K, every $5.7$ kJ/mol of $\Delta G^\circ$ is a factor of 10 in $K$.

**Causal edges**

- Little product present → $\ln Q$ very negative → $\Delta G$ negative → reaction makes product.
- Product builds → $Q$ rises → $RT\ln Q$ rises → $\Delta G$ rises toward 0.
- $\Delta G$ is the slope of $G$ versus progress, so the bottom of the valley is where $\Delta G = 0$ and $Q = K$.
- $\Delta G < 0$ means total entropy rises, so the equilibrium mixture is where total entropy is highest.

**Misconceptions to avoid**

- $\Delta G^\circ$ is fixed, and it is $\Delta G$ (not $\Delta G^\circ$) that is zero at equilibrium.
- A positive $\Delta G^\circ$ means a small $K$, not zero product.

**Boundary conditions**

- $\Delta G$ is an instantaneous description of the composition and says nothing about speed.
- The formulas assume ideal gases and dilute solutions, at the stated temperature (298 K here).
- Next, in ch06.it07, you will examine what happens to the equilibrium position when conditions other than composition change.
