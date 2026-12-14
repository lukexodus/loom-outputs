## Effective Nuclear Charge Across Periods and Down Groups

### Advance Organizer

**Where this fits.** Chapter 5 turns the periodic table into a prediction tool. The previous unit showed that an element's position encodes its electron configuration: the period gives the outer shell, the block gives the subshell, and the group gives the valence configuration. This unit asks a sharper question: **for two atoms, which one holds its outermost electron more tightly?**

**Two earlier ideas are the toolkit:**

- **Shielding and Zeff (ch04.it04).** An outer electron feels the nucleus's charge $+Z$ partly cancelled by the other electrons, leaving the *effective nuclear charge* $Z_{\text{eff}} \approx Z - \text{shielding}$.
- **Coulomb's law (ch00.it06).** The force between charges scales as $q_1 q_2 / r^2$: more charge means more force, and more distance means much less.

**The problem it solves.** The table has over a hundred elements, and nobody can memorize an outer-electron comparison for every pair. We want one reusable argument built from two factors.

**Three ideas introduced here:**

1. $Z_{\text{eff}}$ rises across a period, because each step adds a proton but only weak same-shell shielding.
2. $Z_{\text{eff}}$ changes little down a group, because each new inner shell adds shielding that nearly cancels the added protons.
3. The pull on an outer electron scales as $Z_{\text{eff}} / r^2$.

> [!question] Entry Prediction  
> Sodium (Z = 11) and chlorine (Z = 17) both keep their outermost electron in the **third shell**. Chlorine's nucleus has 6 more protons. Before reading on, commit to answers:  
> (a) Which atom's outer electron feels the stronger net pull from the nucleus-plus-inner-electrons system?  
> (b) Is the pull ratio roughly 1.5× (the ratio of proton counts) or something noticeably different?
>
> > [!check]- Answer & Why  
> > (a) Chlorine's outer electron is pulled harder. (b) The ratio is closer to **2.8×** than 1.5×. The ledger below shows the outer electron of Na feels only about +2.2 and that of Cl about +6.1. Both atoms have almost the same inner electron count (10 core electrons) cancelling nuclear charge. So the *difference* between Z and the shielding grows faster than Z itself. Full derivation follows.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1 — Concrete: a charge ledger for one electron

Pick one outer electron and ask what net positive charge it "sees". Think of a loudspeaker on a stage: people standing *between* you and the stage muffle the sound a lot, while people standing *beside* you muffle it much less. Electrons behave the same way.

**Pre-trained terms (one line each):**

- **Shell:** the region labelled by principal quantum number $n$ (1, 2, 3, …); higher $n$ means larger and higher energy.
- **Core electrons:** electrons in inner, filled shells.
- **Valence electrons:** the electrons in the outermost shell.
- **Shielding:** the cancelling of some of the nucleus's $+Z$ by other electrons.

