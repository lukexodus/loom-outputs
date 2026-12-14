## Kinetic versus Thermodynamic Control

### Advance Organizer

**Where this fits.** So far you have used two kinds of question about a reaction:

- **Thermodynamic questions** ask where a reaction ends up: which direction is downhill in $G$, and what $K$ is. $\Delta G^\circ = -RT\ln K$ links them. (ch03.it01: $G = H - TS$, and $\Delta G < 0$ means the forward direction is favored.)
- **Kinetic questions** ask how fast it gets there, which depends on the activation energy $E_a$. (ch05.it02: $k = A\,e^{-E_a/RT}$, so a higher temperature or a lower barrier means a larger $k$.)

Catalysts and temperature (ch06.it07) showed that these two kinds of question can come apart: a catalyst changes the speed but not $K$.

**The problem this unit solves.** Suppose the same starting material can form two different products. Which one do you get? Neither "the fastest" nor "the most stable" is always right. You will learn when each answer applies.

**The goal.** Given two competing pathways, predict the major product at short versus long times and at low versus high temperature.

> [!question] Entry Prediction  
> Butadiene ($\text{CH}_2{=}\text{CH}{-}\text{CH}{=}\text{CH}_2$, a four-carbon chain with two double bonds) reacts with HBr to give two possible products. Product **B** is lower in Gibbs energy than product **A** by about 4.5 kJ/mol, so B is the more stable product. Predict the **major** product in each case, using only the idea that one product is more stable:
>
> 1. The reaction runs at −80 °C and is stopped fairly early.
> 2. The reaction runs at +40 °C for a long time.
>
> Commit to an answer before reading on.
>
> > [!check]- Answer & Why  
> > Experimentally, −80 °C gives mostly **A** (roughly 80 : 20 A : B) and +40 °C for a long time gives mostly **B** (roughly 15 : 85 A : B). The most stable product is not the major one in both cases, so stability alone cannot decide. At low temperature the product that forms *fastest* wins, because the products cannot revert. At higher temperature the products interconvert until the *most stable* one dominates. The rest of the unit explains why.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: what the flask actually does

First, the cast of molecules. In butadiene, number the carbons C1 to C4 along the chain: C1=C2–C3=C4. HBr splits its pieces across the molecule in two stages:

1. The H of HBr attaches to C1. This leaves a positively charged carbon-containing particle, called an **intermediate** (a short-lived species that is neither reactant nor final product). The positive charge is shared between C2 and C4.
2. The Br⁻ ion then bonds to one of those two carbons.

| Product | Br lands on | Name | Where the C=C ends up |
| --- | --- | --- | --- |
| **A** (the "1,2 adduct") | C2 | 3-bromo-1-butene | at the chain end |
| **B** (the "1,4 adduct") | C4 | 1-bromo-2-butene | inside the chain |

B has its double bond inside the chain, which makes B lower in $G$ than A. (Established as an experimental fact for this system.)

Commonly quoted textbook results (approximate):

| Conditions | % A (1,2) | % B (1,4) |
| --- | --- | --- |
| −80 °C, short run | ≈ 80 | ≈ 20 |
| +40 °C, long run | ≈ 15 | ≈ 85 |
| Pure A, warmed to +40 °C with HBr present | drifts toward ≈ 15 | drifts toward ≈ 85 |

The last row is the key clue. The A that formed first does not stay A. **A turns back into the intermediate and then forms B**, so the system is reversible at 40 °C.

#### 2. Representational: one picture of both pathways

