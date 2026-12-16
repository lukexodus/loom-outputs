## Charge, Voltage, and Moving Ions

### Advance Organizer

**Where this fits.** Earlier units built a single bookkeeping tool, the $\Delta G$ ledger. It combines bond energy ($\Delta H$), disorder ($T\Delta S$), and concentrations ($RT\ln Q$) to decide which way a process runs. **The sign of $\Delta G$ sets direction, never speed.**

**The problem this unit solves.** Everything in that ledger treated molecules as if only their identity and concentration mattered. Many particles in cells are **ions**, atoms or molecules that carry net electric charge. Charge adds a second cost to moving them: when a charged particle crosses a region where the electrical conditions differ, the ledger needs an electrical term.

Without that term you cannot predict which way an ion will drift, or how much energy it takes to push one the wrong way. Later chapters on nerve signals, transport across barriers, and energy-making all use this term.

**One-sentence refresher.** An atom has equal numbers of protons (+) and electrons (−). An **ion** forms when it gains or loses valence electrons, so the counts no longer match.

**Vocabulary pre-trained here.**

- **Cation:** a positive ion, such as Na⁺, K⁺, or Ca²⁺.
- **Anion:** a negative ion, such as Cl⁻.
- **$z$:** the ion's charge in units of one electron's charge. For example, $z=+1$ for Na⁺, $z=+2$ for Ca²⁺, and $z=-1$ for Cl⁻.

---

> [!question] Entry Prediction  
> A very thin wall separates two salt solutions. The inside is **0.1 V more negative** than the outside. A sodium ion (Na⁺) and a chloride ion (Cl⁻) each sit just outside, free to cross.
>
> 1. Which way is each ion pushed, inward or outward?
> 2. For scale: random thermal jostling at body temperature carries about $RT \approx 2.6$ kJ/mol. Is the energy the 0.1 V adds or removes for one ion probably much smaller than that, about the same, or much larger? Commit to a guess before reading on.
>
> > [!check]- Answer & Why
> >
> > 1. **Na⁺ is pushed inward and Cl⁻ outward.** Opposite charges attract, so the positive ion is drawn toward the negative side and the negative ion is pushed away from it.
> > 2. **Much larger.** The energy is about 9.65 kJ/mol per unit charge, roughly 3.7 times $RT$. Most people guess that 0.1 V is "a tiny voltage." This unit shows why that intuition fails at the scale of a membrane.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: a balloon and a wall

Rub a balloon on your hair. Valence electrons transfer from hair to balloon. The balloon ends up with extra electrons (net negative) and the hair is left with a deficit (net positive). Now watch what happens:

- The balloon sticks to a wall, because opposite charges attract.
- Two rubbed balloons push each other apart, because like charges repel.
- The balloon grips better when it is close to the wall and barely at all from across the room.

**Coulomb's law** states this precisely: like charges repel, opposite charges attract, and the strength of the push or pull is

$$
F = k\,\frac{q_1\,q_2}{r^2}
$$

Here $q_1$ and $q_2$ are the two charges, $r$ is the distance between them, and $k$ is a constant. Read it with ratios, which you already know:

- **Double one charge:** double the force.
- **Double the distance:** one quarter of the force ($2^2=4$).
- **Same sign for $q_1q_2$:** positive $F$, repulsion. **Opposite signs:** negative $F$, attraction.

An Na⁺ ion (one valence electron lost) and a Cl⁻ ion (one electron gained) obey the same rule. That attraction is the ionic bond you met in Chemistry 01.

#### Stage 2 — From force to energy: the hill picture

Suppose one plate holds excess positive charge and a parallel plate holds excess negative charge. A **test charge** is a tiny charge you place there to probe what the plates do to it. Between the plates it feels a steady push.

Moving the test charge *against* that push takes work, as when you push a ball uphill. Moving it *with* the push releases energy. So there is an energy landscape, and charge rolls down it.

