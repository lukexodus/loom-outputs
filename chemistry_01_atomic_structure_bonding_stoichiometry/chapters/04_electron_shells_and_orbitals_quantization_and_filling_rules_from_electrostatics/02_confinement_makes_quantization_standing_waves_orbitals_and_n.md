## Confinement Makes Quantization: Standing Waves, Orbitals, and n

### Advance Organizer

The previous unit showed that hydrogen emits only certain wavelengths, so its electron can have only certain energies. *Quantized* means restricted to separate allowed values. This unit answers **why**, then replaces the picture of an electron circling on a track.

```mermaid
flowchart LR
  A["Nucleus attracts electron (Coulomb)"] --> B["Electron is confined near the nucleus"]
  B --> C["Electron behaves as a wave"]
  C --> D["Only certain standing waves fit"]
  D --> E["Only certain energies (line spectrum)"]
  D --> F["Each allowed state is an orbital: a probability map"]
  E --> G["Label n: energy and size"]
  F --> G
```

**Refresher:** line spectra show that a photon carries exactly the energy gap between two levels. Coulomb's law says opposite charges attract with force $\propto q_1q_2/r^2$.

---

> [!question] Entry Prediction  
> A hydrogen atom is in its lowest-energy state. You record where its electron is 1000 times, using a fresh identical atom each time, and plot all 1000 positions around the nucleus. Which picture appears? Commit to one and write a reason.
>
> - (a) Dots lying on one circle
> - (b) A fuzzy ball, crowded near the nucleus and thinning outward
> - (c) A ball filled evenly, with a sharp edge

> [!check]- Answer & Why  
> **(b).** The electron has no fixed track, which rules out (a). The chance of finding it in a given small volume falls smoothly with distance from the nucleus, which rules out both the even filling and the sharp edge in (c).

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1. Concrete: a clamped string

Stretch a 0.65 m guitar string and clamp both ends. Pluck it. The vibrations that persist are **standing waves**: patterns that oscillate in place instead of travelling along. A point that never moves is a **node**. Both clamped ends *must* be nodes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 280" role="img" style="max-width:520px;width:100%">  
<title>(svg_diagram) First three standing-wave modes of a clamped string</title>  
<text x="10" y="16" font-size="13" fill="currentColor">(svg_diagram) Allowed modes of a string clamped at both ends</text>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<path d="M100,65 Q250,15 400,65" />  
<path d="M100,65 Q250,115 400,65" stroke-dasharray="5 5" />  
<path d="M100,145 Q175,95 250,145 T400,145" />  
<path d="M100,145 Q175,195 250,145 T400,145" stroke-dasharray="5 5" />  
<path d="M100,225 Q150,180 200,225 T300,225 T400,225" />  
<path d="M100,225 Q150,270 200,225 T300,225 T400,225" stroke-dasharray="5 5" />  
</g>  
<g fill="currentColor">  
<circle cx="100" cy="65" r="5" /><circle cx="400" cy="65" r="5" />  
<circle cx="100" cy="145" r="5" /><circle cx="400" cy="145" r="5" /><circle cx="250" cy="145" r="4" />  
<circle cx="100" cy="225" r="5" /><circle cx="400" cy="225" r="5" /><circle cx="200" cy="225" r="4" /><circle cx="300" cy="225" r="4" />  
</g>  
<g font-size="14" fill="currentColor">  
<text x="30" y="70">k = 1</text><text x="420" y="70">λ = 2L</text>  
<text x="30" y="150">k = 2</text><text x="420" y="150">λ = L</text>  
<text x="30" y="230">k = 3</text><text x="420" y="230">λ = 2L/3</text>  
<text x="100" y="275">Dots are nodes. Solid and dashed curves are the two extremes of the swing.</text>  
</g>  
</svg>

#### Step 2. Representational: count the half-waves

A node-to-node hump is half a wavelength. Both ends must be nodes, so a **whole number** $k$ of half-waves must fit into length $L$:

$$
k\,\frac{\lambda}{2} = L \quad\Longrightarrow\quad \lambda_k = \frac{2L}{k}, \qquad k = 1, 2, 3, \dots
$$

**Worked example.** $L = 0.65$ m and the wave speed on this string is $v = 286$ m/s. The speed relation you used for light, $c = \lambda\nu$, holds here as $v = \lambda\nu$, so $\nu = v/\lambda$.

