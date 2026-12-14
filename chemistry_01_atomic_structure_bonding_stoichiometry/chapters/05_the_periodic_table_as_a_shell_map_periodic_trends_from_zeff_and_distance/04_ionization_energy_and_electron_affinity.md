## Ionization Energy and Electron Affinity

### Advance Organizer

You can already predict how big an atom is from its **effective nuclear charge** ($Z_{\text{eff}}$, the pull an outer electron feels after shielding) and its distance from the nucleus. This unit uses the same two ideas to answer two **energy** questions:

1. How much energy does it take to pull an electron **off** an atom?
2. What energy change happens when an atom **gains** an electron?

Three refreshers:

- **Radius:** atoms shrink across a period (row) and grow down a group (column).
- **Potential energy:** pulling opposite charges apart raises potential energy, so you must supply energy to do it.
- **Mole:** one mole is $6.022 \times 10^{23}$ of whatever entity you name.

An **ion** is an atom with a net charge. **Ionization** means removing an electron, which makes the ion more positive.

> [!question] Entry Prediction  
> Write down an answer and a one-sentence reason for each.
>
> 1. Boron (B) has one more proton than beryllium (Be). Is B's outermost electron harder or easier to remove than Be's?
> 2. When a lone sodium atom loses its outer electron, is energy absorbed or released?

> [!check]- Answer & Why
>
> 1. **Easier.** B needs 801 kJ/mol and Be needs 899 kJ/mol. B's outermost electron is in a 2p subshell, which is held less tightly than Be's 2s electrons. Counting protons alone misses this.
> 2. **Absorbed.** A negative electron is being pulled away from a positive ion, and separating opposite charges always costs energy.
>
> If you missed either one, keep your reason in mind. The sections below test it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: knocking an electron off sodium

Shine light on a gas of separate sodium atoms. Long-wavelength light does not knock any electrons off. Once the wavelength is about **241 nm** (ultraviolet) or shorter, free electrons appear. One photon must carry at least enough energy to free one electron.

**Worked Example 1: from one atom to one mole**

*Step 1. Find the energy per atom*, because one photon acts on one atom.

$$
E = \frac{hc}{\lambda} = \frac{(6.626\times10^{-34}\ \text{J·s})(2.998\times10^{8}\ \text{m/s})}{241\times10^{-9}\ \text{m}} = 8.24\times10^{-19}\ \text{J per atom}
$$

*Step 2. Scale to one mole*, because chemists weigh out moles, not single atoms.

$$
8.24\times10^{-19}\,\frac{\text{J}}{\text{atom}} \times \frac{6.022\times10^{23}\ \text{atoms}}{1\ \text{mol}} \times \frac{1\ \text{kJ}}{1000\ \text{J}} = 496\ \text{kJ/mol}
$$

*Step 3. Write the balanced change*, so it is clear what the number belongs to.

$$
\text{Na}(g) \rightarrow \text{Na}^+(g) + e^- \qquad \Delta E = +496\ \text{kJ/mol}
$$

Check: there is 1 Na on each side. The charge is $0$ on the left and $(+1)+(-1)=0$ on the right. $\Delta E$ means "energy change", and the plus sign means energy goes **in**.

> [!question] Faded Example 1  
> Potassium needs 419 kJ/mol to lose its outer electron. Find (a) the energy in J per atom and (b) the longest wavelength that can do the job.  
> Start: $419\ \text{kJ/mol} = 4.19\times10^{5}\ \text{J/mol}$. You finish.

> [!check]- Answer & Why  
> (a) $\dfrac{4.19\times10^{5}\ \text{J/mol}}{6.022\times10^{23}\ \text{atoms/mol}} = 6.96\times10^{-19}\ \text{J per atom}$. You **divide** by Avogadro's constant because one atom gets a tiny share of the mole's energy.
>
> (b) $\lambda = hc/E = \dfrac{1.986\times10^{-25}\ \text{J·m}}{6.96\times10^{-19}\ \text{J}} = 2.85\times10^{-7}\ \text{m} = 285\ \text{nm}$. Less energy is needed than for Na, so a longer wavelength is enough.

#### The name for this quantity

The **first ionization energy** ($IE_1$) is the minimum energy needed to remove the most loosely held electron from each atom in one mole of **gaseous** atoms.

"Gaseous" matters. The atoms are far apart, so no neighbors add extra pulls, and the number describes the atom alone.

