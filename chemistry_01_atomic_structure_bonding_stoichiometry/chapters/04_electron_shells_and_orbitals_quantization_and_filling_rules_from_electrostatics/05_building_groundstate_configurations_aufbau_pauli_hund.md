## Building Ground-State Configurations: Aufbau, Pauli, Hund

### Advance Organizer

**Goal.** By the end of this unit you can take an element (Z = 1 to 36) or a simple ion and write its full electron configuration, its noble-gas shorthand, and its orbital-box diagram. You can also count its unpaired electrons and name the rule behind each placement.

**What you already know.**

- Each shell $n$ contains subshells $s, p, d, f$ with $1, 3, 5, 7$ orbitals. Each orbital holds at most 2 electrons (the $2n^2$ capacity from ch04.it03).
- Electrons shield one another. An $s$ orbital reaches nearer the nucleus than a $p$ or $d$ orbital of the same $n$ (penetration), so it feels a larger effective nuclear charge and sits lower in energy (ch04.it04).

**When this procedure applies.** It applies to an isolated atom or simple ion in its **ground state**, the arrangement with the lowest total energy. Stability means lower potential energy, as you saw with Coulomb's law.

**Notation, pre-trained.**

- $2p^4$ means "the 2p subshell holds 4 electrons." The superscript is a count, not an exponent.
- $\uparrow$ and $\downarrow$ are the two spin values $m_s = +\tfrac12$ and $-\tfrac12$.
- A *box* is one orbital: `[↑↓]` is a full orbital, `[↑ ]` a half-filled one.

> [!question] Entry Prediction  
> Carbon has 6 electrons. Two go in 1s and two in 2s. The last two go into the 2p subshell, which has three orbitals of equal energy.
>
> **Option A:** both electrons share one 2p orbital, leaving two orbitals empty.  
> **Option B:** each electron sits in its own 2p orbital.
>
> Use what you know about like charges and potential energy to predict which option is lower in energy. How many unpaired electrons does carbon then have?

> [!check]- Answer & Why  
> **Option B**, with **2 unpaired electrons**. Two electrons in one orbital are squeezed into the same region of space. Like charges at short distance have high potential energy ($U \propto q_1q_2/r$ rises as $r$ shrinks). Separate 2p orbitals point along different axes, so the electrons are on average farther apart and the repulsion energy is lower. This is Hund's rule, which this unit builds out. Experiments on carbon's spectrum and magnetic behavior confirm two unpaired electrons.

### Conceptual Why + Worked Example

#### Concrete: a building with roommates

Picture an apartment building. Each **floor** is a shell $n$. Each floor has rooms (orbitals) grouped by size and position: one $s$ room, three $p$ rooms, five $d$ rooms. Three facts govern who lives where:

1. **Lowest floor and room first.** Tenants take the cheapest, best-located vacancy. This is *Aufbau*, German for "building up."
2. **Two beds per room, facing opposite ways.** A room never holds three people, and its two occupants must have opposite spin. This is *Pauli exclusion*.
3. **Roommates repel.** When several rooms have the same rent, each new tenant takes an empty one first, and later tenants double up. This is *Hund's rule*.

#### Representational: why the filling order is what it is

From ch04.it04, penetration lowers energy in the order $s < p < d$ within a shell. For $n = 3$ and $n = 4$ the effects overlap. The 4s orbital penetrates so well that it lies **below** 3d. This ladder, with energy rising upward, is the order the electrons fill.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 410" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="14">  
<title>(svg_diagram) Orbital energy ladder for Z = 1 to 36 (not to scale)</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<line x1="30" y1="385" x2="30" y2="25" />  
<polyline points="24,35 30,25 36,35" />  
<rect x="100" y="360" width="34" height="18" />  
<rect x="100" y="290" width="34" height="18" />  
<rect x="100" y="240" width="34" height="18" /><rect x="140" y="240" width="34" height="18" /><rect x="180" y="240" width="34" height="18" />  
<rect x="100" y="185" width="34" height="18" />  
<rect x="100" y="150" width="34" height="18" /><rect x="140" y="150" width="34" height="18" /><rect x="180" y="150" width="34" height="18" />  
<rect x="100" y="108" width="34" height="18" />  
<rect x="100" y="85" width="34" height="18" /><rect x="140" y="85" width="34" height="18" /><rect x="180" y="85" width="34" height="18" /><rect x="220" y="85" width="34" height="18" /><rect x="260" y="85" width="34" height="18" />  
<rect x="100" y="45" width="34" height="18" /><rect x="140" y="45" width="34" height="18" /><rect x="180" y="45" width="34" height="18" />  
</g>  
<g fill="currentColor">  
<text x="14" y="20">Energy</text>  
<text x="85" y="374" text-anchor="end">1s</text><text x="320" y="374">step 1 · holds 2</text>  
<text x="85" y="304" text-anchor="end">2s</text><text x="320" y="304">step 2 · holds 2 (total 4)</text>  
<text x="85" y="254" text-anchor="end">2p</text><text x="320" y="254">step 3 · holds 6 (total 10)</text>  
<text x="85" y="199" text-anchor="end">3s</text><text x="320" y="199">step 4 · holds 2 (total 12)</text>  
<text x="85" y="164" text-anchor="end">3p</text><text x="320" y="164">step 5 · holds 6 (total 18)</text>  
<text x="85" y="122" text-anchor="end">4s</text><text x="320" y="122">step 6 · holds 2 (total 20)</text>  
<text x="85" y="99" text-anchor="end">3d</text><text x="320" y="99">step 7 · holds 10 (total 30)</text>  
<text x="85" y="59" text-anchor="end">4p</text><text x="320" y="59">step 8 · holds 6 (total 36)</text>  
</g>  
</svg>

