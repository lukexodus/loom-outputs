## Linking Voltage, Free Energy, and K

### Advance Organizer

**Where you are.** This unit joins two ideas you already hold. One is the voltage of a cell, $E^\circ_{\text{cell}}$ (Unit ch08.it04). The other is how far a reaction runs, measured by the equilibrium constant $K$ (Units ch06.it06 and ch03.it03). The bridge between them is the standard Gibbs energy change, $\Delta G^\circ$.

**Quick refreshers (one line each):**

- ch08.it04: $E^\circ_{\text{cell}} = E^\circ_{\text{cathode}} - E^\circ_{\text{anode}}$, using reduction potentials from a table, and the potential does *not* change when you multiply the equation by a number.
- ch06.it06: $\Delta G^\circ = -RT\ln K$, with $R = 8.314\ \text{J/(mol·K)}$ and $T$ in kelvin.
- ch03.it03: $\Delta G^\circ$ is the Gibbs energy change per mole of reaction *as written*, and $-\Delta G$ is the maximum non-expansion work the reaction can deliver.
- ch00.it09: voltage is energy per unit charge, so 1 volt = 1 joule per coulomb.

**The problem this unit solves.** A cell's voltage is easy to measure, but $K$ can be a number like $10^{37}$ that no one could measure directly by mixing chemicals. If you can convert a voltage into $\Delta G^\circ$ and then into $K$, a table of potentials tells you how far any redox reaction goes.

**What is new (three ideas):** the *Faraday constant*, the relation $\Delta G^\circ = -nFE^\circ$, and *converting $E^\circ$ to $K$*.

> [!question] Entry Prediction  
> The zinc–copper cell, $\text{Zn(s)} + \text{Cu}^{2+}\text{(aq)} \rightarrow \text{Zn}^{2+}\text{(aq)} + \text{Cu(s)}$, has $E^\circ_{\text{cell}} = +1.10\ \text{V}$. That is a modest voltage, about the same as a small battery.
>
> 1. Is $\Delta G^\circ$ positive or negative?
> 2. Is $K$ above or below 1?
> 3. Commit to a guess: is $K$ closer to 10, to 1000, or to something astronomically larger?

> [!check]- Answer & Why
>
> 1. **Negative.** A positive voltage means the reaction can push charge through a circuit and do work, so the system's Gibbs energy goes *down*.
> 2. **Above 1**, because a negative $\Delta G^\circ$ means $K > 1$ (from $\Delta G^\circ = -RT\ln K$).
> 3. **Astronomically larger: about $10^{37}$.** $K$ depends on $E^\circ$ through an exponential. Voltage is multiplied by a big conversion factor (about 78 per volt, for two electrons at 298 K) and then used as an exponent of $e$. So a "small" 1.10 V becomes an enormous $K$. This is the main intuition to take away: a *modest* voltage means a *very lopsided* equilibrium.

---

### Concrete-to-Abstract Model

#### Step 1: A grounded case (what actually moves)

In the zinc–copper cell, each zinc atom that reacts gives up 2 electrons. Those electrons travel through the wire to the copper side. One mole of reaction (as written) moves **2 moles of electrons** through the wire.

A mole of electrons carries a definite amount of charge. One electron carries $1.602\times10^{-19}\ \text{C}$, and a mole is $6.022\times10^{23}$ of them:

$$
F = (1.602\times10^{-19}\ \text{C})(6.022\times10^{23}\ \text{mol}^{-1}) \approx 96{,}485\ \text{C/mol e}^-
$$

This number is the **Faraday constant**, $F$: *the charge carried by one mole of electrons.* It is just a unit converter between "moles of electrons" and "coulombs", like molar mass converting between moles and grams.

#### Step 2: Energy = charge × voltage

You already know voltage is energy per charge, so charge × voltage = energy. For one mole of reaction in the zinc–copper cell:

| Quantity | Value | Why |
| --- | --- | --- |
| Moles of electrons moved ($n$) | 2 mol e⁻ per mol reaction | Counted from the balanced equation |
| Charge moved | $2 \times 96{,}485 = 192{,}970\ \text{C}$ | $n \times F$ |
| Energy per coulomb | 1.10 J/C | The cell's voltage, $E^\circ$ |
| Maximum electrical work | $192{,}970 \times 1.10 \approx 212{,}000\ \text{J}$ | charge × voltage |

#### Step 3: Connect to Gibbs energy

From ch03.it03, $-\Delta G$ is the *maximum non-expansion work* a reaction can do. Electrical work through a wire is non-expansion work. So the maximum electrical work *is* $-\Delta G^\circ$:

$$
\boxed{\Delta G^\circ = -nFE^\circ}
$$

The minus sign is not arbitrary. Work done *by* the system *lowers* the system's Gibbs energy. A positive $E^\circ$ means the cell delivers work, so $\Delta G^\circ$ is negative.

