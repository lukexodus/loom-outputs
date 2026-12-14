## Strong, Weak, and Acid Constants

### Advance Organizer

You already know *who* passes a proton (an $\mathrm{H^+}$) to *whom*, and how to measure the resulting acidity with pH. This unit answers **how far** the transfer goes.

| You already have | This unit adds | What it lets you do |
| --- | --- | --- |
| Conjugate pairs | A number for each pair's strength | Rank acids and bases |
| Equilibrium constant $K$ | $K$ for reactions with water | Predict which side is favored |
| $K_w$ and pH | A link between an acid and its conjugate base | Find one constant from the other |

**Two refreshers**

- **Water's equilibrium:** at 25 °C, $K_w=[\mathrm{H_3O^+}][\mathrm{OH^-}]=1.0\times10^{-14}$, and $\mathrm{pH}=-\log_{10}[\mathrm{H_3O^+}]$.
- **Reaction quotient:** $Q$ has the same form as $K$ but uses current concentrations, so $Q<K$ means net forward reaction and $Q>K$ means net reverse reaction.

**Words used below**

- **Ionization:** a neutral molecule reacting to form ions, such as $\mathrm{HCl}$ giving its proton to water.
- **Concentration ($c$):** how many moles you *put into* each litre, whatever happens to them afterward. The unit M means mol/L.
- **Dilute:** small $c$. **Concentrated:** large $c$.
- **Monoprotic:** able to donate one proton per molecule.

> [!question] Entry Prediction  
> Beaker A holds 0.0010 M hydrochloric acid (HCl). Beaker B holds 1.0 M acetic acid ($\mathrm{CH_3COOH}$, the acid in vinegar).
>
> 1. Which beaker contains the **stronger acid**?
> 2. Which beaker has the **lower pH**?
> 3. Acetic acid is called "weak." Is its partner, acetate ($\mathrm{CH_3COO^-}$), therefore a "strong" base?
>
> Commit to all three answers before reading on.

> [!check]- Answer & Why
>
> 1. **A.** HCl hands essentially all its protons to water. Acetic acid hands over only a small part.
> 2. **B.** A meter reads about 2.4 for B and 3.0 for A. B has so many more acid molecules that even a small part of them yields more $\mathrm{H_3O^+}$.
> 3. **No.** Acetate is also weak. The calculation appears below.
>
> Questions 1 and 2 have different answers because *strength* and *concentration* are different properties.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: same concentration, different result

Prepare two beakers at 25 °C, each with 0.10 mol of acid per litre.

|  | 0.10 M HCl | 0.10 M $\mathrm{CH_3COOH}$ |
| --- | --- | --- |
| pH | 1.00 (dilute-solution model) | 2.88 (measured) |
| $[\mathrm{H_3O^+}]$ | 0.10 M | 0.0013 M |
| Acid left as intact molecules | essentially none | about 0.099 M |
| Label | **strong** | **weak** |

The HCl beaker has about 76 times more $\mathrm{H_3O^+}$, although you added the same number of acid molecules to each.

#### Worked Example 1: turn a pH reading into a constant

**Problem.** 0.10 M acetic acid has pH 2.88. How strong is acetic acid, as a number?

**Step 1: recover the concentration of $\mathrm{H_3O^+}$.** Equilibrium expressions need concentrations, so undo the logarithm.

$$
[\mathrm{H_3O^+}]=10^{-2.88}=1.32\times10^{-3}\ \mathrm{M}
$$

**Step 2: track what changed.** Each proton donated makes one $\mathrm{H_3O^+}$ and one acetate, and uses up one acid molecule.

|  | $\mathrm{CH_3COOH}$ | $\mathrm{H_3O^+}$ | $\mathrm{CH_3COO^-}$ |
| --- | --- | --- | --- |
| Initial (M) | 0.10 | about 0 | 0 |
| Change | $-0.00132$ | $+0.00132$ | $+0.00132$ |
| Equilibrium | 0.0987 | 0.00132 | 0.00132 |

Water's own $10^{-7}$ M of $\mathrm{H_3O^+}$ is far too small to matter here.

