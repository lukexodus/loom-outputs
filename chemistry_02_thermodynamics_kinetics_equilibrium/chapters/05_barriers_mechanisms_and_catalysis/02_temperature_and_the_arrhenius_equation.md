## Temperature and the Arrhenius Equation

### Advance Organizer

**Where you are.** This is Chapter 5, unit 30 of 57. Last unit you read **activation energy** ($E_a$) off an energy profile as the height of the hill reactants must climb. Earlier you measured a **rate constant** $k$ and wrote rate laws such as $\text{rate} = k[A]^m[B]^n$.

**The gap.** So far $k$ has been "a number measured at one temperature." But milk spoils faster in a warm kitchen than in a fridge. This unit asks two questions: *how does $k$ depend on temperature, and can a set of measured $k$ values reveal $E_a$?*

**One-sentence refreshers**

- **Activation energy (ch05.it01):** the minimum energy a colliding pair must carry to reach the top of the barrier.
- **Rate laws (ch04.it03):** $k$ is the experimentally determined number that sets how fast a reaction goes at fixed concentrations.
- **Exponentials and logs (ch00.it06):** $\ln$ undoes $e^x$, so $\ln(e^x) = x$, and $\ln(ab) = \ln a + \ln b$.
- **Slopes and straight lines (ch00.it07):** if you replot data as $y = mx + b$, the slope $m$ is rise over run.
- **Counting arrangements (ch00.it08):** a likelihood is a fraction of equally likely outcomes, and independent choices multiply.

**Three new ideas**

1. The fraction of molecules with energy above $E_a$.
2. The Arrhenius equation, $k = A\,e^{-E_a/RT}$.
3. A plot of $\ln k$ against $1/T$ is a straight line with slope $-E_a/R$.

**Two ground rules.** $T$ is always in kelvin, so 300 °C is not 300 K. $E_a$ is in J/mol and $R = 8.314\ \text{J/(mol·K)}$, so $E_a/RT$ has no units.

> [!question] Entry Prediction  
> A reaction has $E_a = 50\ \text{kJ/mol}$. You warm it from 300 K to 310 K, a rise of only 3% on the kelvin scale. About how much does $k$ grow? Commit to one before reading on.
>
> - (a) about 1.03× (it tracks the 3% temperature rise)
> - (b) about 1.1×
> - (c) about 2×
> - (d) about 100×

> [!check]- Answer & Why  
> **(c), about 1.9×.** Collisions per second rise by under 2% when molecules move slightly faster. But reacting needs a pair carrying at least $E_a$, and the share of molecules that energetic nearly doubles. You will compute both numbers below. The lesson is that a small change in temperature can produce a large change in rate.

### Concrete-to-Abstract Model

#### Step 1: A concrete case, one hill and a crowd

Take a reaction with $E_a = 50.0\ \text{kJ/mol}$ at 300 K (27 °C, a cool room).

A colliding pair climbs the hill by converting its motion energy into stored potential energy (conservation of energy). A pair with less than $E_a$ of motion energy stops short and rolls back, so only pairs carrying at least $E_a$ can react.

To judge how rare that is, we need an energy ruler for the temperature. Temperature tracks the average motion energy per particle (ch00.it04), and the natural ruler is

$$
RT = (8.314)(300) = 2494\ \text{J/mol} \approx 2.49\ \text{kJ/mol}.
$$

