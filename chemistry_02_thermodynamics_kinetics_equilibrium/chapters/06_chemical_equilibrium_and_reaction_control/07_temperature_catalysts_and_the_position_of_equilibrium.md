## Temperature, Catalysts, and the Position of Equilibrium

### Advance Organizer

**Where you are.** You can already tell which way a mixture will run by comparing the reaction quotient $Q$ with the equilibrium constant $K$. You also know that free energy and $K$ are tied together by $\Delta G^\circ = -RT\ln K$. This unit asks what the two big "dials" of industrial chemistry, **temperature** and **catalyst**, do to rate and to final composition.

**Quick refreshers**

- *Disturbing equilibrium (ch06.it05):* adding or removing a species, or changing the volume, moves $Q$ away from $K$, and the reaction runs until $Q = K$ again. In every one of those cases $K$ itself stayed fixed.
- *Free energy meets equilibrium (ch06.it06):* $\Delta G^\circ = -RT\ln K$, so the standard free energy change fixes $K$.
- *Catalysis (ch05.it06):* a catalyst offers an alternative pathway with a lower activation energy, and it is regenerated unchanged.
- *Slopes and straight-line plots (ch00.it07):* for $y = mx + b$, the slope $m$ is the change in $y$ per change in $x$, and replotting data can turn a curve into a line.

**The problem this unit solves.** An ammonia plant wants more product per hour. Heating makes things faster, and a catalyst makes things faster, but does either one give *more ammonia at the end*? Keeping two questions apart is the whole skill:

| Question | Quantity that answers it |
| --- | --- |
| **How fast** does the mixture get there? | rate constants $k$ (activation energy) |
| **How far** does it go before it stops? | the equilibrium constant $K$ (free energy) |

**Three ideas to learn.**

1. Temperature is the one disturbance that changes $K$ itself, and the sign of $\Delta H^\circ$ sets the direction.
2. A van 't Hoff plot ($\ln K$ against $1/T$) is a straight line whose slope reveals $\Delta H^\circ$.
3. A catalyst speeds the approach to equilibrium without changing $K$.

**Test case.** $\mathrm{N_2(g) + 3\,H_2(g) \rightleftharpoons 2\,NH_3(g)}$ with $\Delta H^\circ = -92.2$ kJ and $\Delta S^\circ = -198$ J/K, per mole of reaction as written. The signs make sense: heat is released, and 4 mol of gas become 2 mol, so disorder falls.

> [!question] Entry Prediction  
> An ammonia reactor at 400 K (about 127 °C) is reaching its final composition too slowly. Two fixes are proposed: **(1)** heat it to 700 K, or **(2)** add a solid iron catalyst.
>
> Commit to answers before reading on:  
> **(a)** Does each fix make the mixture reach its final composition sooner, later, or at the same time?  
> **(b)** Once the mixture stops changing, does each fix leave more NH₃, less NH₃, or the same amount?

> [!check]- Answer & Why  
> **(a)** Both fixes make it arrive sooner. Heating raises the fraction of molecules above the activation energy, and a catalyst lowers the barrier itself.
>
> **(b)** Heating leaves **less** NH₃, because the reaction is exothermic and heating pushes equilibrium toward the endothermic (reverse) direction. The catalyst leaves the **same** amount, because it speeds both directions equally and never changes where the balance sits.
>
> If you predicted "more NH₃ when heated, because it's faster," you have found the exact trap this unit takes apart.

### Concrete-to-Abstract Model

#### Step 1 (Concrete): what actually happens to $K$

Here are the values for ammonia, computed from the $\Delta H^\circ$ and $\Delta S^\circ$ above (a model, assuming both stay constant):

| $T$ (K) | $1/T$ (×10⁻³ K⁻¹) | $\ln K$ | $K$ |
| --- | --- | --- | --- |
| 400 | 2.500 | +3.91 | 50 |
| 500 | 2.000 | −1.64 | 0.19 |
| 600 | 1.667 | −5.34 | 4.8 × 10⁻³ |
| 700 | 1.429 | −7.98 | 3.4 × 10⁻⁴ |