#### Representational: the pattern across a row

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" width="100%" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>(svg_diagram) First ionization energy from lithium to sodium</title>  
<text x="320" y="18" text-anchor="middle" font-size="14">(svg_diagram) First ionization energy, Li to Na</text>  
<text x="8" y="36">IE₁ (kJ/mol)</text>  
<g stroke="currentColor" stroke-opacity="0.2"><line x1="60" y1="240.9" x2="615" y2="240.9" /><line x1="60" y1="181.8" x2="615" y2="181.8" /><line x1="60" y1="122.7" x2="615" y2="122.7" /><line x1="60" y1="63.6" x2="615" y2="63.6" /></g>  
<g text-anchor="end"><text x="52" y="245">500</text><text x="52" y="186">1000</text><text x="52" y="127">1500</text><text x="52" y="68">2000</text><text x="52" y="304">0</text></g>  
<line x1="60" y1="300" x2="615" y2="300" stroke="currentColor" />  
<line x1="60" y1="45" x2="60" y2="300" stroke="currentColor" />  
<polyline points="90,238.5 152,193.8 215,205.3 277,171.7 340,134.3 402,144.7 465,101.3 527,54.1 590,241.4" fill="none" stroke="currentColor" stroke-width="2" />  
<g><circle cx="90" cy="238.5" r="4" /><circle cx="152" cy="193.8" r="4" /><circle cx="215" cy="205.3" r="4" /><circle cx="277" cy="171.7" r="4" /><circle cx="340" cy="134.3" r="4" /><circle cx="402" cy="144.7" r="4" /><circle cx="465" cy="101.3" r="4" /><circle cx="527" cy="54.1" r="4" /><circle cx="590" cy="241.4" r="4" /></g>  
<g text-anchor="middle"><text x="90" y="228">520</text><text x="152" y="183">899</text><text x="215" y="222">801</text><text x="215" y="238">dip: 2p begins</text><text x="277" y="161">1086</text><text x="340" y="123">1402</text><text x="402" y="162">1314</text><text x="402" y="178">dip: first 2p pair</text><text x="465" y="90">1681</text><text x="527" y="43">2081</text><text x="590" y="230">496</text><text x="575" y="264">new shell (n = 3)</text><text x="90" y="318">Li</text><text x="152" y="318">Be</text><text x="215" y="318">B</text><text x="277" y="318">C</text><text x="340" y="318">N</text><text x="402" y="318">O</text><text x="465" y="318">F</text><text x="527" y="318">Ne</text><text x="590" y="318">Na</text></g>  
</svg>

Read the graph in three passes:

- **Overall climb** from Li to Ne.
- **Two small dips**, at B and at O.
- **A crash** from Ne to Na.

Going down a group also lowers $IE_1$: Li 520, Na 496, K 419 kJ/mol.

#### Abstract: the invariant rule

> A more tightly held electron costs more energy to remove. Larger $Z_{\text{eff}}$ and smaller distance $r$ mean a tighter hold. Then check **which subshell** the electron leaves and **whether it was paired**.

### First-Principles Mechanism & Misconceptions

#### Why the trend happens

```mermaid
flowchart TD
    A["Nuclear charge Z minus shielding"] --> B["Effective nuclear charge Zeff"]
    C["Shell number n"] --> D["Distance r"]
    B --> E["Attraction on outer electron, scales as Zeff / r²"]
    D --> E
    E --> F["Ionization energy"]
    G["Electron is in p rather than s: less penetration"] -->|lowers| F
    H["Electron shares an orbital: extra repulsion"] -->|lowers| F
```

**Across a period:** protons are added, but electrons in the same shell shield poorly. $Z_{\text{eff}}$ rises, $r$ shrinks, and $IE_1$ generally rises.

**Down a group:** added core shells keep $Z_{\text{eff}}$ roughly steady, while the outer electron sits farther out. $IE_1$ falls.

#### Why the two dips happen

| Atom | 2s | 2p boxes | Electron removed | $IE_1$ (kJ/mol) |
| --- | --- | --- | --- | --- |
| Be | ↑↓ | ☐ ☐ ☐ | a 2s electron | 899 |
| B | ↑↓ | ↑ ☐ ☐ | the 2p electron | 801 |
| N | ↑↓ | ↑ ↑ ↑ | an unpaired 2p electron | 1402 |
| O | ↑↓ | ↑↓ ↑ ↑ | the **paired** 2p electron | 1314 |

**Worked Example 2: Be → B**

1. B has one more proton, which by itself favors a higher $IE_1$.
2. But B's extra electron must go into 2p, since 2s is full.
3. A 2p electron penetrates toward the nucleus less than a 2s electron, so the 2s pair shields it well. It starts at a higher energy.
4. The subshell effect outweighs the extra proton, so $IE_1$ **falls**.

