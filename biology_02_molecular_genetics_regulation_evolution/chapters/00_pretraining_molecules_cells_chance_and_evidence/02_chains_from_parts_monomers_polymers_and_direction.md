## Chains from Parts: Monomers, Polymers, and Direction

### Advance Organizer

**Where this fits.** Much of molecular genetics is about chains. Copying DNA builds a chain, and making a protein builds a chain. Before tracing either one, you need to know how any such chain is put together and taken apart.

**The problem this unit solves.** A living thing has to make a huge variety of large molecules from a limited set of small parts. It also has to take old molecules apart and reuse the parts. You will learn the rule for both.

**Refresher (ch00.it01).** Strong **covalent bonds** (atoms sharing electrons) hold a molecule together. **Weak interactions**, such as hydrogen bonds and the hydrophobic effect, let molecules recognize each other and then let go.

**You will be able to:**

- count the water molecules released or used when a chain is built or broken;
- explain why the chain A–B–C differs from C–B–A.

---

> [!question] Entry Prediction  
> Picture three beads, A, B and C. Each has a **knob** on one side and a **hole** on the other. Every time you snap a knob into a hole, one droplet of water squeezes out.
>
> Commit to an answer for each:
>
> 1. How many droplets come out when you build one straight chain of three?
> 2. When you pull the chain apart again, is water released or used up?
> 3. Is A–B–C the same object as C–B–A?

> [!check]- Answer & Why
>
> 1. **Two.** Water is released per *join*, and three beads in a straight line have two joins.
> 2. **Used up.** Breaking reverses building, so the water has to go back in.
> 3. **No.** In A–B–C, one end of the chain is on bead A's side and the other is on bead C's. In C–B–A, those ends are swapped between the beads.
>
> Real droplets do not come out of real beads. The droplet stands for a water molecule, and the rest of this unit shows where it comes from.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (letters and beads)

The words **DOG** and **GOD** use the same three letters. They differ because the letters are in a different order *and* you agree to read from one particular end.

Molecular chains work in a similar way:

- A **monomer** is one small building block (one bead).
- A **polymer** is a chain made of many monomers joined by covalent bonds (the bead string). *Mono* means one and *poly* means many.

The monomers in one polymer do not have to be identical. They belong to the same family and share the same style of connector.

#### Step 2: Representational (draw the connectors)

Each monomer below has two connectors, drawn as **H** and **OH**. These are the small pieces that come off when a join is made.

```text
   head                tail
    H ──── ( A ) ──── OH          one monomer
```

Joining two monomers:

```text
  H─(A)─OH   +   H─(B)─OH    ──►    H─(A)───(B)─OH    +    H₂O
         ▲       ▲                         ▲
         └───┬───┘                 new covalent bond
     OH and H leave together
          as water
```

- This joining is called **condensation**: two pieces become one, and one water molecule is released.
- The reverse is **hydrolysis** (*hydro* = water, *lysis* = splitting): one water molecule is used to break one link.

```mermaid
flowchart LR
    A["Two separate pieces<br/>H-A-OH and H-B-OH"] -->|"Condensation: 1 bond made, 1 water released"| B["One chain<br/>H-A-B-OH"]
    B -->|"Hydrolysis: 1 water used, 1 bond broken"| A
```

#### Step 3: The real connectors (reactive groups)

A **reactive group** is a small cluster of atoms on a molecule where a new bond can be made. You need four.

| Reactive group | Written as | Plain description |
| --- | --- | --- |
| **Hydroxyl** | –OH | an oxygen carrying a hydrogen |
| **Phosphate** | –OPO₃H₂ | a phosphorus surrounded by oxygens |
| **Amino** | –NH₂ | a nitrogen carrying two hydrogens |
| **Carboxyl** | –COOH | a carbon holding two oxygens, one with a hydrogen |

These are drawn without electric charges to make atom counting easy. In the watery inside of a cell, several of them carry a charge.

Two chain families matter here:

| Chain family | Monomer | Connectors on each monomer | Bond made between monomers | Reading convention |
| --- | --- | --- | --- | --- |
| **Protein** | amino acid | amino and carboxyl | carboxyl joins amino (a **peptide bond**) | amino end → carboxyl end |
| **Nucleic acid** (the family that includes DNA) | a DNA-type building block, opened up in a later unit | phosphate and hydroxyl | phosphate joins hydroxyl | phosphate end → hydroxyl end |

"Head" means the end you start reading from. Which connector gives up the OH differs between the two families. In proteins the tail (carboxyl) gives OH. In nucleic acids the head (phosphate) gives OH. The water count is the same either way.

#### Step 4: Worked Example A (build a chain)

**Task:** build one straight chain A–B–C–D from four separate monomers. From here on, **H– marks the head** and **–OH marks the tail**.

