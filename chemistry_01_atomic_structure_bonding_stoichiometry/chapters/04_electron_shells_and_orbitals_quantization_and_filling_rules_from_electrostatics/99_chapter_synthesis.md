## Chapter 4 Synthesis: Electron Shells and Orbitals: Quantization and Filling Rules from Electrostatics

The chapter is one chain of reasoning. The nucleus attracts electrons, confinement allows only certain states, repulsion shifts their energies, and filling rules place electrons into them.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Nucleus attracts electron (Coulomb pull)"] --> B["Electron is confined"]
    B --> C["Only certain standing waves fit"]
    C --> D["Quantized states: orbitals"]
    D --> E["Labels: n, l, ml"]
    D --> F["Discrete energies"]
    F --> G["Jump between levels: one photon"]
    G --> H["Line spectrum (the evidence)"]
    E --> I["Spin ms: 2 electrons per orbital"]
    I --> J["Shell capacity 2n²"]
    A --> K["Many electrons: repulsion"]
    K --> L["Shielding lowers the pull felt"]
    E --> M["Shape sets penetration"]
    M --> L
    L --> N["Zeff differs: s below p below d"]
    N --> O["Filling order (Aufbau)"]
    I --> P["Pauli limit and Hund spreading"]
    O --> Q["Ground-state configuration"]
    P --> Q
    N --> F
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** Orbit vs **B:** orbital | Describing Bohr's historical picture | Describing where an electron is likely to be found | Drawing an orbital as a track |
| **A:** Shell vs **B:** subshell | You only need $n$ | You need $n$ and shape $l$ | Assuming all of shell 3 has one energy in every atom |
| **A:** Hydrogen formula vs **B:** shielding reasoning | One-electron H | Atoms with two or more electrons | Using $-2.179\times10^{-18}/n^2$ J for sodium |
| **A:** $Z$ vs **B:** $Z_{\text{eff}}$ | Counting protons | Estimating the pull one electron feels | Saying lithium's outer electron feels +3 |
| **A:** Shielding vs **B:** penetration | Asking how much charge is cancelled | Asking how well an electron gets inside that screen | Thinking penetration *raises* energy (it lowers it) |
| **A:** Capacity vs **B:** filling order | Asking how many electrons *can* fit | Asking where they *go* | Filling 3d before 4s in potassium |
| **A:** Pauli vs **B:** Hund | Limiting one orbital to two opposite spins | Spreading electrons over equal-energy orbitals | Pairing too early, or same-spin pairs |
| **A:** Filling vs **B:** ionizing | Building a neutral atom | Removing electrons to make a cation | Removing 3d before 4s |
| **A:** Absorption vs **B:** emission | Electron goes up | Electron drops down | Getting the direction of energy flow backwards |

### Interleaved Practice Set

Try each one before opening the answer. Useful constants: $h = 6.626\times10^{-34}$ J·s, $c = 2.998\times10^{8}$ m/s, $N_A = 6.022\times10^{23}$ mol⁻¹.

> [!question] 1. The red line  
> A hydrogen electron drops from $n = 3$ to $n = 2$.  
> (a) Find the wavelength of the emitted photon.  
> (b) How many orbitals and how many electron states belong to $n = 3$?  
> (c) Would a $3s \to 2p$ drop and a $3d \to 2p$ drop give noticeably different colours?

> [!check]- Answer & Why  
> **(a)** $\Delta E = 2.179\times10^{-18}\left(\tfrac14 - \tfrac19\right) = 3.03\times10^{-19}$ J, so $\lambda = hc/\Delta E \approx 656$ nm (red).
>
> **(b)** $n^2 = 9$ orbitals and $2n^2 = 18$ states. Hydrogen has only one electron, so it occupies just one of these at a time.
>
> **(c)** No. With one electron, 3s and 3d have the same energy (ignoring very fine splitting), so both drops have the same gap.

> [!question] 2. The yellow street lamp  
> Sodium lamps glow at about 589 nm, from a $3p \to 3s$ drop.  
> (a) Write sodium's ground-state configuration ($Z = 11$).  
> (b) Find the energy released per mole of photons.  
> (c) Why is there a 3p–3s gap in sodium but essentially none in hydrogen?

