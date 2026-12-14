## Drawing Lewis Structures: A Deterministic Procedure

### Advance Organizer

**Goal:** Given a molecular formula or ion (H₂O, NH₃, CO₂, HCN, NH₄⁺), produce a correct **Lewis structure** on paper using a fixed sequence of steps. A Lewis structure is a bookkeeping drawing that shows which atoms are joined and where every valence electron sits. In it, a line is a **bond** (a shared pair of electrons), and a **lone pair** is two valence electrons that stay on one atom.

**Prerequisites (one-line refreshers):**

- *ch06.it04:* A shared pair lowers energy by attracting both nuclei, and atoms tend to end up with 8 electrons around them (the octet) or 2 for hydrogen (the duet).
- *ch05.it01:* For a main-group element, the **valence electrons** (the outermost-shell electrons) equal the last digit of its group number (groups 13–18 use group − 10).
- *ch01.it04:* In a formula, a subscript multiplies the atom before it, and a charge superscript like ⁺ belongs to the whole ion.

**When this applies:** small molecules and polyatomic ions made of H, C, N, O. The formula tells you which atom is central, or you are told how the atoms connect.

| Element | Group | Valence electrons $v$ | Electrons still needed to fill (8 − $v$, or 2 − $v$ for H) |
| --- | --- | --- | --- |
| H | 1 | 1 | 1 |
| C | 14 | 4 | 4 |
| N | 15 | 5 | 3 |
| O | 16 | 6 | 2 |

---

### Entry Prediction

> [!question] Entry Prediction  
> Two students start water, H₂O.
>
> - **Student A** adds up *all* the electrons of every neutral atom: 1 + 1 + 8 = **10**.
> - **Student B** adds up only the *valence* electrons: 1 + 1 + 6 = **8**.
>
> Each student then draws O in the middle bonded to both H atoms and gives every atom a full shell. Predict what goes wrong for A, and why the two inner electrons of oxygen should not be in the drawing at all.

> [!check]- Answer & Why  
> After two bonds (4 electrons), A has 6 left. Oxygen takes 4 as two lone pairs, leaving a stray pair with nowhere sensible to go. Forcing it onto O gives oxygen 10 electrons, which no stable arrangement supports. B has 4 left, and they fit exactly as two lone pairs on O.
>
> Oxygen's 1s² electrons sit in the filled inner shell, held close to the nucleus and shielded from neighbours. Sharing happens in the outermost shell, where electrons from two atoms can overlap and be attracted to both nuclei. A Lewis structure draws only the electrons that can take part in sharing: the valence electrons.

---

### Conceptual Why + Worked Example

#### Why the steps work

Three physical facts drive the procedure.

1. **Electrons are conserved.** The drawing must contain exactly the electrons the atoms bring, like the atom tally from balancing equations. For an ion, adjust for its charge:

$$
V = \sum v_i - q
$$

Here $q$ is the ion's charge. A cation ($q=+1$) has lost an electron, so $V$ drops by 1. An anion ($q=-1$) has gained one, so $V$ rises by 1.

2. **Why 8 and 2?** The outer shell of these atoms has one s orbital and three p orbitals, and each orbital holds 2 electrons: $2 \times (1+3) = 8$. Hydrogen's only shell (n = 1) has just one orbital, so it holds 2 electrons.
3. **Every shared pair counts for both atoms.** Each atom's full shell must be accounted for. A bond pair is supplied once but fills two atoms, so each bond gives 2 "extra" counted electrons. That yields a cross-check on the number of bonds $B$:

$$
N_{\text{need}} = 8\,(\text{non-H atoms}) + 2\,(\text{H atoms}), \qquad B = \frac{N_{\text{need}} - V}{2}
$$

**Misconception refuted: "Hydrogen can sit in the middle or bond twice."** Hydrogen's single orbital is full with one shared pair (the duet). A second bond would put 4 electrons around H, which has no room for them. Hydrogen is therefore always an outer atom with exactly one bond.

**Misconception refuted: "Count all electrons."** Only valence electrons are counted, adjusted for charge (see the Entry Prediction).

#### The procedure

```mermaid
flowchart TD
  A["1. Count V: sum of valence electrons, adjusted for charge"] --> B["2. Skeleton: central atom joined to the others by single bonds; subtract 2 per bond"]
  B --> C["3. Give outer atoms lone pairs until each has an octet; H already has its duet"]
  C --> D["4. Any electrons left over go on the central atom as lone pairs"]
  D --> E{"Does every atom have an octet or duet?"}
  E -- "No" --> F["5. Promote: turn a lone pair on an outer atom into a second or third bond to the central atom"]
  F --> E
  E -- "Yes" --> G["6. Recount: electrons in the drawing must equal V"]
```