**Voltage** ($\Delta V$, or $\Delta\psi$ in biology; ψ is the Greek letter psi) is the height of that landscape measured as **energy per unit charge**:

$$
1\ \text{volt} = 1\ \text{joule per coulomb}
$$

A **coulomb** (C) is the SI unit of charge. One elementary charge, the size of one electron's charge, is $e = 1.602\times10^{-19}$ C.

The cost of moving a charge $q$ across a voltage difference is $q\,\Delta V$. Only the *difference* between two places matters, just as only the height difference between two shelves matters, not the number on a ruler.

---

### Worked Example 1 (complete): one K⁺ ion, then one mole

**Setup.** Take outside as 0 V and inside as −0.1 V. One K⁺ ($z=+1$) moves from outside to inside.

**Step 1: Find the voltage change.** $\Delta\psi = \psi_{\text{end}}-\psi_{\text{start}} = (-0.1)-(0) = -0.1$ V. *Why this order: the rule always compares where the ion ends up with where it started.*

**Step 2: Energy for a single ion.**

$$
q\,\Delta\psi = (+1.602\times10^{-19}\ \text{C})(-0.1\ \text{V}) = -1.602\times10^{-20}\ \text{J}
$$

*Why negative: the ion rolls downhill, so energy is released.*

**Step 3: Scale to one mole.** Multiply by Avogadro's number, $6.022\times10^{23}$ ions/mol (the mole idea from Chemistry 01):

$$
(-1.602\times10^{-20}\ \text{J})(6.022\times10^{23}\ \text{mol}^{-1}) \approx -9.65\times10^{3}\ \text{J/mol} = -9.65\ \text{kJ/mol}
$$

**Step 4: Package the constant.** One mole of elementary charges is $F = (1.602\times10^{-19})(6.022\times10^{23}) \approx 96{,}500$ C/mol. Since 1 C × 1 V = 1 J, this is $F\approx 96.5$ kJ per volt per mole of charge. Including the ion's charge number $z$, we get the **molar form**:

$$
\boxed{\Delta G = z\,F\,\Delta\psi}
$$

Check with the constant: $(+1)(96.5)(-0.1) = -9.65$ kJ/mol ✔. A negative $\Delta G$ means this direction is energetically favorable.

---

### Worked Example 2 (complete): Ca²⁺ pushed out

**Setup.** Same barrier, inside at −0.1 V and outside at 0 V. One mole of Ca²⁺ ($z=+2$) moves from **inside to outside**.

**Step 1: $\Delta\psi$.** $(0)-(-0.1) = +0.1$ V. The ion climbs from low to high.

**Step 2: Plug in.** $\Delta G = (+2)(96.5)(+0.1) = +19.3$ kJ/mol.

**Step 3: Interpret.** The sign is positive, so this direction costs energy. Because $z=2$, the cost is twice that of a monovalent ion. Without outside help, Ca²⁺ at these voltages drifts *inward*, the reverse of this move.

*Why $z$ multiplies:* each ion carries two units of charge, so each one feels twice the push per volt.

---

#### Representational view: one rule, one picture

| Ion (move: outside → inside) | $z$ | $\Delta\psi$ | $\Delta G = zF\Delta\psi$ | Verdict |
| --- | --- | --- | --- | --- |
| K⁺ | +1 | −0.1 V | −9.65 kJ/mol | favorable |
| Cl⁻ | −1 | −0.1 V | +9.65 kJ/mol | uphill |
| Ca²⁺ | +2 | −0.1 V | −19.3 kJ/mol | strongly favorable |

```mermaid
flowchart TD
  V["Voltage difference Δψ between two places<br/>energy per unit charge, a property of the two places"]
  Z["Ion charge z<br/>sign and size"]
  G["Free energy change per mole: ΔG = z · F · Δψ"]
  S{"Sign of ΔG"}
  N["Negative: this move releases energy<br/>favorable direction"]
  P["Positive: this move costs energy<br/>needs an input, or the ion goes the other way"]
  C["Current = actual flow of ions<br/>needs an open path, ΔG alone does not supply one"]
  V --> G
  Z --> G
  G --> S
  S -->|"below zero"| N
  S -->|"above zero"| P
  N -.->|"only if a path exists"| C
```