> [!question] Faded Example 2: N → O  
> Step 1: O has one more proton than N, which favors a higher $IE_1$.  
> Step 2: The electron removed from each is in the ______ subshell, so the cause differs from Be → B.  
> Step 3: In O, the removed electron ______.  
> Step 4: Therefore ______.

> [!check]- Answer & Why  
> Step 2: **2p** in both, so a subshell change cannot explain this dip.  
> Step 3: It **shares an orbital** with another electron. Two electrons in the same region of space repel more strongly.  
> Step 4: The repulsion raises its energy, so less added energy frees it, and $IE_1$ **falls** despite the extra proton. Hund's rule is why N has no such pair: its three 2p electrons occupy separate orbitals.

#### Removing more than one electron

The **second ionization energy** ($IE_2$) removes an electron from the $+1$ ion, $IE_3$ from the $+2$ ion, and so on. These are **successive ionization energies**. Each is larger than the one before, because the remaining electrons are held by an increasingly positive ion with less repulsion among them.

The key clue is a **huge jump**. It appears when the valence electrons run out and the next electron must come from a core shell, much closer to the nucleus and far less shielded.

**Worked Example 3: Na and Mg** (kJ/mol)

|  | $IE_1$ | $IE_2$ | $IE_3$ |
| --- | --- | --- | --- |
| Na, [Ne]3s¹ | 496 | **4562** | 6910 |
| Mg, [Ne]3s² | 738 | 1451 | **7733** |

1. Compare neighbors as ratios. For Na, $4562/496 \approx 9.2$, then $6910/4562 \approx 1.5$.
2. The big jump comes **after 1** removal, so Na has 1 valence electron.
3. For Mg, $1451/738 \approx 2.0$, then $7733/1451 \approx 5.3$. The jump comes **after 2**, so Mg has 2 valence electrons.

The cause for Na: its second electron comes from $n=2$. It is closer, and only the two $n=1$ electrons count as core shielding for it, so it feels a far larger $Z_{\text{eff}}$.

> [!question] Faded Example 3: boron  
> B has $IE_1$ to $IE_4$ = 801, 2427, 3660, 25026 kJ/mol. The first ratio is $2427/801 \approx 3.0$. Calculate the other two, locate the core jump, and give the valence count.

> [!check]- Answer & Why  
> $3660/2427 \approx 1.5$ and $25026/3660 \approx 6.8$. The largest jump is after the **3rd** removal, so B has **3 valence electrons** (2s²2p¹). The fourth comes from 1s.
>
> The ratio of 3.0 is a smaller step, partly from moving from a 2p electron to a 2s electron. That is why you compare **all** the ratios before deciding.

**Boundary:** counting valence electrons this way is reliable for s- and p-block elements. In the d-block, the subshells are close in energy and the jumps are less clear.

#### Mole-to-mass: paying for two electrons

**Worked Example 4.** How much energy converts 1.00 g of Mg(g) into Mg²⁺(g)?

*Balance by adding the two steps*, since the second electron can only leave after the first:

$$
\text{Mg}(g)\rightarrow\text{Mg}^{+}(g)+e^- \quad (+738)
$$

$$
\text{Mg}^{+}(g)\rightarrow\text{Mg}^{2+}(g)+e^- \quad (+1451)
$$

$$
\text{Mg}(g)\rightarrow\text{Mg}^{2+}(g)+2e^- \quad (+2189\ \text{kJ/mol})
$$

Check: 1 Mg on each side, and charge $0 = (+2) + 2(-1)$.

*Convert mass to moles, then moles to energy:*

$$
1.00\ \text{g Mg}\times\frac{1\ \text{mol Mg}}{24.31\ \text{g}}\times\frac{2189\ \text{kJ}}{1\ \text{mol Mg}} = 90.0\ \text{kJ absorbed}
$$

> [!question] Faded Example 4  
> What mass of Na(g) can be converted to Na⁺(g) by 25.0 kJ? Write the balanced equation, then run the chain backward: kJ → mol → g. ($M_{\text{Na}} = 22.99$ g/mol)

> [!check]- Answer & Why  
> $\text{Na}(g)\rightarrow\text{Na}^+(g)+e^-$
>
> $25.0\ \text{kJ}\times\dfrac{1\ \text{mol Na}}{496\ \text{kJ}}\times\dfrac{22.99\ \text{g}}{1\ \text{mol Na}} = 1.16\ \text{g Na}$
>
> The energy factor is flipped so that kJ cancels. The equation tells you that 496 kJ belongs to 1 mol of Na atoms.

#### Misconception 1: "Removing an electron releases energy because atoms want full shells"

**Predict:** Na⁺ has the same electron arrangement as neon. Does Na(g) therefore give off energy when it becomes Na⁺(g)?