**The ledger rules** (a bookkeeping recipe known as Slater's rules, a standard hand method for estimating $Z_{\text{eff}}$). For the one outer electron you are tracking:

| Other electron's location | Shielding per electron |
| --- | --- |
| Same shell as the tracked electron | 0.35 |
| One shell down | 0.85 |
| Two or more shells down | 1.00 |

$$
Z_{\text{eff}} = Z - \sum(\text{shielding})
$$

**Why the numbers decrease outward:**

- Deep core electrons sit almost entirely *between* the nucleus and the tracked electron, so they cancel nearly a full unit of charge each.
- Same-shell electrons are at about the same distance, so they are as often beside or beyond the tracked electron as between it and the nucleus, and they cancel only partly.
- The shell directly below reaches partly into the outer shell's region, which is the penetration idea from ch04.it04, so it shields a little less than fully.

These are fitted rules of thumb, so treat the outputs as good for **direction**, not for exact magnitude.

#### Step 2 — Worked Example: Na and Cl

**Goal:** the net charge felt by one outer electron of each atom.

**Sodium:** Z = 11, configuration $1s^2 2s^2 2p^6 3s^1$. Track the $3s$ electron.

1. *Same shell (n = 3):* no other electrons, so $0 \times 0.35 = 0$. (Reason: the 3s electron is alone in its shell.)
2. *One shell down (n = 2):* $2s^2 2p^6$ is 8 electrons, so $8 \times 0.85 = 6.8$.
3. *Two shells down (n = 1):* $1s^2$ is 2 electrons, so $2 \times 1.00 = 2.0$.
4. *Total shielding:* $0 + 6.8 + 2.0 = 8.8$.
5. $Z_{\text{eff}} = 11 - 8.8 = \mathbf{2.2}$.

**Chlorine:** Z = 17, configuration $1s^2 2s^2 2p^6 3s^2 3p^5$. Track one $3p$ electron.

1. *Same shell (n = 3):* 7 valence electrons in total, minus the one we track, leaves 6, so $6 \times 0.35 = 2.1$.
2. *One shell down:* $8 \times 0.85 = 6.8$ (same core layer as sodium).
3. *Two shells down:* $2 \times 1.00 = 2.0$.
4. *Total shielding:* $2.1 + 6.8 + 2.0 = 10.9$.
5. $Z_{\text{eff}} = 17 - 10.9 = \mathbf{6.1}$.

**Compare with Coulomb.** The pull on the electron is $F = k\,(Z_{\text{eff}}\,e)(e)/r^2$. Both outer electrons are in shell $n = 3$, so we treat $r$ as the same for this comparison. (The next unit measures how the distance actually shifts; here we use only the shell label.) Then $k$, $e$ and $r^2$ cancel in the ratio:

$$
\frac{F_{\text{Cl}}}{F_{\text{Na}}} \approx \frac{6.1}{2.2} \approx 2.8
$$

Notice that the proton ratio is only $17/11 \approx 1.5$, yet the pull ratio is about 2.8. Shielding removes a large, nearly constant chunk of $Z$ from both atoms, so what is left changes proportionally much more.

#### Step 3 — Representational: the whole of period 3

Across period 3, the core is identical for every atom (10 electrons, shielding 8.8 in total). Only $Z$ and the number of valence electrons $v$ change, so shielding $= 8.8 + 0.35(v-1)$.

| Atom | Z | v | Shielding | $Z_{\text{eff}}$ |
| --- | --- | --- | --- | --- |
| Na | 11 | 1 | 8.80 | 2.20 |
| Mg | 12 | 2 | 9.15 | 2.85 |
| Al | 13 | 3 | 9.50 | 3.50 |
| Si | 14 | 4 | 9.85 | 4.15 |
| P | 15 | 5 | 10.20 | 4.80 |
| S | 16 | 6 | 10.55 | 5.45 |
| Cl | 17 | 7 | 10.90 | 6.10 |
| Ar | 18 | 8 | 11.25 | 6.75 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 270" role="img" aria-label="Bar chart of model Zeff for period 3 elements rising in equal steps">  
 <title>Zeff on the outer electron across period 3 (svg_diagram)</title>  
 <line x1="40" y1="210" x2="530" y2="210" stroke="currentColor" stroke-width="1.5" />  
 <rect x="50" y="148" width="40" height="62" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <rect x="110" y="130" width="40" height="80" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <rect x="170" y="112" width="40" height="98" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <rect x="230" y="94" width="40" height="116" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <rect x="290" y="76" width="40" height="134" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <rect x="350" y="57" width="40" height="153" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <rect x="410" y="39" width="40" height="171" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <rect x="470" y="21" width="40" height="189" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <g font-size="13" text-anchor="middle" fill="currentColor">  
 <text x="70" y="143">2.20</text><text x="130" y="125">2.85</text>  
 <text x="190" y="107">3.50</text><text x="250" y="89">4.15</text>  
 <text x="310" y="71">4.80</text><text x="370" y="52">5.45</text>  
 <text x="430" y="34">6.10</text><text x="490" y="16">6.75</text>  
 <text x="70" y="228">Na</text><text x="130" y="228">Mg</text>  
 <text x="190" y="228">Al</text><text x="250" y="228">Si</text>  
 <text x="310" y="228">P</text><text x="370" y="228">S</text>  
 <text x="430" y="228">Cl</text><text x="490" y="228">Ar</text>  
 <text x="280" y="255">Each step right: +1 proton (+1.00), +1 same-shell electron (−0.35) → net +0.65</text>  
 </g>  
</svg>

**Why every step is +0.65:** each element to the right adds one proton (+1.00) and one electron in the same shell, which shields only 0.35. The net gain is $1.00 - 0.35 = 0.65$. That is idea 1: **$Z_{\text{eff}}$ rises across a period because same-shell shielding is weak.**

#### Step 4 — Representational: down a group

Now hold the group fixed and add whole shells. Each full ledger below tracks one outer electron.

| Atom | Z | Same shell (×0.35) | One shell down (×0.85) | Deeper (×1.00) | Total shielding | $Z_{\text{eff}}$ |
| --- | --- | --- | --- | --- | --- | --- |
| Li | 3 | 0 | 2 → 1.70 | 0 | 1.70 | 1.30 |
| Na | 11 | 0 | 8 → 6.80 | 2 → 2.00 | 8.80 | 2.20 |
| F | 9 | 6 → 2.10 | 2 → 1.70 | 0 | 3.80 | 5.20 |
| Cl | 17 | 6 → 2.10 | 8 → 6.80 | 2 → 2.00 | 10.90 | 6.10 |
| Br | 35 | 6 → 2.10 | 18 → 15.30 | 10 → 10.00 | 27.40 | 7.60 |

**Reading the table:** from Cl to Br, $Z$ jumps by 18 but total shielding jumps by 16.5, so $Z_{\text{eff}}$ moves only from 6.1 to 7.6. The added protons are almost entirely cancelled by the 18 added core electrons. That is idea 2: **$Z_{\text{eff}}$ changes little down a group.** Compare Cl→Br: $Z$ rises by about 106% while $Z_{\text{eff}}$ rises about 25%.

**The small leftover** comes from the 18 electrons of the shell below counting only 0.85 each, and from the $3d$ electrons that first appear in bromine's core, which shield imperfectly. This is the *d-block insertion bump* from the boundary conditions below.

**A caution on magnitudes:** different calculation methods disagree on the exact numbers, which is why this unit trusts directions only.

#### Step 5 — Abstract invariant

For an outer electron in shell $n$ at typical distance $r$:

$$
\text{pull} \;\propto\; \frac{Z_{\text{eff}}}{r^2}
$$

- **Across a period:** the shell is fixed, so the comparison is $Z_{\text{eff}}$ alone, and it rises.
- **Down a group:** $Z_{\text{eff}}$ is nearly fixed, so the comparison is $r$ alone, which is set by the shell label $n$. Higher $n$ means a larger, farther shell, so the pull is weaker.
- **Diagonal comparisons:** both factors matter and you must weigh them against each other.

> [!question] Faded Example 1 — Mg vs S (finish the ledger)  
> Mg is done for you: Z = 12, $3s^2$, same shell $1 \times 0.35 = 0.35$, one shell down $8 \times 0.85 = 6.8$, deeper $2 \times 1.00 = 2.0$, total 9.15, $Z_{\text{eff}} = 2.85$.  
> Now write the ledger for S (Z = 16, $3s^2 3p^4$) and say which outer electron is pulled harder and by roughly what factor.
>
> > [!check]- Answer & Why  
> > S: same shell has 5 other electrons, $5 \times 0.35 = 1.75$; one shell down $6.8$; deeper $2.0$; total $10.55$; $Z_{\text{eff}} = 16 - 10.55 = 5.45$. Both are in shell $n = 3$, so $r$ cancels and S wins: $5.45 / 2.85 \approx 1.9$. Mechanism: S has 4 more protons than Mg, but the 4 extra same-shell electrons cancel only $4 \times 0.35 = 1.4$ of that.

> [!question] Faded Example 2 — Na vs K (more of it is yours)  
> Na has $Z_{\text{eff}} = 2.2$ (from the worked example). K has Z = 19 and configuration $[\text{Ar}]\,4s^1$. Write K's ledger by yourself, then decide which atom's outer electron is pulled harder, and name the deciding factor.
>
> > [!check]- Answer & Why  
> > K: same shell, none, so 0; one shell down is the third shell $3s^2 3p^6$, so $8 \times 0.85 = 6.8$; deeper is $1s^2 2s^2 2p^6$, so $10 \times 1.00 = 10.0$; total 16.8; $Z_{\text{eff}} = 19 - 16.8 = 2.2$. The $Z_{\text{eff}}$ values are equal, so $Z_{\text{eff}}/r^2$ is decided by $r$. K's outer electron is in $n = 4$, farther out than Na's in $n = 3$, so **Na's** electron is pulled harder. K gained 8 protons over Na and 8 shell-3 electrons shield them almost exactly.

> [!question] Faded Example 3 — F vs I (you do the whole argument)  
> F has $Z_{\text{eff}} = 5.2$ (table above) with its outer electron in $n = 2$. Iodine has Z = 53, configuration $[\text{Kr}]\,4d^{10}\,5s^2 5p^5$, outer electron in $n = 5$. Write iodine's ledger, then argue which outer electron is pulled harder. For the distance factor, assume iodine's outer electron is *at least twice* as far out as fluorine's. (In hydrogen's Bohr model, size grows as $n^2$, so $n = 5$ versus $n = 2$ would be about 6×. For many-electron atoms the exact factor differs but the direction holds [Inference]; "at least 2×" is deliberately conservative.)
>
> > [!check]- Answer & Why  
> > I: same shell $6 \times 0.35 = 2.1$; one shell down (4th shell: $4s^2 4p^6 4d^{10}$ = 18) $\times 0.85 = 15.3$; deeper (shells 1–3: $2 + 8 + 18 = 28$) $\times 1.00 = 28$; total 45.4; $Z_{\text{eff}} = 53 - 45.4 = 7.6$. Then
> >
> > $$
> > \frac{F_{\text{F}}}{F_{\text{I}}} = \frac{5.2}{7.6}\left(\frac{r_{\text{I}}}{r_{\text{F}}}\right)^2 \ge 0.68 \times 4 \approx 2.7
> > $$
> >
> > Fluorine's outer electron is pulled harder. $Z_{\text{eff}}$ grows by only ~1.5× while Z grows ~6×, and the $r^2$ in the denominator punishes the much farther shell.