| Mode $k$ | Why this wavelength | $\lambda_k = 2L/k$ | $\nu_k = v/\lambda_k$ | Interior nodes |
| --- | --- | --- | --- | --- |
| 1 | one half-wave fills $L$ | 1.30 m | 220 Hz | 0 |
| 2 | two half-waves fill $L$ | 0.650 m | 440 Hz | 1 |
| 3 | three half-waves fill $L$ | 0.433 m | 660 Hz | 2 |

No 300 Hz mode exists. It would need $\lambda = 286/300 = 0.953$ m, which puts $2L/\lambda = 1.36$ half-waves on the string, so one end would have to move.

> [!question] Faded Example  
> A 0.50 m clamped string has $v = 200$ m/s. (1) Find $\lambda$ and $\nu$ for $k = 4$. (2) Can a 0.40 m wavelength stand on it? Show the test you used.

> [!check]- Answer & Why
>
> 1. $\lambda_4 = 2(0.50)/4 = 0.25$ m, and $\nu_4 = 200/0.25 = 800$ Hz.
> 2. No. $k = 2L/\lambda = 1.00/0.40 = 2.5$. A non-whole number of half-waves cannot leave both ends as nodes.

#### Step 3. Abstract invariant

> **A wave confined to a region can exist steadily only in certain patterns. Each pattern has its own frequency. Confinement is what produces the discreteness.**

#### Step 4. Transfer to the electron

Experiments show that a beam of electrons passing through a thin crystal makes the alternating strong-and-weak pattern that overlapping waves make. So an electron has wave behaviour. In an atom, the nucleus's attraction keeps that wave close by. The wave is therefore confined, only certain standing patterns are possible, and each has a definite energy.

| String | Hydrogen atom |
| --- | --- |
| Confined by two clamps | Confined by Coulomb attraction (no wall) |
| Wave is in one dimension | Wave fills three dimensions |
| Mode number $k$ | Principal quantum number $n$ |
| Allowed frequencies | Allowed energies |
| Shape of the swing | Orbital |

#### Step 5. What an orbital looks like

An **orbital** is one allowed standing-wave state of an electron in an atom. Its wave does not trace a route. It determines the **probability density**: the chance of finding the electron per unit volume at each place.

The lowest-energy orbital (the *ground state*) is named **1s**. The "1" means $n = 1$; treat the letter as part of the name for now. The picture below shows 40 position snapshots.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 345" role="img" style="max-width:360px;width:100%">  
<title>(svg_diagram) Forty position snapshots of a hydrogen 1s electron</title>  
<circle cx="180" cy="180" r="106" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
<g fill="currentColor">  
<circle cx="173" cy="174" r="3" /><circle cx="181" cy="194" r="3" /><circle cx="191" cy="166" r="3" /><circle cx="160" cy="184" r="3" /><circle cx="199" cy="192" r="3" /><circle cx="173" cy="156" r="3" /><circle cx="167" cy="204" r="3" /><circle cx="208" cy="170" r="3" /><circle cx="151" cy="168" r="3" /><circle cx="194" cy="210" r="3" />  
<circle cx="191" cy="146" r="3" /><circle cx="148" cy="199" r="3" /><circle cx="218" cy="188" r="3" /><circle cx="156" cy="146" r="3" /><circle cx="174" cy="222" r="3" /><circle cx="214" cy="151" r="3" /><circle cx="133" cy="178" r="3" /><circle cx="214" cy="214" r="3" /><circle cx="178" cy="130" r="3" /><circle cx="146" cy="220" r="3" />  
<circle cx="234" cy="173" r="3" /><circle cx="133" cy="147" r="3" /><circle cx="193" cy="237" r="3" /><circle cx="211" cy="127" r="3" /><circle cx="119" cy="199" r="3" /><circle cx="240" cy="208" r="3" /><circle cx="154" cy="117" r="3" /><circle cx="156" cy="247" r="3" /><circle cx="246" cy="146" r="3" /><circle cx="105" cy="160" r="3" />  
<circle cx="223" cy="247" r="3" /><circle cx="195" cy="97" r="3" /><circle cx="110" cy="234" r="3" /><circle cx="272" cy="188" r="3" /><circle cx="114" cy="108" r="3" /><circle cx="180" cy="283" r="3" /><circle cx="255" cy="99" r="3" /><circle cx="60" cy="190" r="3" /><circle cx="286" cy="262" r="3" /><circle cx="152" cy="20" r="3" />  
</g>  
<text x="174" y="185" font-size="16" font-weight="bold" fill="currentColor">+</text>  
<text x="10" y="318" font-size="12" fill="currentColor">(svg_diagram) Dot distance from + is to scale; direction is schematic.</text>  
<text x="10" y="336" font-size="12" fill="currentColor">Dashed circle: radius 141 pm, holds 36 of 40 dots (90%).</text>  
</svg>

