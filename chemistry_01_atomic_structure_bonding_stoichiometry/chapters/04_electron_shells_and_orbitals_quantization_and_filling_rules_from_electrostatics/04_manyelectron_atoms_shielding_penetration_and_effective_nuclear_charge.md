## Many-Electron Atoms: Shielding, Penetration, and Effective Nuclear Charge

### Advance Organizer

**Where this fits.** The last unit gave each electron an address: a shell $n$, a subshell $l$ (s, p, d, f), an orbital $m_\ell$, and a spin $m_s$. We have not yet said which addresses have *lower energy*. For hydrogen, which has a single electron, the answer is simple: energy depends only on $n$. For atoms with two or more electrons, subshells within one shell split apart in energy. This unit explains why, using only Coulomb's law. The next unit uses the resulting energy ordering to decide where each electron sits.

**The problem it solves.** Why is 2s below 2p in lithium, and why is 4s below 3d in potassium?

**Quick refreshers.**

- *Coulomb's law (ch00.it06):* like charges repel and unlike attract, and the force is proportional to $q_1q_2/r^2$.
- *Subshells (ch04.it03):* shell $n$ holds up to $2n^2$ electrons, and each subshell $l$ has $2l+1$ orbitals, each holding two spins.

**Three new terms, pre-trained.**

- **Shielding** (also called screening) is the cancelling of part of the nucleus's pull on one electron by the other electrons, which repel it.
- **Penetration** is how much of an orbital's probability cloud lies close to the nucleus, inside the clouds of the inner electrons.
- **Effective nuclear charge** ($Z_{\text{eff}}$) is the single positive charge that, placed at the nucleus, would reproduce the net pull one electron actually feels.

---

> [!question] Entry Prediction  
> Lithium has $Z = 3$ protons and 3 electrons. The shell $n = 1$ holds at most $2n^2 = 2$ electrons, so lithium's third electron must go to $n = 2$, where 2s and 2p are both available. In hydrogen, 2s and 2p have the same energy. Predict: in lithium, is 2s lower than, equal to, or higher than 2p? Commit to an answer and a one-sentence reason before opening the key.

> [!check]- Answer & Why  
> **2s is lower than 2p.** A lithium atom's 2s electron is, on average, as far out as the 2p electron. But the 2s cloud has some probability close to the nucleus, inside the two inner electrons' cloud, where it feels more of the +3 charge. The 2p cloud has almost none there. More net attraction means lower energy. If your reason was "same $n$, so equal," that is the hydrogen result. Hydrogen has no other electrons to cause the split.

---

### Intuition to Formalism (Concreteness Fading)

**Concrete scenario: one electron outside a cloud.** Picture lithium with its two inner electrons as a fuzzy negative ball around the +3 nucleus, and the third electron far outside that ball.

- Charges inside the ball: $+3$ (nucleus) and $-2$ (inner electrons).
- Seen from outside, the net charge is $3 + (-2) = +1$. This is the "net charge as signed addition" idea from ch00.
- By Coulomb's law the outer electron is attracted as if the nucleus had charge $+1$, not $+3$.

That is shielding, and it gives the first-pass rule:

$$
Z_{\text{eff}} \approx Z - (\text{number of inner-shell electrons})
$$

where "inner-shell" means electrons in shells with smaller $n$.

