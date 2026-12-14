## Chapter 5 Synthesis: The Periodic Table as a Shell Map: Periodic Trends from Zeff and Distance

### Cross-Unit Mental Model Map

```mermaid
graph TD
  CFG["Electron configuration (Aufbau order)"] --> PER["Period = highest occupied n"]
  CFG --> GRP["Group = valence electron count"]
  CFG --> SH["Shielding by core and same-shell electrons"]
  Z["Z = protons in nucleus"] --> ZEFF["Zeff = Z minus shielding"]
  SH --> ZEFF
  PER -->|"n grows down a group"| DIST["Distance r from nucleus"]
  ZEFF -->|"across a period: rises about 0.65 per step"| PULL["Pull on outer electron ~ Zeff / r squared"]
  ZEFF -->|"down a group: nearly flat"| PULL
  DIST --> PULL
  DIST --> RAD["Atomic radius"]
  ZEFF --> RAD
  RAD --> ION["Ionic radius: cation smaller, anion larger, isoelectronic set ordered by Z"]
  PULL --> IE["High IE1"]
  PULL --> EN["High electronegativity"]
  PULL --> MET["Low metallic character"]
  EXC["Subshell and pairing effects: Be to B, N to O"] --> IE
  PULL --> EA["Electron affinity"]
  REP["Repulsion and orbital availability"] --> EA
  IE --> MET
  IE --> EN
  EA --> EN
  EN --> NEXT["Next chapter: who holds shared electrons in a bond"]
```

**How to read it:** every trend in this chapter comes from two levers, $Z_{\text{eff}}$ and distance. Radius, IE, electronegativity, and metallic character all follow from the same pull ($Z_{\text{eff}}/r^2$). Electron affinity is the odd one out because repulsion and orbital space also matter.

### Side-by-Side Discrimination Table

| Pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **Period vs. group** | **Period:** elements share the highest $n$, so compare $Z_{\text{eff}}$ | **Group:** elements share the valence count, so compare shell distance | Using the across-a-period rule ($Z_{\text{eff}}$ rises) for a down-a-group question, where $Z_{\text{eff}}$ is nearly flat |
| **$Z$ vs. $Z_{\text{eff}}$** | **$Z$:** counting protons or ordering the table | **$Z_{\text{eff}}$:** asking how hard the nucleus pulls on one outer electron | "More protons means a stronger pull." Core electrons shield, so Na's outer electron feels about +2.2, not +11 |
| **Atomic vs. ionic radius** | **Atomic:** comparing neutral atoms in the same convention | **Ionic:** comparing an atom to its own ion, or ions with the same electron count | Ranking ions by $Z$ alone. Cations are smaller than their atoms, anions are larger, and among isoelectronic ions higher $Z$ means smaller |
| **IE vs. EA** | **IE:** atom → cation, X(g) → X⁺(g) + e⁻. Always costs energy | **EA:** atom → anion, X(g) + e⁻ → X⁻(g). May release or require energy | "EA is IE with the sign flipped." They connect the atom to different ions |
| **Electronegativity vs. EA** | **Electronegativity:** an atom in a bond, pulling on *shared* electrons | **EA:** an isolated gaseous atom gaining an electron | "F is the most electronegative, so it has the most negative EA." Cl's EA is more negative, because IE dominates for F |
| **Electronegativity vs. metallic character** | **Electronegativity:** who holds the shared electrons (rises toward the upper right) | **Metallic character:** who gives up outer electrons easily (rises toward the lower left) | Treating them as unrelated, or assigning electronegativity to He, Ne, and Ar, where it is undefined |
| **Which lever decides?** | **One lever differs:** that lever decides (same $n$ → $Z_{\text{eff}}$; same $Z_{\text{eff}}$ → $n$) | **Both differ:** the levers compete, so you need data (Li > Cl in radius) | Forcing a confident answer from a rule of thumb when $n$ and $Z_{\text{eff}}$ pull in opposite directions |

### Interleaved Practice Set

> [!question] **Problem 1: Three alkali and alkaline-earth neighbors**  
> Na ($Z = 11$), Mg ($Z = 12$), and K ($Z = 19$).  
> (a) Use the shielding ledger (same shell 0.35, one shell down 0.85, deeper 1.00) to estimate $Z_{\text{eff}}$ for the outer electron of each.  
> (b) Rank the three by atomic radius and by $IE_1$.  
> (c) The $IE_1$ of Na is $8.23 \times 10^{-19}$ J per atom. Express it in kJ/mol.

> [!check]- Answer & Why  
> **(a)** Na: $11 - (8 \times 0.85 + 2 \times 1.00) = 11 - 8.8 = 2.2$. Mg: $12 - (1 \times 0.35 + 8 \times 0.85 + 2 \times 1.00) = 12 - 9.15 = 2.85$. K: $19 - (8 \times 0.85 + 8 \times 1.00 + 2 \times 1.00) = 19 - 16.8 = 2.2$.
>
> **(b)** Radius: **K > Na > Mg**. $IE_1$: **Mg > Na > K**. Na and Mg share the same shell ($n = 3$), so $Z_{\text{eff}}$ decides: Mg is higher, so it is smaller and holds its electron tighter. Na and K have the same $Z_{\text{eff}}$ (2.2), so shell distance decides: K's outer electron is in $n = 4$, so it is farther away and easier to remove.
>
> **(c)** $8.23 \times 10^{-19} \times 6.022 \times 10^{23} \approx 4.96 \times 10^{5}$ J/mol, which is about **496 kJ/mol**. Multiply by $N_A$, then divide by 1000.