| Step | What you have | Bonds made so far | Water released so far | Why |
| --- | --- | --- | --- | --- |
| 0 | A, B, C, D | 0 | 0 | Nothing is joined yet. |
| 1 | H–A–B–OH, C, D | 1 | 1 | A's tail joins B's head. |
| 2 | H–A–B–C–OH, D | 2 | 2 | B's tail was still free, so C joins there. |
| 3 | H–A–B–C–D–OH | 3 | 3 | C's tail joins D's head. |

**Result:** 4 monomers, 3 bonds, 3 water molecules. One head (on A) and one tail (on D) are left unused.

#### Step 5: Worked Example B (break it)

**Task:** cut H–A–B–C–D–OH between B and C.

1. **Find the bond:** it is the single link between B and C.
2. **Supply one water:** each newly exposed end needs its missing piece back.
3. **Split the water:** the OH goes to B's side and the H goes to C's side.

$$
\text{H–A–B–C–D–OH} + \text{H}_2\text{O} \rightarrow \text{H–A–B–OH} + \text{H–C–D–OH}
$$

**Result:** one water used, and two shorter chains, each with its own head and tail.

#### Step 6: The abstract rule

For one straight (unbranched, not circular) chain of $n$ monomers:

$$
\text{water released in building} = \text{number of bonds} = n - 1
$$

- Breaking that chain into $p$ pieces uses $p - 1$ water molecules.
- Breaking it completely into single monomers uses $n - 1$.
- If you know the water released, $w$, then $n = w + 1$.

---

> [!question] Faded Example: trace the sequence  
> Start with six separate monomers. Build H–K–L–M–N–P–Q–OH, then cut the L–M link and the P–Q link.
>
> 1. Water released during building: ___
> 2. Water used by the two cuts: ___
> 3. Write the fragments, with their H– and –OH ends: ___
> 4. Additional water needed to reach single monomers: ___

> [!check]- Answer & Why
>
> 1. **5**, because six monomers in a line have $6 - 1 = 5$ bonds.
> 2. **2**, one for each bond cut.
> 3. **H–K–L–OH**, **H–M–N–P–OH** and **H–Q–OH**. Each cut creates one new tail (which takes OH) and one new head (which takes H). Order inside each fragment does not change.
> 4. **3**: one bond remains in K–L, two in M–N–P and none in Q.
>
> **Check:** 2 + 3 = 5. Complete breakdown uses exactly as much water as building released.

---

### First-Principles Mechanism & Misconceptions

#### Why water appears and disappears

Atoms are not created or destroyed in these reactions.

- To make a new bond between two monomers, each connector must first give up something it was already bonded to. One gives up OH, the other gives up H, and together they form H₂O.
- To break that bond, both freed ends need those pieces again. Water is the source.

So the water count is really **atom bookkeeping**.

#### Misconception 1: "Breaking a polymer releases water, just as building it does"

> [!question] Predict  
> A two-monomer chain, H–A–B–OH, is split back into H–A–OH and H–B–OH. Is water released or used?

> [!check]- Answer & Why  
> **Used.** Count the end pieces. The chain has one H and one OH on its ends. The two separate monomers have two H and two OH in total. The extra H and OH must come from somewhere, and that source is one water molecule.

**Refute:** if breaking also released water, you would lose atoms at both stages while supposedly ending with the original monomers. The atoms would not balance.

**Repair:** *condensation releases, hydrolysis consumes.* They are opposites.

#### Why a chain has direction

Each monomer has **two different** connectors. When monomers link tail to head, one unused head remains at one end and one unused tail at the other. The two ends are chemically different. This property is **chain directionality**.

#### Misconception 2: "A chain is the same molecule whichever end you read from"

> [!question] Predict  
> Glycine and alanine are two amino acids. Is the chain glycine–alanine (amino end on glycine) the same molecule as alanine–glycine (amino end on alanine)?

> [!check]- Answer & Why  
> **No.** They are two different compounds, even though they contain the same atoms.

**Refute with an atom audit:**

| Molecule | Formula |
| --- | --- |
| Glycine | C₂H₅NO₂ |
| Alanine | C₃H₇NO₂ |
| Sum of the two | C₅H₁₂N₂O₄ |
| Minus one water | C₅H₁₀N₂O₃ |

Both orders give C₅H₁₀N₂O₃. But in glycine–alanine, the free amino group sits on the glycine part. In alanine–glycine, it sits on the alanine part. The atoms are connected differently.

**Repair:** a chain is specified by **which monomers**, **in what order**, **read from which end**.

Turning the drawing around does not change the molecule:

```text
  head─ A ─ B ─ C ─tail
  tail─ C ─ B ─ A ─head      same molecule, drawn facing the other way

  head─ C ─ B ─ A ─tail      different molecule
```

#### Boundary conditions: when the model applies