**Step 3: build the equilibrium constant.** Water is the solvent (the liquid doing the dissolving). In dilute solution it is nearly pure liquid, so its activity is 1 and it is left out.

$$
K=\frac{[\mathrm{H_3O^+}][\mathrm{CH_3COO^-}]}{[\mathrm{CH_3COOH}]}=\frac{(1.32\times10^{-3})^2}{0.0987}=1.8\times10^{-5}
$$

A constant far below 1 says the intact acid is favored under standard conditions.

#### Abstract: the constants

For any acid, written $\mathrm{HA}$, the **acid-dissociation constant** $K_a$ is the $K$ for donating a proton to water:

$$
\mathrm{HA(aq)+H_2O(l)\rightleftharpoons H_3O^+(aq)+A^-(aq)}\qquad K_a=\frac{[\mathrm{H_3O^+}][\mathrm{A^-}]}{[\mathrm{HA}]}
$$

For any base, written $\mathrm{B}$, the **base constant** $K_b$ is the $K$ for accepting a proton from water:

$$
\mathrm{B(aq)+H_2O(l)\rightleftharpoons BH^+(aq)+OH^-(aq)}\qquad K_b=\frac{[\mathrm{BH^+}][\mathrm{OH^-}]}{[\mathrm{B}]}
$$

Because $K_a$ spans many powers of ten, chemists often use

$$
\mathrm{p}K_a=-\log_{10}K_a
$$

**Larger $K_a$ means smaller $\mathrm{p}K_a$ and a stronger acid.** One unit of $\mathrm{p}K_a$ is a factor of 10 in $K_a$. For acetic acid, $\mathrm{p}K_a=4.74$.

#### The strong cases: skip the equilibrium table

A **strong** acid or base has such a lopsided equilibrium that, in dilute water, we treat it as **completely** converted to ions.

| Type | Memorize these | Shortcut |
| --- | --- | --- |
| Strong acids | HCl, HBr, HI, $\mathrm{HNO_3}$, $\mathrm{HClO_4}$, $\mathrm{H_2SO_4}$ (first proton only) | $[\mathrm{H_3O^+}]=c$ for one donated proton |
| Strong bases | LiOH, NaOH, KOH, RbOH, CsOH | $[\mathrm{OH^-}]=c$ |
| Strong bases, two OH | $\mathrm{Ca(OH)_2}$, $\mathrm{Sr(OH)_2}$, $\mathrm{Ba(OH)_2}$ | $[\mathrm{OH^-}]=2c$, for what has dissolved |

The hydroxide bases are already made of ions as solids. Dissolving them simply separates the ions.

> [!question] Faded Example 1  
> Find the pH of 0.020 M $\mathrm{Ba(OH)_2}$ at 25 °C.
>
> - Given: it is a strong base, so it separates completely.
> - Your turn: $[\mathrm{OH^-}]=$ ?
> - Your turn: pOH $=$ ?
> - Your turn: pH $=$ ?

> [!check]- Answer & Why
>
> - $[\mathrm{OH^-}]=2\times0.020=0.040$ M, because each formula unit releases two $\mathrm{OH^-}$.
> - $\mathrm{pOH}=-\log_{10}(0.040)=1.40$
> - $\mathrm{pH}=14.00-1.40=12.60$, using $\mathrm{pH+pOH}=14.00$ at 25 °C.

#### Linking an acid to its conjugate base

A **conjugate pair** differs by one proton, as $\mathrm{CH_3COOH}$ and $\mathrm{CH_3COO^-}$ do. Write the acid's reaction and its partner's reaction, then add them. When equations add, their constants multiply.

| Reaction | Constant |
| --- | --- |
| $\mathrm{HA+H_2O\rightleftharpoons H_3O^++A^-}$ | $K_a$ |
| $\mathrm{A^-+H_2O\rightleftharpoons HA+OH^-}$ | $K_b$ |
| **Sum:** $\mathrm{2H_2O\rightleftharpoons H_3O^++OH^-}$ | $K_w$ |