Both products grow from the same intermediate, so the energy profile splits into two branches.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-label="Energy profile with two branches from a shared intermediate (svg_diagram)" font-family="sans-serif" font-size="12">  
 <title>Energy profile: HBr adding to butadiene, two pathways from one intermediate (svg_diagram)</title>  
   
 <line x1="30" y1="270" x2="30" y2="20" stroke="currentColor" stroke-width="1.5" />  
 <polygon points="30,14 25,26 35,26" fill="currentColor" />  
 <line x1="30" y1="270" x2="600" y2="270" stroke="currentColor" stroke-width="1.5" />  
 <polygon points="606,270 594,265 594,275" fill="currentColor" />  
 <text x="38" y="28" fill="currentColor">Gibbs energy G</text>  
 <text x="470" y="288" fill="currentColor">reaction progress</text>  
   
 <path d="M40 150 L100 150 C130 150, 140 60, 185 60 C225 60, 225 115, 265 115" fill="none" stroke="currentColor" stroke-width="2.5" />  
   
 <path d="M265 115 C300 115, 310 95, 345 95 C380 95, 385 190, 415 190 L475 190" fill="none" stroke="`#2a6fdb`" stroke-width="2.5" />  
   
 <path d="M265 115 C300 115, 310 83, 345 83 C380 83, 385 215, 415 215 L475 215" fill="none" stroke="`#d9730d`" stroke-width="2.5" stroke-dasharray="7 4" />  
   
 <text x="42" y="168" fill="currentColor">Reactants</text>  
 <text x="42" y="182" fill="currentColor">butadiene + HBr</text>  
 <text x="150" y="50" fill="currentColor">first transition state</text>  
 <text x="222" y="138" fill="currentColor">shared intermediate</text>  
 <text x="310" y="72" fill="`#d9730d`">higher barrier to B</text>  
 <text x="318" y="112" fill="`#2a6fdb`" text-anchor="start">lower barrier to A</text>  
 <text x="482" y="194" fill="`#2a6fdb`">A (1,2): kinetic product</text>  
 <text x="482" y="219" fill="`#d9730d`">B (1,4): thermodynamic product</text>  
 <text x="482" y="234" fill="`#d9730d`">(lowest G)</text>  
</svg>

*Reading the picture.* The blue branch has the lower peak, so A forms faster. The orange branch ends lower, so B is more stable. Energies are schematic, scaled only so the two gaps are in the ratio the real data imply.

#### 3. Abstract: the invariant rule

Two pathways from one intermediate give two different questions:

- **How fast does each product form?** The ratio of rate constants is $\dfrac{k_A}{k_B} = \dfrac{A_A}{A_B}\,e^{(E_{a,B}-E_{a,A})/RT}$. If the prefactors $A$ are similar, this is about $e^{\Delta E_a/RT}$, where $\Delta E_a = E_{a,B}-E_{a,A}$. This ratio is the product ratio under **kinetic control: the lowest barrier wins.**
- **Where does the mixture settle if the products can interconvert?** Then A ⇌ B reaches equilibrium with $K = [B]/[A] = e^{-\Delta G^\circ/RT}$, where $\Delta G^\circ = G_B - G_A$. This is the ratio under **thermodynamic control: the lowest $G$ dominates.**

Which rule applies depends on one thing: whether the products can turn back within the experiment's time and temperature.

```mermaid
flowchart TD
  A[Two products can form from the same intermediate] --> B{Can each product revert to the intermediate within the experiment's time and temperature?}
  B -- "No: reversal half-life much longer than the run" --> K[Kinetic control: the lowest barrier forms fastest and the ratio is locked in. Ratio = rate-constant ratio]
  B -- "Yes: reversal half-life much shorter than the run" --> T[Thermodynamic control: the mixture equilibrates and the lowest G dominates. Ratio = K]
  B -- "Comparable" --> M[Mixed regime: the ratio drifts from the kinetic value toward the equilibrium value over time]
```

---

### First-Principles Mechanism & Misconceptions

#### Why temperature and time select the regime

Reversal is itself a reaction. To turn product A back into the intermediate, A must climb its *reverse* barrier $E_{a,\text{rev}}$, the gap from A's level up to its transition state. This reverse barrier is bigger than the forward barrier by about the amount A sits below the intermediate (ch05.it01: forward barrier − reverse barrier ≈ ΔH, and the lower the product, the taller the reverse climb).

Reversal is first-order, so it has a half-life (ch05.it01 and ch05.it02 tools). Take an **illustrative** case: $E_{a,\text{rev}} = 80$ kJ/mol and $A = 10^{13}\ \text{s}^{-1}$. These numbers are chosen to show the effect and are not measured for butadiene.

| T | $k = A\,e^{-E_a/RT}$ | Half-life $=\ln 2/k$ |
| --- | --- | --- |
| 193 K (−80 °C) | $e^{-49.9}\approx 2\times10^{-22}$, so $k\approx 2\times10^{-9}\ \text{s}^{-1}$ | ≈ 10 **years** |
| 313 K (+40 °C) | $e^{-30.7}\approx 4.5\times10^{-14}$, so $k\approx 0.45\ \text{s}^{-1}$ | ≈ 1.5 **seconds** |