The running totals 2, 10, 18, 36 land exactly on the electron counts of helium, neon, argon and krypton. Later units explain why these elements are special. For now they are convenient **landmarks** for shorthand.

**Compact bookkeeping rule.** Fill in order of increasing $n + l$ (with $l = 0, 1, 2$ for $s, p, d$). If two subshells tie, the lower $n$ goes first. For example, 4s ($4+0$) comes before 3d ($3+2 = 5$), and 3d comes before 4p ($4+1 = 5$, tie, lower $n$ first). This rule only summarizes the penetration results. It is not a separate law.

#### Abstract: the three rules, stated precisely

> **Aufbau.** Fill the lowest-energy available orbital first.
>
> **Pauli exclusion.** No two electrons in an atom can have the same four quantum numbers $(n, l, m_l, m_s)$. One orbital has fixed $(n, l, m_l)$ and only two values of $m_s$, so it holds at most **2** electrons, with opposite spins.
>
> **Hund's rule.** Electrons entering a set of **degenerate** orbitals (orbitals of equal energy, such as the three 2p orbitals) occupy them **singly, with parallel spins**, before any orbital is doubly occupied.

Pauli is not a consequence of Coulomb's law. It is an independent law of nature, and its test is that it reproduces the observed $2n^2$ shell capacities. Hund's rule has two parts. Separate orbitals keep electrons apart, which lowers repulsion as in your Entry Prediction. Parallel spins add a further quantum-mechanical benefit, because same-spin electrons avoid each other even more.

#### The procedure

```mermaid
flowchart TD
  A["1. Count electrons: Z for a neutral atom"] --> B["2. Fill subshells in ladder order: s holds 2, p holds 6, d holds 10"]
  B --> C{"3. Is the atom Cr or Cu?"}
  C -- "yes" --> D["Move one 4s electron into 3d"]
  C -- "no" --> E["Keep the ladder result"]
  D --> F{"4. Is it an ion?"}
  E --> F
  F -- "cation" --> G["Remove electrons from the highest n first; 4s before 3d"]
  F -- "anion" --> H["Add electrons by the ladder order"]
  F -- "neutral" --> I["5. Write shorthand: replace the start by the noble-gas symbol"]
  G --> I
  H --> I
  I --> J["6. Draw boxes for the unfinished subshell: singly first, then pair"]
  J --> K["7. Count unpaired arrows and name the rule for each placement"]
```

#### Worked Example 1: oxygen (Z = 8)

**Step 1, count.** A neutral atom has electrons = protons, so there are **8** electrons.

**Step 2, fill the ladder.**

- 1s is lowest, and one orbital holds 2 (Pauli). This gives $1s^2$, and 6 electrons remain.
- 2s is next lowest, so $2s^2$ (Aufbau, Pauli). 4 electrons remain.
- 2p is next, and it has room for 6. The remaining 4 go here: $2p^4$.

**Full configuration:** $1s^2\,2s^2\,2p^4$. Check: $2 + 2 + 4 = 8$ ✓.

**Step 5, shorthand.** The first two subshells, $1s^2$, match helium (2 electrons). So the shorthand is $[\mathrm{He}]\,2s^2\,2p^4$.

**Step 6, boxes for 2p.** The first three electrons go singly with parallel spins, one per box (Hund). Now no empty box remains. The fourth electron must share a box, and Pauli requires it to have opposite spin.

```
1s: [↑↓]
2s: [↑↓]
2p: [↑↓] [↑ ] [↑ ]
```

**Step 7, count.** Two unpaired electrons.

| Placement | Rule |
| --- | --- |
| 1s² before anything else | Aufbau (lowest energy) |
| Two arrows in a box, opposite | Pauli |
| First three 2p electrons in separate boxes, parallel | Hund |
| Fourth 2p electron pairs up | Pauli (only legal choice left) |