$\mathrm{HA}$ and $\mathrm{A^-}$ cancel, leaving water's own equilibrium:

$$
K_a\times K_b=K_w \qquad\text{so at 25 °C}\qquad \mathrm{p}K_a+\mathrm{p}K_b=14.00
$$

**Worked Example 2: how strong a base is acetate?**

$$
K_b=\frac{K_w}{K_a}=\frac{1.0\times10^{-14}}{1.8\times10^{-5}}=5.6\times10^{-10}
$$

This is far below 1, so acetate is a **weak** base. It takes protons from water only slightly.

#### Which way does a proton transfer go?

Now let an acid $\mathrm{HA}$ meet a base $\mathrm{B^-}$:

$$
\mathrm{HA+B^-\rightleftharpoons A^-+HB}
$$

This is $\mathrm{HA}$ donating to water ($K_a$ of HA) plus the *reverse* of $\mathrm{HB}$ donating to water (1 over $K_a$ of HB). Therefore

$$
K=\frac{K_a(\mathrm{HA})}{K_a(\mathrm{HB})}=10^{\,\mathrm{p}K_a(\mathrm{HB})-\mathrm{p}K_a(\mathrm{HA})}
$$

**Rule:** equilibrium favors the side holding the **weaker acid** (larger $\mathrm{p}K_a$) and the weaker base.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 370" width="100%" role="img" aria-label="Proton ladder (svg_diagram)" fill="currentColor" font-family="sans-serif" font-size="15">  
<title>Proton ladder (svg_diagram)</title>  
<g text-anchor="middle" font-weight="bold">  
<text x="60" y="28">pKa (25 °C)</text><text x="190" y="28">Acid (gives H⁺)</text><text x="470" y="28">Base (takes H⁺)</text>  
</g>  
<g text-anchor="middle">  
<text x="60" y="65">below 0</text><text x="190" y="65">HCl, HNO₃</text><text x="470" y="65">Cl⁻, NO₃⁻</text>  
<text x="60" y="115">0</text><text x="190" y="115">H₃O⁺</text><text x="470" y="115">H₂O</text>  
<text x="60" y="155">3.17</text><text x="190" y="155">HF</text><text x="470" y="155">F⁻</text>  
<text x="60" y="195">4.74</text><text x="190" y="195">CH₃COOH</text><text x="470" y="195">CH₃COO⁻</text>  
<text x="60" y="235">7.52</text><text x="190" y="235">HClO</text><text x="470" y="235">ClO⁻</text>  
<text x="60" y="275">9.25</text><text x="190" y="275">NH₄⁺</text><text x="470" y="275">NH₃</text>  
<text x="60" y="315">14</text><text x="190" y="315">H₂O</text><text x="470" y="315">OH⁻</text>  
<text x="300" y="353">Higher on the left: stronger acid. Lower on the right: stronger base.</text>  
<text x="355" y="145" font-size="13">K ≈ 38</text>  
</g>  
<line x1="20" y1="85" x2="580" y2="85" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="300" y="80" text-anchor="middle" font-size="12">above this line, water takes the proton</text>  
<line x1="225" y1="153" x2="420" y2="189" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
</svg>

*Reading the ladder (spacing not to scale): a transfer from a left-hand acid **down** to a right-hand base has $K>1$. A transfer **up** has $K<1$.*

**Worked Example 3.** Does $\mathrm{HF+CH_3COO^-\rightleftharpoons F^-+CH_3COOH}$ favor products?

1. **Find the acid on each side**, since they are competing to be the donor: HF on the left, $\mathrm{CH_3COOH}$ on the right.
2. **Compare their constants:** $K_a(\mathrm{HF})=6.8\times10^{-4}$ and $K_a(\mathrm{CH_3COOH})=1.8\times10^{-5}$.
3. **Divide left by right:** $K=38$.
4. **Interpret:** $K>1$, so products are favored. HF is the better donor, and the proton ends up mostly on acetate.