Heating from 400 K to 700 K shrinks $K$ by a factor of roughly 150,000. Products are strongly favored when cool and strongly disfavored when hot.

#### Step 2 (Representational): replot as a line

Plot $\ln K$ on the vertical axis and $1/T$ on the horizontal axis. The four points fall on one straight line.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 320" width="100%" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>van 't Hoff plot: ln K versus 1/T for ammonia synthesis (svg_diagram)</title>  
<rect x="70" y="30" width="420" height="230" fill="none" stroke="currentColor" stroke-opacity="0.4" />  
<line x1="70" y1="116.25" x2="490" y2="116.25" stroke="currentColor" stroke-opacity="0.5" stroke-dasharray="4 3" />  
<text x="74" y="111" font-size="11">ln K = 0 (K = 1)</text>  
<line x1="319" y1="116.25" x2="319" y2="260" stroke="currentColor" stroke-opacity="0.5" stroke-dasharray="4 3" />  
<text x="324" y="238" font-size="11">crossover</text>  
<text x="324" y="252" font-size="11">T ≈ 466 K</text>  
<line x1="83" y1="259" x2="461" y2="30" stroke="`#1f6feb`" stroke-width="2" />  
<circle cx="130" cy="231" r="5" fill="`#d1242f`" />  
<circle cx="192.6" cy="193" r="5" fill="`#d1242f`" />  
<circle cx="280" cy="139.8" r="5" fill="`#d1242f`" />  
<circle cx="411.3" cy="60" r="5" fill="`#d1242f`" />  
<text x="138" y="235">700 K</text>  
<text x="200" y="197">600 K</text>  
<text x="288" y="144">500 K</text>  
<text x="419" y="64">400 K</text>  
<text x="80" y="52">slope = −ΔH°/R ≈ +11,090 K</text>  
<text x="80" y="68" font-size="11">(positive because ΔH° is negative)</text>  
<line x1="148.75" y1="260" x2="148.75" y2="265" stroke="currentColor" />  
<line x1="280" y1="260" x2="280" y2="265" stroke="currentColor" />  
<line x1="411.25" y1="260" x2="411.25" y2="265" stroke="currentColor" />  
<text x="148.75" y="278" text-anchor="middle">1.5</text>  
<text x="280" y="278" text-anchor="middle">2.0</text>  
<text x="411.25" y="278" text-anchor="middle">2.5</text>  
<text x="148.75" y="292" text-anchor="middle" font-size="11">(667 K)</text>  
<text x="280" y="292" text-anchor="middle" font-size="11">(500 K)</text>  
<text x="411.25" y="292" text-anchor="middle" font-size="11">(400 K)</text>  
<text x="280" y="312" text-anchor="middle">1/T (×10⁻³ K⁻¹): hotter ← → colder</text>  
<text x="64" y="264" text-anchor="end">−10</text>  
<text x="64" y="192" text-anchor="end">−5</text>  
<text x="64" y="120" text-anchor="end">0</text>  
<text x="64" y="48" text-anchor="end">5</text>  
<text x="18" y="145" transform="rotate(-90 18 145)" text-anchor="middle">ln K</text>  
</svg>

#### Step 3 (Abstract): why the line is straight, and what its slope means

Start from two facts you already own:

$$
\Delta G^\circ = -RT\ln K \qquad\text{and}\qquad \Delta G^\circ = \Delta H^\circ - T\Delta S^\circ
$$

Set them equal and divide both sides by $-RT$:

$$
\ln K = -\frac{\Delta H^\circ}{R}\cdot\frac{1}{T} + \frac{\Delta S^\circ}{R}
$$

This is $y = mx + b$ with $y = \ln K$ and $x = 1/T$. The **slope** is $-\Delta H^\circ/R$ and the **intercept** is $\Delta S^\circ/R$. This is the **van 't Hoff plot**.

**The invariant.** The sign of $\Delta H^\circ$ sets the direction in which $K$ moves with temperature:

