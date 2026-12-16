## Competitive Inhibition: Blocking the Active Site

### Advance Organizer

**Where this fits.** An **enzyme** is a protein catalyst. It binds a starting molecule, the **substrate** (S), in a pocket called the **active site**, converts it to **product** (P), and releases it.

**What you already have (ch04.it03).** $v = \dfrac{V_{max}[S]}{K_m + [S]}$, where $v$ is the reaction rate, $V_{max}$ is the ceiling rate, and $K_m$ is the substrate concentration that gives half the ceiling.

**The problem this unit solves.** Many drugs and poisons work by slowing an enzyme. To predict what one will do, you need to know which part of that equation it changes, and whether adding more substrate can undo it.

> [!question] Entry Prediction  
> An enzyme is running at half its ceiling rate. You add a molecule that resembles the substrate, fits in the active site, comes and goes freely, and cannot be converted to product. The rate drops.
>
> You then add an enormous excess of substrate. Does the rate (a) stay stuck at a lower ceiling, (b) climb back to nearly the original ceiling, or (c) stay exactly where the added molecule left it? Write down your choice and one reason.

> [!check]- Answer & Why  
> **(b).** The added molecule does not damage the enzyme. It only occupies the site part of the time. Each time a site empties, whatever arrives first takes it. With an enormous excess of substrate, substrate almost always arrives first, so nearly every enzyme is working again.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a look-alike molecule

The mitochondrial enzyme **succinate dehydrogenase** removes two hydrogen atoms from succinate, an oxidation that creates a C=C double bond. A second molecule, **malonate**, looks very similar.

| Molecule | Structure at pH 7 | Fits the site? | Gives product? |
| --- | --- | --- | --- |
| Succinate (substrate) | ⁻OOC–CH₂–CH₂–COO⁻ | Yes | Yes |
| Malonate (look-alike) | ⁻OOC–CH₂–COO⁻ | Yes | No |

Both carry two negatively charged **carboxylate** groups (–COO⁻), which can pair with positive charges in the site. Succinate has two neighbouring CH₂ carbons, so a double bond can form between them. Malonate has only one CH₂, so it has no such pair.

A molecule that resembles the substrate in shape and charge is called a **structural analog**. An analog that occupies the active site and keeps the substrate out is a **competitive inhibitor** (I).

#### Representational: three states of one enzyme

```mermaid
flowchart LR
    EI["EI: inhibitor in site<br/>no product possible"]
    E["E: free enzyme<br/>site empty"]
    ES["ES: substrate in site"]
    E -->|"I binds"| EI
    EI -->|"I leaves"| E
    E -->|"S binds"| ES
    ES -->|"S leaves unchanged"| E
    ES -->|"product made and released"| E
```

Read it as a state machine:

- Only the **empty** enzyme (E) can accept either molecule.
- The site holds one molecule at a time, so there is no state containing both S and I.
- Only ES leads to product.
- The arrow out of EI goes back to E, so inhibitor binding is **reversible**.

#### Representational: counting the enzymes

How tightly does I bind? The measure is $K_i$, the **inhibitor's dissociation constant**. It is the free inhibitor concentration at which half the enzymes hold I *when no substrate is present*. A smaller $K_i$ means tighter binding. It is the $K_d$ you met for ligands, given a new subscript.

Now count states in "parts". Give free enzyme 1 part. Then:

- ES gets $[S]/K_m$ parts.
- EI gets $[I]/K_i$ parts.

The rate is $V_{max}$ times the fraction of all enzymes that are in ES.

Take $K_m = 1.0$ mM, $K_i = 0.5$ mM and $V_{max} = 100$ µM/min. These are illustrative numbers chosen for easy arithmetic, not measured values for this enzyme.

| [S] (mM) | [I] (mM) | Parts E : ES : EI | Fraction in ES | $v$ (µM/min) |
| --- | --- | --- | --- | --- |
| 1 | 0 | 1 : 1 : 0 | 1/2 | 50 |
| 1 | 0.5 | 1 : 1 : 1 | 1/3 | 33 |
| 2 | 0.5 | 1 : 2 : 1 | 2/4 | 50 |
| 18 | 0.5 | 1 : 18 : 1 | 18/20 | 90 |

With $[I] = K_i$, you need **2 mM** substrate to reach the half-ceiling rate that 1 mM gave before. More substrate keeps shrinking the share held by inhibitor.

#### Abstract: the rule

The counting table, written with symbols, is:

$$
v = V_{max}\,\frac{[S]/K_m}{1 + [S]/K_m + [I]/K_i}
$$

Multiply top and bottom by $K_m$ and group the terms:

$$
v = \frac{V_{max}[S]}{K_m\left(1 + \dfrac{[I]}{K_i}\right) + [S]}
$$

This has the same shape as the equation you already know, with one change:

