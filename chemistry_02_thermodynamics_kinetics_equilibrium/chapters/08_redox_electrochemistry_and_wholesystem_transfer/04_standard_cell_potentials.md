## Standard Cell Potentials

### Advance Organizer

**Where you are.** In the last unit you built a galvanic cell: two half-cells (each a metal strip in a solution of its own ions) joined by a wire and a salt bridge. Oxidation (electron loss) happens at the **anode**, reduction (electron gain) happens at the **cathode**, and electrons travel through the wire from anode to cathode.

**The problem this unit solves.** Until now, you had to build a cell and read a voltmeter to learn its voltage. Chemists have thousands of possible metal and ion pairings, and nobody builds them all. You will learn to *predict* both the direction electrons flow and the voltage for any pair, using one printed table.

**Three ideas to introduce (and one pre-trained term):**

1. Every half-reaction gets a **reduction potential**, measured against an agreed zero: the hydrogen electrode.
2. A cell's voltage is a *difference*: $E^\circ_{\text{cell}} = E^\circ_{\text{cathode}} - E^\circ_{\text{anode}}$.
3. A potential does **not** scale when you multiply a half-reaction by a coefficient.

*Pre-trained term.* **Standard state** means every dissolved species is at 1 M, every gas is at 1 bar, and the temperature is 25 °C. The degree sign in $E^\circ$ means "measured at standard state." Recall that voltage is energy per unit charge (1 V = 1 J per coulomb).

> [!question] Entry Prediction  
> A cell with a Zn strip in 1 M $\mathrm{Zn^{2+}}$ and a Cu strip in 1 M $\mathrm{Cu^{2+}}$ reads **1.10 V**. A cell with Cu in 1 M $\mathrm{Cu^{2+}}$ and Ag in 1 M $\mathrm{Ag^{+}}$ reads **0.46 V**, with Ag as the electron-receiving electrode. Without looking anything up, commit to a guess: what would a Zn / Ag cell (1 M each) read, and what *structure* would make your guess reliable?
>
> > [!check]- Answer & Why  
> > **1.56 V** ($1.10 + 0.46$). The numbers add because each electrode sits at a fixed "height" on a single ladder, and a cell reads the *height gap* between its two electrodes. Zn is lowest, Cu is 1.10 V above it, and Ag is 0.46 V above Cu, so Ag is 1.56 V above Zn. If that ladder exists, we only need one height per half-cell instead of one voltage per pair.

### Concrete-to-Abstract Model

**Concrete case: giving the ladder a zero.**

A voltmeter reads a gap between two electrodes, so no single electrode has a measurable "height" by itself. To build a ladder, chemists chose one electrode as the zero and measured everything against it. The choice is the **standard hydrogen electrode (SHE)**: an inert platinum surface in 1 M $\mathrm{H^+}$, with $\mathrm{H_2}$ gas at 1 bar bubbling over it. Its half-reaction $2\mathrm{H^+} + 2e^- \rightarrow \mathrm{H_2}$ is *defined* as 0.00 V.

Two real measurements against the SHE:

| Half-cell wired to SHE | What the electrons do | Voltmeter | Role of the metal |
| --- | --- | --- | --- |
| Zn in 1 M $\mathrm{Zn^{2+}}$ | Flow Zn → SHE (Zn is oxidized, $\mathrm{H^+}$ is reduced) | 0.76 V | Anode |
| Cu in 1 M $\mathrm{Cu^{2+}}$ | Flow SHE → Cu ($\mathrm{H_2}$ is oxidized, $\mathrm{Cu^{2+}}$ is reduced) | 0.34 V | Cathode |