- $\Delta H^\circ < 0$ (exothermic): the slope is positive, so as $T$ rises ($1/T$ falls), $\ln K$ falls. Heating *lowers* $K$.
- $\Delta H^\circ > 0$ (endothermic): the slope is negative, so heating *raises* $K$.

**Spiral link (ch03.it02).** The line crosses $K = 1$ ($\Delta G^\circ = 0$) at the crossover temperature $T = \Delta H^\circ/\Delta S^\circ = (-92{,}200)/(-198) \approx 466$ K. This is the "both negative" sign case you met earlier: spontaneous only when cool enough that $-T\Delta S^\circ$ doesn't win.

**An entropy view of the same fact.** An exothermic reaction dumps $|\Delta H|$ of heat into the surroundings, raising their entropy by $|\Delta H|/T$ (from $\Delta S_{surr} = -\Delta H_{sys}/T$). That payoff is *larger when $T$ is low*, so cold conditions let it outweigh the system's own entropy loss.

#### Step 4 (Mechanism): heat helps both directions, but not equally

**Spiral link (ch05.it02).** By the Arrhenius equation, raising $T$ increases both $k_f$ (forward) and $k_r$ (reverse). But the two directions climb different barriers. For an exothermic reaction the reverse direction is the uphill one: $E_{a,r} \approx E_{a,f} + |\Delta H|$. A higher barrier means a steeper gain from heat, so $k_r$ grows *faster* than $k_f$.

Since $K = k_f/k_r$ for an elementary reaction, $K$ falls. The mechanism and the van 't Hoff slope agree, because $E_{a,f} - E_{a,r} \approx \Delta H$.

A catalyst changes the picture differently. It lowers *both* barriers by the same amount, so both rate constants grow by the same factor and their ratio does not move.

```mermaid
flowchart TD
  subgraph HEAT["Heating an exothermic reaction"]
    T["Raise T"] --> F["kf rises"]
    T --> R["kr rises MORE: reverse barrier is higher"]
    F --> S["Both directions faster: equilibrium reached sooner"]
    R --> S
    R --> K["K = kf / kr falls: less product at equilibrium"]
  end
  subgraph CAT["Adding a catalyst"]
    C["Lower both barriers by the same amount"] --> F2["kf rises by factor X"]
    C --> R2["kr rises by the same factor X"]
    F2 --> S2["Equilibrium reached sooner"]
    R2 --> S2
    F2 --> K2["K = kf / kr unchanged: same product at equilibrium"]
    R2 --> K2
  end
```

#### Step 5: the plant's dilemma

Heating from 400 K to 700 K multiplies the forward rate constant by roughly 4 × 10⁵ (using an illustrative $E_a$ = 100 kJ/mol), while $K$ shrinks by about 1.5 × 10⁵. Speed and yield pull in opposite directions.

Industry's compromise, in round numbers, is about 400–500 °C with an iron-based catalyst. High pressure (150–300 bar) recovers yield, since 4 mol of gas become 2 (the volume effect from ch06.it05). Unreacted gas is recycled back into the reactor.

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: find $K$ at one temperature

**Task:** find $K$ for ammonia synthesis at 500 K from $\Delta H^\circ = -92.2$ kJ and $\Delta S^\circ = -198$ J/K.

1. **Match units.** $R = 8.314$ J/(mol·K) uses joules, so convert: $\Delta H^\circ = -92{,}200$ J. *Why: mixing kJ with J is the most common error and is off by a factor of 1000.*
2. **Enthalpy term.** $-\Delta H^\circ/(RT) = 92{,}200/(8.314 \times 500) = +22.18$. *Why: the negative $\Delta H^\circ$ flips to a positive contribution to $\ln K$, favoring products.*
3. **Entropy term.** $\Delta S^\circ/R = -198/8.314 = -23.82$. *Why: the entropy loss works against products.*
4. **Add.** $\ln K = 22.18 - 23.82 = -1.64$.
5. **Exponentiate.** $K = e^{-1.64} \approx 0.19$.

*Check:* 500 K is above the 466 K crossover, so $K < 1$. ✓

#### Worked Example B: move $K$ from one temperature to another