$$
K_m^{app} = K_m\left(1 + \frac{[I]}{K_i}\right) \qquad V_{max}^{app} = V_{max}
$$

"**Apparent**" (app) means the value you would read off the measured curve while inhibitor is present. The factor $1 + [I]/K_i$ depends on the *ratio* of inhibitor concentration to $K_i$, not on either number alone.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 320" width="100%" role="img">  
<title>Rate versus substrate with and without a competitive inhibitor (svg_diagram)</title>  
<text x="260" y="18" text-anchor="middle" font-size="13" fill="currentColor">Same ceiling, shifted half-way point (svg_diagram)</text>  
<line x1="60" y1="260" x2="490" y2="260" stroke="currentColor" />  
<line x1="60" y1="260" x2="60" y2="30" stroke="currentColor" />  
<line x1="60" y1="40" x2="480" y2="40" stroke="`#888888`" stroke-dasharray="6 4" />  
<line x1="60" y1="150" x2="144" y2="150" stroke="`#888888`" stroke-dasharray="3 3" />  
<line x1="81" y1="150" x2="81" y2="260" stroke="`#2f7ed8`" stroke-dasharray="3 3" />  
<line x1="144" y1="150" x2="144" y2="260" stroke="`#e06c2f`" stroke-dasharray="3 3" />  
<polyline fill="none" stroke="`#2f7ed8`" stroke-width="2.5" points="60,260 65,216 71,187 81,150 92,128 102,113 123,95 144,84 186,71 228,64 312,57 396,53 480,50" />  
<polyline fill="none" stroke="`#e06c2f`" stroke-width="2.5" points="60,260 65,247 71,236 81,216 92,200 102,187 123,166 144,150 186,128 228,113 312,95 396,84 480,77" />  
<text x="52" y="44" text-anchor="end" font-size="11" fill="currentColor">100</text>  
<text x="52" y="154" text-anchor="end" font-size="11" fill="currentColor">50</text>  
<text x="52" y="264" text-anchor="end" font-size="11" fill="currentColor">0</text>  
<text x="81" y="275" text-anchor="middle" font-size="11" fill="currentColor">1</text>  
<text x="144" y="275" text-anchor="middle" font-size="11" fill="currentColor">4</text>  
<text x="228" y="275" text-anchor="middle" font-size="11" fill="currentColor">8</text>  
<text x="312" y="275" text-anchor="middle" font-size="11" fill="currentColor">12</text>  
<text x="396" y="275" text-anchor="middle" font-size="11" fill="currentColor">16</text>  
<text x="480" y="275" text-anchor="middle" font-size="11" fill="currentColor">20</text>  
<text x="270" y="298" text-anchor="middle" font-size="12" fill="currentColor">[S] in mM</text>  
<text x="18" y="150" text-anchor="middle" font-size="12" fill="currentColor" transform="rotate(-90 18 150)">v in µM/min</text>  
<text x="470" y="34" text-anchor="end" font-size="11" fill="currentColor">Vmax</text>  
<line x1="270" y1="196" x2="300" y2="196" stroke="`#2f7ed8`" stroke-width="2.5" />  
<text x="308" y="200" font-size="12" fill="currentColor">no inhibitor (Km = 1)</text>  
<line x1="270" y1="218" x2="300" y2="218" stroke="`#e06c2f`" stroke-width="2.5" />  
<text x="308" y="222" font-size="12" fill="currentColor">[I] = 1.5 mM (apparent Km = 4)</text>  
</svg>

The inhibited curve is still below the ceiling at 20 mM. It is approaching the same $V_{max}$, just more slowly.

#### Worked Example

**Given:** $V_{max} = 100$ µM/min, $K_m = 1.0$ mM, $K_i = 0.50$ mM, $[I] = 1.5$ mM, $[S] = 4.0$ mM. Find the rate, then the substrate needed to undo the inhibition.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Inhibitor strength here | $[I]/K_i = 1.5/0.50 = 3$ | Compares inhibitor present with what half-occupancy takes |
| 2. Factor | $1 + 3 = 4$ | The "1" is free enzyme; the "3" is the added EI share |
| 3. Apparent $K_m$ | $1.0 \times 4 = 4.0$ mM | Only the half-way point moves |
| 4. Inhibited rate | $100 \times 4/(4+4) = 50$ µM/min | $[S]$ now equals apparent $K_m$, so half ceiling |
| 5. Uninhibited rate | $100 \times 4/(1+4) = 80$ µM/min | Gives the baseline for comparison |
| 6. Substrate to restore 80 | $4 \times 4.0 = 16$ mM | Scaling $[S]$ and apparent $K_m$ by the same factor restores $[S]/K_m^{app}$ |

Check step 6: $100 \times 16/(4+16) = 80$ µM/min.

#### Faded Example