The same barrier means "frozen" at −80 °C and "instantly equilibrated" at +40 °C. Running that at −80 °C for a week changes nothing. The first-formed ratio is locked in, because the reversal is too slow to observe.

Two effects of temperature pull in the same direction:

1. **Reversal speeds up exponentially.** This lets the system reach equilibrium.
2. **Forward selectivity shrinks.** $e^{\Delta E_a/RT}\to 1$ as $T$ grows, so the kinetic advantage fades.

So raising $T$ does two things: it moves the system toward the equilibrium regime, and it weakens the kinetic ratio that would otherwise hold.

#### Where the numbers in the data come from

> [!question] Worked Example: reading barriers out of the butadiene data  
> At 193 K the product ratio is A : B ≈ 80 : 20 under kinetic control. At 313 K the equilibrium ratio is A : B ≈ 15 : 85. Find $\Delta E_a$ and $\Delta G^\circ$. Work out each step before opening the answer.
>
> > [!check]- Answer & Why  
> > **Step 1, kinetic ratio.** $k_A/k_B = 80/20 = 4$. This is the forward-rate ratio, assuming equal prefactors.
> >
> > **Step 2, solve for the barrier gap.** $4 = e^{\Delta E_a/RT}$, so $\Delta E_a = RT\ln 4 = (8.314)(193)(1.386) \approx 2.2\ \text{kJ/mol}$. The route to A is lower by about 2.2 kJ/mol. *Why:* a small gap gives a modest ratio, because the dependence is exponential in $\Delta E_a/RT$.
> >
> > **Step 3, equilibrium ratio.** $K = [B]/[A] = 85/15 = 5.67$.
> >
> > **Step 4, solve for the energy gap.** $\Delta G^\circ = -RT\ln K = -(8.314)(313)(1.735) \approx -4.5\ \text{kJ/mol}$. B is lower by about 4.5 kJ/mol, the figure used in the Entry Prediction. *Why:* the equilibrium ratio reflects the whole $G$ difference, not the barrier.
> >
> > **Step 5, check the story.** A has the lower barrier, so it forms first. B has the lower $G$, so it wins once the products interconvert. Both energy gaps are only a few kJ/mol, which is why the ratios are moderate and not 100 : 0.

> [!question] Faded Example: your turn on a new system  
> Two products, X and Y, form from one intermediate at 298 K. X has the lower barrier by 6.0 kJ/mol. Y is lower in $G$ by 10.0 kJ/mol. Assume equal prefactors. (a) Kinetic ratio X : Y? (b) Equilibrium ratio Y : X? (c) What does a run of a few seconds at 298 K give if the reversal half-life is 10⁶ s?
>
> > [!check]- Answer & Why  
> > **(a)** $RT = 8.314\times298 = 2478$ J/mol. Kinetic ratio $= e^{6000/2478} = e^{2.42} \approx 11$. X : Y ≈ 11 : 1, so X is about 92 % of the product. This is the barrier ratio.
> >
> > **(b)** Equilibrium ratio $= e^{10000/2478} = e^{4.04} \approx 57$. Y : X ≈ 57 : 1, so Y is about 98 %. This is the $G$ ratio.
> >
> > **(c)** The reversal half-life (10⁶ s ≈ 12 days) is far longer than a few seconds, so the products cannot interconvert. This is **kinetic control**, and the mixture is about 92 % X. Y would only become the major product after weeks, and only if the system really equilibrates. *Why:* the regime depends on the time available compared with the reversal half-life, not on which product is more stable.

#### Misconception 1: "The most stable product is always the major one"

> [!question] Predict  
> At −80 °C B is the more stable product. After a short run the mixture is mostly A. Does that violate the rule that reactions go "downhill"?
>
> > [!check]- Answer & Why  
> > No. Each reaction step *is* downhill overall, since both A and B are lower than the reactants. But **spontaneous** only says the direction is favorable. It does not say which favorable step wins when two compete. Competing downhill routes are decided by their *speeds*, not by how far down they end.

**Refute.** "Most stable wins" would require every product to be able to reach the lowest-$G$ state. At −80 °C A cannot get back over its reverse barrier within a human timescale, so the system never gets to sample B's deeper well. The lower-$G$ product only dominates when the reaction can reach equilibrium among products.