> [!question] **Problem 2: An isoelectronic set and its parent atoms**  
> Consider S²⁻, Cl⁻, K⁺, and Ca²⁺.  
> (a) Rank them by radius and explain why.  
> (b) Why is K⁺ much smaller than the K atom?  
> (c) Among the parent elements K, Ca, S, and Cl, which is the most metallic and which is the most electronegative?

> [!check]- Answer & Why  
> **(a)** **S²⁻ > Cl⁻ > K⁺ > Ca²⁺.** All four have 18 electrons, so shielding is the same. Higher $Z$ means higher $Z_{\text{eff}}$, which pulls the same electron cloud in tighter.
>
> **(b)** K's single outer electron is in $n = 4$. Removing it leaves $n = 3$ as the outermost shell, so the distance drops sharply, and the remaining electrons feel a higher $Z_{\text{eff}}$ with less repulsion.
>
> **(c)** **K** is the most metallic (lower left of the four, and it needs to give up only one electron). **Cl** is the most electronegative (upper right of the four).

> [!question] **Problem 3: Spot the error**  
> A student writes: "Fluorine is the most electronegative element, so it must have the most negative electron affinity of all." Is this correct? Use the F and Cl data (EA about −328 kJ/mol for F and about −349 kJ/mol for Cl; $IE_1$ about 1681 and 1251 kJ/mol) to explain.

> [!check]- Answer & Why  
> **Incorrect.** Electronegativity is the pull on *shared* electrons by a *bonded* atom, while EA describes an *isolated* atom gaining an electron. They are different measurements, not the same quantity. Cl actually has the more negative EA. F's tiny $2p$ subshell is cramped, so an incoming electron feels extra repulsion. F still tops the electronegativity scale because it holds its own electrons very tightly (highest $IE_1$ of the two) and pulls hard on shared ones. For F versus Cl, IE dominates. This is also why "EA is IE with a flipped sign" fails: the two processes lead to different ions.

> [!question] **Problem 4: A mystery element from its ionization data**  
> An element has $IE_1 = 738$, $IE_2 = 1451$, and $IE_3 = 7733$ kJ/mol.  
> (a) How many valence electrons does it have, and which group is it in?  
> (b) Predict whether the element directly below it in the table has a larger or smaller radius and a higher or lower $IE_1$.  
> (c) Compare the radius of its 2+ ion with its neutral atom.

> [!check]- Answer & Why  
> **(a)** The huge jump comes after $IE_2$, so the third electron must come from a core shell. That means **2 valence electrons**, **Group 2** (it is Mg). Each removal costs more than the last, but the jump marks the move from valence to core.
>
> **(b)** The element below (Ca) has the same valence count and $Z_{\text{eff}}$ nearly flat, but one more shell. So it has a **larger radius** and a **lower $IE_1$**.
>
> **(c)** The 2+ ion is **much smaller**. Losing both valence electrons empties the $n = 3$ shell, so the outermost electrons are now in $n = 2$ and feel a higher $Z_{\text{eff}}$. Note that removal always costs energy; it is never "released" just because a full shell results.

### Novel Transfer Challenge

> [!question] **Element 119 on paper**  
> Imagine a lab succeeds in making element 119, which would start period 8 of the table. Using only the rules from this chapter:  
> (a) Predict its valence configuration, group, and block.  
> (b) Compared with Cs and Fr, predict its $Z_{\text{eff}}$ trend, atomic radius, $IE_1$, electronegativity, and metallic character.  
> (c) Predict what ion it would form and whether that ion would be larger or smaller than the atom.  
> (d) Name one reason your predictions should be treated as estimates rather than facts.

> [!check]- Answer & Why  
> **(a)** A new shell starts filling, so it begins period 8 with one valence electron: **$8s^1$, Group 1, $s$ block**. Ordering by $Z$ puts it below Fr.
>
> **(b)** Down a group, added protons are roughly cancelled by added core electrons, so $Z_{\text{eff}}$ stays **nearly flat** (only a modest bump from weaker $d$- and $f$-block shielding), while the shell number grows. The result: **larger radius** than Fr, **lower $IE_1$**, **lowest electronegativity** in the column, and **highest metallic character** (lower left of the table).
>
> **(c)** It would lose its one valence electron to form **119⁺**. The ion would be **much smaller** than the atom, since the $n = 8$ shell empties and the outermost electrons are in $n = 7$ with a higher $Z_{\text{eff}}$.
>
> **(d)** The ledger and trends are directional rules of thumb. $d$- and $f$-block insertions weaken shielding, and when both $n$ and $Z_{\text{eff}}$ change, only measured values can settle close calls. This element would have to be measured, not just predicted.