**Abstract invariant.** Positive ions fall toward the more negative place, and negative ions fall toward the more positive place. The energy per mole is $zF\Delta\psi$, with $F\approx96.5$ kJ·V⁻¹·mol⁻¹. **Each 0.1 V is about 9.65 kJ/mol per unit of charge.**

---

> [!question] Faded Example 1 (one step removed)  
> One mole of hydrogen phosphate (HPO₄²⁻, $z=-2$) moves from outside to a side that is **+0.05 V** relative to where it started.  
> **Step 1:** $\Delta\psi = $ ? **Step 2:** $\Delta G = zF\Delta\psi = $ ? **Step 3:** favorable or uphill?
>
> > [!check]- Answer & Why  
> > **Step 1:** $\Delta\psi = +0.05$ V (the destination is more positive).  
> > **Step 2:** $(-2)(96.5)(+0.05) = -9.65$ kJ/mol.  
> > **Step 3:** favorable. A negative ion moving toward a more positive place is falling downhill. Doubling the charge and halving the voltage gives the same magnitude as one unit of charge across 0.1 V.

> [!question] Faded Example 2 (two steps removed)  
> One mole of Cl⁻ moves from **inside** (−0.1 V) to **outside** (0 V). Find $\Delta G$ and say whether the move is favorable.
>
> > [!check]- Answer & Why  
> > $\Delta\psi = (0)-(-0.1) = +0.1$ V and $z=-1$, so $\Delta G = (-1)(96.5)(+0.1) = -9.65$ kJ/mol. This is favorable. The negative inside repels Cl⁻, so the outward move is the downhill one. Compare this with the Cl⁻ row in the table: the same ion at the same voltage gives opposite signs when you reverse the direction.

---

### First-Principles Mechanism & Misconceptions

**Why separated charge gives a push.** Excess positive charge on one side and excess negative charge on the other means every test charge between them feels Coulomb forces from both. Work equals force times distance, so voltage is the work per unit charge needed to carry a test charge from one place to the other. That is why voltage is **defined between two places** and has no meaning at a single point.

**Why $z$ and direction both matter.** $\Delta G = zF\Delta\psi$ is a product of two signs. Reversing the ion's charge flips the sign of $\Delta G$, and so does reversing the direction of the move. Doubling $z$ doubles the magnitude.

#### Misconception 1: "Voltage is something that flows"

> [!question] Predict  
> A battery sits on a shelf, connected to nothing. A friend says: "There's no voltage, because nothing is flowing." Right or wrong?
>
> > [!check]- Answer & Why  
> > **Wrong.** The battery still has its rated voltage, such as 1.5 V. Voltage is a difference in energy per charge between two places, and it exists whether or not anything moves.

**Refute.** A hill has a height whether or not a ball rolls down it. A thin barrier with excess negative charge on one face and excess positive on the other has a voltage even when no ion can get through it. If voltage were the flow, a sealed battery would read zero.

**Repair.** Use two separate words. **Voltage** ($\Delta\psi$) is the energy per charge between two places, the height. **Current** is the flow of charge per unit time, a rate in the "amount per time" sense from your earlier work on flux. Voltage can drive current, but only if charge has a path.

This matches an earlier rule: $\Delta G$ sets direction, never speed. A large $|zF\Delta\psi|$ says which way an ion *would* go. It does not say it will get there fast, or at all.

#### Misconception 2: "0.1 V is negligible"

> [!question] Predict  
> A AA battery supplies 1.5 V. Roughly how does the electric field (volts per metre) across a 5 nm barrier at 0.1 V compare with the field that makes a spark jump through dry air, about $3\times10^{6}$ V/m? Bigger, smaller, or similar?
>
> > [!check]- Answer & Why  
> > **Bigger, by a factor of about seven.** The field is $E = \Delta V/d = 0.1\ \text{V} / (5\times10^{-9}\ \text{m}) = 2\times10^{7}$ V/m. A "small" voltage across an extremely thin gap makes an enormous field.

