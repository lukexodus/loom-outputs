## Subshells and Orbitals: l, mₗ, mₛ and the 2n² Capacity

### Advance Organizer

**Where you are:** Chapter 4 explains how electrons are arranged in atoms. That arrangement later helps you predict bonding and molecular shape.

**Refresher:** An electron held by the nucleus's attraction can exist only in certain standing-wave patterns called **orbitals** (maps of where the electron is likely to be found), and the whole number $n = 1, 2, 3, \dots$ sets their size and energy level.

**The problem to solve:** The shells with $n = 1, 2, 3, 4$ can hold at most **2, 8, 18, 32** electrons. A single number $n$ does not say where those capacities come from. You need to know how many different orbitals each shell contains and what they look like.

> [!question] Entry Prediction  
> The $n = 1$ shell has one round orbital and holds at most 2 electrons. The $n = 2$ shell holds at most 8.
>
> Predict how many orbitals the $n = 2$ shell has. Do they all have the same shape? Write down a number and a reason before opening the answer.

> [!check]- Answer & Why  
> **Four orbitals, in two shapes.** One is round, and three have two lobes each, pointing along three perpendicular directions.
>
> **Why:** If each orbital holds at most 2 electrons, then 8 electrons need $8 \div 2 = 4$ orbitals. A wave in three-dimensional space can form more than one pattern at the same $n$. The rest of this unit shows how to count them.

---

### Concrete-to-Abstract Model

#### Concrete: patterns on a drum

A guitar string's standing waves can be numbered with one whole number. A drum skin is wider than a line, so it has more kinds of pattern. A **node** is a place that stays still while the rest vibrates.

- In one pattern, the whole skin moves up and down together. It looks round.
- In another, the left half rises while the right half falls. A straight node line runs across the middle.
- That node line can instead run at right angles, giving a second pattern with the **same shape in a different direction**.

So a pattern needs a label for its **shape** and another for its **direction**. An atom's waves fill three dimensions, where a two-lobed pattern has three independent directions. (The drum is only an analogy; an electron is not a vibrating skin.)

#### Representational: the outlines