> [!check]- Answer & Why  
> **(a)** $1s^2\,2s^2\,2p^6\,3s^1$. The superscripts add to 11.
>
> **(b)** $E = hc/\lambda = 3.37\times10^{-19}$ J per photon. Multiplying by $N_A$ gives about **203 kJ/mol**.
>
> **(c)** Sodium's ten inner electrons shield the nucleus. A 3s electron penetrates that inner cloud more than a 3p electron does, so it feels a larger $Z_{\text{eff}}$ and sits lower. Hydrogen has no other electrons to do any shielding.
>
> The first-pass estimate $Z_{\text{eff}} \approx 11 - 10 = 1$ is too low for 3s, and it cannot tell 3s from 3p.

> [!question] 3. Two kinds of iron  
> Iron ($Z = 26$) commonly forms Fe²⁺ and Fe³⁺.  
> (a) Write the configurations of Fe, Fe²⁺ and Fe³⁺.  
> (b) How many unpaired electrons does each ion have?  
> (c) Which values of $n$, $l$ and $m_s$ describe the electron removed in going from Fe²⁺ to Fe³⁺?

> [!check]- Answer & Why  
> **(a)** Fe: $[\text{Ar}]\,4s^2\,3d^6$. Fe²⁺: $[\text{Ar}]\,3d^6$. Fe³⁺: $[\text{Ar}]\,3d^5$. The 4s electrons leave first.
>
> **(b)** Fe²⁺ has **4**: one d orbital holds a pair and four hold single electrons. Fe³⁺ has **5**.
>
> **(c)** $n = 3$, $l = 2$. Its $m_s$ is opposite to that of the other five d electrons, because it was the paired one. If the other five are $+\tfrac12$, it is $-\tfrac12$.

> [!question] 4. Fix the student's claim  
> "Shell 3 holds 18 electrons, so potassium's 19th electron is the first in shell 4, but only after 3d fills. So its last electron has $n = 3$, $l = 2$. A 4s electron would circle far outside and never get near the nucleus."  
> Find the errors ($Z = 19$).

> [!check]- Answer & Why
>
> - **Capacity is not filling order.** $2n^2 = 18$ says what shell 3 *can* hold. Potassium is $[\text{Ar}]\,4s^1$, so the last electron has $n = 4$, $l = 0$.
> - **An orbital is not a circular path.** It is a probability distribution.
> - **4s does reach near the nucleus.** It has some density inside the inner cloud. This penetration is why 4s lies below 3d in potassium.

### Novel Transfer Challenge

> [!question] Knocking electrons out with light  
> In **photoelectron spectroscopy**, high-energy light ejects electrons from atoms. The energy needed to remove an electron from a subshell is its **binding energy**:
>
> photon energy = binding energy + kinetic energy of the ejected electron
>
> Each subshell gives one peak, and the peak's height is proportional to the number of electrons in it. A gas of single atoms of an unknown element gives:
>
| Peak | Binding energy (MJ/mol) | Relative height |
| --- | --- | --- |
| P | 151 | 2 |
| Q | 12.1 | 2 |
| R | 7.79 | 6 |
| S | 1.09 | 2 |
| T | 0.58 | 1 |
>
> (a) Identify the element and assign each peak.  
> (b) Why is Q above R, and why is P so much larger than the rest?  
> (c) What is the longest wavelength that can eject an electron in peak P?  
> (d) Which electrons are lost to form the 3+ ion?

> [!check]- Answer & Why  
> **(a)** The heights add to $2+2+6+2+1 = 13$, so the element is **aluminium**. P = 1s, Q = 2s, R = 2p, S = 3s, T = 3p.
>
> **(b)** 2s penetrates more than 2p, so it feels a larger $Z_{\text{eff}}$ and is held more tightly. The 1s electrons are closest to the nucleus and have no inner shell shielding them, so they feel nearly the full +13 charge.
>
> **(c)** The longest wavelength supplies just enough energy, leaving zero kinetic energy.  
> $E = \dfrac{151\times10^{6}\ \text{J/mol}}{6.022\times10^{23}\ \text{mol}^{-1}} = 2.51\times10^{-16}$ J  
> $\lambda = hc/E \approx 7.9\times10^{-10}$ m, or **0.79 nm** (an X-ray).
>
> **(d)** The one 3p electron and both 3s electrons, leaving $1s^2\,2s^2\,2p^6$.
>
> **The big idea:** line spectra measure *gaps between* levels. This experiment measures the energy needed to lift an electron from a level *all the way out*. Both show that electron energies in atoms are discrete.