**Task:** given $K(500\ \text{K}) = 0.19$, find $K(600\ \text{K})$, then say what happens to a mixture heated from 500 K to 600 K.

1. **Write the line at both temperatures and subtract.** The intercept $\Delta S^\circ/R$ cancels, leaving

   $$
   \ln\frac{K_2}{K_1} = -\frac{\Delta H^\circ}{R}\left(\frac{1}{T_2} - \frac{1}{T_1}\right)
   $$

   *Why: this lets you skip $\Delta S^\circ$ entirely when you already know one $K$.*
2. **Plug in.** $-\Delta H^\circ/R = +92{,}200/8.314 = 11{,}090$ K, and $1/600 - 1/500 = -3.333\times10^{-4}$ K⁻¹. So $\ln(K_2/K_1) = 11{,}090 \times (-3.333\times10^{-4}) = -3.70$.
3. **Exponentiate.** $K_2/K_1 = e^{-3.70} = 0.025$, so $K_2 = 0.19 \times 0.025 = 4.8\times10^{-3}$. This matches the table.
4. **Interpret with $Q$ versus $K$.** A mixture settled at 500 K has $Q = K = 0.19$. Heat it to 600 K and the composition has not changed yet, so $Q$ is still 0.19, but $K$ is now $4.8\times10^{-3}$. Now $Q > K$, so the reaction runs in reverse and NH₃ decomposes until $Q$ falls to the new $K$.

*Contrast with last unit:* concentration changes moved $Q$ while $K$ held still. Here temperature moves $K$ while $Q$ momentarily holds still.

> [!question] Faded Step: you finish it  
> Using $K(600\ \text{K}) = 4.8\times10^{-3}$ and the same $\Delta H^\circ$, find $K(700\ \text{K})$. Then state, using $Q$ versus $K$, what a mixture equilibrated at 600 K does when heated to 700 K.

> [!check]- Answer & Why  
> $1/700 - 1/600 = -2.381\times10^{-4}$ K⁻¹, so $\ln(K_2/K_1) = 11{,}090 \times (-2.381\times10^{-4}) = -2.64$.
>
> $K_2/K_1 = e^{-2.64} = 0.0714$, so $K(700\ \text{K}) = 4.8\times10^{-3} \times 0.0714 \approx 3.4\times10^{-4}$.
>
> **Why the direction:** the mixture still has $Q = 4.8\times10^{-3}$, which is now greater than $K = 3.4\times10^{-4}$. The reverse reaction runs, so ammonia decomposes into N₂ and H₂. Higher $T$ keeps pushing an exothermic equilibrium toward the endothermic direction.

#### Misconception repair

**Misconception 1: "Heating raises yield because it raises rate."**

*Refutation:* rate decides how soon the mixture stops changing. $K$ decides where it stops. Heating from 400 K to 700 K speeds the forward reaction by roughly 10⁵-fold, yet it leaves vastly less ammonia at the end, because $K$ fell by a similar factor. The half-truth in the idea: if a mixture is so slow it never gets near equilibrium, heating really does produce more product *per hour*, but it does so by paying the yield penalty. For an endothermic reaction, heating helps both speed and yield.

**Misconception 2: "A catalyst shifts equilibrium toward products."**

*Refutation:* a catalyst lowers the forward and reverse barriers by the same amount. Illustration, assuming equal pre-exponential factors: a 60 kJ/mol drop at 700 K multiplies *both* rate constants by $e^{60000/(8.314\times700)} \approx 3\times10^{4}$, so $k_f/k_r$ does not change. The deeper reason does not depend on that assumption: $K$ is fixed by $\Delta G^\circ$, a state function that depends only on starting and ending substances, not on the route between them. A catalyzed vessel and an uncatalyzed vessel, started from either reactants or products, end at identical composition.

*Why it feels true:* in a flowing reactor, a catalyst does raise output per hour, but only because the gas gets closer to its fixed equilibrium composition in the time it spends in the bed.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In two or three sentences, and without looking back, explain why adding a catalyst lets an ammonia reactor reach equilibrium sooner but leaves the equilibrium composition unchanged. Use $k_f$, $k_r$, and $K$ in your answer.

