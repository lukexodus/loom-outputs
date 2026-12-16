## Thermal Motion, Activation Barriers, and Reaction Rate

### Advance Organizer

Almost everything in this course is a reaction or a molecular movement happening at some speed: a sugar molecule being broken down, an ion crossing a membrane, an enzyme converting one molecule into another. Cells depend on very different speeds. Some processes finish in microseconds, while others would take longer than the age of the universe if left alone.

This unit answers one question: **what sets how fast a single reaction step goes, and which knobs change it?** The answer has three parts, each tied to something you can sketch or calculate:

1. Molecules have a *spread* of energies, not one energy.
2. A reaction step has a *barrier* that a molecule must climb, and the barrier is separate from the net energy released or absorbed.
3. Speed depends exponentially on the barrier height, which makes it extremely sensitive to the barrier, and only linearly on concentration.

From here on, a perturbation (a drug, a temperature change, a missing helper protein) will be read as one of these three knobs.

**Prerequisite refreshers.** A covalent bond is a shared electron pair, and pulling bonded atoms apart costs energy (Chemistry 01). A logarithm counts how many tens separate two numbers, so equal steps on a log scale are equal ratios (ch00.it01). Rate is change per unit time, and curves can saturate (ch00.it02).

**What this unit does not cover.** Whether a reaction goes forward at all is a different question, taken up in ch00.it04. Here we only ask about speed.

> [!question] Entry Prediction  
> Two reactions run at 25 °C with the same concentrations.
>
> - **Reaction P** releases a lot of energy overall (300 kJ/mol) but has a barrier of 100 kJ/mol.
> - **Reaction Q** releases only a little energy (20 kJ/mol) and has a barrier of 50 kJ/mol.
>
> (A *kJ/mol* is kilojoules of energy per mole of molecules; moles are from Chemistry 01.) Which reaction is faster, and by roughly how many powers of ten? Commit to a guess before reading on.
>
> > [!check]- Answer & Why  
> > **Q is faster, by roughly $10^{9}$** (about $6\times10^{8}$). Speed is set by barrier height, not by how much energy is released overall. Q's barrier is 50 kJ/mol lower, and at 25 °C each 5.7 kJ/mol of barrier is a factor of ten, so $50/5.7 \approx 8.8$ powers of ten. If you picked P because it "releases more energy", that is exactly the intuition this unit repairs.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete

Sugar in a bowl, sitting in air, can burn. Hold a flame to it and it caramelizes and burns, releasing a great deal of heat. Yet the bowl can sit on a shelf for decades and nothing happens. Your cells break down the same sugar at body temperature, quietly and fast enough to keep you alive.

The energy released overall is the same in all three situations. The *speed* differs by an astronomical factor. So the total energy released cannot be what sets the speed.

Picture a ball resting in a small dip on a hillside. Below it the slope drops steeply, which is a big payoff, but between the dip and the slope is a ridge. How far the ball ultimately drops and how long it waits are two separate facts. The waiting time depends on the ridge height.

For molecules, the ridge exists because bonds must be partly broken before new bonds form. At the top of the ridge the atoms are in a strained, in-between arrangement (chemists call it the *transition state*). That strain costs energy.

#### Stage 2: Representational