#### Step 6. Counts versus density

The model predicts these counts for 1000 snapshots, sorted into spherical layers (like onion layers), each 53 pm thick. A ball's volume grows as $r^3$, so the layer volumes are in the ratio $1^3 : (2^3-1^3) : (3^3-2^3) : (4^3-3^3) = 1:7:19:37$.

| Distance from nucleus | Snapshots | Relative volume | Snapshots per unit volume |
| --- | --- | --- | --- |
| 0 to 53 pm | 323 | 1 | 323 |
| 53 to 106 pm | 439 | 7 | 63 |
| 106 to 159 pm | 176 | 19 | 9 |
| 159 to 212 pm | 48 | 37 | 1.3 |
| beyond 212 pm | 14 | (unbounded) | very small |

The density is **highest at the nucleus** and falls steadily. The second layer still collects the most snapshots because it offers seven times as much room. "Where is it densest?" and "At what distance is it most often found?" are different questions. For 1s, the most likely *distance* is 52.9 pm, called the **Bohr radius** $a_0$.

#### Step 7. What n controls

All hydrogen states with the same $n$ form a **shell** and share one energy:

$$
E_n = -\frac{2.18\times10^{-18}\ \text{J}}{n^2}, \qquad n = 1, 2, 3, \dots
$$

Zero energy means the electron is completely separated from the nucleus and at rest. Negative values mean it is bound, and you must supply energy to free it.

Size also grows with $n$. For the family 1s, 2s, 3s, the average distance is $\langle r\rangle = 1.5\,n^2a_0$, where the brackets mean "average over many snapshots".

| $n$ (orbital shown) | $E_n$ (J) | $\langle r\rangle$ (pm) |
| --- | --- | --- |
| 1 (1s) | $-2.18\times10^{-18}$ | 79 |
| 2 (2s) | $-5.45\times10^{-19}$ | 318 |
| 3 (3s) | $-2.42\times10^{-19}$ | 714 |

**Worked example, $n = 1 \to 2$.**

1. Energy: $E_2 = E_1/2^2$, so $\Delta E = E_2 - E_1 = -5.45\times10^{-19} - (-2.18\times10^{-18}) = +1.64\times10^{-18}$ J. The sign is positive because the electron moves, on average, farther from the charge attracting it, which takes energy.
2. Size: $\langle r\rangle$ scales as $n^2$, so it grows by $2^2/1^2 = 4$, from 79 pm to 318 pm.

> [!question] Faded Example  
> For the 4s orbital, find $E_4$ and $\langle r\rangle$. Then state whether the gap from $n=3$ to $n=4$ is larger or smaller than the gap from $n=1$ to $n=2$.

> [!check]- Answer & Why  
> $E_4 = -2.18\times10^{-18}/16 = -1.36\times10^{-19}$ J. $\langle r\rangle = 1.5 \times 16 \times 52.9 \approx 1.27\times10^{3}$ pm.
>
> The 3 to 4 gap is $2.42\times10^{-19} - 1.36\times10^{-19} = 1.06\times10^{-19}$ J, far **smaller** than $1.64\times10^{-18}$ J. Since $1/n^2$ changes less and less at large $n$, the levels crowd together toward zero.

---

### First-Principles Mechanism & Misconceptions

#### Why the electron does not fall into the nucleus

Two effects compete:

- **Potential energy** falls as the electron's cloud is pulled closer to the positive nucleus. This favours shrinking.
- **Energy of motion** (kinetic energy) rises as the cloud shrinks. A smaller space forces a shorter wavelength, and a shorter electron wavelength means more energy of motion. This resists shrinking.

A quantum calculation for a 1s-shaped cloud of size $x$ (in units of 53 pm) gives the values below in units of $2.18\times10^{-18}$ J. The formulas are stated here, not derived.