**Representational step: the ladder.** Each half-reaction is written *as a reduction*, and its measured height against the SHE is its **standard reduction potential**, $E^\circ$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" width="100%" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Reduction potential ladder relative to the hydrogen electrode (svg_diagram)</title>  
<text x="48" y="22" text-anchor="middle">E° (V)</text>  
<text x="100" y="18">More positive: reduction more favorable</text>  
<line x1="90" y1="30" x2="90" y2="270" stroke="currentColor" stroke-width="2" />  
<line x1="84" y1="40" x2="90" y2="40" stroke="currentColor" /><text x="78" y="44" text-anchor="end">+1.0</text>  
<line x1="84" y1="95" x2="90" y2="95" stroke="currentColor" /><text x="78" y="99" text-anchor="end">+0.5</text>  
<line x1="84" y1="150" x2="90" y2="150" stroke="currentColor" /><text x="78" y="154" text-anchor="end">0</text>  
<line x1="84" y1="205" x2="90" y2="205" stroke="currentColor" /><text x="78" y="209" text-anchor="end">−0.5</text>  
<line x1="84" y1="260" x2="90" y2="260" stroke="currentColor" /><text x="78" y="264" text-anchor="end">−1.0</text>  
<line x1="90" y1="62" x2="300" y2="62" stroke="currentColor" stroke-width="2" />  
<text x="308" y="66">Ag⁺ + e⁻ → Ag +0.80 V</text>  
<line x1="90" y1="113" x2="300" y2="113" stroke="currentColor" stroke-width="2" />  
<text x="308" y="117">Cu²⁺ + 2e⁻ → Cu +0.34 V</text>  
<line x1="90" y1="150" x2="300" y2="150" stroke="currentColor" stroke-width="4" />  
<text x="308" y="154">2H⁺ + 2e⁻ → H₂ 0.00 V (reference)</text>  
<line x1="90" y1="234" x2="300" y2="234" stroke="currentColor" stroke-width="2" />  
<text x="308" y="238">Zn²⁺ + 2e⁻ → Zn −0.76 V</text>  
<line x1="560" y1="113" x2="560" y2="234" stroke="currentColor" stroke-width="2" />  
<line x1="552" y1="113" x2="560" y2="113" stroke="currentColor" stroke-width="2" />  
<line x1="552" y1="234" x2="560" y2="234" stroke="currentColor" stroke-width="2" />  
<text x="568" y="172">1.10 V</text>  
<text x="568" y="188">= E°cell</text>  
<text x="100" y="292">More negative: oxidation more favorable</text>  
</svg>

**The invariant.** For any pair, the electrode higher on the ladder is the cathode (it wins the electrons), and the one lower is the anode (it gives them up):

$$
E^\circ_{\text{cell}} = E^\circ_{\text{cathode}} - E^\circ_{\text{anode}}
$$

*Why subtraction?* A cell reads a gap between two heights, and a gap is a difference. The table lists only reductions, but the anode runs *backward* (as an oxidation), and running a half-reaction backward flips the sign of its contribution. That flip is exactly the minus sign in the formula.

This also explains the SHE table above. With the SHE as cathode, $0 - E^\circ_{\text{Zn}} = 0.76$, so $E^\circ_{\text{Zn}} = -0.76$ V. With the SHE as anode, $E^\circ_{\text{Cu}} - 0 = 0.34$, so $E^\circ_{\text{Cu}} = +0.34$ V.

**Reference table (25 °C, standard state):**

| Reduction half-reaction | $E^\circ$ (V) |
| --- | --- |
| $\mathrm{F_2} + 2e^- \rightarrow 2\mathrm{F^-}$ | +2.87 |
| $\mathrm{Cl_2} + 2e^- \rightarrow 2\mathrm{Cl^-}$ | +1.36 |
| $\mathrm{Ag^+} + e^- \rightarrow \mathrm{Ag}$ | +0.80 |
| $\mathrm{Fe^{3+}} + e^- \rightarrow \mathrm{Fe^{2+}}$ | +0.77 |
| $\mathrm{Cu^{2+}} + 2e^- \rightarrow \mathrm{Cu}$ | +0.34 |
| $2\mathrm{H^+} + 2e^- \rightarrow \mathrm{H_2}$ | 0.00 |
| $\mathrm{Ni^{2+}} + 2e^- \rightarrow \mathrm{Ni}$ | −0.26 |
| $\mathrm{Fe^{2+}} + 2e^- \rightarrow \mathrm{Fe}$ | −0.44 |
| $\mathrm{Zn^{2+}} + 2e^- \rightarrow \mathrm{Zn}$ | −0.76 |
| $\mathrm{Al^{3+}} + 3e^- \rightarrow \mathrm{Al}$ | −1.66 |
| $\mathrm{Mg^{2+}} + 2e^- \rightarrow \mathrm{Mg}$ | −2.37 |

**Third idea: potential does not scale.** Voltage is energy *per unit charge*. If you double a half-reaction, twice as many electrons move and twice as much energy is involved, but the energy per coulomb stays the same. It is like the height of a waterfall: two buckets pouring over it do not make it taller. So $E^\circ$ is the same whether you write $\mathrm{Ag^+} + e^- \rightarrow \mathrm{Ag}$ or $2\mathrm{Ag^+} + 2e^- \rightarrow 2\mathrm{Ag}$ (both +0.80 V).

### Worked -> Faded Practice + Misconception Repair

**Worked Example 1: the Zn/Cu cell, with reasons.**

Goal: direction of electron flow, overall reaction, and $E^\circ_{\text{cell}}$ for Zn and Cu in 1 M solutions.