#### Worked Example 2: iron (Z = 26), where 3d appears

**Step 2, fill.** The ladder gives $1s^2\,2s^2\,2p^6\,3s^2\,3p^6$, a total of 18 electrons. 8 remain. Next is **4s**: $4s^2$ (total 20, 6 remaining). Then **3d**: the last 6 go in, giving $3d^6$.

**Shorthand.** The first 18 electrons match argon, so Fe is $[\mathrm{Ar}]\,4s^2\,3d^6$. Check: $18 + 2 + 6 = 26$ ✓. Many textbooks write $[\mathrm{Ar}]\,3d^6\,4s^2$, grouped by shell. Both are the same configuration. The difference is only whether you list in filling order or in order of $n$.

**Boxes for 3d (five boxes, six electrons).** The first five go singly with parallel spins (Hund). The sixth pairs with one of them (Pauli).

```
3d: [↑↓] [↑ ] [↑ ] [↑ ] [↑ ]      4s: [↑↓]
```

Iron has **4 unpaired electrons**.

### Faded Example

> [!question] Faded Example: cobalt (Z = 27) and Co²⁺  
> Complete each blank. Use the ladder and the procedure.
>
> **Step 1.** A neutral Co atom has ___ electrons.
>
> **Step 2.** The ladder fills $1s^2\,2s^2\,2p^6\,3s^2\,3p^6$ (18 electrons), then $4s^{\_}$, then $3d^{\_}$. The number of electrons left for 3d is ___.
>
> **Step 3.** Noble-gas shorthand: $[\;\_\_\;]\,4s^{\_}\,3d^{\_}$.
>
> **Step 4.** Draw the five 3d boxes, singly first and then pairing. Unpaired electrons: ___.
>
> **Step 5.** Co²⁺ has $27 - 2 = $ ___ electrons. Which subshell do the two electrons come from? Write the shorthand and the unpaired count for Co²⁺.

> [!check]- Answer & Why  
> **Step 1.** 27 electrons (neutral, so electrons = $Z$).
>
> **Step 2.** After 18, the ladder gives $4s^2$, leaving 7 electrons, so $3d^7$.
>
> **Step 3.** $[\mathrm{Ar}]\,4s^2\,3d^7$ (check: $18 + 2 + 7 = 27$).
>
> **Step 4.** Five boxes, seven electrons. Hund places the first five singly, and Pauli pairs the other two: `[↑↓] [↑↓] [↑ ] [↑ ] [↑ ]`. That is **3 unpaired**.
>
> **Step 5.** Co²⁺ has 25 electrons. Cations lose electrons from the **highest $n$** first, so both come from **4s**, not 3d. The result is $[\mathrm{Ar}]\,3d^7$, still with **3 unpaired**.
>
> The common slip is removing from 3d because "3d filled last." The ladder describes how to *build* the neutral atom. Removal follows a different bookkeeping rule (see the next section).

### Boundary Conditions & Failure Modes

#### Failure 1: "Every element follows the ladder." (Misconception)

Two elements up to Z = 36 do not follow it.

| Element | Ladder predicts | Measured | Unpaired (measured) |
| --- | --- | --- | --- |
| Cr (24) | $[\mathrm{Ar}]\,4s^2\,3d^4$ | $[\mathrm{Ar}]\,4s^1\,3d^5$ | **6** |
| Cu (29) | $[\mathrm{Ar}]\,4s^2\,3d^9$ | $[\mathrm{Ar}]\,4s^1\,3d^{10}$ | **1** |

The measured configurations come from spectra, not from the ladder. The 4s and 3d levels are very close in energy, so small differences in repulsion and spin alignment tip the balance. Do not turn this into a rule like "half-filled and filled subshells are magically stable." That slogan does not predict other cases reliably. Treat Cr and Cu as two facts to memorize. More exceptions exist beyond Z = 36 [Established]. The ladder is a good summary, not a law.

#### Failure 2: "Fill one orbital completely before the next." (Misconception)

For any subshell with several degenerate boxes, Hund says to go **singly first**. Writing nitrogen's 2p as `[↑↓] [↑ ] [ ]` is wrong. The correct form is `[↑ ] [↑ ] [↑ ]`, with 3 unpaired electrons.

#### Failure 3: ions

- **Cations** lose electrons from the subshell with the highest $n$. When both 4s and 3d are occupied, **4s goes first**. For example, Fe²⁺ is $[\mathrm{Ar}]\,3d^6$ and Ga³⁺ is $[\mathrm{Ar}]\,3d^{10}$. A rough picture is that 4s electrons are on average farther out, but a full quantitative account needs computation [Inference]. Use the bookkeeping rule.
- **Anions** gain electrons by the same ladder. For example, Cl⁻ has 18 electrons: $[\mathrm{Ne}]\,3s^2\,3p^6$.
- This unit does **not** predict which ions an element tends to form. Here the charge is always given.