> [!check]- Answer & Why  
> A catalyst opens a pathway with lower activation energy in *both* directions by the same amount, so $k_f$ and $k_r$ each increase by the same factor and the system closes in on equilibrium sooner. Because $K = k_f/k_r$, multiplying top and bottom by the same factor leaves $K$ unchanged, and the composition at which forward and reverse rates are equal stays put. This matches the state-function argument: $\Delta G^\circ$ depends only on the initial and final substances, not the route.

> [!question] Exit Check 2: Novel application  
> The reaction $\mathrm{N_2O_4(g) \rightleftharpoons 2\,NO_2(g)}$ (colorless to brown) has $\Delta H^\circ = +57.2$ kJ and $K \approx 0.15$ at 298 K.
>
> **(a)** Predict whether the mixture gets browner or paler when heated, and whether $K$ rises or falls. Explain via the van 't Hoff slope and via the barriers.  
> **(b)** Estimate $K$ at 350 K.  
> **(c)** A vendor claims their catalyst "will make the mixture browner at the same temperature." Evaluate the claim.

> [!check]- Answer & Why  
> **(a)** $\Delta H^\circ > 0$, so the slope $-\Delta H^\circ/R$ is negative: $K$ **rises** with $T$, and the mixture gets **browner**. Mechanistically, the forward direction is the uphill one, with the higher barrier, so $k_f$ gains more from heat than $k_r$ and $k_f/k_r$ grows.
>
> **(b)** $-\Delta H^\circ/R = -57{,}200/8.314 = -6{,}880$ K, and $1/350 - 1/298 = -4.99\times10^{-4}$ K⁻¹. So $\ln(K_2/K_1) = (-6{,}880)(-4.99\times10^{-4}) = +3.43$, giving $K_2/K_1 = 31$ and $K(350\ \text{K}) \approx 0.15 \times 31 \approx 4.6$. A rise in $K$ agrees with part (a).
>
> **(c)** False as stated. A catalyst leaves $K$ unchanged at fixed $T$, so the final color at equilibrium is the same. It could only reach that color sooner.

### Retention Anchors

**Core primitives**

- $\ln K = -\dfrac{\Delta H^\circ}{R}\cdot\dfrac{1}{T} + \dfrac{\Delta S^\circ}{R}$, a straight line in $\ln K$ versus $1/T$, with slope $-\Delta H^\circ/R$.
- Two-point form: $\ln(K_2/K_1) = -\dfrac{\Delta H^\circ}{R}\left(\dfrac{1}{T_2} - \dfrac{1}{T_1}\right)$. Use joules with $R = 8.314$.
- Rate answers "how fast" (rate constants); $K$ answers "how far" (free energy).

**Causal edges**

- Exothermic: heating lowers $K$. Endothermic: heating raises $K$. Heating always favors the endothermic direction.
- Heating raises both $k_f$ and $k_r$, but raises the one with the higher barrier more, so $K = k_f/k_r$ shifts.
- Temperature moves $K$ while $Q$ momentarily holds, whereas concentration or volume changes move $Q$ while $K$ holds.
- A catalyst lowers both barriers equally, so the rate constants scale together, $K$ is unchanged, and equilibrium is reached sooner.

**Boundary conditions**

- A *straight* van 't Hoff line assumes $\Delta H^\circ$ and $\Delta S^\circ$ stay constant over the range. Over wide ranges the line curves slightly.
- The numbers here are model values for ideal gases at standard conditions. At 150–300 bar, real-gas behavior shifts the numbers, but the *direction* of each effect stands.
- A catalyst cannot change the equilibrium yield. When a system can form more than one product, though, how fast each route runs matters, and the next unit (ch06.it08) picks up there.

**Spiral links:** ch03.it02 (crossover $T = \Delta H/\Delta S$ is where $K = 1$), ch05.it02 (Arrhenius sets how each $k$ responds to $T$), ch05.it06 (catalysis lowers barriers without altering start or end states).