---

#### Worked Example 1: H₂O (no promotion needed)

1. **Count $V$.** $2(1) + 6 = 8$. *Why:* each H brings 1, O brings 6, and the molecule is neutral.
2. **Skeleton.** H is never central, so O is central: H–O–H. Two bonds use 4 electrons, leaving $8 - 4 = 4$.
3. **Outer atoms.** Each H already has its duet (one bond), so nothing is placed here.
4. **Leftover to the central atom.** Oxygen has 4 electrons from its two bonds and receives the remaining 4 as two lone pairs.
5. **Check shells.** O has $4 + 4 = 8$ and each H has 2, so no promotion is needed.
6. **Recount.** 2 bonds × 2 + 2 lone pairs × 2 = 8 = $V$ ✓. Bond-count check: $N_{\text{need}} = 8 + 4 = 12$, so $B = (12-8)/2 = 2$ ✓.

```
   ··
H — O — H
   ··
```

---

#### Worked Example 2: CO₂ (promotion needed)

1. **Count $V$.** $4 + 2(6) = 16$.
2. **Skeleton.** C is central: O–C–O. Two bonds use 4 electrons, leaving 12.
3. **Outer atoms first.** Each O has 2 electrons from its bond and needs 6 more, which is 3 lone pairs. That uses $2 \times 6 = 12$ electrons, so 0 remain. *Why outer first:* it is where the electrons are needed most visibly.
4. **Leftover.** None.
5. **Check shells.** Each O has $2 + 6 = 8$, but C has only 2 bonds = 4 electrons. **Promote:** one lone pair on each O becomes a second bond to C. Now C has 4 bonds (8 electrons), and each O has 2 bonds + 2 lone pairs (8 electrons).
6. **Recount.** 4 bonds × 2 + 4 lone pairs × 2 = 16 = $V$ ✓. Bond-count check: $N_{\text{need}} = 24$, so $B = (24-16)/2 = 4$ ✓.

```
 ··     ··
 O ═ C ═ O
 ··     ··
```

*Promotion moves no electrons in or out.* A pair that sat on O is now shared between O and C, so the total stays 16.

---

#### Worked Example 3: NH₄⁺ (ion charge)

1. **Count $V$.** $5 + 4(1) - (+1) = 8$. *Why subtract:* the ion has lost one electron compared with the neutral atoms.
2. **Skeleton.** N is central with four single bonds to H. That uses all 8 electrons, so 0 remain.
3. **Outer atoms.** Each H has its duet.
4. **Leftover.** None, so N has no lone pair.
5. **Check shells.** N has 4 bonds = 8 electrons, so no promotion is needed.
6. **Recount.** 4 × 2 = 8 = $V$ ✓. Bond-count check: $N_{\text{need}} = 8 + 8 = 16$, so $B = 4$ ✓.

```
     H
|
H —  N  — H      (draw the whole ion in brackets with a + charge)
|
     H
```

Neutral nitrogen usually makes 3 bonds (table above), yet here it makes 4. The electron count decides the structure, not a memorised bonding habit.

---

### Faded Example

> [!question] Faded Example: HCN  
> The connectivity is given as H–C–N. Fill in the blanks.
>
> 1. $V = 1 + 4 + 5 =$ ____.
> 2. Two single bonds use ____ electrons, leaving ____.
> 3. H already has its ____. N has 2 electrons from its bond and needs ____ more, which is ____ lone pairs. Electrons left after this: ____.
> 4. C has ____ bonds, so ____ electrons around it. It needs ____ more.
> 5. Promote ____ lone pairs from N into bonds to C. The C–N link is now a ____ bond.
> 6. Recount: ____ bond pairs × 2 + ____ lone pair(s) × 2 = ____ = $V$?
> 7. Bond-count check: $N_{\text{need}} =$ ____, so $B =$ ____.

> [!check]- Answer & Why
>
> 1. $V = 10$.
> 2. 4 electrons are used, leaving 6.
> 3. H has its duet. N needs 6 more, which is 3 lone pairs, leaving 0.
> 4. C has 2 bonds, so 4 electrons, and needs 4 more.
> 5. Promote 2 lone pairs from N, so C–N becomes a triple bond. Each promoted pair is now shared, so it counts for C and N at once. C ends with 4 pairs (8 electrons), and N keeps 1 lone pair + 3 bond pairs (8 electrons).
> 6. 4 bond pairs (1 + 3) × 2 + 1 lone pair × 2 = 10 ✓.
> 7. $N_{\text{need}} = 2 + 8 + 8 = 18$, so $B = (18-10)/2 = 4$ ✓.
>
> 
>
```
H — C ≡ N:
```
>
> The count tells you how many promotions are needed: carbon was short by 4 electrons, so two pairs had to move, giving a triple bond.