The hill is $50.0 / 2.494 = 20.05$ rulers tall. Reaching it is rare because of the statistics of sharing energy. Total energy is shared among an enormous number of molecules. If one pair grabs 20 rulers, everyone else shares what is left, and there are far fewer ways to do that than when energy is spread evenly. Each extra ruler a pair demands cuts the number of ways by the same factor, about $1/e$. That repeated factor is an exponential. The standard result (Boltzmann's statistical treatment, used here rather than derived) is

$$
\text{fraction of molecules with energy} \ge E_a \;\approx\; e^{-E_a/RT}.
$$

Strictly this is the fraction of colliding pairs, but "molecules" is the usual shorthand. For our case, $e^{-20.05} \approx 2.0\times10^{-9}$, about 2 in a billion.

#### Step 2: Representation, what warming does to the crowd

|  | 300 K | 310 K | Change |
| --- | --- | --- | --- |
| $RT$ (kJ/mol) | 2.494 | 2.577 | +3.3% |
| Hill height $E_a/RT$ (rulers) | 20.05 | 19.40 | −3.2% |
| Fraction with energy $\ge E_a$ | $1.97\times10^{-9}$ | $3.76\times10^{-9}$ | **×1.91** |
| Relative collisions per second | 1.000 | 1.017 | ×1.017 |

The collision row uses a gas rule of thumb. Kinetic energy is proportional to $T$ and $KE = \tfrac12 mv^2$, so average speed, and therefore collision rate, grows roughly as $\sqrt{T}$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" role="img" aria-label="Energy distribution of molecules at a lower and a higher temperature with the activation energy marked (svg_diagram)" style="max-width:640px;width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Energy distribution at two temperatures, with the tail above Ea shaded (svg_diagram)</title>  
<line x1="60" y1="260" x2="610" y2="260" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="260" x2="60" y2="30" stroke="currentColor" stroke-width="1.5" />  
<text x="335" y="295" text-anchor="middle" fill="currentColor">Energy of a molecule (more →)</text>  
<text x="18" y="145" text-anchor="middle" fill="currentColor" transform="rotate(-90 18 145)">Fraction of molecules</text>  
<path d="M330,208 C380,240 470,254 600,259 L600,260 L330,260 Z" fill="`#c05621`" fill-opacity="0.55" />  
<path d="M330,257 C400,259 500,259.5 600,260 L600,260 L330,260 Z" fill="`#2b6cb0`" fill-opacity="0.85" />  
<path d="M60,260 C85,150 105,70 135,70 C170,70 215,190 262,235 C290,248 320,256 330,257 C400,259 500,259.5 600,260" fill="none" stroke="`#2b6cb0`" stroke-width="2.5" />  
<path d="M60,260 C95,215 140,120 195,120 C250,120 300,185 330,208 C380,240 470,254 600,259" fill="none" stroke="`#c05621`" stroke-width="2.5" />  
<line x1="330" y1="48" x2="330" y2="260" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 4" />  
<text x="330" y="40" text-anchor="middle" fill="currentColor">Ea (energy needed to react)</text>  
<line x1="400" y1="62" x2="430" y2="62" stroke="`#2b6cb0`" stroke-width="2.5" />  
<text x="438" y="66" fill="currentColor">Lower temperature</text>  
<line x1="400" y1="84" x2="430" y2="84" stroke="`#c05621`" stroke-width="2.5" />  
<text x="438" y="88" fill="currentColor">Higher temperature</text>  
<text x="345" y="150" fill="currentColor">Shaded tails: molecules with</text>  
<text x="345" y="167" fill="currentColor">energy ≥ Ea (able to react)</text>  
<line x1="430" y1="178" x2="430" y2="244" stroke="currentColor" stroke-width="1.2" marker-end="url(#ea-arrow)" />  
</svg>

*Schematic, not to scale. Warming shifts the whole distribution right and fattens its tail. The dashed line for $E_a$ does not move.*

#### Step 3: Abstract, the Arrhenius equation

Reaction speed needs two things: a collision, and enough energy in it (plus the right orientation, from the collision model in ch04.it02). Multiply the two factors:

$$
k = A\,e^{-E_a/RT}
$$

- $e^{-E_a/RT}$ is the fraction of collisions with enough energy, a number between 0 and 1.
- $A$, the **frequency factor**, is the $k$ you would get if every collision had enough energy. It bundles collision frequency and orientation requirements, and it has the same units as $k$ (s⁻¹ for first order, L mol⁻¹ s⁻¹ for second).
- As $T$ grows, the exponent shrinks toward 0, the exponential approaches 1, and $k$ approaches its ceiling $A$.

This model treats $A$ and $E_a$ as constants. The $\sqrt{T}$ drift in collisions is real but tiny next to the exponential, so we fold it into $A$.

#### Step 4: Turn the curve into a straight line

Take $\ln$ of both sides. The log rules (products add, $\ln e^x = x$) give

$$
\ln k = \ln A - \frac{E_a}{R}\cdot\frac{1}{T}
$$

Compare with $y = mx + b$:

| $y$ | $x$ | slope $m$ | intercept $b$ |
| --- | --- | --- | --- |
| $\ln k$ | $1/T$ | $-E_a/R$ | $\ln A$ |

A steeper line means a larger $E_a$, so a reaction more sensitive to temperature.

Subtracting the equation at $T_1$ from the one at $T_2$ cancels $\ln A$:

$$
\ln\frac{k_2}{k_1} = \frac{E_a}{R}\left(\frac{1}{T_1} - \frac{1}{T_2}\right)
$$

Knowing $E_a$ and one $k$ therefore lets you predict $k$ at any other temperature. Check the sign: if $T_2 > T_1$ then $1/T_1 > 1/T_2$, so $k_2 > k_1$.

#### Step 5: Two questions, two quantities (kinetic versus thermodynamic control)

|  | Question it answers | Quantity | Where it sits on the energy profile | Effect of heating |
| --- | --- | --- | --- | --- |
| **Thermodynamic** | Is the change favorable, and how far downhill? | $\Delta G = \Delta H - T\Delta S$ | Gap between start and finish levels | Can stay or flip sign, depending on the signs of $\Delta H$ and $\Delta S$ |
| **Kinetic** | How fast does it go? | $k = A e^{-E_a/RT}$ | Height of the hill in between | Always faster when $E_a > 0$ |

These are independent. Paper in air has a strongly negative $\Delta G$ for burning, yet it sits for decades until a flame supplies the energy. Diamond turning into graphite has $\Delta G^\circ \approx -2.9\ \text{kJ/mol}$ at room conditions, yet no change is measurable, because the barrier is enormous. Spontaneous does not mean fast.

A reactant can also have two routes to two products. Suppose a fast product has $E_a = 50\ \text{kJ/mol}$ and $\Delta G = -20\ \text{kJ/mol}$, and a stable product has $E_a = 80\ \text{kJ/mol}$ and $\Delta G = -60\ \text{kJ/mol}$. Assume equal $A$ and that each product stays once formed.

- **Kinetic control:** the lower barrier decides the outcome. At 300 K the fast route is $e^{30000/(8.314\cdot300)} \approx 1.7\times10^{5}$ times quicker.
- **Thermodynamic control:** the lowest-$G$ product wins. This needs one more ingredient, a way for formed products to be undone and re-formed. That is a later topic, so in this unit products stay put.

At 600 K the fast route's lead shrinks to about $4\times10^{2}$ but does not vanish. The higher barrier is more temperature-sensitive, which is the steeper line in Step 4.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: from four measurements to $E_a$, $A$, and a prediction

A first-order decomposition has these measured rate constants. Find $E_a$ and $A$, then predict $k$ at 310 K.

| $T$ (K) | $k$ (s⁻¹) | $1/T$ (K⁻¹) | $\ln k$ |
| --- | --- | --- | --- |
| 300 | 0.0118 | $3.333\times10^{-3}$ | −4.440 |
| 320 | 0.0873 | $3.125\times10^{-3}$ | −2.438 |
| 340 | 0.512 | $2.941\times10^{-3}$ | −0.669 |
| 360 | 2.47 | $2.778\times10^{-3}$ | +0.904 |

**Step 1: Convert to plotting variables.** The columns $1/T$ and $\ln k$ above are the conversion. *Why:* the Arrhenius equation is a straight line only in these variables, and slopes are easy to read from straight lines.

**Step 2: Plot and check straightness.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 310" role="img" aria-label="Arrhenius plot of ln k versus 1/T for four temperatures with a slope triangle (svg_diagram)" style="max-width:620px;width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Arrhenius plot: ln k versus 1/T for four measurements, with slope triangle (svg_diagram)</title>  
<line x1="70" y1="240" x2="560" y2="240" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="240" x2="70" y2="20" stroke="currentColor" stroke-width="1.5" />  
<line x1="139" y1="240" x2="139" y2="245" stroke="currentColor" /><text x="139" y="259" text-anchor="middle" fill="currentColor">2.8</text>  
<line x1="276" y1="240" x2="276" y2="245" stroke="currentColor" /><text x="276" y="259" text-anchor="middle" fill="currentColor">3.0</text>  
<line x1="413" y1="240" x2="413" y2="245" stroke="currentColor" /><text x="413" y="259" text-anchor="middle" fill="currentColor">3.2</text>  
<line x1="550" y1="240" x2="550" y2="245" stroke="currentColor" /><text x="550" y="259" text-anchor="middle" fill="currentColor">3.4</text>  
<line x1="65" y1="205" x2="70" y2="205" stroke="currentColor" /><text x="60" y="209" text-anchor="end" fill="currentColor">−4</text>  
<line x1="65" y1="135" x2="70" y2="135" stroke="currentColor" /><text x="60" y="139" text-anchor="end" fill="currentColor">−2</text>  
<line x1="65" y1="65" x2="70" y2="65" stroke="currentColor" /><text x="60" y="69" text-anchor="end" fill="currentColor">0</text>  
<text x="315" y="284" text-anchor="middle" fill="currentColor">1/T (×10⁻³ K⁻¹): ← hotter colder →</text>  
<text x="16" y="130" text-anchor="middle" fill="currentColor" transform="rotate(-90 16 130)">ln k</text>  
<line x1="124" y1="33" x2="504" y2="33" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" />  
<line x1="504" y1="33" x2="504" y2="220" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" />  
<line x1="110" y1="27" x2="530" y2="233" stroke="currentColor" stroke-width="1.5" />  
<circle cx="504" cy="220" r="5" fill="`#2b6cb0`" /><text x="514" y="238" fill="currentColor">300 K</text>  
<circle cx="361" cy="150" r="5" fill="`#2b6cb0`" /><text x="371" y="144" fill="currentColor">320 K</text>  
<circle cx="235" cy="88" r="5" fill="`#2b6cb0`" /><text x="245" y="80" fill="currentColor">340 K</text>  
<circle cx="124" cy="33" r="5" fill="`#2b6cb0`" /><text x="78" y="56" fill="currentColor">360 K</text>  
<text x="314" y="52" text-anchor="middle" fill="currentColor">run: 1/T grows by 5.56×10⁻⁴ K⁻¹</text>  
<text x="512" y="120" fill="currentColor">rise: ln k</text>  
<text x="512" y="137" fill="currentColor">falls by 5.34</text>  
<text x="90" y="170" fill="currentColor">slope = rise / run</text>  
<text x="90" y="188" fill="currentColor">≈ −9.62×10³ K</text>  
<text x="90" y="206" fill="currentColor">= −Ea / R</text>  
</svg>

The slopes between neighboring points are $-9.61\times10^3$, $-9.62\times10^3$ and $-9.63\times10^3$ K, all within 0.2% of each other. *Why:* a straight line is evidence that one $E_a$ and one $A$ describe the whole range. A bend would be a warning.

**Step 3: Slope using the end points.** Going from 360 K to 300 K, the run is $3.333\times10^{-3} - 2.778\times10^{-3} = +5.56\times10^{-4}\ \text{K}^{-1}$ and the rise is $-4.440 - 0.904 = -5.344$.

$$
\text{slope} = \frac{-5.344}{5.56\times10^{-4}\ \text{K}^{-1}} = -9.62\times10^{3}\ \text{K}
$$

*Why the end points:* a longer baseline makes rounding error in the readings matter less.

**Step 4: Convert slope to $E_a$.** Since slope $= -E_a/R$,

$$
E_a = (9.62\times10^{3}\ \text{K})\left(8.314\ \tfrac{\text{J}}{\text{mol·K}}\right) = 8.00\times10^{4}\ \text{J/mol} = 80.0\ \text{kJ/mol}.
$$

*Why units work:* K cancels, leaving J/mol, which is the unit the hill height on an energy profile uses.

**Step 5: Intercept gives $A$.** From the 300 K row, $\ln A = \ln k + \dfrac{E_a}{R}\cdot\dfrac1T = -4.440 + (9.62\times10^{3})(3.333\times10^{-3}) = 27.6$, so $A \approx 1\times10^{12}\ \text{s}^{-1}$. *Why s⁻¹:* $A$ shares the units of $k$, and this reaction is first order.

**Step 6: Predict $k$ at 310 K.**

$$
\ln\frac{k_{310}}{k_{300}} = (9.62\times10^{3})\left(\frac1{300} - \frac1{310}\right) = (9.62\times10^{3})(1.075\times10^{-4}) = 1.034
$$

$$
k_{310} = 0.0118 \times e^{1.034} = 0.0118 \times 2.81 \approx 0.033\ \text{s}^{-1}
$$

*Reasonableness:* a 10 K rise gives ×2.8 here, bigger than the ×1.9 we found for $E_a = 50$. A larger $E_a$ means a bigger response to heating. Because 310 K lies inside the measured 300–360 K range, this is interpolation, which is safe. Extrapolating far outside the range assumes $E_a$ never changes.

#### Faded Example

A different reaction has $k_1 = 2.0\times10^{-4}\ \text{s}^{-1}$ at 300 K and $k_2 = 1.6\times10^{-3}\ \text{s}^{-1}$ at 320 K. Steps 1 and 2 are done for you.

- **Step 1 (ratio):** $\ln(k_2/k_1) = \ln 8 = 2.079$.
- **Step 2 (temperature term):** $\dfrac1{300} - \dfrac1{320} = 2.083\times10^{-4}\ \text{K}^{-1}$.

> [!question] Faded step  
> **Step 3:** Use $\ln(k_2/k_1) = \dfrac{E_a}{R}\left(\dfrac1{T_1} - \dfrac1{T_2}\right)$ to solve for $E_a$ in kJ/mol. Then say whether this reaction is more or less temperature-sensitive than the worked example's 80.0 kJ/mol.

> [!check]- Answer & Why  
> $\dfrac{E_a}{R} = \dfrac{2.079}{2.083\times10^{-4}\ \text{K}^{-1}} = 9.98\times10^{3}\ \text{K}$, so $E_a = (9.98\times10^{3})(8.314) = 8.30\times10^{4}\ \text{J/mol} = \mathbf{83.0\ \text{kJ/mol}}$. This is slightly larger than 80.0, so the reaction is slightly more sensitive. Check against the data: the worked example's $k$ rose ×7.4 from 300 K to 320 K, and this one rose ×8. A bigger $E_a$ means a steeper Arrhenius line, so a bigger jump in $k$ for the same warming.

#### Misconception Repair

**Claim 1: "Heating speeds reactions mainly because molecules collide more often."**

Why it feels right: hotter molecules move faster, so they must hit each other more. That is true, but the size is the problem. From 300 K to 310 K collisions rise about 1.7%, while the share of molecules above $E_a$ rises 91%. If collisions were the main cause, doubling the rate would need collisions to double, which takes $\sqrt{T}$ up by ×2, or $T$ from 300 K to about 1200 K. A reaction with $E_a = 50\ \text{kJ/mol}$ roughly doubles with only 10 K. **Repair:** the collision effect is real but small (it lives in $A$). The energy tail, $e^{-E_a/RT}$, does almost all of the work.

**Claim 2: "Raising the temperature lowers the activation energy."**

Why it feels right: the reaction behaves as if the hill got lower. **Repair:** the hill is set by the molecules' bonds and arrangement (ch05.it01), not by how hot the sample is. What changed in the table was the ruler. $RT$ grew from 2.494 to 2.577 kJ/mol, so $E_a/RT$ shrank from 20.05 to 19.40 while $E_a$ stayed 50.0. The data agree: four temperatures fell on one straight line with one slope, $-E_a/R$. If $E_a$ dropped as the sample warmed, the line would curve.

**Boundary:** the model assumes constant $A$ and $E_a$. It breaks when the reaction happens in a different way at different temperatures, because then no single $E_a$ exists and the plot bends. It also strains over very wide temperature ranges, and when something besides the reaction changes with temperature, such as a reactant boiling off. The next unit looks at how a reaction can happen in several stages.

### Exit Check (Production & Transfer)

> [!question] Q1: Causal explanation  
> In two or three sentences, explain why warming a reaction by 10 K can roughly double $k$ even though molecules collide only about 2% more often. Do not use the word "faster" without saying what it means.

> [!check]- Answer & Why  
> A strong answer includes three links. (1) A reaction needs a collision carrying at least $E_a$. (2) The share of molecules with that much energy is $e^{-E_a/RT}$, an exponential in $1/T$, so a small rise in $T$ shrinks $E_a/RT$ slightly and nearly doubles the exponential. (3) The collision rate rises only about 1.7% and $E_a$ itself stays fixed. Answers that say "collisions" or "lower barrier" are repeating Claims 1 and 2.

> [!question] Q2: Unaided calculation  
> A first-order reaction has $k = 4.0\times10^{-3}\ \text{s}^{-1}$ at 298 K and $E_a = 60.0\ \text{kJ/mol}$. Predict $k$ at 318 K.

> [!check]- Answer & Why  
> $\ln\dfrac{k_2}{k_1} = \dfrac{60000}{8.314}\left(\dfrac1{298} - \dfrac1{318}\right) = (7217)(2.11\times10^{-4}) = 1.523$, so $k_2/k_1 = e^{1.523} = 4.59$ and $k_2 = (4.0\times10^{-3})(4.59) \approx \mathbf{1.8\times10^{-2}\ \text{s}^{-1}}$. Sanity check: roughly ×2 per 10 K for 20 K gives about ×4. Common errors are using °C instead of K, or putting $E_a$ in kJ without converting to J, which would make the exponent 1000 times too small.

> [!question] Q3: Transfer (kinetic versus thermodynamic)  
> A reactant R (first order in each route, same $A$) can form P1 ($E_a = 55\ \text{kJ/mol}$, $\Delta G = -10\ \text{kJ/mol}$) or P2 ($E_a = 80\ \text{kJ/mol}$, $\Delta G = -45\ \text{kJ/mol}$). Products stay once formed.  
> (a) Which forms faster at 300 K, and by roughly what factor? (b) Which is lower in Gibbs energy? (c) Which type of control operates here? (d) What happens to the product ratio at 600 K? (e) On an Arrhenius plot, which route has the steeper line?

> [!check]- Answer & Why  
> (a) P1, by $e^{25000/(8.314\cdot300)} \approx 2.3\times10^{4}$, because its barrier is 25 kJ/mol lower. (b) P2 is lower, since $-45 < -10$. (c) Kinetic control: the faster route sets the product ratio, and P2's greater stability never gets a chance to matter because nothing is undone. (d) The ratio falls to $e^{25000/(8.314\cdot600)} \approx 1.5\times10^{2}$. P1 still dominates, but P2's share rises from about 0.004% to about 0.7%. Heating does not make the more stable product win, because the higher barrier gains only some ground. (e) P2: its slope is $-80000/8.314 = -9.62\times10^{3}$ K against $-6.62\times10^{3}$ K for P1, which also explains why it gains on P1 when heated.

### Retention Anchors

**Core primitives**

- $e^{-E_a/RT}$ is the fraction of molecules (really colliding pairs) with energy $\ge E_a$. It is always between 0 and 1.
- $k = A\,e^{-E_a/RT}$, where $A$ is the ceiling $k$ would have if every collision had enough energy.
- $\ln k = \ln A - (E_a/R)(1/T)$, a straight line with slope $-E_a/R$ and intercept $\ln A$.
- $\ln(k_2/k_1) = (E_a/R)(1/T_1 - 1/T_2)$, with $T$ in K and $E_a$ in J/mol.

**Causal edges**

- Higher $T$ → bigger $RT$ → smaller $E_a/RT$ → larger tail above $E_a$ → larger $k$.
- Larger $E_a$ → steeper Arrhenius line → larger response of $k$ to the same warming.
- $\Delta G$ sets how favorable a change is. $E_a$ sets how fast it goes. Neither predicts the other.
- With two routes and products that stay, the lower barrier wins at ordinary temperatures (kinetic control). Heating narrows its lead without erasing it.

**Boundary conditions**

- Constant $A$ and $E_a$: the plot bends if the reaction proceeds differently at different temperatures.
- Extrapolating far beyond the measured range is unsafe. Interpolation is far safer.
- This unit treats only how fast reactions go. How products that can be undone settle out comes later.

**Spiral links:** energy, temperature and heat at the particle scale (ch00.it04) gives the ruler $RT$. Slopes and straight-line plots (ch00.it07) turn an exponential into a line. The collision model (ch04.it02) supplies the pieces that $A$ and $e^{-E_a/RT}$ multiply.

**Next:** ch05.it03 examines how a reaction can be built from smaller stages, which is where a single $E_a$ can stop describing the whole process.