> [!question] Faded Example 2  
> Which side is favored for $\mathrm{NH_4^++F^-\rightleftharpoons NH_3+HF}$? Use $K_b(\mathrm{NH_3})=1.8\times10^{-5}$ and $K_a(\mathrm{HF})=6.8\times10^{-4}$.
>
> - Given: the competing acids are $\mathrm{NH_4^+}$ (left) and HF (right).
> - Your turn: $K_a(\mathrm{NH_4^+})=$ ?
> - Your turn: $K=$ ?
> - Your turn: favored side, and why?

> [!check]- Answer & Why
>
> - $K_a(\mathrm{NH_4^+})=K_w/K_b=5.6\times10^{-10}$. You must convert because the formula compares two **acids**.
> - $K=(5.6\times10^{-10})/(6.8\times10^{-4})=8.2\times10^{-7}$
> - **Reactants**, strongly. HF is a far better donor than $\mathrm{NH_4^+}$, so the reverse transfer dominates. On the ladder, the forward arrow would point upward.

### First-Principles Mechanism & Misconceptions

#### Why the constants differ

In solution, protons move in both directions continually. $\mathrm{A^-}$ and $\mathrm{H_2O}$ compete for each one. At equilibrium, forward and reverse rates are equal, although the amounts usually are not.

The outcome of this competition is set by the standard Gibbs energy change:

$$
\Delta G^\circ=-RT\ln K_a
$$

Here $R$ is the gas constant and $T$ is the Kelvin temperature. $\Delta G^\circ$ includes both enthalpy and entropy, including how water molecules arrange around the new ions. So bond strength alone does not decide acid strength.

For acetic acid, $\Delta G^\circ=+27$ kJ/mol. It still ionizes a little because a fresh solution has almost no products. Then $Q<K_a$, so the actual $\Delta G$ is negative until $Q$ rises to $K_a$.

#### Misconception 1: "Strong means concentrated"

**Predict:** if you dilute HCl with a great deal of water, does it become a weak acid?

**Refute:** no. In 0.0010 M HCl, the HCl is still essentially all converted to ions. There is simply less of it. And 1.0 M acetic acid remains weak, with most molecules intact.

**Repair:** keep two separate dials.

|  | Weak | Strong |
| --- | --- | --- |
| **Dilute** | 0.0010 M $\mathrm{CH_3COOH}$ | 0.0010 M HCl |
| **Concentrated** | 1.0 M $\mathrm{CH_3COOH}$ | 1.0 M HCl |

```mermaid
graph LR
    I["Acid identity, solvent, temperature"] --> S["Strength: Ka and pKa"]
    C["Concentration: how much you added"] --> H["Equilibrium H3O+ level"]
    S --> H
    H --> P["pH"]
```

Concentration affects pH, but it does **not** change $K_a$.

#### Misconception 2: "Every weak acid has a strong conjugate base"

**Predict:** HF is weak. Should $\mathrm{F^-}$ be a strong base?

**Refute:** $K_b=K_w/(6.8\times10^{-4})=1.5\times10^{-11}$. That is a very weak base.

**Repair:** the true statement is **comparative**: the stronger the acid, the weaker its conjugate base. The product $K_aK_b$ is fixed, so one rises as the other falls. But the fixed product is tiny ($10^{-14}$), so **both** can be far below 1. For an acid with $\mathrm{p}K_a$ between 0 and 14, both partners are weak in water.

#### Where the model stops working

- **Water levels strong acids.** Any acid much stronger than $\mathrm{H_3O^+}$ gives its protons to water. Dilute HCl, $\mathrm{HNO_3}$, and $\mathrm{HClO_4}$ therefore look equally strong: what remains as the donor is $\mathrm{H_3O^+}$. A solvent that accepts protons less readily, such as pure acetic acid, can reveal differences between them.
- **Water levels strong bases too.** A base much stronger than $\mathrm{OH^-}$, such as $\mathrm{NH_2^-}$, takes protons from water and leaves $\mathrm{OH^-}$.
- **"Complete" is a dilute-solution idealization.** In concentrated acid, some molecules or closely paired ions persist. Even at 0.10 M, ions affect one another enough that a meter reads HCl near pH 1.1 instead of 1.00.
- **Extremely dilute solutions break the shortcut.** $[\mathrm{H_3O^+}]=c$ requires $c$ far above $10^{-7}$ M, because water supplies ions too.
- **Only the first proton of $\mathrm{H_2SO_4}$ is strong.** The second has $K_a$ of about $1.2\times10^{-2}$.
- **Temperature matters.** $K_a$, $K_b$, and $K_w$ all depend on it. The number 14.00 applies at 25 °C.