---

### First-Principles Mechanism & Misconceptions

**The causal chain.** Electrons are negative, so the electrons between the nucleus and your tracked electron cancel part of the nuclear charge (like charges repel, unlike attract; net charge is signed addition). Two bookkeeping facts then explain every trend above:

- **Within one shell,** adding an element adds one proton (+1) and one electron that shields only partly (−0.35).
- **Adding a new shell** adds many protons and an almost equal number of electrons *beneath* the outer electron, which shield nearly fully.

So $Z_{\text{eff}}$ climbs steadily across a period and creeps down a group, while $r$ jumps whenever $n$ goes up.

**Boundary conditions:**

- **Reliable for directions, not magnitudes.** The 0.35, 0.85 and 1.00 values are fitted shortcuts.
- **d- and f-block insertions weaken shielding.** The first row after a filled d subshell (such as Br after the $3d$ electrons) gets a larger $Z_{\text{eff}}$ than simple core counting predicts. The ledger's 0.85 for the shell below partly captures this.
- **Subshell detail is averaged.** The ledger lumps $s$ and $p$ together, but $s$ penetrates more than $p$, so a specific $2s$ electron feels a slightly different charge than a $2p$ electron.
- **Close calls fail.** When $Z_{\text{eff}}$ rises and the shell number rises together, the two effects can nearly cancel and the shell label alone cannot decide. Cl versus Br is the example (see the exit check).