---

### Boundary Conditions & Failure Modes

The procedure produces a **candidate** structure. It is not a proof that the structure is the best one.

- **Connectivity must be given or obvious.** Two different atom arrangements can share one formula, and the electron count cannot choose between them. Here H is outer, and the unique or carbon-like atom is central.
- **Choosing between candidates is not covered.** When more than one valid-looking drawing satisfies steps 1–6, ranking them needs a tool introduced in the next unit (*ch06.it06*, starting with formal charge).
- **The count can refuse to work.** If $V$ is odd, you cannot pair every electron. If $B$ comes out fractional, or some atom cannot reach 8 however you promote, the procedure has hit its limit. Do not force a wrong answer. These are signals for the next unit's tools.
- **Not for ionic solids.** NaCl is a repeating lattice with no molecules to draw. The procedure suits molecules and polyatomic ions.
- **A Lewis structure is not a shape.** H–O–H on paper looks straight, but this drawing records only connections and electron placement. Angles come in a later unit.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Check  
> Work by hand, writing all six steps and the bond-count check.
>
> **(a) Unassisted:** Draw NH₃ (N is central).
>
> **(b) Transfer, ion:** Draw H₃O⁺ (O is central).
>
> **(c) Transfer, promotion:** Draw H₂CO, with C central bonded to two H atoms and one O.
>
> **(d) Stoichiometry bridge:** Using the structure of H₂O from Worked Example 1, how many lone pairs are in 18.0 g of water? (Use molar mass 18.02 g/mol and $N_A = 6.022 \times 10^{23}$ mol⁻¹.)

> [!check]- Answer & Why  
> **(a)** $V = 5 + 3 = 8$. Three bonds use 6, leaving 2, which become one lone pair on N. N has $6 + 2 = 8$ and each H has its duet. Recount: 3 × 2 + 1 × 2 = 8 ✓. Check: $N_{\text{need}} = 8 + 6 = 14$, so $B = 3$ ✓.
>
> 
>
> ```
>    H — N — H
|        (N has one lone pair, ··)
>        H
> ```
>
> **(b)** $V = 6 + 3 - (+1) = 8$. Three bonds use 6, leaving 2, which become one lone pair on O. O has 8 electrons. The ion has the same electron count as NH₃. Check: $N_{\text{need}} = 8 + 6 = 14$, so $B = 3$ ✓. Write it in brackets with a + charge.
>
> **(c)** $V = 2(1) + 4 + 6 = 12$. Three single bonds use 6, leaving 6. O needs 6, which is 3 lone pairs, leaving 0. C has only 3 bonds (6 electrons), so promote one lone pair from O into a second C–O bond. This gives C=O with 2 lone pairs on O, and C has 4 bonds. Recount: 4 bond pairs × 2 + 2 lone pairs × 2 = 12 ✓. Check: $N_{\text{need}} = 2 + 2 + 8 + 8 = 20$, so $B = 4$ ✓.
>
> **(d)** Moles: $18.0\ \text{g} \times \dfrac{1\ \text{mol}}{18.02\ \text{g}} = 0.999\ \text{mol}$. Molecules: $0.999 \times 6.022\times10^{23} = 6.02 \times 10^{23}$. Each H₂O has 2 lone pairs, so the total is $\approx 1.20 \times 10^{24}$ lone pairs. The structure converts "one molecule" into a count that scales by the mole, just as the atom tally scales in stoichiometry.

---

### Retention Anchors

**Decision triggers**

- A formula is given → write $V = \sum v_i - q$ first.
- Hydrogen appears → it is outer, with exactly one bond.
- Electrons left after the skeleton → outer atoms to octets first, then the central atom.
- A central atom still short of 8 → promote a lone pair from a neighbour into a bond.

**Invariants**

- The electrons in the drawing always equal $V$, and promotion never changes the total.
- Each bond contributes 2 electrons to the atoms on both ends.
- Check: $B = (N_{\text{need}} - V)/2$ must match the bonds you drew, counting a double bond as 2 and a triple bond as 3.

**Error traps**

| Trap | Fix |
| --- | --- |
| Counting all electrons (e.g., 10 for H₂O) | Valence electrons only |
| Forgetting charge adjustment | Cation: subtract. Anion: add |
| Placing H in the centre or giving it 2 bonds | The duet means one bond |
| Skipping the recount | Always verify the total equals $V$ |
| Trusting "N always has 3 bonds" | The electron count decides, as in NH₄⁺ |

**Next:** *ch06.it06* handles what to do when a candidate does not fit or more than one candidate fits.