**Representational step: where does each orbital's density sit?** The diagram is schematic, not to scale. It shows the probability of finding the electron at distance $r$, where each curve's height is the density of that orbital's snapshots at that distance.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 300" role="img" aria-labelledby="t1 d1" font-family="sans-serif" font-size="13">  
 <title id="t1">Schematic radial probability for 1s, 2s and 2p electrons (svg_diagram)</title>  
 <desc id="d1">The 1s curve peaks close to the nucleus. The 2s curve has a small inner bump inside the 1s region and a large outer peak. The 2p curve has one peak, slightly nearer than the 2s outer peak, and no inner bump.</desc>  
 <line x1="50" y1="240" x2="550" y2="240" stroke="currentColor" stroke-width="1.5" />  
 <line x1="50" y1="240" x2="50" y2="30" stroke="currentColor" stroke-width="1.5" />  
 <text x="300" y="275" text-anchor="middle" fill="currentColor">distance r from nucleus →</text>  
 <text x="14" y="140" transform="rotate(-90 14 140)" text-anchor="middle" fill="currentColor">probability at that distance</text>  
 <path d="M50 240 C55 60 105 60 125 160 S180 238 240 240" fill="none" stroke="#777" stroke-width="2.5" />  
 <path d="M50 240 C100 238 150 120 230 105 S360 225 430 239 L550 240" fill="none" stroke="`#c0392b`" stroke-width="2.5" />  
 <path d="M50 240 C60 165 95 165 115 205 C130 236 150 238 170 225 C200 160 240 78 290 78 S400 220 450 239 L550 240" fill="none" stroke="`#2471a3`" stroke-width="2.5" />  
 <text x="130" y="60" fill="#777">1s: the inner cloud</text>  
 <text x="300" y="62" fill="`#2471a3`">2s (outer peak)</text>  
 <text x="228" y="96" fill="`#c0392b`" text-anchor="end">2p</text>  
 <text x="62" y="150" fill="`#2471a3`">2s inner bump</text>  
 <text x="62" y="166" fill="`#2471a3`">dips inside 1s cloud</text>  
</svg>

Read the diagram causally:

- The **2s** curve has a small bump inside the 1s region, so a small fraction of the time it is close to the nucleus and unshielded.
- The **2p** curve has no inner bump. A p orbital has a flat plane through the nucleus where the density is exactly zero, so the electron stays out of the inner region.
- Both curves have their main peak well outside the 1s cloud.

**Abstract invariant.** Within one shell, more penetration means less shielding, a larger $Z_{\text{eff}}$, and a lower energy. The pattern is s lowest, then p, then d, then f. In terms of the quantum number $l$, the energy of a subshell rises with $l$ at fixed $n$.

```mermaid
flowchart TD
  Z["Nucleus: charge +Z"] --> Net["Net pull felt by one electron = Zeff"]
  Inner["Inner-shell electrons: each repels it and cancels part of +Z (shielding)"] --> Net
  Pen["Penetration: share of the orbital's density inside the inner cloud"] -->|"more penetration, less cancelling"| Net
  Net -->|"larger Zeff, stronger attraction"| E["Lower energy for that orbital"]
  E --> Order["Same n: s lower than p lower than d lower than f"]
```

---

### First-Principles Mechanism & Misconceptions

**Calibrating Zeff against data.** For a one-electron ion, the Bohr-type energy of level $n$ is

$$
E = -\left(2.18\times10^{-18}\ \text{J}\right)\frac{Z^2}{n^2}
$$

(For hydrogen, $Z = 1$.) We can borrow this form for a many-electron atom by replacing $Z$ with $Z_{\text{eff}}$. This is a model fit, not an exact law [Inference: it treats the electron as hydrogen-like].

> [!question] Worked Example 1: Is the lithium outer electron's pull +3 or +1 or in between?  
> The measured energy needed to detach lithium's outer electron (the 2s one) is $8.6\times10^{-19}$ J. Find $Z_{\text{eff}}$ by comparing it with $Z_{\text{eff}} = 3$ and $Z_{\text{eff}} = 1$, with $n = 2$. Try each calculation before opening the key.