**Refute.** Energy is the real test, not the number of volts. At 0.1 V, one unit of charge carries 9.65 kJ/mol, about 3.7 times the thermal energy $RT\approx2.6$ kJ/mol at 37 °C.

**Repair, using the ledger from it05.** A concentration ratio contributes $RT\ln Q$. Setting $RT\ln Q = 9.65$ kJ/mol gives $\ln Q \approx 3.7$, so $Q\approx 42$. **A 0.1 V difference is energetically comparable to a roughly 40-fold concentration ratio for a singly charged ion.** Electrical and concentration "pressures" are directly comparable in kJ/mol.

#### The complete ledger and its boundaries

For one mole of an ion moving between two sides of a barrier, the ledger gains an electrical term. The chemical term is the $RT\ln Q$ rule you already know, with $\Delta G^{\circ\prime}=0$ because the species is the same on both sides:

$$
\Delta G = RT\ln\frac{c_{\text{end}}}{c_{\text{start}}} + zF\Delta\psi
$$

**Boundary conditions.**

- **Screening.** In salty water, ions cluster around any charge and cancel its field within roughly a nanometre ([established]). Coulomb's law as written, and long-range fields generally, do not apply in the bulk solution. A voltage difference persists across a thin barrier but not across the salty water on either side of it.
- **Neutral particles.** If $z=0$, the electrical term vanishes regardless of voltage.
- **Direction only.** $\Delta G$ says nothing about rate or about whether a pathway exists.
- **Standard state.** $\Delta G^{\circ\prime}$ is the lab standard (1 M, pH 7), not the cell. The concentration term carries the cell's actual conditions.

---

### Contrasting Cases

All moves below are from outside (0 V) to inside (−0.1 V).

| Case | Particle | $z$ | $\Delta G = zF\Delta\psi$ | What it teaches |
| --- | --- | --- | --- | --- |
| A | Na⁺ | +1 | −9.65 kJ/mol | Cations fall toward the negative side. |
| B | Cl⁻ | −1 | +9.65 kJ/mol | Flipping the charge sign flips the verdict. |
| C | Ca²⁺ | +2 | −19.3 kJ/mol | Doubling $z$ doubles the magnitude. |
| **Non-example** | Glucose (net neutral) | 0 | 0 kJ/mol | A polar molecule with partial charges but no net charge feels no electrical term. |
| **Non-example** | Na⁺ with the path blocked | +1 | still −9.65 kJ/mol | $\Delta G$ is unchanged, but nothing moves. Direction without speed. |

**What varies:** $z$, direction, and whether a path exists. **What stays fixed:** the formula $\Delta G=zF\Delta\psi$ and the unit conversion of 9.65 kJ/mol per 0.1 V per unit charge.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, write the molar equation for moving an ion across a voltage. Define each symbol with its units, and explain in two sentences why the sign of $\Delta G$ is negative when a cation moves toward the more negative side.
>
> > [!check]- Answer & Why  
> > $\Delta G = zF\Delta\psi$. Here $z$ is the unitless charge number, $F\approx96.5$ kJ·V⁻¹·mol⁻¹ (one mole of charge), and $\Delta\psi=\psi_{\text{end}}-\psi_{\text{start}}$ in volts. A cation has $z>0$ and moves toward the more negative place, so $\Delta\psi<0$. A positive times a negative is negative, so energy is released. Opposite charges attract, so the ion is falling downhill.