> [!question] Misconception 1 — Predict  
> A student says: "Bromine has 35 protons and chlorine has 17, so bromine's outer electron must be pulled about twice as hard." Predict what is wrong with this claim before opening the answer.
>
> > [!check]- Refute & Repair  
> > **Refute:** Bromine also has 18 more *core* electrons (the full $3d^{10} 3s^2 3p^6$ layer plus shells below), and they cancel almost all of the 18 extra protons. The ledger gives $Z_{\text{eff}}$ of 7.6 for Br versus 6.1 for Cl: about 1.25×, not 2×. And the distance to bromine's 4th shell works against it. **Repair:** replace "more protons means more pull" with "more protons *minus the electrons in the way* means more pull, divided by distance squared."

> [!question] Misconception 2 — Predict  
> A student says: "The effective nuclear charge on sodium's outer electron is Z, which is +11." Use the Na ledger to test this.
>
> > [!check]- Refute & Repair  
> > **Refute:** The ledger gives about +2.2, only a fifth of Z, because 10 core electrons sit between the nucleus and the 3s electron. Even for Cl the outer electron feels about 6.1 of the +17 (roughly 36%). **Repair:** $Z$ is the *nucleus's* charge; $Z_{\text{eff}}$ is the *net charge one outer electron feels* after shielding. They are never equal for an electron with inner electrons beneath it.