> [!check]- Answer & Why  
> **Step 1, $Z_{\text{eff}} = 3$ (no shielding):** $E = 2.18\times10^{-18}\times\dfrac{3^2}{2^2} = 4.9\times10^{-18}$ J. This is 5.7 times too large.  
> **Step 2, $Z_{\text{eff}} = 1$ (first-pass rule, $3 - 2$):** $E = 2.18\times10^{-18}\times\dfrac{1}{4} = 5.45\times10^{-19}$ J. This is about 37% too small.  
> **Step 3, solve for the data:** $Z_{\text{eff}}^2 = \dfrac{(8.6\times10^{-19})(4)}{2.18\times10^{-18}} = 1.58$, so $Z_{\text{eff}} \approx 1.3$.  
> **Why:** the answer lies *between* "no shielding" and "full shielding." The two inner electrons screen most of the charge but not all, because the 2s electron dips inside their cloud part of the time. The first-pass rule gives the right idea but **under-counts the true pull**.

**A toy model of penetration** (invented numbers, for intuition only). Suppose the 2s electron spends 13% of its time deep inside the 1s cloud, where it sees about $+3$, and 87% outside, where it sees $+1$. This is the same weighted-average idea as isotope abundances:

$$
Z_{\text{eff}} \approx 0.13(3) + 0.87(1) = 1.26
$$

That matches the measured fit of about 1.3. The 13% was chosen to match it. The real calculation integrates a continuous curve rather than splitting the electron's time into two regions.

> [!question] Faded Example 2: Now do 2p with the same toy model.  
> Suppose the 2p electron spends only 2% of its time deep inside (seeing $+3$) and 98% outside (seeing $+1$).  
> (a) Find $Z_{\text{eff}}$. (b) Find the energy of the 2p electron using $n = 2$. (c) Use the 2s value from Worked Example 1 ($8.6\times10^{-19}$ J) to find the 2s–2p gap. (d) Lithium's flame emits a red line at 671 nm. Use $E = hc/\lambda$ with $hc = 1.986\times10^{-25}$ J·m to find that photon's energy. Does it match your gap?

> [!check]- Answer & Why  
> (a) $0.02(3) + 0.98(1) = 1.04$.  
> (b) $E = 2.18\times10^{-18}\times\dfrac{1.04^2}{4} = 5.9\times10^{-19}$ J.  
> (c) Gap $= 8.6\times10^{-19} - 5.9\times10^{-19} \approx 2.7\times10^{-19}$ J, so 2s is lower.  
> (d) $E = \dfrac{1.986\times10^{-25}}{671\times10^{-9}} = 2.96\times10^{-19}$ J.  
> **Why it matches:** the red line is an electron moving between the 2p and 2s levels. A gap of about $3\times10^{-19}$ J is real spectroscopic evidence that the two levels are *not* equal in lithium. In hydrogen they are equal.

**Potassium: when penetration beats a smaller $n$.** Potassium has $Z = 19$. Experiments show that its 18 inner electrons occupy $n = 1$, $n = 2$, and the 3s and 3p subshells. The rules for assigning these come next unit. The question is where the 19th electron goes: 3d or 4s?

- First pass: $Z - 18 = 1$ for *either* choice. Shielding alone cannot decide.
- **3d** is a heavily "sideways" orbital with zero density at the nucleus. It stays outside the inner clouds and feels $Z_{\text{eff}} \approx 1$.
- **4s** is farther out on average, but its inner lobes dive through the 3-shell and 2-shell clouds. Published screening fits give $Z_{\text{eff}} \approx 2.2$ [approximate].

> [!question] Faded Example 3: Which is lower in potassium, 4s or 3d?  
> Use $E = -(2.18\times10^{-18}\ \text{J})\,Z_{\text{eff}}^2/n^2$. For 4s use $Z_{\text{eff}} = 2.2$, $n = 4$. For 3d use $Z_{\text{eff}} = 1.0$, $n = 3$. Compute both and decide.

> [!check]- Answer & Why  
> **4s:** $2.18\times10^{-18}\times\dfrac{2.2^2}{4^2} = 2.18\times10^{-18}\times\dfrac{4.84}{16} = 6.6\times10^{-19}$ J.  
> **3d:** $2.18\times10^{-18}\times\dfrac{1.0}{9} = 2.4\times10^{-19}$ J.  
> **4s is lower** (more tightly bound). Two effects compete. A bigger $n$ shrinks the energy through the $1/n^2$ factor (16 versus 9), but the larger $Z_{\text{eff}}$ enters *squared* (4.84 versus 1). Penetration wins. The measured value for potassium's outer electron, about $6.9\times10^{-19}$ J, agrees well with the 4s result.