**Refute:** No. It absorbs 496 kJ/mol. Every ionization energy of a neutral atom or positive ion is positive.

**Repair:** Atoms do not want anything. A negative electron is attracted to the positive ion left behind, so separating them costs energy. In other processes, the Na⁺ can later move close to a negative ion, and *that separate step* releases energy. Keep the two steps in separate accounts.

#### Electron affinity: adding an electron

**Electron affinity** (EA) is the energy change when each atom in one mole of gaseous atoms gains an electron:

$$
X(g) + e^- \rightarrow X^-(g)
$$

In this course, **negative EA means energy is released**, and positive means energy must be supplied. Many reference tables use the opposite sign by listing "energy released" as positive, so always check the convention.

| Atom | Li | Be | B | C | N | O | F | Ne | Cl |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EA (kJ/mol) | −60 | >0 | −27 | −122 | >0 | −141 | −328 | >0 | −349 |

">0" means the gaseous negative ion is not stable and readily loses the extra electron.

The sign reflects a competition. The nucleus attracts the newcomer, which lowers energy. The electrons already present repel it, which raises energy. Where the newcomer must go also matters.

**Worked Example 5: two positive cases and a mass calculation**

- **Be:** 2s is full, so the newcomer must enter the higher, well-shielded 2p.
- **Ne:** shell 2 is full, so the newcomer must enter shell 3, far out and strongly shielded.

For 5.00 g of Cl atoms, with $\text{Cl}(g)+e^-\rightarrow\text{Cl}^-(g)$:

$$
5.00\ \text{g}\times\frac{1\ \text{mol Cl}}{35.45\ \text{g}}\times\frac{-349\ \text{kJ}}{1\ \text{mol Cl}} = -49.2\ \text{kJ}
$$

So 49.2 kJ is released. The entity counted is Cl **atoms**, not Cl₂ molecules.

> [!question] Faded Example 5  
> C has EA = −122, but its neighbor N has EA > 0. C is 2p² and N is 2p³. Where must the added electron go in each, and why does that matter?

> [!check]- Answer & Why  
> In **C**, it can enter an **empty** 2p orbital, and the attraction wins. In **N**, all three 2p orbitals already hold one electron, so it must **pair**. The added repulsion is enough to cancel the benefit of the attraction. This is the same pairing effect that lowers O's $IE_1$.

#### Boundary: EA is not a clean trend

$Z_{\text{eff}}$ and distance alone suggest that small F should release more energy than larger Cl. The data show the reverse: F is −328 and Cl is −349. The usual explanation is that F's compact $n=2$ shell crowds the newcomer, so repulsion is strong. Cl's $n=3$ shell is roomier.

Use $Z_{\text{eff}}$ and distance as a first guess for EA, then expect exceptions.

#### Misconception 2: "EA is just IE with the sign flipped"

**Predict:** Cl has $IE_1 = +1251$ kJ/mol. Is its EA therefore −1251 kJ/mol?

**Refute:** No. It is −349 kJ/mol.

**Repair:** The two processes end at **different species**.

```mermaid
flowchart LR
    A["Cl(g)"] -->|"remove e⁻: IE₁ = +1251"| P["Cl⁺(g) + e⁻"]
    A -->|"add e⁻: EA = −349"| N["Cl⁻(g)"]
    N -->|"remove that e⁻ again: +349"| A
```

Flipping a sign is valid only for the **exact reverse** of a process. The reverse of adding an electron to Cl is removing one from **Cl⁻**, not from Cl.

### Contrasting Cases

| Comparison | Lower removal energy | Deciding cause |
| --- | --- | --- |
| Li (520) vs Na (496) | Na | Electron is in a farther shell |
| Be (899) vs B (801) | B | 2p instead of 2s |
| N (1402) vs O (1314) | O | Paired electron |
| $IE_2$: Na (4562) vs Mg (1451) | Mg | Na must break into its core, Mg still has a valence electron |

**Non-examples: these are not ionization energies**

| Process | Why it does not qualify |
| --- | --- |
| Na(g) absorbs light and its electron moves to a higher level | The electron never leaves the atom |
| Na(s) → Na⁺(g) + e⁻ | Starts from solid, so the energy also includes freeing the atom from its neighbors |
| Cl(g) + e⁻ → Cl⁻(g) | Makes an ion by **gaining** an electron, so it is EA |

### Exit Check (Unassisted Production)

Close the sections above and write each answer by hand before opening its key.

> [!question] 1. Mechanism recall and prediction  
> Across Na → Ar, $IE_1$ mostly rises. Name the **two** neighboring pairs where you expect a drop, and give the cause of each using shielding, penetration, or pairing.