> [!question] Complete steps 2 to 5  
> $V_{max} = 60$ µM/min, $K_m = 2.0$ mM, $K_i = 0.10$ mM, $[I] = 0.40$ mM, $[S] = 10$ mM.
>
> 1. $[I]/K_i = 0.40/0.10 = 4$
> 2. Factor = ?
> 3. $K_m^{app}$ = ?
> 4. Rate with inhibitor = ? Rate without = ?
> 5. What $[S]$ restores the uninhibited rate?

> [!check]- Answer & Why
>
> - **Factor:** $1 + 4 = 5$. Forgetting the 1 leaves out the free-enzyme share.
> - **Apparent $K_m$:** $2.0 \times 5 = 10$ mM.
> - **With inhibitor:** $60 \times 10/(10+10) = 30$ µM/min, since $[S] = K_m^{app}$.
> - **Without:** $60 \times 10/(2+10) = 50$ µM/min.
> - **Restoring substrate:** $5 \times 10 = 50$ mM. Check: $60 \times 50/(10+50) = 50$ µM/min. Substrate must rise by the same factor that $K_m$ did.

### First-Principles Mechanism & Misconceptions

#### Why extra substrate rescues activity

Substrate does **not** pry the inhibitor out. While I is in the site, S cannot touch that site. The inhibitor leaves on its own, through random thermal motion, at a rate that does not depend on how much substrate is around.

What substrate changes is **who gets the empty site next**. More S means more frequent S arrivals, so S wins more of these races. The enzyme spends less of its time as EI.

Two things stay untouched:

- **Total enzyme:** every EI can become E again.
- **Turnover of ES:** I is never present in ES, so $k_{cat}$ (products per enzyme per second) is unchanged.

Since $V_{max} = k_{cat}[E]_{total}$, the ceiling cannot change. The enzyme's own preference for S, when its site is free, is also unchanged. Only the measured half-way point moves.

#### Misconception 1: "A competitive inhibitor lowers $V_{max}$"

**Predict.** With the factor equal to 4, the rate at 4 mM fell from 80 to 50. Will the loss stay near that size at any substrate level?

**Refute.** Using $K_m = 1$ mM and $V_{max} = 100$:

| [S] (mM) | No inhibitor | Factor of 4 |
| --- | --- | --- |
| 4 | 80.0 | 50.0 |
| 40 | 97.6 | 90.9 |
| 400 | 99.8 | 99.0 |

**Repair.** A lower rate at one substrate level is not a lower ceiling. $V_{max}$ describes the limit as $[S]$ becomes very large, and both columns approach 100.

In a real experiment the substrate may not dissolve well enough to get close to that limit. The curve can then *look* capped even though the model's ceiling is unchanged.

#### Misconception 2: "Once the inhibitor binds, that enzyme is finished"

**Predict.** You mix enzyme with malonate. You then put the mixture in a **dialysis bag**, whose membrane keeps large proteins in but lets small molecules out, and repeatedly replace the surrounding buffer. Does activity return?

**Refute.** It does. Malonate molecules keep leaving their sites, diffuse out of the bag, and are washed away. With $[I]$ near zero, the factor $1 + [I]/K_i$ returns to 1.

**Repair.** "Inhibited" describes a shifting population, not a set of dead enzymes. Each molecule of enzyme flickers between E, EI and ES. Tighter binding (small $K_i$) means less inhibitor is needed to fill the sites, but the binding here is still reversible.

#### Boundary conditions

The equation applies when all of these hold:

- I binds **only free enzyme**, at one site, and cannot be there together with S.
- Binding is **reversible and fast** compared with the time of your measurement.
- There is far more S and I than enzyme, so binding barely changes their free concentrations.
- You measure the early rate, before much product builds up.

If an inhibitor lowers $V_{max}$, or binds so slowly that the rate keeps drifting, this model does not describe it. Also, rate curves alone show that S and I cannot both be bound; showing that they share the same pocket takes structural evidence.

### Contrasting Cases

| Case | What happens at the site | Ceiling | Half-way point | Does more S rescue? |
| --- | --- | --- | --- | --- |
| **Example 1:** malonate with succinate dehydrogenase | Look-alike sits in the site, no product | Same | Higher | Yes |
| **Example 2:** ethanol with methanol at alcohol dehydrogenase | A second *real substrate* occupies the same site | Same for methanol conversion | Higher for methanol | Yes, more methanol would win back sites |
| **Non-example:** half the enzyme is lost during preparation | Remaining sites behave normally | Halved | Same | No |

**Example 2 in context.** Alcohol dehydrogenase converts methanol into formaldehyde, which the body turns into toxic formic acid. Ethanol competes for the same sites and slows that conversion. Hospitals treating methanol poisoning use this competition, today often with the drug fomepizole, a competitive inhibitor of the same enzyme. This is an emergency treatment, never a home remedy.