| Size $x$ | Energy of motion $+1/x^2$ | Potential energy $-2/x$ | Total |
| --- | --- | --- | --- |
| 0.5 | +4.00 | −4.00 | 0.00 |
| **1** | **+1.00** | **−2.00** | **−1.00 (minimum)** |
| 2 | +0.25 | −1.00 | −0.75 |
| 4 | +0.06 | −0.50 | −0.44 |

This is an energy-versus-size curve with a minimum. The position of the minimum sets the atom's size (53 pm scale), and its depth is $E_1$. The nucleus, found by alpha scattering to be tiny, is roughly 100 000 times smaller than this cloud.

#### Misconception 1: "An orbital is the path the electron travels"

> [!question] Predict  
> Someone says the 1s orbital is a circle of radius 53 pm that the electron runs around. If true, what fraction of snapshots would land closer than 27 pm?

> [!check]- Answer & Why  
> **Predicted by the path idea:** 0%, since every point of that circle is 53 pm out.
>
> **Refute:** the orbital model gives about 8% of snapshots inside 27 pm, with others well beyond 100 pm. The snapshots fill a three-dimensional cloud.
>
> **Repair:** an orbital is a *probability map*. The electron has no trajectory, so joining the dots in order would be meaningless. Bohr's circular-orbit model gets hydrogen's energies right and its motion picture wrong. His 53 pm survives only as the most likely distance.

#### Misconception 2: "The 90% surface is the wall of the atom"

> [!question] Predict  
> The 90% sphere for 1s has radius 141 pm. In 1000 snapshots, how many fall outside it? What is at the surface itself?

> [!check]- Answer & Why  
> About **100** fall outside, and nothing physical is at the surface.
>
> **Refute:** the table shows snapshots continuing past 159 pm and 212 pm. Density fades smoothly and has no jump at 141 pm.
>
> **Repair:** 90% is a drawing convention. A 99% sphere would be a different, larger, equally legitimate outline.

#### Where the model holds and where it stops

| Claim | Boundary |
| --- | --- |
| $E_n \propto -1/n^2$ | Hydrogen. Other one-electron ions keep the $1/n^2$ pattern with a different constant. Not valid for atoms with two or more electrons |
| Exact orbital solutions | One-electron atoms only (H, He⁺, Li²⁺). Larger atoms need approximations |
| $\langle r\rangle = 1.5\,n^2a_0$ | Hydrogen 1s, 2s, 3s, …; other orbitals of a shell differ somewhat but size still grows roughly as $n^2$ |
| String analogy | Explains *why* values are discrete. It does not give their spacing |

---

### Contrasting Cases

| Feature | Clamped string | Bound electron in H | **Non-example:** electron freed from the atom |
| --- | --- | --- | --- |
| Confined? | Yes, by clamps | Yes, by attraction | No |
| Allowed values | $\nu_k = k\,\nu_1$ | $E_n = E_1/n^2$ | Any energy above zero |
| Spacing | Equal steps | Steps crowd toward zero | No steps |
| Lesson | Confinement gives whole numbers | Same logic, different spacing | No confinement, no quantization |

| Feature | 1s | 2s |
| --- | --- | --- |
| Energy | Lower (more tightly bound) | Higher |
| Average distance | 79 pm | 318 pm |
| Zero-density surface | None | One sphere at 106 pm (a three-dimensional node) |
| Edge | Fades smoothly | Fades smoothly |

---

### Exit Check (Unassisted Production)

Close the material above. Write every answer before opening its key.

> [!question] 1. Mechanism recall  
> (a) In at most four sentences, explain why a hydrogen electron has only certain energies, using a string. (b) Sketch a 1s probability-density picture. (c) State how energy and average distance change as $n$ increases.

> [!check]- Answer & Why  
> **(a)** A clamped string supports only whole numbers of half-waves, so only certain frequencies. An electron behaves as a wave and is confined by attraction to the nucleus. Only certain standing patterns are therefore possible, each with a definite energy.
>
> **(b)** Required features: nucleus at the centre, dots or shading densest there, smooth fading in all directions, no track and no hard edge. A dashed circle is acceptable only if labelled as a 90% convention.
>
> **(c)** Energy rises toward zero (less negative, as $-1/n^2$). Average distance increases, roughly as $n^2$.