**Unit check:** $n$ in mol e⁻/mol rxn × $F$ in C/mol e⁻ × $E^\circ$ in J/C gives **J per mol rxn**, the same units as $\Delta G^\circ$.

#### Step 4: Chain to K

Both $-nFE^\circ$ and $-RT\ln K$ equal $\Delta G^\circ$, so set them equal:

$$
-nFE^\circ = -RT\ln K \quad\Longrightarrow\quad \ln K = \frac{nFE^\circ}{RT}
$$

```mermaid
flowchart LR
  E["E° (volts = J per C)"] -->|"multiply by −nF"| G["ΔG° (J per mol reaction)"]
  G -->|"divide by −RT, then take e to the power"| K["K (no units)"]
  K -->|"take ln, multiply by −RT"| G
  G -->|"divide by −nF"| E
```

Every arrow runs both ways, so you can enter at whichever of the three quantities you know.

#### Step 5: Size intuition at 298 K

At 298 K, $F/RT \approx 38.9\ \text{V}^{-1}$, so $\ln K \approx 38.9\,nE^\circ$. Converting to powers of ten ($\log_{10}K = \ln K / 2.303$) gives

$$
\log_{10}K \approx 16.9\; nE^\circ \quad(\text{with } E^\circ \text{ in volts, at 298 K only})
$$

Every 0.059 V of the product $nE^\circ$ multiplies $K$ by 10.

#### The invariant

| Sign of $E^\circ$ | Sign of $\Delta G^\circ$ | $K$ |
| --- | --- | --- |
| positive | negative | greater than 1 (products favored) |
| negative | positive | less than 1 (reactants favored) |

If $E^\circ$ were exactly 0, then $\Delta G^\circ = 0$ and $K = 1$.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: Zinc–copper cell, every step explained

**Given:** $\text{Zn(s)} + \text{Cu}^{2+}\text{(aq)} \rightarrow \text{Zn}^{2+}\text{(aq)} + \text{Cu(s)}$ at 298 K.

**Step 1: Find $E^\circ_{\text{cell}}$ from the table.** Cu²⁺ + 2e⁻ → Cu has +0.34 V, and Zn²⁺ + 2e⁻ → Zn has −0.76 V. Copper is reduced (cathode) and zinc is oxidized (anode):  
$E^\circ_{\text{cell}} = 0.34 - (-0.76) = +1.10\ \text{V}$.

**Step 2: Find $n$.** Zinc loses 2 e⁻ and copper gains those same 2 e⁻, so $n = 2$.

**Step 3: Find $\Delta G^\circ$.**  
$\Delta G^\circ = -(2)(96{,}485)(1.10) = -212{,}267\ \text{J} \approx -212\ \text{kJ per mol rxn}$.  
*The sign is negative because $E^\circ$ is positive: the cell can deliver work.*

**Step 4: Find $K$.**  
$\ln K = \dfrac{212{,}267}{(8.314)(298)} = \dfrac{212{,}267}{2478} \approx 85.7$.  
Then $\log_{10}K = 85.7/2.303 \approx 37.2$, so $K \approx 1.6\times10^{37}$.  
*Cross-check with the shortcut: $16.9 \times 2 \times 1.10 = 37.2$. ✓*

**Step 5: Interpret.** With $K \approx 10^{37}$, essentially all the copper ions get consumed at equilibrium. This describes the *extent* of the reaction, not how long it takes.

#### Misconception Repair 1: "n is the electrons of both half-reactions added together"

A common slip is to say "oxidation has 2 e⁻, reduction has 2 e⁻, so $n = 4$." That would double-count.

```mermaid
flowchart LR
  A["Anode: Zn gives up 2 e−"] -->|"the same 2 e− flow through the wire"| B["Cathode: Cu2+ takes 2 e−"]
```

The electrons lost at the anode *are* the electrons gained at the cathode. They are one stream of charge, so you count them once. The rule: **$n$ = electrons transferred per mole of reaction in the balanced equation as written.**

Here is how $n$ legitimately changes. Double the equation, $2\text{Zn} + 2\text{Cu}^{2+} \rightarrow 2\text{Zn}^{2+} + 2\text{Cu}$. Now 4 e⁻ move, so $n = 4$, but only because the equation as written moves 4 e⁻, not because you added halves.

| Equation as written | $n$ | $E^\circ$ | $\Delta G^\circ$ | $K$ |
| --- | --- | --- | --- | --- |
| Zn + Cu²⁺ → Zn²⁺ + Cu | 2 | 1.10 V | −212 kJ | $1.6\times10^{37}$ |
| 2Zn + 2Cu²⁺ → 2Zn²⁺ + 2Cu | 4 | 1.10 V | −425 kJ | $2.6\times10^{74}$ (that is $K^2$) |