#### Failure 4: scope

These rules describe an isolated atom or ion in its ground state. They do not describe excited states (an electron promoted to a higher level), and the picture changes when atoms join in compounds. Later units build on this.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Problem  
> For **arsenic (Z = 33)** and for **Mn²⁺**, give:  
> (a) the full configuration (neutral As only),  
> (b) the noble-gas shorthand,  
> (c) the orbital boxes for the unfinished subshell,  
> (d) the number of unpaired electrons,  
> (e) the rule that fixes the placement of the last electron added.
>
> Mn has Z = 25.

> [!check]- Answer & Why  
> **Arsenic:** (a) $1s^2\,2s^2\,2p^6\,3s^2\,3p^6\,4s^2\,3d^{10}\,4p^3$ (sum: $2+2+6+2+6+2+10+3 = 33$ ✓).  
> (b) $[\mathrm{Ar}]\,4s^2\,3d^{10}\,4p^3$.  
> (c) 4p: `[↑ ] [↑ ] [↑ ]`.  
> (d) **3 unpaired**.  
> (e) **Hund**: three electrons, three degenerate boxes, so singly with parallel spins. 3d is full, and Pauli forbids a third electron per box.
>
> **Mn²⁺:** Neutral Mn is $[\mathrm{Ar}]\,4s^2\,3d^5$ (25 electrons). Mn²⁺ has 23 electrons, and the two removed come from **4s** (highest $n$). The result is $[\mathrm{Ar}]\,3d^5$ with boxes `[↑ ] [↑ ] [↑ ] [↑ ] [↑ ]`, so **5 unpaired**. The placement is Hund: five electrons in five degenerate boxes, all singly with parallel spins.

> [!question] Transfer Problem  
> **Part 1.** Each student drawing below breaks exactly one rule. Name the rule and fix the drawing.  
> (i) Nitrogen: `2p: [↑↓] [↑ ] [ ]`  
> (ii) Carbon: $1s^2\,2s^1\,2p^3$  
> (iii) Neon: `2p: [↑↑] [↑↓] [↑↓]`
>
> **Part 2.** Cu (Z = 29) is an exception. Give its true configuration and unpaired count. Then give the configuration and unpaired count of **Cu²⁺**. Also say what the ladder alone would have predicted for neutral Cu and whether its unpaired count differs from the true one.

> [!check]- Answer & Why  
> **Part 1.**  
> (i) Breaks **Hund**. A pair was formed while an empty degenerate box remained. Correct: `[↑ ] [↑ ] [↑ ]`, with 3 unpaired.  
> (ii) Breaks **Aufbau**. A 2p electron was placed while 2s was still not full. Correct: $1s^2\,2s^2\,2p^2$.  
> (iii) Breaks **Pauli**. Two same-spin electrons in one box would share all four quantum numbers. Correct: `[↑↓] [↑↓] [↑↓]`.
>
> **Part 2.**  
> True Cu: $[\mathrm{Ar}]\,4s^1\,3d^{10}$, **1 unpaired** (the lone 4s electron).  
> Ladder prediction: $[\mathrm{Ar}]\,4s^2\,3d^9$, also **1 unpaired** (the odd 3d electron). The *count* happens to agree, but the *configuration* is wrong. A matching count is not evidence that the ladder was right.  
> Cu²⁺ has 27 electrons. Remove the 4s electron and then one 3d electron, giving $[\mathrm{Ar}]\,3d^9$, with **1 unpaired** (nine electrons in five boxes: four pairs and one single).

### Retention Anchors

**Decision triggers**

- Need a configuration? Count electrons first ($Z$ minus the charge for a cation, plus the charge for an anion).
- Filling a subshell with several boxes? Go **singly first** (Hund). Pair only when no empty box remains (Pauli).
- Seeing 24 or 29? Use the Cr and Cu exceptions.
- Making a cation? Remove from highest $n$ first, so **4s before 3d**.

**Invariants**

- Capacities: s = 2, p = 6, d = 10.
- Ladder through Z = 36: 1s, 2s, 2p, 3s, 3p, 4s, 3d, 4p.
- Landmarks: He = 2, Ne = 10, Ar = 18, Kr = 36 electrons.
- Your answer's superscripts must sum to the electron count. Check this every time.

**Error traps**

| Trap | Fix |
| --- | --- |
| Pairing up in a p or d subshell too early | Hund: one per box first |
| Same-spin pair in one box | Pauli: opposite spins only |
| Writing 4s *after* 3d when filling | The ladder fills 4s first (writing order is a separate convention) |
| Using the Cr/Cu pattern for other elements | It applies to Z = 24 and 29 only within Z ≤ 36 |
| Removing 3d electrons to make a cation | Remove 4s first |
