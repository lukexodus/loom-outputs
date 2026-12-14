## Line Spectra and Energy Levels: The Evidence for Quantization

### Advance Organizer

**The problem.** You know an atom has a tiny positive nucleus with negative electrons outside it. That does not yet say **what energies an electron is allowed to have**. Light from glowing gases answers this.

**Where it fits.** Atom parts → counting atoms in moles → **electron energies (you are here)** → how electrons are arranged → periodic trends → bonding.

**What you need first:**

| Prerequisite | One-sentence refresher | Why this unit needs it |
| --- | --- | --- |
| Atom structure | A positive nucleus attracts negative electrons. | The attraction holds the electron. |
| Potential energy | Systems tend toward lower energy, and pulling attracting charges apart takes energy. | Explains "up" and "down" jumps. |
| Waves | $c = \lambda\nu$: speed of light = wavelength × frequency. | Links colour to frequency. |
| The mole | 1 mol = $6.022\times10^{23}$ items. | Scales one atom up to lab amounts. |

**Colour as a number.** Each single colour of light has a wavelength, given in nanometres (1 nm = $10^{-9}$ m). Visible light runs from about 400 nm (violet) through blue, green, yellow and orange to about 700 nm (red). Shorter than this is ultraviolet (UV), and longer is infrared (IR).

**Your learning arc:** colour → wavelength → energy of light → energy levels in an atom. We need energy of light *before* levels, because light is how we measure the levels.

---

> [!question] Entry Prediction  
> A sealed glass tube holds a little hydrogen gas. Electricity makes it glow pinkish. You pass the glow through a prism, a device that spreads light out by wavelength. What will you see?
>
> - **A.** A smooth, unbroken rainbow
> - **B.** A few thin bright lines with darkness between them
> - **C.** One single line
>
> Write your choice and one reason before opening the answer.

> [!check]- Answer & Why  
> **B.** Hydrogen gives a few sharp lines. The pinkish glow is a *mixture* of those few colours, and your eye blends them. If you chose A, you made a very reasonable guess from everyday glowing objects. The rest of this unit shows why separate gas atoms behave differently.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Look at the light (concrete)

A **spectrum** is light spread out by wavelength. **Emission** means light given off. A **continuous spectrum** has every wavelength in a range. A **line spectrum** has only certain sharp wavelengths.