**Misconception 1: "An outer electron feels the full nuclear charge $Z$."**

- *Predict:* lithium's outer electron feels $+3$.
- *Refute:* Worked Example 1 gave $4.9\times10^{-18}$ J for $+3$, which is 5.7 times the measured value. Two negative charges sit between the electron and the nucleus, and like charges repel.
- *Repair:* the outer electron feels $Z_{\text{eff}} = Z - \text{shielding}$, which is about 1.3 for lithium.

**Misconception 2: "Inner electrons shield perfectly and same-shell electrons not at all."**

- *Predict:* subtract every inner electron and nothing else.
- *Refute (inner):* if shielding were perfect, 2s would equal 2p ($Z_{\text{eff}} = 1$ for both). The spectrum shows a gap, and the lithium 2s fit gives 1.3, not 1.
- *Refute (same shell):* lithium's two 1s electrons share a shell, and the first-pass rule gives $Z - 0 = 3$ for each. Published fits give about 2.7 [approximate], so they shield each other a little.
- *Repair:* "$Z$ minus inner electrons" is a **first approximation**. Inner electrons screen *most* of the charge and same-shell electrons screen *some*.

**Boundary conditions.**

- $Z_{\text{eff}}$ is a **model parameter** fitted to hydrogen-like energies, not a directly measured quantity.
- The ordering heuristic "lower $n + l$ is lower in energy, with ties going to lower $n$" (s = 0, p = 1, d = 2, f = 3) gives 2s (2) below 2p (3), and 4s (4) below 3d (5). It is a heuristic for **neutral ground-state atoms**, and it can fail for ions.

---

### Contrasting Cases

| Case | Inner electrons | Shielding / penetration | Result |
| --- | --- | --- | --- |
| **H**, 2s vs 2p | none | none | $Z_{\text{eff}} = 1$ for both, so equal energy |
| **He⁺** (one electron, $Z = 2$), $n = 1$ | none | none | $Z_{\text{eff}} = Z = 2$, so $E = -2.18\times10^{-18}\times\dfrac{4}{1} = -8.7\times10^{-18}$ J, four times H's $n=1$ energy |
| **Li**, 2s vs 2p | 2 | 2s penetrates, 2p barely | $Z_{\text{eff}} \approx 1.3$ vs about 1.0, so 2s is lower |
| **K**, 4s vs 3d | 18 | 4s penetrates deeply, 3d stays out | 4s is lower despite larger $n$ |
| **Non-example: H**, 4s vs 3d | none | no inner cloud to penetrate | energy depends only on $n$, so 3d ($n=3$) is *lower* than 4s ($n=4$) |

The non-example matters. The $n + l$ heuristic and the penetration story apply only when other electrons are present. Hydrogen has none, so there is nothing to shield and nothing to penetrate.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words and using Coulomb's law, explain why a 2s electron in lithium is lower in energy than a 2p electron, even though both have $n = 2$. Name shielding, penetration, and $Z_{\text{eff}}$.

> [!check]- Answer & Why  
> The two 1s electrons form a negative cloud around the +3 nucleus and cancel part of its pull (shielding). The 2s orbital's density reaches into that cloud, where the unscreened nuclear charge attracts it strongly (penetration). The 2p orbital has zero density at the nucleus and stays outside. So the 2s electron feels a larger $Z_{\text{eff}}$ (about 1.3 vs about 1.0), and a stronger Coulomb attraction means lower energy.