(svg_diagram) Below, the energy of the reacting molecules is plotted against *reaction progress*, which runs from reactants through the strained peak to products. The two labeled vertical arrows are different quantities.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 310" width="100%" style="max-width:600px;color:inherit" role="img" aria-label="Energy versus reaction progress, with barrier height and net energy change shown as separate arrows">  
<title>(svg_diagram) Energy versus reaction progress: barrier height and net energy change are separate quantities</title>  
<line x1="50" y1="20" x2="50" y2="270" stroke="currentColor" stroke-width="1.5" />  
<line x1="50" y1="270" x2="560" y2="270" stroke="currentColor" stroke-width="1.5" />  
<text x="14" y="150" transform="rotate(-90 14 150)" text-anchor="middle" font-size="13" fill="currentColor" font-family="sans-serif">Energy of the molecules</text>  
<text x="300" y="296" text-anchor="middle" font-size="13" fill="currentColor" font-family="sans-serif">Reaction progress (bonds partly break, then new bonds form)</text>  
<path d="M70,170 L150,170 C200,170 215,60 265,60 C315,60 330,220 380,220 L460,220" fill="none" stroke="currentColor" stroke-width="2.5" />  
<line x1="100" y1="60" x2="265" y2="60" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
<line x1="350" y1="170" x2="440" y2="170" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
<line x1="100" y1="168" x2="100" y2="62" stroke="currentColor" stroke-width="1.5" marker-start="url(#arr1)" marker-end="url(#arr1)" />  
<text x="108" y="118" font-size="13" fill="currentColor" font-family="sans-serif">Barrier Eₐ</text>  
<line x1="430" y1="172" x2="430" y2="218" stroke="currentColor" stroke-width="1.5" marker-start="url(#arr1)" marker-end="url(#arr1)" />  
<text x="440" y="192" font-size="13" fill="currentColor" font-family="sans-serif">Net energy change</text>  
<text x="440" y="208" font-size="13" fill="currentColor" font-family="sans-serif">(here: released)</text>  
<text x="110" y="192" text-anchor="middle" font-size="13" fill="currentColor" font-family="sans-serif">Reactants</text>  
<text x="420" y="242" text-anchor="middle" font-size="13" fill="currentColor" font-family="sans-serif">Products</text>  
<text x="265" y="44" text-anchor="middle" font-size="13" fill="currentColor" font-family="sans-serif">Peak (strained transition state)</text>  
</svg>

The **barrier height** ($E_a$, the *activation energy*) is measured from the reactants *up* to the peak. The **net energy change** is measured from reactants to products. A reaction can have a huge net release and a huge barrier (sugar in air), or a small net release and a tiny barrier. The two are independent.

#### Stage 3: Abstract. Temperature and the spread of energies

In a liquid or gas, molecules are constantly jostling and colliding, trading motion energy (*kinetic energy*) with each other. Temperature measures the **average** kinetic energy, but individual molecules differ widely, and a few carry far more than average.

At 25 °C (298 K; *kelvin* is temperature counted from absolute zero), the typical thermal energy scale is about 2.5 kJ/mol. A barrier of 50 kJ/mol is about twenty times that. A molecule can only get over it if collisions happen to concentrate a large share of energy in it, and that is rare. The fraction of molecules with at least energy $E$ falls by a factor of ten for every additional 5.7 kJ/mol (at 25 °C):

| Energy needed $E$ (kJ/mol) | Fraction of molecules with at least $E$ (25 °C) |
| --- | --- |
| 0 | $1$ |
| 5.7 | $10^{-1}$ |
| 28.5 | $10^{-5}$ |
| 57 | $10^{-10}$ |
| 100 | $\approx 10^{-17.5}$ |

This is a log scale, so equal steps of 5.7 kJ/mol give equal ratios, the same idea as ch00.it01. In general:

$$
\text{fraction clearing the barrier} = 10^{-E_a/(2.303\,RT)} = e^{-E_a/RT}
$$

Here $R = 8.314\ \text{J/(mol·K)}$ and $T$ is the temperature in kelvin. The 2.303 is $\ln 10$ (ln and log₁₀ differ only by base). At 25 °C, $2.303\,RT \approx 5.7$ kJ/mol, which is the number you will use throughout. This exponential form is a result of the statistics of energy-sharing collisions. We use it as a rule rather than derive it.

Putting the pieces together, for a step in which two molecules must meet:

$$
\text{rate} \;\propto\; \underbrace{[\text{A}][\text{B}]}_{\text{encounters per second}} \times \underbrace{10^{-E_a/(5.7\ \text{kJ/mol})}}_{\text{fraction that clear the barrier (25 °C)}}
$$