1. **Look up both reductions.** $\mathrm{Cu^{2+}}/\mathrm{Cu}$ is +0.34 V and $\mathrm{Zn^{2+}}/\mathrm{Zn}$ is −0.76 V. *Why:* the table is the only source of heights.
2. **Higher is the cathode.** Cu (+0.34) is higher, so $\mathrm{Cu^{2+}}$ is reduced there. Zn is the anode, so Zn is oxidized. *Why:* the more positive $E^\circ$ means that species wins the competition for electrons.
3. **Subtract.** $E^\circ_{\text{cell}} = 0.34 - (-0.76) = +1.10$ V. *Why:* a gap is a difference, and subtracting a negative adds.
4. **Write the electron path.** Electrons leave Zn through the wire toward Cu. *Why:* the anode releases electrons and the cathode absorbs them.
5. **Add the half-reactions.** Anode: $\mathrm{Zn} \rightarrow \mathrm{Zn^{2+}} + 2e^-$. Cathode: $\mathrm{Cu^{2+}} + 2e^- \rightarrow \mathrm{Cu}$. Sum: $\mathrm{Zn} + \mathrm{Cu^{2+}} \rightarrow \mathrm{Zn^{2+}} + \mathrm{Cu}$. *Why:* the electrons lost equal the electrons gained, so they cancel.

**Worked Example 2: when coefficients appear.**

Goal: find $E^\circ_{\text{cell}}$ for $\mathrm{Cu} + 2\mathrm{Ag^+} \rightarrow \mathrm{Cu^{2+}} + 2\mathrm{Ag}$.

1. **Identify the roles.** $\mathrm{Ag^+}$ is reduced, so Ag is the cathode (+0.80 V). Cu is oxidized, so Cu is the anode (+0.34 V).
2. **Match electrons.** Cu releases 2 electrons but each $\mathrm{Ag^+}$ accepts 1, so the silver half-reaction is used twice. *Why:* atoms and charge must balance.
3. **Do not multiply the potential.** The Ag half stays at **+0.80 V**, not +1.60 V.
4. **Subtract.** $E^\circ_{\text{cell}} = 0.80 - 0.34 = +0.46$ V, matching the entry prediction's Cu/Ag cell.

**Faded Example 3 (you finish the last steps).** Build a cell from $\mathrm{Fe^{2+}}/\mathrm{Fe}$ (−0.44 V) and $\mathrm{Ag^+}/\mathrm{Ag}$ (+0.80 V). Ag is the cathode and Fe is the anode.

> [!question] Complete the Example  
> Calculate $E^\circ_{\text{cell}}$ and write the balanced overall reaction.
>
> > [!check]- Answer & Why  
> > $E^\circ_{\text{cell}} = 0.80 - (-0.44) = +1.24$ V. Fe gives 2 electrons and each $\mathrm{Ag^+}$ takes 1, so the silver half is used twice: $\mathrm{Fe} + 2\mathrm{Ag^+} \rightarrow \mathrm{Fe^{2+}} + 2\mathrm{Ag}$. The voltage is **1.24 V, not 2.04 V**. The doubling changes the *amount* of reaction, not the *energy per coulomb*, so 0.80 is used once in the subtraction.

**Faded Example 4 (predict feasibility).** A student asks whether Cu metal can reduce $\mathrm{Zn^{2+}}$ to Zn at standard state. She sets $\mathrm{Zn^{2+}}$ as the cathode (−0.76 V) and Cu as the anode (+0.34 V).

> [!question] Decide  
> Calculate $E^\circ_{\text{cell}}$ and say what its sign tells her.
>
> > [!check]- Answer & Why  
> > $E^\circ_{\text{cell}} = -0.76 - 0.34 = -1.10$ V. A negative value means the reaction *as written* is not feasible at standard state; the reverse, $\mathrm{Zn} + \mathrm{Cu^{2+}} \rightarrow \mathrm{Zn^{2+}} + \mathrm{Cu}$, is the feasible direction at +1.10 V. A positive $E^\circ_{\text{cell}}$ is the electrochemical version of the "ΔG < 0" direction test from ch03.it03. This unit gives you the sign; the next unit will tie the voltage quantitatively to free energy.

**Misconception repair.**

**"Doubling a half-reaction doubles its $E^\circ$."** This is refuted by the energy-per-charge argument above. Examples 2 and 3 are the evidence: using the silver half twice left 0.80 V unchanged. If doubling worked, Zn/Ag would read 2.36 V and break the additive ladder from the entry prediction.