> [!question] 2. Discrimination  
> Which statements are correct? (a) In a one-electron ion such as He⁺, 3s and 3p have the same energy. (b) In sodium, first-pass $Z_{\text{eff}}$ for the 3s and 3p electron is the same, yet the energies differ. (c) The first-pass rule over-estimates the pull on an s outer electron. (d) $Z_{\text{eff}}$ can be read directly off a meter.

> [!check]- Answer & Why  
> **(a) and (b) are correct.** (a) With one electron there is no shielding or penetration effect, so energy depends only on $n$. (b) The first-pass count ($11 - 10 = 1$) is the same for both, but penetration differs, so the real $Z_{\text{eff}}$ differs. (c) is false: the first-pass rule *under*-counts the pull on s electrons. (d) is false: $Z_{\text{eff}}$ is a model parameter inferred from energies.

> [!question] 3. Novel transfer  
> Sodium ($Z = 11$) has 10 electrons in $n = 1$ and $n = 2$, and its 11th is in $n = 3$ (options 3s, 3p, 3d). (a) Give the first-pass $Z_{\text{eff}}$. (b) Rank 3s, 3p, 3d from lowest to highest energy. (c) Explain why the ranking cannot come from the first-pass number alone.

> [!check]- Answer & Why  
> (a) $11 - 10 = 1$. (b) 3s < 3p < 3d. (c) All three subshells have the same first-pass value. The ranking comes from penetration, which falls in the order s, p, d (the density near the nucleus drops as $l$ rises), so $Z_{\text{eff}}$ is largest for 3s and smallest for 3d.

> [!question] 4. Hand calculation  
> Compare the energy of an $n = 2$ electron in Li²⁺ (a one-electron ion, $Z = 3$) with the lithium atom's 2s electron ($8.6\times10^{-19}$ J in magnitude). How many times more tightly bound is it, and what does the factor tell you?

> [!check]- Answer & Why  
> Li²⁺: $E = 2.18\times10^{-18}\times\dfrac{9}{4} = 4.9\times10^{-18}$ J. Ratio: $\dfrac{4.9\times10^{-18}}{8.6\times10^{-19}} \approx 5.7$. The full $+3$ charge binds an $n = 2$ electron about 5.7 times as strongly as the shielded atom does. The factor is the energy cost of the inner electrons' shielding, which is partial but large.

> [!question] 5. Spiral link (ch04.it03, ch00.it06)  
> (a) Using the $2n^2$ capacity, explain why lithium's third electron cannot be in the $n = 1$ shell. (b) If a model charge doubles with the distance unchanged, what happens to the Coulomb force on the outer electron? What if the distance halves?

> [!check]- Answer & Why  
> (a) The $n = 1$ shell holds $2(1)^2 = 2$ electrons, so a third electron has to go to $n = 2$. (b) Force $\propto q_1q_2/r^2$, so doubling the effective charge doubles the force, and halving the distance quadruples it. $Z_{\text{eff}}$ plays the role of $q_1$, and penetration is, loosely, the electron spending time at small $r$ and small shielding.

---

### Retention Anchors

- **Primitives:** shielding (other electrons cancel part of $+Z$), penetration (density inside the inner cloud), and $Z_{\text{eff}} \approx Z - (\text{inner-shell electrons})$.
- **Causal edges:** more penetration leads to less screening, a larger $Z_{\text{eff}}$, a stronger Coulomb pull, and a lower energy.
- **Same-$n$ ordering:** s < p < d < f.
- **Cross-$n$ result:** in potassium, penetration of 4s outweighs its larger $n$, so 4s is below 3d. The $n + l$ rule is a heuristic that summarizes this for neutral ground-state atoms.
- **Refuted:** "outer electrons feel the full $Z$" (Li data: $Z_{\text{eff}} \approx 1.3$, not 3) and "inner electrons shield fully, same-shell not at all" (the 2s–2p gap and the 2.7 for 1s).
- **Boundaries:** $Z_{\text{eff}}$ is a fitted model parameter. The first-pass rule under-counts the pull on s electrons. Hydrogen and other one-electron ions have no splitting within a shell.