#### Worked Example 1: how much does a barrier throttle the rate?

*Problem:* A step has $E_a = 57$ kJ/mol at 25 °C. What fraction of encounters have enough energy?

1. **Convert the barrier to "how many 5.7s".** $57 / 5.7 = 10$. *Why:* each 5.7 kJ/mol costs one factor of ten, so we need to count the factors.
2. **Apply the rule.** Fraction $= 10^{-10}$. *Why:* ten factors of ten fewer molecules than if there were no barrier.
3. **Interpret.** Only 1 encounter in ten billion succeeds. *Why this matters:* molecules in a liquid collide about $10^{12}$–$10^{13}$ times per second each, so even this tiny fraction still gives a usable rate.

#### Worked Example 2: why warming by 10 °C roughly doubles the rate

*Problem:* A step has $E_a = 50$ kJ/mol. Compare 25 °C (298 K) with 35 °C (308 K).

1. **Find the energy-per-decade at each temperature.** $2.303 \times 8.314 \times 298 \approx 5.71$ kJ/mol; at 308 K, $\approx 5.90$ kJ/mol. *Why:* a warmer system has a wider energy spread, so each factor of ten spans a larger energy range.
2. **Compute exponents.** $50/5.71 = 8.76$ and $50/5.90 = 8.48$. *Why:* this is the number of powers of ten of "rarity".
3. **Take the ratio.** $10^{8.76-8.48} = 10^{0.28} \approx 1.9$. *Why:* subtracting exponents divides the two fractions.
4. **Compare with the average.** The average kinetic energy rose by only $308/298 \approx 1.034$, which is 3.4%.

A 3.4% rise in average energy produced roughly a 90% rise in rate. The next section explains why.

The plot below shows this on a semi-log axis (the fraction on a log scale, so each line is straight).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 350" width="100%" style="max-width:580px;color:inherit" role="img" aria-label="Semi-log plot of fraction of molecules with at least energy E at 25 and 35 degrees Celsius">  
<title>(svg_diagram) Fraction of molecules with energy at or above E, on a log scale, at 25 °C and 35 °C</title>  
<line x1="60" y1="20" x2="60" y2="310" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="310" x2="490" y2="310" stroke="currentColor" stroke-width="1.5" />  
<text x="64" y="34" font-size="12" fill="currentColor" font-family="sans-serif">10⁰</text>  
<text x="64" y="174" font-size="12" fill="currentColor" font-family="sans-serif">10⁻⁵</text>  
<text x="64" y="306" font-size="12" fill="currentColor" font-family="sans-serif">10⁻¹⁰</text>  
<text x="60" y="328" text-anchor="middle" font-size="12" fill="currentColor" font-family="sans-serif">0</text>  
<text x="200" y="328" text-anchor="middle" font-size="12" fill="currentColor" font-family="sans-serif">20</text>  
<text x="340" y="328" text-anchor="middle" font-size="12" fill="currentColor" font-family="sans-serif">40</text>  
<text x="480" y="328" text-anchor="middle" font-size="12" fill="currentColor" font-family="sans-serif">60</text>  
<text x="275" y="344" text-anchor="middle" font-size="13" fill="currentColor" font-family="sans-serif">Energy needed E (kJ/mol)</text>  
<text x="14" y="170" transform="rotate(-90 14 170)" text-anchor="middle" font-size="13" fill="currentColor" font-family="sans-serif">Fraction with energy ≥ E (log scale)</text>  
<line x1="60" y1="30" x2="459" y2="310" stroke="currentColor" stroke-width="2.5" />  
<line x1="60" y1="30" x2="459" y2="300.5" stroke="currentColor" stroke-width="2.5" stroke-dasharray="7 4" />  
<line x1="410" y1="30" x2="410" y2="310" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" />  
<circle cx="410" cy="275.5" r="4" fill="currentColor" />  
<circle cx="410" cy="267.3" r="4" fill="currentColor" />  
<text x="150" y="82" font-size="13" fill="currentColor" font-family="sans-serif">Solid: 25 °C Dashed: 35 °C</text>  
<text x="150" y="102" font-size="13" fill="currentColor" font-family="sans-serif">At E = 50: ≈1.9× more molecules clear at 35 °C</text>  
<text x="150" y="122" font-size="13" fill="currentColor" font-family="sans-serif">(10⁻⁸·⁷⁶ vs 10⁻⁸·⁴⁸), while average energy rose only 3.4%</text>  
</svg>