---

### Contrasting Cases

| Pair | Same shell? | $Z_{\text{eff}}$ (ledger) | Deciding factor | Verdict |
| --- | --- | --- | --- | --- |
| Na vs Cl | Yes ($n = 3$) | 2.2 vs 6.1 | $Z_{\text{eff}}$ alone | Cl pulled ~2.8× harder |
| Na vs K | No ($n = 3$ vs 4) | 2.2 vs 2.2 | $r$ alone | Na pulled harder |
| F vs I | No ($n = 2$ vs 5) | 5.2 vs 7.6 | Both; $r^2$ outweighs the $Z_{\text{eff}}$ gain | F pulled harder |
| **Non-example:** "I (Z = 53) vs F (Z = 9), so I is pulled ~6× harder" | — | uses Z, not $Z_{\text{eff}}$ | Ignores 45.4 units of shielding and the farther shell | **Invalid reasoning** (opposite of the correct verdict) |

**Pattern:** same shell → compare $Z_{\text{eff}}$; same $Z_{\text{eff}}$ → compare shell distance; both differ → weigh the $Z_{\text{eff}}$ ratio against the *square* of the distance ratio.

```mermaid
flowchart TD
  A["Pick the two outer electrons"] --> B{"Same shell n?"}
  B -- "Yes" --> C["Compare Zeff from the ledger: larger Zeff = stronger pull"]
  B -- "No" --> D{"Are the Zeff values about equal?"}
  D -- "Yes" --> E["Compare shell distance: smaller n = nearer = stronger pull"]
  D -- "No" --> F["Compare Zeff ratio against (r ratio) squared"]
  F --> G{"Shells far apart?"}
  G -- "Yes" --> H["Distance squared usually wins: call it"]
  G -- "No, adjacent shells" --> I["Model cannot call it reliably: need measured distances"]
```

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> (a) Explain, using the numbers 1.00 and 0.35, why $Z_{\text{eff}}$ rises by about 0.65 for each element across period 3. (b) Why do core electrons shield more per electron than same-shell electrons?
>
> > [!check]- Answer & Why  
> > (a) Each step adds one proton (+1.00) and one same-shell electron that shields only 0.35, so the net gain is 0.65. (b) Core electrons lie mostly between the nucleus and the outer electron, so they cancel charge almost fully. Same-shell electrons are at about the same distance, equally often beside or beyond the tracked electron rather than between it and the nucleus, so they cancel only partly.