#### Where it ends up versus how fast it gets there

| Question | Answered by | Control idea |
| --- | --- | --- |
| Which side holds more at equilibrium? | $K$, from $\Delta G^\circ$ | Thermodynamic |
| How quickly is equilibrium reached? | Rate constants and energy barriers | Kinetic |

Proton transfers between oxygen or nitrogen atoms in water are usually very fast, so equilibrium predictions work almost immediately. This is not guaranteed everywhere. Some acids that donate a proton from carbon, such as nitromethane, react noticeably slowly. A large $K$ never proves that a reaction is fast.

**Equilibrium also does not mean "stopped" or "half and half."** In acetic acid, molecules keep ionizing and ions keep recombining, with intact molecules far outnumbering ions in our 0.10 M beaker.

### Contrasting Cases

| Case | What you might notice | What is actually true | Deciding idea |
| --- | --- | --- | --- |
| 0.10 M HCl vs. 0.10 M HF | Both are hydrogen plus a halogen | HCl is strong, HF is weak. Weak HF is still dangerously toxic | Strength is measured, not read from appearance |
| Saturated $\mathrm{Ca(OH)_2}$ | Only about 0.02 M dissolves | A **strong** base that cannot be made concentrated in water | Strength differs from solubility and concentration |
| $\mathrm{NH_3}$ vs. NaOH | $\mathrm{NH_3}$ contains no OH | Both are bases: $\mathrm{NH_3}$ is weak and *makes* $\mathrm{OH^-}$ by taking a proton | A base is a proton acceptor |
| Pure acetic acid (about 17 M) | Highly corrosive | Still a weak acid by $K_a$ | Hazard is not the same as strength |
| **Non-example:** $\mathrm{CH_4}$ | Has four H atoms | Donates essentially no protons to water | Containing H does not make something an acid in water |

### Exit Check (Unassisted Production)

Work each one on paper before opening its answer. All data are for 25 °C.

> [!question] 1. Mechanism recall  
> Without looking back, show why $K_a\times K_b=K_w$ for a conjugate pair. What does this force to happen to $K_b$ if you compare an acid whose $K_a$ is 100 times larger?

> [!check]- Answer & Why  
> $\mathrm{HA+H_2O\rightleftharpoons H_3O^++A^-}$ plus $\mathrm{A^-+H_2O\rightleftharpoons HA+OH^-}$ gives $\mathrm{2H_2O\rightleftharpoons H_3O^++OH^-}$. Adding reactions multiplies their constants, so $K_aK_b=K_w$.
>
> At fixed temperature $K_w$ is fixed, so a 100-times larger $K_a$ forces a 100-times smaller $K_b$ for that acid's partner.

> [!question] 2. Discrimination  
> $K_a$ values: HCN $6.2\times10^{-10}$; formic acid (HCOOH) $1.8\times10^{-4}$; HClO $3.0\times10^{-8}$.
>
> 1. Rank the three acids, strongest first.
> 2. Rank their conjugate bases, strongest first. Is any of them a strong base?
> 3. A classmate says 0.0010 M $\mathrm{HNO_3}$ is weak because it is so dilute. Correct this.

> [!check]- Answer & Why
>
> 1. HCOOH > HClO > HCN, following larger $K_a$.
> 2. $\mathrm{CN^-}$ ($K_b=1.6\times10^{-5}$) > $\mathrm{ClO^-}$ ($3.3\times10^{-7}$) > $\mathrm{HCOO^-}$ ($5.6\times10^{-11}$). The order reverses. None is strong, since every $K_b$ is far below 1.
> 3. $\mathrm{HNO_3}$ is strong because essentially all of it donates its proton. "Dilute" describes only how much was added.