- **It applies** to proteins and nucleic acids, which are chains of repeating monomers.
- **The $n - 1$ rule needs one straight chain.** A closed ring of $n$ monomers has $n$ bonds, so building it releases $n$ water molecules.
- **Other polymers exist.** Starch is one, and it can branch, so "one head and one tail" does not describe it.
- **Fats are not polymers.** Their parts are joined by condensation, but they are not chains of repeating units.
- **A palindrome reads the same both ways.** A–B–A reversed is still A–B–A. The ends still differ chemically.
- **This is net bookkeeping.** Cells join monomers by multi-step routes that need energy. In DNA building, for example, the piece released at the joining step is a two-phosphate fragment rather than water.

---

### Contrasting Cases

| Case | What it is made of | Water when assembled | Repeating chain? | Direction? |
| --- | --- | --- | --- | --- |
| **Protein chain of 4** | 4 amino acids | 3 released | Yes | Yes: amino end vs carboxyl end |
| **Nucleic acid chain of 4** | 4 DNA-type building blocks | 3 released (net bookkeeping) | Yes | Yes: phosphate end vs hydroxyl end |
| **One fat molecule** (non-example) | 1 glycerol + 3 fatty acids | 3 released | **No** | No head-to-tail monomer order |
| **Two chains stuck by hydrogen bonds** (non-example) | 2 chains already built | 0 | Not a new chain | Each chain keeps its own |

**The fat case in detail.** Glycerol is a small molecule with three hydroxyl groups. A fatty acid is a long carbon tail ending in one carboxyl group.

```text
              ┌── fatty acid 1
   glycerol ──┼── fatty acid 2      3 links, so 3 water released
              └── fatty acid 3
```

Each fatty acid attaches to glycerol, not to the previous fatty acid. There is no chain that you could extend by adding a fifth, sixth and seventh unit in the same way.

**Lesson:** condensation is a type of joining. A polymer is one kind of thing you can build with it.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening the key.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences where the water comes from when two monomers join, and where it goes when they are separated.

> [!check]- Answer & Why  
> When two monomers join, one reactive group loses OH and the other loses H. These form water as a new covalent bond links the monomers. In hydrolysis, water is consumed: its OH goes to one freed end and its H to the other. Atoms are conserved in both directions.

> [!question] 2. Discrimination  
> M, N and P are protein monomers. "Head" marks the amino end. Which chains are the same molecule?
>
> - (i) head–M–N–P–tail
> - (ii) tail–P–N–M–head
> - (iii) head–P–N–M–tail

> [!check]- Answer & Why  
> **(i) and (ii) are the same.** In both, M holds the head, N is in the middle and P holds the tail. Only the drawing is turned around. **(iii) differs** because P now holds the head. Compare which monomer owns each end, not left-to-right appearance.

> [!question] 3. Novel transfer: cutting  
> A single straight protein chain of 120 amino acids is hydrolyzed into 5 fragments. Later, all fragments are broken into single amino acids. How much water is used at each stage?

> [!check]- Answer & Why  
> **First stage: 4.** Making 5 pieces from 1 chain needs 4 cuts.  
> **Second stage: 115.** The chain began with 119 bonds, and $119 - 4 = 115$ remain. The fragment lengths do not matter for the total.

> [!question] 4. Novel transfer: working backwards  
> You start with 90 separate monomers. After some joining, 87 water molecules have been released. All products are straight chains (a leftover single monomer counts as a chain of one). How many separate molecules are there?

> [!check]- Answer & Why  
> **3.** Each join reduces the number of separate molecules by one and releases one water. So $90 - 87 = 3$. For several chains, the water released is (total monomers) − (number of chains).

> [!question] 5. Spiral link (ch00.it01)  
> Two nucleic acid chains are held side by side by hydrogen bonds. Gentle heating separates them, and each chain stays whole. How much water was consumed? Why?

> [!check]- Answer & Why  
> **None.** Separating them disrupted only weak interactions. No covalent bond inside either chain was broken, so no hydrolysis occurred. Strong bonds keep each chain's sequence intact, while weak interactions allow the two chains to part.

---

### Retention Anchors

**Primitives**

- **Monomer:** one building block. **Polymer:** a chain of them.
- **Connectors:** hydroxyl, phosphate, amino, carboxyl.
- **Condensation:** joins and releases water. **Hydrolysis:** uses water and breaks.

**Causal edges**

- Each connector gives up a piece → water is released.
- A bond is broken → both ends need a piece back → water is used.
- Two different connectors per monomer → two different chain ends → order has direction.

**Refuted**

- ~~Breaking releases water.~~ It consumes water.
- ~~A–B–C equals C–B–A read from the same kind of end.~~ They are different molecules.

**Next Steps**

Before moving on, sketch a three-monomer chain from memory, label both ends, and mark each bond with its water count. The next unit (ch00.it03, Proteins and Enzymes) takes up the protein chain and asks what a particular sequence of monomers lets it do.