> [!question] 2. Discrimination  
> For each pair, say which outer electron is pulled harder and what decides it. (a) Si vs Cl. (b) Mg vs Ca (Ca: Z = 20, $[\text{Ar}]\,4s^2$). (c) Cl vs Br: can the ledger alone settle it?
>
> > [!check]- Answer & Why  
> > (a) Both $n = 3$. $Z_{\text{eff}}$ is 4.15 vs 6.10, so **Cl**, by $Z_{\text{eff}}$. (b) Ca ledger: same shell $1 \times 0.35 = 0.35$, one shell down $8 \times 0.85 = 6.8$, deeper $10 \times 1.00 = 10$, total 17.15, $Z_{\text{eff}} = 2.85$, equal to Mg's. So distance decides: Ca's outer shell is $n = 4$ vs Mg's $n = 3$, so **Mg** is pulled harder. (c) No. $Z_{\text{eff}}$ is 6.1 vs 7.6 (up 25%) while the shell goes from $n = 3$ to 4. Cl wins only if $r_{\text{Br}}/r_{\text{Cl}} > \sqrt{1.25} \approx 1.12$, and the shell label alone cannot show that. This is an adjacent-shell close call; we need actual distances, which the next unit provides.

> [!question] 3. Novel transfer  
> Which outer electron is pulled harder, that of nitrogen (Z = 7, $1s^2 2s^2 2p^3$) or aluminium (Z = 13, $[\text{Ne}]\,3s^2 3p^1$)? Show the ledgers.
>
> > [!check]- Answer & Why  
> > N: same shell $4 \times 0.35 = 1.40$; one shell down $2 \times 0.85 = 1.70$; total 3.10; $Z_{\text{eff}} = 3.9$. Al: same shell $2 \times 0.35 = 0.70$; one shell down $8 \times 0.85 = 6.8$; deeper $2.0$; total 9.50; $Z_{\text{eff}} = 3.5$. $Z_{\text{eff}}$ is slightly higher for N, *and* N's outer electron is in $n = 2$, nearer than Al's in $n = 3$. Both factors favour **N**, even though Al has nearly twice the protons. This is the "more protons" misconception failing.

> [!question] 4. Spiral link (Coulomb's law and shielding)  
> An outer electron feels $Z_{\text{eff}} = 6.1$ at a distance $r$. (a) With $Z_{\text{eff}}$ unchanged but the distance now $1.5r$, by what factor does the pull change? (b) With $Z_{\text{eff}} = 7.6$ and distance $1.5r$, what is the pull relative to the original?
>
> > [!check]- Answer & Why  
> > (a) Pull scales as $1/r^2$, so $1/1.5^2 = 1/2.25 \approx 0.44$: the pull falls by more than half. (b) $\dfrac{7.6}{6.1} \times \dfrac{1}{2.25} \approx 1.25 \times 0.44 \approx 0.55$. A 25% gain in effective charge cannot beat a 50% increase in distance, because distance enters squared.

---

### Retention Anchors

**Lean primitives**

- $Z_{\text{eff}} = Z - \text{shielding}$: net charge felt by one outer electron.
- Ledger: same shell 0.35, one shell down 0.85, deeper 1.00 per electron (directional rules of thumb).
- Pull on an outer electron $\propto Z_{\text{eff}} / r^2$, with $r$ tied to the shell number $n$.

**Causal edges**

- Across a period: +1 proton, +1 weakly shielding same-shell electron → $Z_{\text{eff}}$ rises ≈ 0.65 per step.
- Down a group: added protons ≈ cancelled by added core electrons → $Z_{\text{eff}}$ nearly flat, while the shell number (distance) grows.
- Same shell → compare $Z_{\text{eff}}$; same $Z_{\text{eff}}$ → compare shell distance; both differ → $Z_{\text{eff}}$ ratio against $(r \text{ ratio})^2$.
- d- and f-block insertions weaken shielding, bumping $Z_{\text{eff}}$ up; adjacent-shell close calls need measured distances.

**Refuted misconceptions**

- "More protons always means a stronger pull" fails because core electrons shield (Br has 35 protons, yet Cl is not out-pulled by anything like 2×).
- "$Z_{\text{eff}}$ is $Z$" fails because the Na outer electron feels about +2.2, not +11.