> [!check]- Answer & Why  
> **Mg → Al** (738 → 578): Al's electron leaves 3p, which penetrates less than 3s and is shielded by the 3s pair.
>
> **P → S** (1012 → 1000): S is the first in the row with a paired 3p electron, and the repulsion makes it easier to remove. This dip is small.
>
> The pattern repeats because elements in the same group share a valence configuration.

> [!question] 2. Discrimination  
> (a) Which has the larger $IE_2$, K or Ca? Why?  
> (b) Write the equations for $IE_1$ of F and EA of F. Then write the equation whose $\Delta E$ is +328 kJ/mol.

> [!check]- Answer & Why  
> (a) **K** (3052 vs 1145 kJ/mol). After one removal, K has only core electrons left, so the next comes from a closer, less shielded shell. Ca still has a 4s valence electron.
>
> (b) $IE_1$: F(g) → F⁺(g) + e⁻. EA: F(g) + e⁻ → F⁻(g), −328. The +328 process is **F⁻(g) → F(g) + e⁻**, the exact reverse of EA. It is not F's $IE_1$, which starts from a different species.

> [!question] 3. Novel transfer  
> (a) A period-3 element has $IE_1$ to $IE_5$ = 787, 1577, 3232, 4356, 16091 kJ/mol. Identify it.  
> (b) Rank the energy needed to remove one electron from Na⁺, Ne, and F⁻, and explain.

> [!check]- Answer & Why  
> (a) The successive ratios are about 2.0, 2.0, 1.3, and **3.7**. The largest jump is after the 4th removal, so there are 4 valence electrons: **silicon**.
>
> (b) **Na⁺ > Ne > F⁻** (4562, 2081, 328 kJ/mol). All three have 10 electrons in the same arrangement. More protons with the same shielding electrons means a tighter hold and a smaller radius.

> [!question] 4. Critique a claim  
> "Oxygen wants a full shell, so it releases energy when it gains its first **and** second electrons." Evaluate this claim.

> [!check]- Answer & Why  
> The first addition does release energy (−141 kJ/mol). The second, O⁻(g) + e⁻ → O²⁻(g), **requires** several hundred kJ/mol, because a negative electron is being pushed onto an already negative ion.
>
> A similar electron arrangement to neon does not guarantee an energy release. This also marks a limit on "removal always costs": an isolated O²⁻(g) is unstable and **releases** energy when it loses an electron.

> [!question] 5. Spiral link: mole-to-mass by hand  
> What mass of Ca(g) can be converted completely to Ca²⁺(g) by 75.0 kJ? How many moles of electrons come off? Use $IE_1 = 590$, $IE_2 = 1145$ kJ/mol, and $M = 40.08$ g/mol. Show the balanced equation.

> [!check]- Answer & Why  
> $\text{Ca}(g)\rightarrow\text{Ca}^{2+}(g)+2e^-$, with $\Delta E = 590+1145 = +1735$ kJ/mol. Atoms and charge balance.
>
> $75.0\ \text{kJ}\times\dfrac{1\ \text{mol Ca}}{1735\ \text{kJ}} = 0.04323\ \text{mol Ca}$
>
> $0.04323\ \text{mol}\times 40.08\ \text{g/mol} = \mathbf{1.73\ g\ Ca}$
>
> $0.04323\ \text{mol Ca}\times\dfrac{2\ \text{mol } e^-}{1\ \text{mol Ca}} = \mathbf{0.0865\ mol}\ e^-$
>
> Both energies are needed because each Ca atom loses two electrons. Using only $IE_1$ would overstate the mass about threefold.

### Retention Anchors

**Primitives**

- $IE_1$: X(g) → X⁺(g) + e⁻. It is always positive for a neutral atom.
- Successive $IE$: each removal costs more than the last.
- EA: X(g) + e⁻ → X⁻(g). It can be negative (released) or positive (required).
- $\text{kJ/mol} = (\text{J per atom}) \times N_A \div 1000$

**Causal edges**

- Higher $Z_{\text{eff}}$ and smaller $r$ → tighter hold → higher $IE$.
- p rather than s → less penetration → lower $IE$ (Be → B).
- Paired electron → more repulsion → lower $IE$ (N → O).
- Valence electrons used up → core shell → huge jump.
- Attraction versus repulsion and orbital availability → irregular EA (Cl beats F).

**Refuted**

- ✗ "Atoms release energy to lose electrons and get full shells." ✓ Removal from a neutral atom or positive ion costs energy.
- ✗ "EA is IE with a flipped sign." ✓ They connect the atom to different ions.