> [!question] 2. Discrimination  
> Inside a cell is **+0.05 V** relative to outside. For each of Na⁺, Cl⁻, Ca²⁺, and HPO₄²⁻ moving **inward**, give the sign of the electrical $\Delta G$. Then say which of these is a voltage and which is a current: "0.05 V," or "a net flow of 3 × 10⁻¹² C per second."
>
> > [!check]- Answer & Why  
> > With $\Delta\psi=+0.05$ V: Na⁺ is $(+1)(96.5)(0.05)=+4.8$ (uphill). Cl⁻ is $-4.8$ (favorable). Ca²⁺ is $+9.65$ (uphill). HPO₄²⁻ is $-9.65$ (favorable). Negative ions fall toward the positive side. "0.05 V" is a voltage, an energy-per-charge difference. "3 × 10⁻¹² C per second" is a current, a flow per unit time. Having the voltage does not imply having the flow.

> [!question] 3. Novel transfer  
> A different barrier is 7.5 nm thick and has 0.15 V across it, inside negative. (a) What is the electric field in V/m? (b) How much free energy is released, in kJ/mol, when one mole of Mg²⁺ moves in?
>
> > [!check]- Answer & Why  
> > (a) $E = 0.15/(7.5\times10^{-9}) = 2\times10^{7}$ V/m, the same field as before, because voltage and thickness scaled together. (b) $z=+2$, $\Delta\psi=-0.15$ V, so $\Delta G=(+2)(96.5)(-0.15)=-29.0$ kJ/mol. Releasing energy means the move is favorable. The field depends on $\Delta V/d$ while the energy depends only on $\Delta V$ and $z$.

> [!question] 4. Spiral link (it05: K versus Q, ΔG under cell conditions)  
> Na⁺ is at 100 mM outside and 10 mM inside, with the inside at −0.1 V. Use $RT=2.58$ kJ/mol, $\ln 10\approx2.30$, and the full ledger $\Delta G=RT\ln(c_{\text{end}}/c_{\text{start}})+zF\Delta\psi$. (a) Compute $\Delta G$ for one mole of Na⁺ moving **in**. (b) Is Na⁺ at equilibrium, and what does that imply about moving it out?
>
> > [!check]- Answer & Why  
> > (a) Chemical term: $RT\ln(10/100)=2.58\times(-2.30)=-5.94$ kJ/mol. Electrical term: $(+1)(96.5)(-0.1)=-9.65$. Total $=-15.6$ kJ/mol. (b) Not at equilibrium, because $\Delta G\neq0$ means $Q\ne K$ and there is a net push inward. Moving Na⁺ **out** costs $+15.6$ kJ/mol, which would need an external energy source. Both terms point inward: the concentration gradient and the voltage cooperate here.

---

### Retention Anchors

**Primitives**

- **Ion:** net charge from unequal electrons and protons. $z$ is the charge number.
- **Coulomb's law:** like repels, opposite attracts, $F\propto q_1q_2/r^2$.
- **Voltage:** energy per unit charge between two places, $1\ \text{V}=1\ \text{J/C}$.
- **$F\approx96.5$ kJ·V⁻¹·mol⁻¹:** $\Delta G=zF\Delta\psi$ for moles of ions.
- **Rule of thumb:** 0.1 V is about 9.65 kJ/mol per unit charge.

**Causal edges**

- Separated charge → force on a test charge → work per charge = voltage.
- Sign of $z$ × sign of $\Delta\psi$ → sign of $\Delta G$ → direction of the favorable move.
- Same $|\Delta\psi|$ → $|\Delta G|$ scales with $|z|$.
- Total ledger = concentration term + electrical term, both in kJ/mol.
- $\Delta G$ sets direction. Current needs a path.

**Refuted misconceptions**

- *Voltage flows:* wrong. It is a difference in energy per charge; current is the flow.
- *0.1 V is negligible:* wrong. Across 5 nm it is a field near $2\times10^{7}$ V/m, worth about 9.65 kJ/mol per unit charge, comparable to a 40-fold concentration ratio.

**Boundary:** Screening in salty water shortens the reach of fields. The electrical term applies only across the thin barrier where the voltage difference exists, and it is zero for net-neutral particles.