**Figure 1: Continuous spectrum compared with two line spectra (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 265" width="100%" role="img">  
<title>Continuous versus line spectra (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="80" y="18">Hot solid filament: continuous</text>  
<rect x="80" y="25" width="520" height="36" fill="url(#u26rainbow)" />  
<text x="80" y="88">Hydrogen gas: lines</text>  
<rect x="80" y="95" width="520" height="36" fill="`#000000`" />  
<rect x="96" y="95" width="3" height="36" fill="`#9b30ff`" />  
<rect x="138" y="95" width="3" height="36" fill="`#5a4bff`" />  
<rect x="228" y="95" width="3" height="36" fill="`#00d5ff`" />  
<rect x="522" y="95" width="3" height="36" fill="`#ff2a00`" />  
<text x="97" y="146" text-anchor="middle">410</text>  
<text x="140" y="146" text-anchor="middle">434</text>  
<text x="229" y="146" text-anchor="middle">486</text>  
<text x="524" y="146" text-anchor="middle">656</text>  
<text x="80" y="173">Sodium gas: lines</text>  
<rect x="80" y="180" width="520" height="36" fill="`#000000`" />  
<rect x="406" y="180" width="4" height="36" fill="`#ffd000`" />  
<text x="408" y="231" text-anchor="middle">589</text>  
<line x1="80" y1="240" x2="600" y2="240" stroke="currentColor" />  
<text x="80" y="257" text-anchor="middle">400</text>  
<text x="253" y="257" text-anchor="middle">500</text>  
<text x="427" y="257" text-anchor="middle">600</text>  
<text x="600" y="257" text-anchor="middle">700 nm</text>  
</g>  
</svg>

Each element has its own set of lines, so the set works as a **fingerprint**. An **emission line spectrum** identifies which element is glowing.

| Element | Main visible lines used here (nm) |
| --- | --- |
| Hydrogen | 410, 434, 486, 656 |
| Helium | 447, 502, 588, 668 |
| Sodium | 589, 590 (a very close pair) |

> [!question] Checkpoint 1  
> A glowing sample shows lines at 410, 434, 486, 589, 590 and 656 nm. What is in it, and how do you know?

> [!check]- Answer & Why  
> **Hydrogen and sodium.** Four lines match hydrogen's fingerprint and the close pair matches sodium's. In a mixture of separate atoms, each element contributes its own lines. Helium's 588 nm is near sodium's lines, but helium's other lines (447, 502, 668) are missing. Match the *whole set*, not one line.

#### Step 2: Turn colour into energy

Experiments show that light delivers energy in separate packets called **photons**. You can receive one photon or two, but never half of one. The energy of one photon is set by its frequency:

$$
E = h\nu = \frac{hc}{\lambda}
$$

The second form comes from substituting $\nu = c/\lambda$.

| Symbol | Meaning | Value |
| --- | --- | --- |
| $E$ | energy of **one** photon | in joules (J) |
| $h$ | Planck's constant, the fixed link between frequency and energy | $6.626\times10^{-34}$ J·s |
| $c$ | speed of light | $2.998\times10^{8}$ m/s |
| $\nu$ | frequency | in s⁻¹ |
| $\lambda$ | wavelength | in m |

A handy product: $hc = 1.9865\times10^{-25}$ J·m.

Because $\lambda$ is in the denominator, **shorter wavelength means more energy per photon**.

So a sharp line means that the atoms are giving out photons of **one particular energy**.

> [!question] Checkpoint 2  
> Without a calculator, which photon carries more energy, 450 nm or 650 nm? Then calculate both.

> [!check]- Answer & Why  
> **450 nm**, because $E$ is inversely proportional to $\lambda$.
>
> $$
> E_{450} = \frac{1.9865\times10^{-25}}{4.50\times10^{-7}} = 4.41\times10^{-19}\ \text{J}
> $$
>
>
>
> $$
> E_{650} = \frac{1.9865\times10^{-25}}{6.50\times10^{-7}} = 3.06\times10^{-19}\ \text{J}
> $$
>
> If your exponent was far off, check that you converted nm to m.

#### Step 3: Where does that one energy come from? (representational)

Picture a ladder with **unevenly spaced** rungs. You can stand on a rung but not between rungs.

- Each rung is an allowed electron energy, called an **energy level**, numbered $n = 1, 2, 3, \dots$
- $n = 1$ is the lowest, called the **ground state**.
- Any higher level is an **excited state**.
- A jump between levels is a **transition**.

Energy that can take only certain values is called **quantized**.

**Figure 2: Hydrogen energy levels, with heights drawn to scale (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 375" width="100%" role="img">  
<title>Hydrogen energy level ladder (svg_diagram)</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor" stroke="none">  
<line x1="100" y1="30" x2="420" y2="30" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="100" y1="50" x2="420" y2="50" stroke="currentColor" />  
<line x1="100" y1="66" x2="420" y2="66" stroke="currentColor" />  
<line x1="100" y1="110" x2="420" y2="110" stroke="currentColor" />  
<line x1="100" y1="350" x2="420" y2="350" stroke="currentColor" />  
<text x="20" y="32">n = ∞</text>  
<text x="20" y="52">n = 4</text>  
<text x="20" y="70">n = 3</text>  
<text x="20" y="114">n = 2</text>  
<text x="20" y="354">n = 1</text>  
<text x="432" y="32">0</text>  
<text x="432" y="52">−1.36</text>  
<text x="432" y="70">−2.42</text>  
<text x="432" y="114">−5.45</text>  
<text x="432" y="354">−21.79</text>  
<text x="420" y="372">× 10⁻¹⁹ J</text>  
<line x1="180" y1="110" x2="180" y2="342" stroke="currentColor" stroke-width="2" />  
<polygon points="175,340 185,340 180,350" />  
<text x="192" y="235">2 → 1: 122 nm (UV)</text>  
<line x1="320" y1="66" x2="320" y2="102" stroke="currentColor" stroke-width="2" />  
<polygon points="315,100 325,100 320,110" />  
<text x="332" y="92">3 → 2: 656 nm (red)</text>  
</g>  
</svg>

**Why are the energies negative?** Zero is defined as the electron infinitely far from the nucleus and at rest. An electron held by the nucleus needs energy *added* to get there, so it sits **below** zero. The level energy is the total of the attraction's potential energy and the electron's energy of motion (kinetic energy).

#### Step 4: The invariant rule (abstract)

When an electron drops, the energy it loses leaves as one photon:

$$
E_{\text{photon}} = E_{\text{higher}} - E_{\text{lower}} = \frac{hc}{\lambda}
$$

For hydrogen, Niels Bohr's 1913 model gives each level:

$$
E_n = -\frac{2.179\times10^{-18}\ \text{J}}{n^2}
$$

The first rule is energy conservation and applies to atoms generally. The second is a specific formula with a limited range, covered below.

---

### Worked Example A: The red line of hydrogen

**Task:** For the $3 \to 2$ drop, find the wavelength and the energy per mole of photons.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Upper level | $E_3 = -2.179\times10^{-18}/9 = -2.4211\times10^{-19}$ J | Find where the electron starts. |
| 2. Lower level | $E_2 = -2.179\times10^{-18}/4 = -5.4475\times10^{-19}$ J | Find where it lands. |
| 3. Gap | $E_3 - E_2 = 3.0264\times10^{-19}$ J | The photon carries exactly what the electron lost. |
| 4. Wavelength | $\lambda = \dfrac{1.9865\times10^{-25}}{3.0264\times10^{-19}} = 6.564\times10^{-7}$ m $= 656.4$ nm | Turn energy into the measurable line position. |
| 5. Per mole | $(3.0264\times10^{-19}\ \text{J})(6.022\times10^{23}\ \text{mol}^{-1}) = 182.2$ kJ/mol | Scale one photon to 1 mol of photons. |
| 6. Sanity check | 656 nm is red | The measured line is 656.3 nm. |

Note the unit change in step 5: divide joules by 1000 to get kilojoules.

### Worked Example B: From a mass of gas to total energy

**Task:** 1.008 mg of H₂ is split into atoms. Assume, to keep the counting simple, that each atom then emits exactly one $3\to2$ photon. How much energy leaves as red light?

**1. Balance the change.** The electricity breaks molecules into atoms:

$$
\text{H}_2(g) \rightarrow 2\,\text{H}(g)
$$

Atom tally: 2 H on the left, 2 H on the right.

**2. Mass → moles of H₂** (1.008 mg = $1.008\times10^{-3}$ g):

$$
1.008\times10^{-3}\ \text{g} \times \frac{1\ \text{mol H}_2}{2.016\ \text{g}} = 5.000\times10^{-4}\ \text{mol H}_2
$$

**3. Coefficients → moles of H atoms:**

$$
5.000\times10^{-4}\ \text{mol H}_2 \times \frac{2\ \text{mol H}}{1\ \text{mol H}_2} = 1.000\times10^{-3}\ \text{mol H}
$$

**4. Atoms → photons → energy** (one photon per atom):

$$
1.000\times10^{-3}\ \text{mol photons} \times 182.2\ \frac{\text{kJ}}{\text{mol}} = 0.1822\ \text{kJ} = 182.2\ \text{J}
$$

This counts only the red light. It does not include the energy used to break the H₂ molecules.

### Faded Example: You finish it

> [!question] Faded Step: the $4 \to 2$ line  
> Fill in each blank.
>
> 1. $E_4 = -2.179\times10^{-18}/\_\_\_ = \_\_\_$ J
> 2. $E_2 = -5.4475\times10^{-19}$ J
> 3. Gap $= \_\_\_$ J
> 4. $\lambda = hc/\text{gap} = \_\_\_$ nm, colour: ___
> 5. Per mole of photons: ___ kJ/mol
> 6. Compared with $3\to2$, the gap is larger, so the wavelength is ___.

> [!check]- Answer & Why
>
> 1. $E_4 = -2.179\times10^{-18}/16 = -1.3619\times10^{-19}$ J
> 2. Gap $= 4.0856\times10^{-19}$ J (higher minus lower)
> 3. $\lambda = 486.2$ nm, blue-green
> 4. $246.0$ kJ/mol
> 5. **Shorter**, because energy and wavelength are inversely related.
>
> A negative gap means you subtracted in the wrong order. If the levels themselves feel unclear, return to Figure 2 before going on.

---

### First-Principles Mechanism & Misconceptions

#### The causal chain

```mermaid
flowchart TD
    A["Energy supplied by electricity or flame"] --> B["Electron moves to a higher level"]
    B --> C["Electron drops to a lower level"]
    C --> D["One photon carries away the energy gap"]
    E["Only certain levels exist"] --> F["Only certain gaps exist"]
    F --> D
    D --> G["Wavelength = hc / gap"]
    G --> H["A sharp line at that wavelength"]
```

The nucleus attracts the electron, so lifting the electron to a higher level costs energy. It can then fall to a lower, more stable level. Energy is conserved, so the difference must go somewhere, and here it leaves as light.

A tube contains a huge number of atoms. Different atoms make different drops at the same moment, so you see several lines at once.

**What this does not yet explain:** *why* only certain levels exist. Bohr set that up as a rule because it reproduced the measurements. The next unit gives the reason.

#### Misconception 1: "Electrons can have any energy"

> [!question] Predict  
> Suppose an electron in an atom *could* have any energy. What would the hydrogen spectrum look like?

> [!check]- Answer & Why  
> **Predict:** Drops of every size would be possible, giving photons of every energy and so a continuous spread.
>
> **Refute:** Hydrogen gas shows sharp lines with darkness between them. No photons at, for example, 550 nm come from hydrogen atoms.
>
> **Repair:** Only certain energies are allowed *inside the atom*, so only certain differences can be emitted. A hot solid does give a continuous spectrum, because its closely packed atoms affect one another and vastly more energy values become available.

#### Misconception 2: "Every downward jump gives the same colour"

> [!question] Predict  
> $2\to1$, $3\to2$ and $4\to3$ are each "one step down". Do they give the same colour?

> [!check]- Answer & Why  
> **No.**
>
| Drop | Gap (J) | Wavelength | Region | kJ/mol |
| --- | --- | --- | --- | --- |
| $2\to1$ | $1.634\times10^{-18}$ | 121.6 nm | UV | 984.1 |
| $3\to2$ | $3.026\times10^{-19}$ | 656.4 nm | red | 182.2 |
| $4\to3$ | $1.059\times10^{-19}$ | 1875 nm | IR | 63.8 |
>
> **Repair:** Colour depends on the **size of the gap**, not the number of steps. The rungs crowd together as $n$ rises. A colour belongs to a *pair* of levels, not to a single level.

#### Boundary conditions: when the model works

| Idea | Where it holds | Where it breaks |
| --- | --- | --- |
| Discrete levels; photon energy = gap | Atoms generally | Levels alone do not tell you which gap formula to use. |
| Sharp line spectrum | Thin gas of separate atoms | Hot solids give continuous light. |
| $E_n$ formula | **One-electron** species: H, He⁺, Li²⁺ | Two or more electrons also repel each other, which the formula ignores. |
| Electron circling on fixed paths | A historical picture only | It is **wrong**, even for hydrogen. Keep Bohr's energies and drop the paths. |

For one-electron species with nuclear charge $Z$ (the atomic number):

$$
E_n = -\frac{(2.179\times10^{-18}\ \text{J})\,Z^2}{n^2}
$$

A larger positive charge attracts the electron more strongly, so the levels lie deeper. In Bohr's calculation the dependence is $Z^2$. For He⁺ ($Z=2$), every gap is 4 times hydrogen's, so its $3\to2$ light is at 164.1 nm, in the UV.

---

### Contrasting Cases

| Case | What happens | Line emission from atoms? | Deciding feature |
| --- | --- | --- | --- |
| Hydrogen tube | Drops between hydrogen's levels | **Yes** | Separate gas atoms |
| Sodium in a flame | Yellow 589 and 590 nm light | **Yes** | Separate atoms with a different set of levels |
| Glowing metal filament (non-example) | Continuous spread | **No** | Atoms packed in a solid |
| H electron going $1\to2$ (non-example) | Energy is taken in | **No** | An upward jump absorbs energy |

> [!question] Checkpoint 3  
> Many hydrogen atoms have electrons excited to $n=4$. How many different emission lines can the sample produce as the electrons return to $n=1$ by all possible routes? List them.

> [!check]- Answer & Why  
> **Six:** $4\to3$, $4\to2$, $4\to1$, $3\to2$, $3\to1$, $2\to1$.  
> Each pair of levels has its own gap. One atom follows only one route, but a large sample follows all of them. Four levels therefore give six lines, so "one level, one colour" cannot be right.

---

### Exit Check (Unassisted Production)

Answer all five on paper before opening any key. You may use the constants above.

> [!question] 1. Mechanism recall  
> In three or four sentences, explain why a heated or electrified gas emits only certain colours.

> [!check]- Answer & Why  
> A complete answer links these: (1) electrons in an atom can have only certain energies; (2) supplied energy raises an electron to a higher level; (3) when it drops, one photon carries away the energy difference; (4) only certain differences exist, so only certain wavelengths $\lambda = hc/\text{gap}$ appear. If you wrote only "because energy is quantized", add the step from **gap** to **photon** to **wavelength**.

> [!question] 2. Discrimination  
> Rank hydrogen's $3\to2$ and $2\to1$ emissions by photon energy, frequency and wavelength. Which can you see?

> [!check]- Answer & Why  
> **Energy:** $2\to1 > 3\to2$. **Frequency:** $2\to1 > 3\to2$. **Wavelength:** $3\to2 > 2\to1$.  
> Only $3\to2$ (656 nm) is visible; $2\to1$ (122 nm) is UV. The $2\to1$ gap is 5.4 times larger. Frequency follows energy, while wavelength runs the opposite way.

> [!question] 3. Novel transfer  
> An **invented** atom has only three levels: $-8.0$, $-5.0$ and $-3.5$ (all $\times10^{-19}$ J). Predict every emission wavelength and say which are visible.

> [!check]- Answer & Why  
> Take each pair, higher minus lower:
>
| Drop | Gap (J) | $\lambda$ | Visible? |
| --- | --- | --- | --- |
| middle → bottom | $3.0\times10^{-19}$ | 662 nm | Yes, red |
| top → bottom | $4.5\times10^{-19}$ | 441 nm | Yes, blue-violet |
| top → middle | $1.5\times10^{-19}$ | 1300 nm | No, IR |
>
> You did not need the hydrogen formula. "Photon energy = gap" works from any set of levels. The level values themselves are not photon energies.

> [!question] 4. Mole-to-mass derivation  
> 5.040 mg of H₂ is split into atoms. Assume each atom emits exactly one $2\to1$ photon. Write the balanced equation and find the total energy emitted, in kJ.

> [!check]- Answer & Why
>
> $$
> \text{H}_2 \rightarrow 2\,\text{H}
> $$
>
>
>
> $$
> \frac{5.040\times10^{-3}\ \text{g}}{2.016\ \text{g/mol}} = 2.500\times10^{-3}\ \text{mol H}_2
> $$
>
>
>
> $$
> 2.500\times10^{-3}\ \text{mol H}_2 \times \frac{2\ \text{mol H}}{1\ \text{mol H}_2} = 5.000\times10^{-3}\ \text{mol H}
> $$
>
>
>
> $$
> 5.000\times10^{-3}\ \text{mol} \times 984.1\ \text{kJ/mol} = 4.921\ \text{kJ}
> $$
>
> If you got half this value, you skipped the 2:1 mole ratio. Each molecule gives **two** atoms.

> [!question] 5. Boundary and spiral link  
> (a) Which of He, He⁺, Li and Li²⁺ can use the $E_n$ formula?  
> (b) Find the Li²⁺ $3\to2$ wavelength.  
> (c) Using charge and potential energy, explain why it is shorter than hydrogen's.

> [!check]- Answer & Why  
> **(a)** Only **He⁺ and Li²⁺**, which have one electron each. Neutral He has 2 and neutral Li has 3.
>
> **(b)** $Z=3$, so the gap is $9 \times 3.0264\times10^{-19} = 2.724\times10^{-18}$ J, giving $\lambda = 72.9$ nm (UV).
>
> **(c)** Lithium's +3 nucleus attracts the single electron more strongly than hydrogen's +1. The levels are deeper and the gaps larger, so each photon has more energy and a shorter wavelength.

**Ready to move on?** You are ready when you can do questions 1, 3 and 4 without looking back. If not, use this repair map:

| Trouble with | Go back to |
| --- | --- |
| Wavelength and energy | Step 2 |
| Which levels to subtract | Figure 2 and Worked Example A |
| Grams to moles to photons | Worked Example B |

---

### Retention Anchors

**Primitives**

- **Line spectrum:** the set of sharp wavelengths that fingerprints an element.
- **Photon:** one packet of light, with $E = h\nu = hc/\lambda$.
- **Energy level:** an allowed electron energy, $n = 1, 2, 3, \dots$
- **Hydrogen levels:** $E_n = -2.179\times10^{-18}\ \text{J}/n^2$

**Causal edges**

- Energy supplied → electron goes up.
- Electron drops → one photon carries away the gap.
- Discrete levels → discrete gaps → discrete lines.
- Bigger gap → higher frequency → shorter wavelength.
- Per photon × $6.022\times10^{23}$ → per mole of photons.

**Refuted misconceptions**

- ✗ "Electrons can have any energy." Sharp lines show that atoms have discrete levels.
- ✗ "All downward jumps give one colour." The gap sets the colour.
- ✗ "Electrons travel on Bohr's circular paths." Only the energy results are kept.

**Open question for the next unit:** why are only certain energies allowed?