**"A single half-cell has an absolute, directly measurable voltage."** A voltmeter needs a closed circuit through two electrodes, so it can only report a *gap*. The table's numbers are gaps measured from an agreed zero, the way altitude is measured from sea level. The zero is a convention: if you added 5 V to every entry, every $E^\circ_{\text{cell}}$ would be unchanged, because subtraction cancels the shift. Only differences carry physical meaning.

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> In two or three sentences, explain (a) why $E^\circ_{\text{cell}}$ is a subtraction rather than a sum of the two table values, and (b) why the table needs a reference electrode at all.
>
> > [!check]- Answer & Why  
> > (a) The cell voltage is the height *gap* between its electrodes. The table lists reductions, but the anode runs as an oxidation, which reverses its half-reaction and flips its sign, so "cathode minus anode" results. (b) A voltmeter can only measure a gap between two electrodes, never one electrode alone, so heights must be measured against a chosen zero (the SHE). The zero is a convention, which is why shifting it would not change any cell's voltage.

> [!question] Novel Application  
> A cell is built from $\mathrm{Mg^{2+}}/\mathrm{Mg}$ and $\mathrm{Fe^{3+}}/\mathrm{Fe^{2+}}$, all at standard state. Because both $\mathrm{Fe^{3+}}$ and $\mathrm{Fe^{2+}}$ are dissolved, there is no iron strip, so an inert platinum wire dips into that solution to carry electrons. Find the cathode, the anode, the direction of electron flow in the wire, the overall balanced reaction, and $E^\circ_{\text{cell}}$.
>
> > [!check]- Answer & Why  
> > $\mathrm{Fe^{3+}}/\mathrm{Fe^{2+}}$ (+0.77 V) is higher, so it is the cathode (at the platinum wire), and Mg (−2.37 V) is the anode. Electrons flow from Mg through the wire to the platinum. $E^\circ_{\text{cell}} = 0.77 - (-2.37) = +3.14$ V. Mg gives 2 electrons and each $\mathrm{Fe^{3+}}$ takes 1, so the iron half is used twice: $\mathrm{Mg} + 2\mathrm{Fe^{3+}} \rightarrow \mathrm{Mg^{2+}} + 2\mathrm{Fe^{2+}}$. The voltage stays 3.14 V despite the factor of 2, and platinum only supplies a surface for electron transfer without taking part in the reaction.

> [!question] Boundary Case  
> Aluminum ($E^\circ = -1.66$ V) sits far below the $\mathrm{H^+}/\mathrm{H_2}$ reference. Standard potentials predict that aluminum should react with water and acid, yet aluminum foil lasts for years in air. Does this contradict the table? Explain using kinetic control versus thermodynamic control.
>
> > [!check]- Answer & Why  
> > No contradiction. $E^\circ_{\text{cell}}$ is a **thermodynamic** prediction: it says which direction has the lower Gibbs energy at standard state (the same kind of verdict as ΔG° in ch03.it03). It says nothing about **speed**. Aluminum forms a thin, tightly bound oxide film that blocks the reaction path, which acts like a large activation-energy barrier (ch05.it01). Under *kinetic control*, the reaction you see is the one with the lowest barrier, even when another path ends at lower G. Under *thermodynamic control*, given enough time, a way to cross barriers, or higher temperature, the system heads for its lowest-G state. Aluminum in air is a **metastable** system: strongly favorable on paper, slow in practice.

### Retention Anchors

**Core primitives**

- $E^\circ$ is a *standard reduction potential*: the height of a half-reaction, written as a reduction, measured against the standard hydrogen electrode (defined as 0.00 V).
- A cell voltage is a *gap*: $E^\circ_{\text{cell}} = E^\circ_{\text{cathode}} - E^\circ_{\text{anode}}$.
- The higher (more positive) $E^\circ$ is the cathode; the lower is the anode. Electrons flow from anode to cathode through the wire.

**Causal edges**

- Voltmeters read gaps between two electrodes, so the table needs a reference zero.
- The anode runs backward, so its table sign flips, which makes the formula a subtraction.
- Voltage is energy per charge, so doubling a half-reaction doubles energy and charge together and leaves $E^\circ$ unchanged.
- Shifting every table value by the same constant changes no $E^\circ_{\text{cell}}$, so only differences are physical.

**Boundary conditions**

- The table applies at standard state (1 M, 1 bar, 25 °C). Other conditions are outside this unit.
- A positive $E^\circ_{\text{cell}}$ predicts *feasibility and direction*, not speed. Slow reactions such as aluminum with water are kinetically controlled, not thermodynamically forbidden.
- A negative value for a written reaction means the *reverse* is the feasible direction at standard state.
- This unit gives direction and voltage only; how voltage, free energy, and the extent of reaction connect is the subject of ch08.it05.