> [!question] 2. Discrimination  
> Mark each true or false and repair the false ones.
>
> - A. A 1s electron is never farther than 141 pm from the nucleus.
> - B. A hydrogen electron can have an energy halfway between $E_1$ and $E_2$ as a steady bound state.
> - C. The 1s density is greatest at the nucleus, yet the most likely distance is 53 pm.
> - D. A 2s electron travels a circle four times larger than a 1s electron.

> [!check]- Answer & Why
>
> - **A, false.** About 10% of snapshots are farther. The 141 pm sphere is a convention.
> - **B, false.** No standing pattern has that energy, just as no string mode has 1.5 half-waves.
> - **C, true.** Density is per unit volume; the likely distance also depends on how much volume exists at that distance.
> - **D, false.** Neither electron has a path. The 2s *average distance* is four times the 1s value.

> [!question] 3. Novel transfer  
> Some dye molecules have electrons free to spread along a chain of atoms, roughly like a wave on a string of length $L$. The chain is made longer. Predict whether the light the dye absorbs shifts to longer or shorter wavelength. Justify the full causal chain.

> [!check]- Answer & Why  
> **Longer wavelength.** Larger $L$ allows longer electron wavelengths ($\lambda_k = 2L/k$). Longer electron waves mean less energy of motion, so the levels and the gaps between them shrink. The absorbed photon matches a gap, and from $E = hc/\lambda$, a smaller $E$ means a larger $\lambda$ for the *light*.
>
> Keep the two wavelengths separate: one belongs to the electron, one to the photon. The string picture is a simplified model that gives the direction of the shift, not precise colours.

> [!question] 4. Spiral link: waves, atoms, and moles  
> Start with 1.00 g of H₂ gas. All of it is split into H atoms, $\text{H}_2(g) \rightarrow 2\,\text{H}(g)$, with every atom in $n = 1$. By hand:
>
> - (a) Find the wavelength of light that raises one atom from $n=1$ to $n=2$.
> - (b) Find the total energy, in kJ, needed to raise *every* atom to $n = 2$ (excitation only, not bond breaking). Use $M(\text{H}_2) = 2.016$ g/mol, $h = 6.626\times10^{-34}$ J·s, $c = 2.998\times10^8$ m/s.

> [!check]- Answer & Why  
> **(a)** $\Delta E = 2.18\times10^{-18}\,(1 - \tfrac14) = 1.635\times10^{-18}$ J.
>
> $\nu = \Delta E/h = 2.47\times10^{15}$ Hz, and $\lambda = c/\nu = 1.21\times10^{-7}$ m, about 121 nm (ultraviolet).
>
> **(b)** The coefficient 2 is the mole ratio of H to H₂:
>
> $$
> 1.00\ \text{g H}_2 \times \frac{1\ \text{mol H}_2}{2.016\ \text{g}} \times \frac{2\ \text{mol H}}{1\ \text{mol H}_2} = 0.992\ \text{mol H}
> $$
>
>
>
> $$
> 0.992\ \text{mol} \times 6.022\times10^{23}\ \tfrac{\text{atoms}}{\text{mol}} \times 1.635\times10^{-18}\ \tfrac{\text{J}}{\text{atom}} = 9.77\times10^{5}\ \text{J} = 977\ \text{kJ}
> $$
>
> Mass check: $0.992\ \text{mol} \times 1.008\ \text{g/mol} = 1.00$ g of H, so mass is conserved.

---

### Retention Anchors

**Primitives**

- Standing wave: an allowed pattern of a confined wave; node: a place of zero amplitude.
- String: $\lambda_k = 2L/k$.
- Orbital: an allowed electron state, pictured as a probability-density map.
- Hydrogen: $E_n = -2.18\times10^{-18}\,\text{J}/n^2$; size grows roughly as $n^2$; $a_0 = 52.9$ pm.

**Causal edges**

- Confinement → only certain wave patterns → only certain energies → line spectra.
- Smaller cloud → lower potential energy but higher energy of motion → the balance sets atomic size.
- Higher $n$ → farther on average → weaker attraction → energy closer to zero.

**Refuted**

- ✗ Orbital = path. ✓ Orbital = where the electron is likely to be found.
- ✗ 90% surface = wall. ✓ It is a chosen outline on a smoothly fading cloud.
- ✗ String levels spacing = atom level spacing. ✓ Only the reason for discreteness carries over.

**Open thread for the next unit:** hydrogen's $n = 2$ energy is one value. How many *different* standing patterns share it?