> [!question] 3. Novel system  
> An unfamiliar monoprotic acid HX is dissolved at 0.050 M, and the pH is 3.00.
>
> 1. Find $K_a$ and $\mathrm{p}K_a$. Is HX strong or weak?
> 2. Find $K_b$ for $\mathrm{X^-}$.
> 3. Which side is favored for $\mathrm{HCOOH+X^-\rightleftharpoons HCOO^-+HX}$?
> 4. Separately, find the pH of 0.0050 M $\mathrm{Ca(OH)_2}$.

> [!check]- Answer & Why
>
> 1. $[\mathrm{H_3O^+}]=[\mathrm{X^-}]=1.0\times10^{-3}$ M and $[\mathrm{HX}]=0.049$ M. So $K_a=(1.0\times10^{-3})^2/0.049=2.0\times10^{-5}$ and $\mathrm{p}K_a=4.69$. HX is **weak**: a strong acid would give $[\mathrm{H_3O^+}]=0.050$ M.
> 2. $K_b=K_w/K_a=4.9\times10^{-10}$.
> 3. $K=(1.8\times10^{-4})/(2.0\times10^{-5})\approx9$. **Products** are favored because formic acid is a stronger donor than HX.
> 4. $[\mathrm{OH^-}]=0.010$ M, so pOH $=2.00$ and pH $=12.00$.

> [!question] 4. Spiral link: favored side versus actual direction  
> For $\mathrm{HClO+NH_3\rightleftharpoons ClO^-+NH_4^+}$, use $K_a(\mathrm{HClO})=3.0\times10^{-8}$ and $K_b(\mathrm{NH_3})=1.8\times10^{-5}$.
>
> 1. Label the two conjugate pairs and find $K$.
> 2. A mixture has $[\mathrm{HClO}]=[\mathrm{NH_3}]=0.010$ M and $[\mathrm{ClO^-}]=[\mathrm{NH_4^+}]=0.50$ M. Which way does the net reaction run?
> 3. Does your answer to part 2 contradict part 1?

> [!check]- Answer & Why
>
> 1. The pairs are $\mathrm{HClO/ClO^-}$ and $\mathrm{NH_4^+/NH_3}$. $K_a(\mathrm{NH_4^+})=5.6\times10^{-10}$, so $K=(3.0\times10^{-8})/(5.6\times10^{-10})\approx54$.
> 2. $Q=(0.50)^2/(0.010)^2=2500$. Since $Q>K$, the net reaction runs **in reverse**, toward HClO and $\mathrm{NH_3}$.
> 3. No. $K>1$ says products are favored when starting from standard conditions, where every solute is 1 M. A particular mixture can already hold more product than equilibrium allows. In Gibbs terms, $\Delta G^\circ$ is negative here, while the actual $\Delta G=RT\ln(Q/K)$ is positive.

### Retention Anchors

**Primitives**

- **Strong:** treated as completely ionized in dilute water.
- **Weak:** an equilibrium with both forms present.
- $K_a$ measures proton donation to water, and $K_b$ measures proton acceptance from water.
- $\mathrm{p}K_a=-\log_{10}K_a$: smaller means stronger.

**Causal edges**

- Lower $\Delta G^\circ$ of ionization → larger $K_a$ → stronger acid.
- Stronger acid → weaker conjugate base, because $K_aK_b=K_w$.
- Proton transfer favors the weaker acid: $K=K_a(\text{reactant acid})/K_a(\text{product acid})$.
- Strength **and** concentration together → $[\mathrm{H_3O^+}]$ → pH.
- Acid much stronger than $\mathrm{H_3O^+}$ → leveled to $\mathrm{H_3O^+}$.

**Refuted**

- ✗ "Strong means concentrated." Strength and amount are independent.
- ✗ "A weak acid has a strong conjugate base." Both are often weak.
- ✗ "A large $K$ means a fast reaction." $K$ says where, not how fast.
- ✗ "Equilibrium means stopped or half and half." It means equal opposing rates.