Each outline below encloses most (say 90%) of the probability of finding the electron. The dot is the nucleus. The x-axis points right, y points up, and z points out of the page toward you.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" width="100%" role="img" aria-label="s and p orbital outlines (svg_diagram)">  
<title>s and p orbital outlines (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" opacity="0.5">  
<line x1="20" y1="100" x2="140" y2="100" /><line x1="80" y1="40" x2="80" y2="160" />  
<line x1="180" y1="100" x2="300" y2="100" />  
<line x1="400" y1="30" x2="400" y2="170" />  
<line x1="500" y1="100" x2="620" y2="100" /><line x1="560" y1="40" x2="560" y2="160" /><line x1="518" y1="142" x2="602" y2="58" />  
</g>  
<g fill="currentColor" fill-opacity="0.18" stroke="currentColor" stroke-width="1.5">  
<circle cx="80" cy="100" r="40" />  
<ellipse cx="210" cy="100" rx="30" ry="18" /><ellipse cx="270" cy="100" rx="30" ry="18" />  
<ellipse cx="400" cy="70" rx="18" ry="30" /><ellipse cx="400" cy="130" rx="18" ry="30" />  
<ellipse cx="581" cy="79" rx="30" ry="18" transform="rotate(-45 581 79)" /><ellipse cx="539" cy="121" rx="30" ry="18" transform="rotate(-45 539 121)" />  
</g>  
<g stroke="currentColor" stroke-width="2" stroke-dasharray="5 4">  
<line x1="240" y1="45" x2="240" y2="155" /><line x1="345" y1="100" x2="455" y2="100" />  
</g>  
<g fill="currentColor">  
<circle cx="80" cy="100" r="3" /><circle cx="240" cy="100" r="3" /><circle cx="400" cy="100" r="3" /><circle cx="560" cy="100" r="3" />  
</g>  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="143" y="95">x</text><text x="90" y="42">y</text><text x="303" y="95">x</text><text x="240" y="38">y</text><text x="458" y="95">x</text><text x="400" y="24">y</text><text x="512" y="155">z</text>  
<text x="80" y="195">s: sphere</text><text x="240" y="195">p_x</text><text x="400" y="195">p_y</text><text x="560" y="195">p_z</text>  
</g>  
</svg>

Dashed lines show a **nodal plane** seen edge-on: a flat surface through the nucleus where the probability is zero. For $p_z$, that plane is the page itself.

#### Abstract: four labels

A **quantum number** is a label that can take only certain values. The allowed values below come from the mathematical equation for electron waves. Take them as given here.

| Label | Name | Allowed values | What it tells you |
| --- | --- | --- | --- |
| $n$ | principal | $1, 2, 3, \dots$ | shell: size and energy level |
| $l$ | subshell | $0$ to $n-1$ | shape |
| $m_l$ | magnetic | $-l$ to $+l$, whole steps | which orientation-type within that shape |
| $m_s$ | spin | $+\tfrac12$ or $-\tfrac12$ | which of two spin states |

A **shell** is all orbitals with the same $n$. A **subshell** is all orbitals with the same $n$ **and** the same $l$.

| $l$ | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Letter | s | p | d | f |
| Shape | sphere | two lobes | mostly four lobes | more complex |
| Orbitals ($2l+1$) | 1 | 3 | 5 | 7 |

The letters continue g, h, … for larger $l$. A name such as **2p** means $n = 2$, $l = 1$. The value of $l$ also equals the number of nodal surfaces passing through the nucleus: none for s, one for p, two for d.

**Why $2l+1$?** Counting from $-l$ to $+l$ gives $l$ negative values, $l$ positive values, and zero.

The name "magnetic" comes from the fact that a magnetic field can separate the energies of different $m_l$ values.

#### The structure for n = 2

```mermaid
flowchart TD
  N["Shell n = 2"] --> S["l = 0 : subshell 2s"]
  N --> P["l = 1 : subshell 2p"]
  S --> S0["orbital mₗ = 0"]
  P --> P1["orbital mₗ = −1"]
  P --> P2["orbital mₗ = 0"]
  P --> P3["orbital mₗ = +1"]
  S0 --> A["mₛ = +½ or −½"]
  P1 --> B["mₛ = +½ or −½"]
  P2 --> C["mₛ = +½ or −½"]
  P3 --> D["mₛ = +½ or −½"]
```

**Capacity rule (given):** one orbital holds at most **2 electrons**, one with each value of $m_s$. The deeper reason comes later.

#### The invariant

A shell has one subshell for each $l$ from 0 to $n-1$, so its orbital count is a sum of the first $n$ odd numbers:

$$
1 + 3 + 5 + \dots + (2n-1) = n^2
$$

These numbers are evenly spaced, so their average is $\dfrac{\text{first} + \text{last}}{2} = \dfrac{1 + (2n-1)}{2} = n$. There are $n$ of them, so the total is $n \times n = n^2$.

With two spin states per orbital:

$$
\text{maximum electrons in shell } n = 2n^2
$$

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: everything in n = 3

**Step 1: List the allowed $l$.** $l$ runs from 0 to $n-1 = 2$, so $l = 0, 1, 2$.  
*Why first:* $l$ decides which $m_l$ values are allowed.

**Step 2: For each $l$, list $m_l$ from $-l$ to $+l$.**

| Subshell | $(l, m_l)$ pairs | Orbitals |
| --- | --- | --- |
| 3s | (0, 0) | 1 |
| 3p | (1, −1), (1, 0), (1, +1) | 3 |
| 3d | (2, −2), (2, −1), (2, 0), (2, +1), (2, +2) | 5 |

*Why:* each allowed pair is one distinct orbital.

**Step 3: Add the orbitals.** $1 + 3 + 5 = 9 = 3^2$.

**Step 4: Multiply by the two spin states.** $9 \times 2 = 18$ electrons at most.  
*Why:* each orbital offers one place for $+\tfrac12$ and one for $-\tfrac12$. The result matches the known capacity of 18.

> [!question] Faded step 1: finish n = 4  
> Given: $l = 0, 1, 2, 3$, and the s, p and d subshells contain 1, 3 and 5 orbitals.
>
> List the $m_l$ values for 4f. Then find the total orbitals and the maximum electrons.

> [!check]- Answer & Why  
> **4f:** $m_l = -3, -2, -1, 0, +1, +2, +3$, which is 7 orbitals.  
> **Total:** $1 + 3 + 5 + 7 = 16 = 4^2$ orbitals and $2 \times 16 = 32$ electrons.
>
> **Why:** $l = 3$ is allowed because $3 \le n - 1$. Its $m_l$ values run in whole steps from $-3$ to $+3$. The total matches the known capacity of 32.

> [!question] Faded step 2: allowed or impossible?  
> Each set is written $(n, l, m_l, m_s)$. Judge each one and name any rule it breaks.
>
> 1. $(3, 2, -2, +\tfrac12)$
> 2. $(2, 2, 0, -\tfrac12)$
> 3. $(4, 1, 2, +\tfrac12)$
> 4. $(1, 0, 0, 0)$

> [!check]- Answer & Why
>
> 1. **Allowed** (a 3d orbital): $2 \le 3-1$, and $-2$ lies between $-2$ and $+2$.
> 2. **Impossible:** for $n = 2$, $l$ can only be 0 or 1. There is no "2d".
> 3. **Impossible:** for $l = 1$, $m_l$ can only be $-1, 0, +1$.
> 4. **Impossible:** $m_s$ must be $+\tfrac12$ or $-\tfrac12$. It is never 0.
>
> **Why this order works:** check $n$, then $l$ against $n$, then $m_l$ against $l$, then $m_s$. Each limit depends on the label before it, except $m_s$, which always has the same two values.

#### Drawing an orbital

**Worked sketch of $p_x$:**

1. Draw the axes and mark the nucleus, because every shape is positioned around it.
2. Mark the y–z plane as nodal, because $l = 1$ means one nodal surface through the nucleus.
3. Draw two equal lobes along $+x$ and $-x$, pinching to the nucleus.

> [!question] Faded sketch  
> Step 1 is done: you have axes and a nucleus. On paper, sketch $p_y$. State its nodal plane and the direction of its lobes.

> [!check]- Answer & Why  
> The nodal plane is **x–z**. Two equal lobes lie along $+y$ and $-y$.
>
> **Why:** the subscript names the axis the lobes follow. The nodal plane contains the other two axes. Both lobes together are **one** orbital, so together they hold at most 2 electrons (not 2 per lobe).

**A caution about labels:** $p_x, p_y, p_z$ and $m_l = -1, 0, +1$ are two ways of describing three orbitals. They do **not** pair off one by one. $p_z$ corresponds to $m_l = 0$, while $p_x$ and $p_y$ are each mixtures of $-1$ and $+1$.

#### Misconception 1: "Spin means the electron is literally rotating"

**Test case:** In the Stern–Gerlach experiment, a beam of silver atoms passes through an uneven magnetic field. The magnetic behaviour of each atom here comes from the spin of one electron.

- A tiny spinning magnet, tilted at random, could be deflected by any amount in a range. You would expect a **continuous smear**.
- The experiment shows **two separate bands**.

**Repair:** Spin is a built-in property of the electron, like its charge, and a measurement of it along a chosen direction gives only two results. Experiments have found no size for the electron, so there is no known surface to rotate. "Spin up" and "spin down" are names for the two values, not directions of turning.

#### Misconception 2: "All subshells in a shell have the same energy"

This is true for a **one-electron** atom such as hydrogen (ignoring very tiny effects). There, 2s and 2p have the same energy.

**Test case:** Lithium has three electrons. It gives off red light of wavelength 670.8 nm when an electron drops from **2p to 2s**. Using $E = hc/\lambda$:

$$
E = \frac{(6.626 \times 10^{-34}\ \text{J·s})(2.998 \times 10^{8}\ \text{m/s})}{670.8 \times 10^{-9}\ \text{m}} = 2.961 \times 10^{-19}\ \text{J}
$$

A photon's energy equals the gap between two levels. The gap is not zero, so 2s and 2p differ in lithium.

**Repair:** With more than one electron, each electron is attracted by the nucleus **and** repelled by the other electrons. Its potential energy then depends on how its cloud is arranged relative to theirs, and different shapes are arranged differently. The next unit works out which subshell ends up lower and why.

The three 2p orbitals still match each other in an isolated atom with no external magnetic field: space has no preferred direction, so turning a p orbital to point another way cannot by itself change its energy.

---

### Exit Check (Production & Transfer)

Close your notes. Write every answer by hand.

> [!question] 1. Explain the cause  
> A classmate says, "Just memorise 2, 8, 18, 32." Explain how these numbers are built from the allowed labels. Then explain why 2s and 2p match in hydrogen but not in lithium.

> [!check]- Answer & Why  
> **Capacity:** $n$ permits $l = 0$ to $n-1$. Each $l$ gives $2l+1$ orbitals. These add to $n^2$. Each orbital takes at most 2 electrons (the two $m_s$ values), giving $2n^2$: 2, 8, 18, 32.
>
> **Energy:** Hydrogen has only the attraction between one electron and the nucleus, and for that case the energy depends on $n$ alone. Lithium also has repulsion between electrons, which affects differently shaped clouds differently. Its 670.8 nm light shows that 2p and 2s are separated.

> [!question] 2. Apply it to new cases  
> **(a)** For $n = 5$, list the subshells, the orbitals in each, the total orbitals and the maximum electrons.  
> **(b)** A certain subshell holds at most 14 electrons. Find $l$ and the smallest $n$ that has this subshell.  
> **(c)** From memory, sketch an s orbital and a $p_z$ orbital with labelled axes.

> [!check]- Answer & Why  
> **(a)** 5s (1), 5p (3), 5d (5), 5f (7), 5g (9). Total $25 = 5^2$ orbitals and $50$ electrons. $l$ reaches $n - 1 = 4$, which is why a g subshell appears. This is a count of available places; it does not say any atom fills them all.
>
> **(b)** $14 \div 2 = 7$ orbitals. From $2l + 1 = 7$, $l = 3$ (f). Since $l \le n-1$, the smallest $n$ is **4**.
>
> **(c)** s: a sphere centred on the nucleus. $p_z$: two equal lobes along $+z$ and $-z$, with the x–y plane nodal. The s shape has no preferred direction ($l = 0$, one orientation). The p shape does.

> [!question] 3. Balanced mole-to-mass transfer  
> Molten lithium chloride is split by electric current: $\text{LiCl(l)} \rightarrow \text{Li(l)} + \text{Cl}_2\text{(g)}$ (not yet balanced). Start with 4.24 g of LiCl and assume complete reaction. Molar masses in g/mol: Li 6.94, Cl 35.45.
>
> **(a)** Balance the equation and find the masses of Li and Cl₂. Check conservation of mass.  
> **(b)** Suppose every Li atom produced later emits one 670.8 nm photon ($2.961 \times 10^{-19}$ J). Find the total energy in kJ.

> [!check]- Answer & Why  
> **(a)** $2\text{LiCl(l)} \rightarrow 2\text{Li(l)} + \text{Cl}_2\text{(g)}$
>
> $$
> 4.24\ \text{g LiCl} \times \frac{1\ \text{mol LiCl}}{42.39\ \text{g LiCl}} = 0.1000\ \text{mol LiCl}
> $$
>
>
>
> $$
> 0.1000\ \text{mol LiCl} \times \frac{2\ \text{mol Li}}{2\ \text{mol LiCl}} \times \frac{6.94\ \text{g Li}}{1\ \text{mol Li}} = 0.694\ \text{g Li}
> $$
>
>
>
> $$
> 0.1000\ \text{mol LiCl} \times \frac{1\ \text{mol Cl}_2}{2\ \text{mol LiCl}} \times \frac{70.90\ \text{g Cl}_2}{1\ \text{mol Cl}_2} = 3.55\ \text{g Cl}_2
> $$
>
> Check: $0.694 + 3.55 = 4.24$ g.
>
> **(b)**
>
> $$
> 0.1000\ \text{mol Li} \times \frac{6.022 \times 10^{23}\ \text{atoms}}{1\ \text{mol}} \times \frac{2.961 \times 10^{-19}\ \text{J}}{1\ \text{atom}} \times \frac{1\ \text{kJ}}{1000\ \text{J}} = 17.8\ \text{kJ}
> $$
>
> **Why:** the coefficients convert moles to moles, never grams to grams. The photon energy is for **one atom**, so you need the number of atoms, not the mass number or the number of electrons.

---

### Retention Anchors

**Core primitives**

- $n$: shell. $l = 0$ to $n-1$: shape (s, p, d, f, …).
- $m_l = -l$ to $+l$: $2l+1$ orbitals in a subshell.
- $m_s = \pm\tfrac12$: two spin states, so at most 2 electrons per orbital.

**Causal edges**

- Allowed $l$ and $m_l$ values → $n^2$ orbitals in a shell.
- $n^2$ orbitals × 2 spin states → $2n^2$ maximum electrons.
- One electron only → subshells of a shell share one energy.
- Added electron–electron repulsion → subshells of different shape differ in energy.

**Boundary conditions**

- The allowed-value rules are taken from the wave equation, not derived here.
- $2n^2$ is a maximum capacity, not the order in which electrons occupy orbitals.
- An outline is a probability boundary, not a hard wall or a path. A 2s orbital also has an inner spherical node that the simple outline hides.
- Spin is not literal rotation.
- $p_x$ and $p_y$ do not each correspond to a single $m_l$ value.