**Repair.** Replace the rule with: *the most stable product is the major product only under thermodynamic control, meaning the products can interconvert within the experiment.* Otherwise the product with the lowest barrier from the shared intermediate is major.

#### Misconception 2: "A mixture that shows no change must be at equilibrium"

> [!question] Predict  
> A sealed flask holds 2 mol H₂ and 1 mol O₂ at 25 °C. Nothing happens for years. Is it at equilibrium? Use $\Delta G^\circ$ for 2 H₂ + O₂ → 2 H₂O(l), which is about −474 kJ.
>
> > [!check]- Answer & Why  
> > It is **not** at equilibrium. $K = e^{-\Delta G^\circ/RT}$ is astronomically large, on the order of 10⁸³ (pressures in bar). Reactants alone give $Q = 0$ for the product side, so $Q \ll K$ and the flask should make water. A spark or a platinum catalyst makes it go explosively, so the barrier, not the thermodynamics, was holding it still. (If it were truly at equilibrium, a catalyst would change nothing.)

**Refute.** "No visible change" has three possible explanations:

1. At equilibrium: $Q = K$ and the forward and reverse rates are equal (ch06.it01).
2. Metastable: $Q \ne K$ but a high barrier blocks the change.
3. Merely slow: the change is happening, but too gradually to notice yet.

A **metastable** state is one that is *not* the lowest-$G$ state available but sits in a local energy well deep enough that nothing observable happens on the experiment's timescale. Diamond at room temperature is another example. Graphite is lower in $G$ by about 2.9 kJ/mol, but the barrier for rearranging carbon atoms is enormous, so diamond persists for geological time.

**Repair.** To tell equilibrium from metastability, compute $Q$ and compare it with $K$. Or approach from the other side. At true equilibrium, starting from products gives the same $Q = K$ mixture. Or add a catalyst. At equilibrium a catalyst changes nothing (it only speeds the approach), but a metastable system moves.

#### Boundary conditions

- **Thermodynamic control needs reversibility.** The products must interconvert, usually through the shared intermediate, on the experiment's timescale. Otherwise the relative barriers decide.
- **Control is not a switch.** If the reversal half-life is comparable to the run time, the ratio drifts from the kinetic value toward the equilibrium value.
- **"Lowest $G$" includes entropy.** The equilibrium ratio follows $\Delta G = \Delta H - T\Delta S$, not just the energy of bonds. At higher temperature the $T\Delta S$ term can shift which product is favored.
- **A catalyst can change the kinetic product.** A catalyst that lowers one barrier more than the other changes the kinetic ratio. It never changes $K$, so the thermodynamic ratio is unchanged.
- **High temperature does not guarantee equilibrium.** If the reversal barrier is large enough, products can still be locked in at the highest temperature the system survives.

---

### Contrasting Cases

| Case | Can products interconvert in the run? | What fixes the ratio | Major product |
| --- | --- | --- | --- |
| **1.** Butadiene + HBr, −80 °C, short | No (reversal half-life ≈ years) | Barrier gap: $e^{\Delta E_a/RT}$ | A (1,2): kinetic |
| **2.** Butadiene + HBr, +40 °C, long | Yes (half-life ≈ seconds) | $K = e^{-\Delta G^\circ/RT}$ | B (1,4): thermodynamic |
| **3.** Same system as case 1, left at −80 °C for a week | Still no | Unchanged barrier gap | Still A: **time alone does not unlock thermodynamic control** |
| **4. Non-example:** diamond at room temperature | No path available in practice | Neither: there are no competing products | Diamond persists although graphite is lower in $G$: **metastability** |

What varies across cases 1–3 is temperature and time. What stays fixed is the energy profile, so the profile does not change; the *conditions* decide how much of it is explored. The non-example shows that "lowest $G$" never acts unless a pathway is open to reach it.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in your own words why butadiene + HBr gives mostly the 1,2 product at −80 °C and mostly the 1,4 product after a long time at +40 °C. Name what sets the ratio in each regime.
>
> > [!check]- Answer & Why  
> > Both products form from one shared intermediate. The 1,2 product has the lower barrier, so it forms faster. At −80 °C reversal is far too slow, so the first-formed ratio is locked in (**kinetic control**, set by the rate-constant ratio). At +40 °C the products revert to the intermediate quickly, so the mixture equilibrates, and the more stable 1,4 product dominates (**thermodynamic control**, set by $K = e^{-\Delta G^\circ/RT}$). Temperature matters because reversal rate rises exponentially with $T$.