**What the cases show.** A competitor does not need to be inert. It only needs to keep the substrate of interest out while it sits in the site. The non-example also slows the reaction, but nothing is competing, so extra substrate cannot replace the missing enzyme.

### Exit Check (Unassisted Production)

Answer each from memory before opening its key.

> [!question] 1. Mechanism recall  
> Explain why high substrate restores the rate even though substrate cannot push a bound inhibitor out. Then explain why malonate binds succinate dehydrogenase but yields no product.

> [!check]- Answer & Why  
> Inhibitor leaves by itself because binding is reversible. Each empty site is then contested, and a higher $[S]$ makes S more likely to get it. So the fraction of time spent as EI falls toward zero and ES approaches all of the enzyme.
>
> Malonate has the two carboxylates needed to fit the site. It lacks two neighbouring CH₂ carbons, so hydrogens cannot be removed to form a C=C bond.

> [!question] 2. Discrimination  
> Rates are in µM/min. Treatment X adds 2.0 mM of a compound. Treatment Y is something else.
>
| [S] (mM) | Control | X | Y |
| --- | --- | --- | --- |
| 1 | 50 | 17 | 20 |
| 5 | 83 | 50 | 33 |
| 1000 | 100 | 100 | 40 |
>
> Which treatment fits competitive inhibition? Find its $K_i$.

> [!check]- Answer & Why  
> **X.** At very high substrate it returns to the control ceiling. Y stays capped near 40, so extra substrate cannot rescue it.
>
> For the control, half of 100 occurs at 1 mM, so $K_m = 1$ mM. For X it occurs at 5 mM, so the factor is 5:
>
> $$
> 5 = 1 + \frac{2.0}{K_i} \;\Rightarrow\; K_i = 0.50 \text{ mM}
> $$
>
> Note that rates at 1 mM alone (17 versus 20) could not have told you which was which.

> [!question] 3. Novel transfer: an inhibitor inside a pathway  
> In a cell, S is supplied at a constant rate equal to 30% of this enzyme's $V_{max}$, and the enzyme is the only way S is removed. $K_m = 0.10$ mM. At steady state, $[S] = 0.043$ mM.
>
> A competitive drug is added and held at $[I]/K_i = 9$. Predict what happens to the rate and to $[S]$ right away, and then at the new steady state.

> [!check]- Answer & Why  
> The factor is 10, so $K_m^{app} = 1.0$ mM.
>
> **Right away:** $v/V_{max} = 0.043/(1.0 + 0.043) \approx 4\%$. Supply (30%) now exceeds removal, so S accumulates.
>
> **New steady state:** removal must again equal supply:
>
> $$
> \frac{[S]}{1.0 + [S]} = 0.30 \;\Rightarrow\; [S] \approx 0.43 \text{ mM}
> $$
>
> Flux returns to its old value, but $[S]$ is **10 times higher**. The piled-up substrate outcompetes the drug. So under these conditions a competitive inhibitor changes the concentration and not the long-run flux. This would differ if supply fell, S had another exit, or the required rate were at or above $V_{max}$ (then no finite $[S]$ could balance it).

> [!question] 4. Spiral link: carriers (ch03.it04)  
> A membrane carrier has $J_{max} = 100$ (flux units) and $K_t = 5$ mM for its sugar. A look-alike sugar is present at $[I]/K_i = 2$. Find the sugar flux at 5 mM sugar, with and without the look-alike. Would the look-alike change the flux of a gas that crosses by simple diffusion?

> [!check]- Answer & Why  
> **Without:** $100 \times 5/(5+5) = 50$. **With:** $K_t^{app} = 5 \times (1+2) = 15$ mM, so flux is $100 \times 5/(15+5) = 25$. $J_{max}$ stays 100.
>
> It would not affect the gas through this mechanism. Simple diffusion has no binding site to occupy. Carriers and enzymes show the same competition pattern because both have a limited set of sites that two molecules contest.

### Retention Anchors

**Primitives**

- Competitive inhibitor: binds free enzyme at the active site, giving EI; S and I are never bound together.
- $K_i$: the inhibitor's dissociation constant; smaller means tighter.
- $K_m^{app} = K_m(1 + [I]/K_i)$, and $V_{max}$ is unchanged.

**Causal edges**

- Higher $[I]/K_i$ → more enzyme held as EI → more substrate needed for the same rate.
- Higher $[S]$ → S wins more empty sites → inhibition fades.
- $[I] = K_i$ → apparent $K_m$ doubles (the rate does not necessarily halve).
- Constant supply + competitive inhibitor → substrate piles up until the flux is restored.

**Refuted**

- "It lowers $V_{max}$." It raises apparent $K_m$; the ceiling is still reachable in the limit of high $[S]$.
- "Binding is permanent." It is reversible; remove the inhibitor and activity returns.