> [!question] Faded Example 1: lowering the barrier  
> A step has $E_a = 57$ kJ/mol at 25 °C. A helper lowers the barrier by 17.1 kJ/mol (the cell's helper proteins, called *enzymes*, do this; they get their own units later).
>
> 1. How many "5.7s" is 17.1 kJ/mol? (Fill in.)
> 2. Convert that to a factor on rate. (Fill in.)
> 3. Does the net energy change appear anywhere in your calculation?
>
> > [!check]- Answer & Why
> >
> > 1. $17.1/5.7 = 3$. 2. Three powers of ten, so the rate rises about **1000-fold** ($10^3$). 3. **No.** Only the barrier moved; the products' level on the diagram is unchanged. A lower barrier makes the step faster without releasing any more energy overall. In the earlier notation, the new fraction is $10^{-7}$ instead of $10^{-10}$.

> [!question] Faded Example 2: two knobs at once  
> Same step ($E_a = 57$ kJ/mol, 25 °C). Now the concentration of one reactant is tripled, and the barrier is lowered by 11.4 kJ/mol. By what overall factor does the rate change? (Hint: knobs multiply. Find one factor for each.)
>
> > [!check]- Answer & Why  
> > Concentration: tripling the number of encounters gives $\times 3$ (linear). Barrier: $11.4/5.7 = 2$ powers of ten, so $\times 10^2 = 100$ (exponential). Overall $3 \times 100 = $ **300-fold**. The two effects multiply because the rate is "encounters per second" times "fraction that succeed". Note how lopsided the knobs are: a barrier drop of just 11.4 kJ/mol outweighs tripling the concentration by a factor of 33.

> [!question] Trace the code (audit-level)
>
> 
>
```python
for ea in [0, 11.4, 57]:
    f = 10 ** (-ea / 5.7)
    print(f"{f:.0e}")
```
>
> What is printed, and what does each line mean physically?
>
> > [!check]- Answer & Why  
> > It prints `1e+00`, `1e-02`, `1e-10`. Each line is the fraction of molecules with enough energy at 25 °C for a barrier of 0, 11.4, and 57 kJ/mol. The loop evaluates the same rule from Worked Example 1 with no state carried between iterations. With no barrier, every encounter succeeds (fraction 1), and each 5.7 kJ/mol multiplies the fraction by 0.1.

### First-Principles Mechanism & Misconceptions

#### The causal chain

For one elementary step (a single bond-rearranging event; real reactions chain several, see the boundaries below):

1. Collisions constantly redistribute energy among molecules, producing a spread with a rare high-energy tail.
2. A pair of reactants can only convert if a molecule's energy reaches the barrier height $E_a$, to strain the bonds into the peak arrangement.
3. The tail is exponentially thin, so the number of molecules that can do this changes by a factor of ten per 5.7 kJ/mol of barrier.
4. Those molecules must also *meet* a partner. Encounters rise linearly with concentration.

Each factor of ten of barrier change counts a lot, but concentration changes of 2 or 3 are minor by comparison. This is why cells control speed mainly by changing barriers.

#### Misconception 1: "Reactions that release a lot of energy are fast"

> [!question] Predict  
> A log in air releases enormous energy when it burns, yet sits unburnt for years. If "downhill means fast" were true, what would you expect to see? What do you conclude about what actually limits the rate?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute:** "Downhill means fast" predicts logs, sugar, and oil should burn on contact with air. They do not, so the claim fails. **Repair:** the net release is the *vertical gap between reactants and products*; the *speed* is set by the *ridge between them* (the barrier). Release tells you how much energy comes out in total, and the barrier tells you how long the molecules wait before it does. A flame supplies the energy to start the reaction, after which the released heat keeps nearby molecules energetic enough to continue.

#### Misconception 2: "Warming only speeds reactions because molecules move faster"

> [!question] Predict  
> Average molecular speed scales with $\sqrt{T}$ (since kinetic energy $=\tfrac12 mv^2$ scales with $T$). Warming from 298 K to 308 K, how much faster do molecules move on average? If speed alone mattered, how much would a reaction rate rise? Compare with the observed ≈1.9× in Worked Example 2.
>
> > [!check]- Answer & Why (Refute → Repair)  
> > $\sqrt{308/298} \approx 1.017$, so molecules move only **1.7%** faster, and collisions occur only about 1.7% more often. That cannot explain a ~90% rate rise. **Repair:** the dominant effect is on the *tail*. The few molecules above the barrier are exponentially sensitive to the spread of energies. A small shift in the average produces a large relative change in the rare high-energy molecules. Faster motion contributes a few percent. The rest is more molecules reaching the barrier.

#### Boundary conditions

- **One elementary step.** Real reactions are chains of steps, each with its own barrier. This unit predicts one step's speed, not the whole pathway.
- **Constant barrier.** We treated $E_a$ as fixed across the temperature change. That is a good approximation over modest ranges.
- **Not only energy.** The molecules must also collide in a workable orientation. That adds a roughly constant factor, which does not change our comparisons.
- **Living systems.** Cells cannot simply warm up to go faster, because their proteins stop working properly if heated too far (a later unit).
- **Speed only.** This unit does not say whether a reaction will go forward at all. That is ch00.it04.

### Contrasting Cases

| Case | Barrier $E_a$ | Net energy change | Condition | Predicted speed and why |
| --- | --- | --- | --- | --- |
| **A.** Sugar in air | High (≈100 kJ/mol) | Large release | 25 °C | **Essentially frozen.** Fraction clearing ≈ $10^{-17.5}$; big release is irrelevant. |
| **B.** Same sugar, flame | Same | Same | ≈ 600 °C (873 K) | **Fast.** $2.303RT \approx 16.7$ kJ/mol, so fraction ≈ $10^{-6}$. That is roughly $3\times10^{11}$ more molecules clearing the barrier than at 25 °C (assuming a constant barrier). |
| **C.** Same sugar, helper lowers barrier | ≈ 40 kJ/mol lower | Same | 25 °C | **Faster by about $10^7$** ($40/5.7 \approx 7$ powers of ten), with no change in net release or temperature. |
| **D.** Small release, low barrier | Low (≈ 20 kJ/mol) | Small release | 25 °C | **Fast.** Fraction ≈ $10^{-3.5}$ and a small release does not matter. |
| **Non-example:** speeding up molecules | n/a | n/a | 25 → 35 °C | Average speed rises only 1.7%. Molecular speed is not the same as the fraction clearing the barrier; this is **linear-ish** while barrier-clearing is **exponential**. |

**What to notice.** A and B have the same energy diagram, and only temperature differs. A and C also have the same diagram, except that C's peak is lower. D has a *smaller* release than A and is far faster. The pattern is always the same: look at the peak, not the final level. The non-example shows that "molecules move faster" and "more molecules clear the barrier" are different quantities that happen to both increase with temperature.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In 3–4 sentences, explain why a reaction's speed depends on the barrier height and not on the net energy it releases. Name the two quantities on an energy-versus-progress diagram.
>
> > [!check]- Answer & Why  
> > The diagram has a *barrier height* (reactants up to the peak) and a *net energy change* (reactants to products). To react, a molecule must reach the peak, and only a thin high-energy tail of molecules can. That tail shrinks tenfold for every 5.7 kJ/mol (at 25 °C), so speed is exponentially sensitive to the barrier. The net release sits beyond the peak and does not affect how many molecules get over it.

> [!question] 2. Discrimination  
> At 25 °C for a step with $E_a = 50$ kJ/mol, rank these three changes by how much they speed the step, and say which diagram feature or factor each one acts on: (a) raise the concentration of one reactant by 50%; (b) warm from 25 °C to 35 °C; (c) lower the barrier by 5.7 kJ/mol.
>
> > [!check]- Answer & Why  
> > **(c) ×10 > (b) ×1.9 > (a) ×1.5.** (a) acts on encounter frequency, which is linear, so +50% gives ×1.5. (b) widens the energy spread, enlarging the tail (Worked Example 2). (c) lowers the peak, giving exactly one power of ten. Only (c) changes the diagram's barrier, and it wins even though it is the smallest-sounding change.

> [!question] 3. Novel transfer  
> In a cell at 37 °C, $2.303\,RT \approx 5.9$ kJ/mol. A step has $E_a = 70$ kJ/mol on its own. With a helper protein its barrier is 40 kJ/mol. (a) By what factor does the helper speed the step? (b) A drug then raises the helped step's barrier by 11.9 kJ/mol. By what factor does that step slow?
>
> > [!check]- Answer & Why  
> > (a) $30/5.9 \approx 5.1$ powers of ten, so about $10^5$-fold faster ($\approx 1.1\times10^5$). (b) $11.9/5.9 \approx 2.0$ powers of ten, so the step slows about **100-fold**. Both are barrier-height changes, so the same conversion applies: divide by the energy-per-decade and exponentiate. Boundary: this tells you the speed of *that one step*, not what the whole pathway does, which needs the chain idea from later units.

> [!question] 4. Spiral link (logarithms and concentration)  
> One reactant's concentration drops from 1 mM to 1 nM, a change of $10^6$ in the encounter rate. What barrier change at 25 °C would produce the same size of rate change, and why does "equal ratio" correspond to "equal energy step"?
>
> > [!check]- Answer & Why  
> > A millionfold is 6 powers of ten, so $6 \times 5.7 \approx 34$ kJ/mol. Equal steps on a log axis are equal *ratios* (ch00.it01), and the energy axis in the semi-log plot is linear, so each 5.7 kJ/mol multiplies the rate by 10. This also shows how powerful barrier changes are: a modest 34 kJ/mol shift equals a millionfold concentration change.

### Retention Anchors

**Lean primitives**

- Temperature = average kinetic energy, with a *spread*; a thin high-energy tail exists.
- Activation energy $E_a$ = barrier height on an energy-versus-progress diagram, **separate** from the net energy change.
- Rate ∝ (encounters, linear in concentration) × $10^{-E_a/(2.303RT)}$ (exponential in barrier). At 25 °C: **5.7 kJ/mol per factor of ten**; a 40 kJ/mol drop gives ≈ $10^7$.

**Causal edges**

```mermaid
flowchart LR
  T["Temperature"] -->|"widens spread; tail grows most"| F["Fraction of molecules at or above the barrier"]
  B["Barrier height Ea"] -->|"each +5.7 kJ/mol = 10x fewer (25 C)"| F
  F --> R["Rate of one step"]
  C["Concentration"] -->|"more encounters per second"| N["Collision frequency"]
  N --> R
  NE["Net energy change"] -. "does not set speed" .-> R
```

**Refuted misconceptions**

- ~~Downhill means fast.~~ Barrier height sets speed; net release does not.
- ~~Warming only makes molecules move faster.~~ Speed gains a few percent. The big effect is on the high-energy tail that clears the barrier.

**Boundary:** one elementary step; real reactions chain several barriers. Next: ch00.it04 introduces what decides whether a reaction goes at all, the separate question this unit set aside.