$E^\circ$ stays fixed (potential does not scale). $\Delta G^\circ$ doubles. $K$ is squared. This matches what you learned before: doubling an equation squares $K$.

#### Faded Example B: Copper and silver ions

**Given:** $\text{Cu(s)} + 2\text{Ag}^+\text{(aq)} \rightarrow \text{Cu}^{2+}\text{(aq)} + 2\text{Ag(s)}$ at 298 K.  
Table: Ag⁺ + e⁻ → Ag has +0.80 V; Cu²⁺ + 2e⁻ → Cu has +0.34 V.

**Step 1 (done for you).** Silver is reduced (cathode) and copper is oxidized (anode):  
$E^\circ_{\text{cell}} = 0.80 - 0.34 = +0.46\ \text{V}$.  
Notice that the silver half-reaction in the *equation* is used twice, but its potential is still +0.80 V, not 1.60 V.

> [!question] Faded step 1  
> Find $n$, then find $\Delta G^\circ$ in kJ per mol reaction.

> [!check]- Answer & Why  
> Each Cu atom releases 2 e⁻, and the two Ag⁺ ions together accept those same 2 e⁻, so $n = 2$. (Counting 1 e⁻ per Ag⁺ and then adding the copper side's 2 would wrongly give 4.)  
> $\Delta G^\circ = -(2)(96{,}485)(0.46) \approx -88{,}800\ \text{J} = -88.8\ \text{kJ}$.  
> It is negative because $E^\circ$ is positive.

> [!question] Faded step 2  
> Use your $\Delta G^\circ$ to find $K$ at 298 K. Then say what $K$ tells you about the extent of reaction.

> [!check]- Answer & Why  
> $\ln K = 88{,}766/2478 \approx 35.8$, so $\log_{10}K \approx 15.6$ and $K \approx 3.6\times10^{15}$.  
> Shortcut check: $16.9 \times 2 \times 0.46 = 15.6$. ✓  
> A $K$ this large means the reaction goes essentially to completion, so almost no Ag⁺ remains at equilibrium. It does not say how fast the silver plates out.

#### Misconception Repair 2: "A positive $E^\circ_{\text{cell}}$ marks a nonspontaneous reaction"

This belief comes from "positive ΔG means trouble", so a positive number looks bad. The relation $\Delta G^\circ = -nFE^\circ$ contains a minus sign, so the two have **opposite** signs. The reason is physical. A positive voltage means the reaction can push charge through the circuit, which means it releases usable energy, which lowers $G$.

Test it on a reaction that *should* fail. Copper does not fizz in acid: $\text{Cu(s)} + 2\text{H}^+\text{(aq)} \rightarrow \text{Cu}^{2+}\text{(aq)} + \text{H}_2\text{(g)}$.  
$E^\circ_{\text{cell}} = 0 - 0.34 = -0.34\ \text{V}$ (hydrogen is reduced, copper is oxidized, $n = 2$).  
$\Delta G^\circ = +(2)(96{,}485)(0.34) \approx +65.6\ \text{kJ}$, and $K \approx 3\times10^{-12}$.  
**Negative $E^\circ$ goes with positive $\Delta G^\circ$ and $K < 1$.** That matches the observation. A tiny $K$ means the reaction runs only to a minuscule extent.

#### Boundary: what $E^\circ$, $\Delta G^\circ$, and $K$ do not tell you

Take $2\text{H}_2\text{(g)} + \text{O}_2\text{(g)} \rightarrow 2\text{H}_2\text{O(l)}$. From potentials, $E^\circ = 1.23\ \text{V}$ and $n = 4$, so  
$\Delta G^\circ = -(4)(96{,}485)(1.23) \approx -475\ \text{kJ}$.  
This agrees with $2\Delta G_f^\circ(\text{H}_2\text{O, l}) = 2(-237.1) = -474.2\ \text{kJ}$ (ch03.it03), so the two routes check each other.

Yet a flask of $\text{H}_2$ and $\text{O}_2$ at room temperature can sit unreacted for years, until a spark or a platinum catalyst appears. The two questions have different answers:

| Question | Governed by | Control regime |
| --- | --- | --- |
| *Where* does the system end up, and how far? | $E^\circ$, $\Delta G^\circ$, $K$ (lowest $G$) | thermodynamic control |
| *How fast* does it get there? | $E_a$ and the mechanism (lowest barrier path) | kinetic control |

The unreacted gas mixture is *metastable*. It is far above the lowest-$G$ state but blocked by a high barrier. A catalyst lowers the barrier and speeds the approach. It does not change $E^\circ$, $\Delta G^\circ$, or $K$.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words:  
> (a) Why does a *positive* $E^\circ$ give a *negative* $\Delta G^\circ$? Use "work" and "charge" in your explanation.  
> (b) Why is $n$ for $\text{Zn} + \text{Cu}^{2+}$ equal to 2 and not 4?

> [!check]- Answer & Why  
> (a) The reaction pushes charge $nF$ through the wire at $E^\circ$ joules per coulomb, so it delivers maximum electrical work $nFE^\circ$. Work done *by* the system comes out of its Gibbs energy, so $\Delta G^\circ = -nFE^\circ$. Positive $E^\circ$ means energy leaves the system, so $\Delta G^\circ$ is negative.  
> (b) The 2 electrons zinc releases are the very same 2 electrons copper accepts. They are one flow of charge through the wire, so they are counted once.

> [!question] Exit Check 2: Novel application  
> At 298 K, consider $\text{Sn(s)} + 2\text{Fe}^{3+}\text{(aq)} \rightarrow \text{Sn}^{2+}\text{(aq)} + 2\text{Fe}^{2+}\text{(aq)}$.  
> Table: Fe³⁺ + e⁻ → Fe²⁺ has +0.77 V; Sn²⁺ + 2e⁻ → Sn has −0.14 V.  
> (a) Find $E^\circ_{\text{cell}}$, $n$, $\Delta G^\circ$, and $K$.  
> (b) A classmate rewrites the equation with every coefficient halved: $\tfrac12\text{Sn} + \text{Fe}^{3+} \rightarrow \tfrac12\text{Sn}^{2+} + \text{Fe}^{2+}$. What are $E^\circ$, $n$, $\Delta G^\circ$, and $K$ now?

> [!check]- Answer & Why  
> (a) Iron(III) is reduced (cathode) and tin is oxidized (anode): $E^\circ = 0.77 - (-0.14) = +0.91\ \text{V}$. Tin gives 2 e⁻ and the two Fe³⁺ take them, so $n = 2$.  
> $\Delta G^\circ = -(2)(96{,}485)(0.91) \approx -1.76\times10^5\ \text{J} = -176\ \text{kJ}$.  
> $\ln K = 175{,}603/2478 \approx 70.9$, so $\log_{10}K \approx 30.8$ and $K \approx 6\times10^{30}$.  
> (b) $E^\circ$ is unchanged at **+0.91 V** (potential does not scale). Now only 1 e⁻ is transferred, so $n = 1$. $\Delta G^\circ$ halves to about **−88 kJ**, and $K$ becomes the square root of the old one, about **$2.5\times10^{15}$**. Both writings describe the same chemistry. They differ only in "per how much reaction" bookkeeping.

> [!question] Exit Check 3: Boundary  
> An engineer says: "This cell has $K \approx 10^{37}$, so the reaction will finish in a fraction of a second once the circuit is closed." Is the reasoning valid? What does $K$ actually tell you, and what would you need to know to judge the speed?

> [!check]- Answer & Why  
> Not valid. $K$ (and $E^\circ$, $\Delta G^\circ$) describe where the system *ends up* and how lopsided the final mixture is. They say nothing about the *rate*. Speed is set by the activation energy and mechanism (for example, the rate law and the barrier). The $\text{H}_2/\text{O}_2$ case shows that a hugely favorable $\Delta G^\circ$ can coexist with an extremely slow reaction when the barrier is high.

---

### Retention Anchors

**Core primitives**

- $F \approx 96{,}485\ \text{C per mole of electrons}$: the charge of one mole of electrons.
- $n$ = moles of electrons transferred per mole of reaction **as written** (counted once).
- $\Delta G^\circ = -nFE^\circ$ and $\Delta G^\circ = -RT\ln K$, so $\ln K = \dfrac{nFE^\circ}{RT}$.
- At 298 K: $\log_{10}K \approx 16.9\,nE^\circ$ (each 0.059 V of $nE^\circ$ is a factor of 10 in $K$).

**Causal edges**

- Charge × voltage = energy, so $nF \times E^\circ$ is the maximum electrical work.
- Work delivered *lowers* $G$, so positive $E^\circ$ gives negative $\Delta G^\circ$, which gives $K > 1$.
- Doubling an equation: $E^\circ$ stays, $n$ and $\Delta G^\circ$ double, and $K$ is squared.
- Reversing an equation: $E^\circ$ flips sign, $\Delta G^\circ$ flips sign, and $K$ becomes $1/K$.

**Boundary conditions**

- $n$ counts electrons in the balanced equation as written. Never add the two half-reactions' electrons together.
- The relations are for **standard conditions at one stated temperature**. The 298 K shortcut and tabulated $E^\circ$ values apply at 298 K only. The next unit extends the picture to non-standard mixtures.
- These are **thermodynamic** quantities: they give direction and extent, never speed. A catalyst changes the speed but not $K$.
- A very small $K$ means a tiny extent of reaction, not "no reaction at all".