> [!question] 2. Discrimination  
> Products P and Q both form from one intermediate. P has the lower barrier and Q has the lower $G$. Name the control regime in each run, and name the major product.  
> (i) 10 minutes at 0 °C. The reversal half-life of P is 5 days.  
> (ii) 6 hours at 120 °C. The reversal half-life of P is 3 seconds.  
> (iii) 30 minutes at 60 °C. The reversal half-life of P is 30 minutes.
>
> > [!check]- Answer & Why  
> > (i) **Kinetic control**, major product **P**: 10 min ≪ 5 days, so P cannot revert. (ii) **Thermodynamic control**, major product **Q**: 6 h ≫ 3 s, so the mixture equilibrates and the lowest $G$ wins. (iii) **Mixed regime**: the run time equals the reversal half-life. The mixture starts near the P-rich kinetic ratio and drifts toward Q, so it contains substantial amounts of both. Regime is set by run time compared with reversal half-life.

> [!question] 3. Novel transfer  
> A system forms A and B from one intermediate. A has the lower barrier by 4.0 kJ/mol. B is lower in $G$ by 8.0 kJ/mol. Assume equal prefactors. (a) What A : B ratio does kinetic control give at 250 K? (b) What B : A ratio does thermodynamic control give at 350 K? (c) What assumption makes (b) valid?
>
> > [!check]- Answer & Why  
> > (a) $RT = 8.314\times250 = 2079$ J/mol. $e^{4000/2079} = e^{1.92} \approx 6.9$, so A : B ≈ 6.9 : 1 (≈ 87 % A). (b) $RT = 8.314\times350 = 2910$ J/mol. $e^{8000/2910} = e^{2.75} \approx 15.6$, so B : A ≈ 15.6 : 1 (≈ 94 % B). (c) The products must interconvert within the run time at 350 K. If the reversal half-life is longer than the run, the ratio at 350 K is set by the barriers instead.

> [!question] 4. Spiral link (ch06.it01, ch03.it01, ch05.it01)  
> A student says: "My flask of H₂ and O₂ at 25 °C hasn't changed in a year, so it is at dynamic equilibrium." Use $Q$, $K$, $\Delta G$, and the energy-profile picture from ch05.it01 to evaluate this claim, and describe one experiment that would test it.
>
> > [!check]- Answer & Why  
> > Dynamic equilibrium (ch06.it01) means $Q = K$ with forward and reverse rates equal. Here $\Delta G^\circ \approx -474$ kJ for 2 H₂ + O₂ → 2 H₂O(l), so $K$ is enormous while $Q$ for the product side is essentially zero. $\Delta G = \Delta G^\circ + RT\ln Q$ is very negative, so the forward direction is strongly favored. The flask is **metastable**, held by a high activation-energy barrier on the energy profile. Test: add a platinum catalyst or a spark. A system truly at equilibrium would not change (a catalyst only speeds approach to equilibrium), but this one reacts vigorously.

---

### Retention Anchors

**Lean primitives**

- *Kinetic control:* the product that forms fastest wins. Ratio ≈ $e^{\Delta E_a/RT}$ (lower barrier wins).
- *Thermodynamic control:* the products interconvert and equilibrate. Ratio $= K = e^{-\Delta G^\circ/RT}$ (lowest $G$ dominates).
- *Metastable:* not the lowest $G$, but held by a barrier on the experiment's timescale.

**Causal edges**

- Reversal is a reaction with its own barrier, and a lower-$G$ product has a taller reverse barrier.
- Higher $T$ → much faster reversal → equilibration → thermodynamic control.
- Higher $T$ also shrinks the kinetic ratio, since $e^{\Delta E_a/RT}\to 1$.
- Regime = (experiment time) compared with (reversal half-life).
- A catalyst can change the kinetic product but never $K$.

**Refuted misconceptions**

- ~~The most stable product is always the major one.~~ It is major only if the products can interconvert.
- ~~No visible change means equilibrium.~~ It may be metastability. Compare $Q$ with $K$, or add a catalyst.
