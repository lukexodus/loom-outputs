## Loss or Gain of Function: The Sickle-Cell Chain

### Advance Organizer

**Where you are:** Chapter 5 asks how a change in sequence becomes a change you can observe. You can already name a substitution as silent, missense, or nonsense. That name tells you what happened to the **codon**, but not what happens to the **person**.

**What you bring:**

| Earlier idea | One-line refresher |
| --- | --- |
| Folding, conditions, destination | A chain's side chains and surroundings determine its shape and behavior. |
| Substitutions | One base is swapped: silent keeps the amino acid, missense changes it, nonsense creates a stop. |
| Shape does the work | A protein's job depends on which surfaces and pockets it presents, and what fits them. |

**Problem this unit solves:** given a mutation, explain every step from DNA to symptom, and say how the surroundings change the outcome.

**Terms you need first:**

- **Red blood cell:** a flexible, disc-shaped cell that carries oxygen.
- **Hemoglobin:** the protein packed inside red cells that binds oxygen. It is built from four chains, two called **α (alpha)** and two called **β (beta)**.
- ***HBB*:** the gene that codes for the β chain.
- **Capillary:** the narrowest kind of blood vessel. Red cells must bend to squeeze through it.

---

> [!question] Entry Prediction  
> A mutation replaces one amino acid on the outer surface of the β chain. Glutamate (negatively charged) becomes valine (water-avoiding). Write down your predictions before reading on:
>
> 1. Can this hemoglobin still bind oxygen?
> 2. Will the red cells behave the same in the lungs (much oxygen) as in a hard-working muscle (little oxygen)?

> [!check]- Answer & Why
>
> 1. **Yes.** The change is on the outer surface, away from the iron-containing sites that hold oxygen.
> 2. **No.** Hemoglobin changes shape slightly when it lets go of oxygen. That shape offers a small pocket into which the new valine on a neighboring molecule can fit. With oxygen bound, the pocket is not available.
>
> If you predicted "the protein is broken and carries no oxygen," keep that guess in mind. This unit tests it.

---

### Concrete-to-Abstract Model

#### Step 1: A case you can picture

Take red cells from a person whose **two** copies of *HBB* both carry the sickle change. Split them into two tubes. Everything is kept the same except oxygen, the manipulated variable.

| Tube | Oxygen | What you see under a microscope |
| --- | --- | --- |
| A | Plentiful | Mostly round, flexible discs |
| B | Removed | Many cells become long, stiff, and curved ("sickle") |
| B, then oxygen returned | Plentiful again | Many cells become round again |

The DNA is identical in all three observations. The **phenotype** (here, cell shape) is different. So the genotype alone did not fix the outcome.

#### Step 2: What happens between the molecules

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 350" role="img" aria-label="Knob and pocket model of hemoglobin sticking (svg_diagram)" font-family="sans-serif">  
<title>Knob and pocket: when does hemoglobin stick? (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="350" fill="`#ffffff`" />  
<text x="340" y="22" text-anchor="middle" font-size="15" font-weight="bold" fill="`#111111`">Knob and pocket: when does hemoglobin stick? (svg_diagram)</text>  
<g font-size="13" fill="`#111111`">  
<text x="12" y="76" font-weight="bold">1. Normal hemoglobin</text><text x="12" y="94">oxygen removed</text>  
<text x="12" y="176" font-weight="bold">2. Sickle hemoglobin</text><text x="12" y="194">oxygen bound</text>  
<text x="12" y="276" font-weight="bold">3. Sickle hemoglobin</text><text x="12" y="294">oxygen removed</text>  
<text x="475" y="76">Pocket open, but charged</text><text x="475" y="94">spot (−) does not enter</text>  
<text x="475" y="176">Knob present, but no</text><text x="475" y="194">pocket to receive it</text>  
<text x="475" y="276">Knob enters pocket:</text><text x="475" y="294">a chain (fiber) grows</text>  
</g>  
<g fill="`#f4b6b6`" stroke="`#8b1e1e`" stroke-width="2">  
<circle cx="255" cy="80" r="30" /><circle cx="370" cy="80" r="30" />  
<circle cx="255" cy="180" r="30" /><circle cx="370" cy="180" r="30" />  
<circle cx="250" cy="280" r="30" /><circle cx="311" cy="280" r="30" /><circle cx="372" cy="280" r="30" />  
</g>  
<g fill="`#ffffff`" stroke="`#8b1e1e`" stroke-width="2">  
<circle cx="340" cy="80" r="9" /><circle cx="281" cy="280" r="9" /><circle cx="342" cy="280" r="9" />  
</g>  
<circle cx="286" cy="80" r="8" fill="`#2563a8`" />  
<text x="286" y="84" text-anchor="middle" font-size="13" fill="`#ffffff`">−</text>  
<g fill="`#e8890c`">  
<circle cx="286" cy="180" r="8" /><circle cx="281" cy="280" r="8" /><circle cx="342" cy="280" r="8" /><circle cx="403" cy="280" r="8" />  
</g>  
<g font-size="13" text-anchor="middle" fill="`#111111`">  
<text x="255" y="185">O₂</text><text x="370" y="185">O₂</text>  
<text x="428" y="285">…</text>  
<text x="340" y="335">Orange = valine knob · Blue = glutamate (charged) · White notch = pocket</text>  
</g>  
</svg>

Read the three rows as a test. Sticking needs **both**:

- a **knob**: the water-avoiding valine, supplied by the mutation; and
- a **pocket**: a water-avoiding dent, exposed when hemoglobin has released its oxygen.

The hydrophobic effect (water-avoiding surfaces clustering together) holds the knob in the pocket. The drawing is simplified to one line of molecules. Each real hemoglobin has two β chains and several contact surfaces, so the chains bundle into thick, rigid fibers.

#### Step 3: The full causal chain

For a person with two sickle copies:

```mermaid
flowchart TD
    A["DNA coding strand: GAG becomes GTG"] --> B["mRNA codon: GAG becomes GUG"]
    B --> C["Beta chain position 6: Glu becomes Val"]
    C --> D["Water-avoiding knob on hemoglobin surface"]
    D --> E{"Has hemoglobin released oxygen?"}
    E -->|"No"| F["Molecules stay separate: cell stays flexible"]
    E -->|"Yes"| G["Knob enters neighbor pocket: fibers grow"]
    G -.->|"Oxygen returns: fibers dissolve"| F
    G --> H["Red cell stiffens and sickles"]
    H --> I["Capillaries become blocked"]
    H --> J["Cells break early"]
    I --> K["Pain and tissue damage"]
    J --> L["Anemia: too few red cells"]
```

#### Step 4: The general pattern

**Molecule → cell → organism causal chain:** a sequence change matters only through a series of links, and each link must *cause* the next.

$$
\text{DNA} \to \text{RNA} \to \text{protein property} \to \text{cell behavior} \to \text{body phenotype}
$$

**Loss versus gain of function:** compare the mutant protein with the normal one under the same conditions.

| Type | Question that identifies it |
| --- | --- |
| **Loss of function** | Does the protein do *less* of its normal job, or none of it? |
| **Gain of function** | Does the protein do *something new and extra*, or do its normal job more than it should? |

**Environment-dependent phenotype:** the same genotype gives different observable outcomes under different conditions, because a condition controls one of the links.

Sickle hemoglobin is a **gain of function**. Its new harmful property is that **it sticks to other hemoglobin molecules and forms fibers when it has released oxygen**.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example: *HBB* GAG → GTG

**Sequence trace.** These are the first codons of the *HBB* coding strand, written 5'→3'. The starting methionine (Met) is later removed, so numbering begins at the next amino acid.

| Position | (start) | 1 | 2 | 3 | 4 | 5 | **6** | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Normal DNA | ATG | GTG | CAT | CTG | ACT | CCT | **GAG** | GAG |
| Sickle DNA | ATG | GTG | CAT | CTG | ACT | CCT | **GTG** | GAG |
| Normal protein | Met | Val | His | Leu | Thr | Pro | **Glu** | Glu |
| Sickle protein | Met | Val | His | Leu | Thr | Pro | **Val** | Glu |

At position 6, the template strand changes from 3'-CTC-5' to 3'-CAC-5', so the mRNA codon changes from GAG to GUG.

**Causal trace.**

| Link | What happens | Why it leads to the next |
| --- | --- | --- |
| 1. DNA | A is replaced by T in the coding strand | Transcription copies the change into mRNA. |
| 2. mRNA | GAG → GUG | A tRNA carrying valine now pairs here. |
| 3. Amino acid | Glu → Val (missense) | A charged side chain becomes a water-avoiding one. |
| 4. Protein | A sticky knob appears on the surface | It can enter a neighbor's pocket once oxygen is released. |
| 5. Molecules | Fibers grow inside the red cell | Rigid rods push the cell out of shape. |
| 6. Cell | Stiff, sickled, fragile cell | It cannot bend well and breaks early. |
| 7. Organism | Blocked capillaries and anemia | Tissues receive too little oxygen, causing pain and damage. |

**Classification:** gain of function at link 4.

**Environment:** oxygen acts between links 4 and 5. Less oxygen means more molecules in the pocket-exposing shape, so more fibers. More oxygen means fewer fibers.

#### Faded Practice 1: A different change in the same gene

Here the change is in codon 39:

| Position | 38 | **39** | 40 |
| --- | --- | --- | --- |
| Normal coding DNA | ACC | **CAG** | AGG |
| Mutant coding DNA | ACC | **TAG** | AGG |

Codon key: CAG = glutamine (Gln), UAG = stop. The normal β chain has 146 amino acids.

> [!question] Complete the chain  
> Suppose both copies of *HBB* carry this change. Fill in: (a) the mRNA codon change, (b) the substitution type, (c) what happens to the β chain, (d) loss or gain of function, (e) the likely effect on red cells and the body.

> [!check]- Answer & Why
>
> - **(a)** CAG → UAG.
> - **(b)** Nonsense.
> - **(c)** Translation stops after amino acid 38. Only $38/146 \approx 26\%$ of the chain is made, too little to fold and work as a β chain.
> - **(d)** **Loss of function:** the normal job is not done, and no new harmful sticking property is described.
> - **(e)** Very little working hemoglobin can be assembled, so red cells are poorly filled and short-lived, giving severe anemia. This condition is a form of **β-thalassemia**, a disorder caused by a shortage of β chains.
>
> Notice that both this mutation and the sickle mutation can cause anemia. The same symptom does not tell you the type. Classify by what happened to the **protein**.

#### Faded Practice 2: Move the environment

> [!question] Predict the direction  
> Sickle cells travel from a hard-working muscle back to the lungs. What happens to (a) the oxygen on hemoglobin, (b) the pocket, (c) the fibers, (d) the cell shape?

> [!check]- Answer & Why  
> (a) Oxygen binds again. (b) The pocket is no longer available. (c) Fibers come apart. (d) Many cells regain the disc shape.
>
> **Why "many" and not "all":** repeated rounds of sickling damage the cell's outer membrane. Some cells eventually stay sickled even with plenty of oxygen.

#### Misconception Repair 1: "A mutant protein is just a broken protein"

**Why it is tempting:** many mutations do reduce function, as codon 39 does.

**Why it fails here:** sickle hemoglobin still binds and carries oxygen. The main problem is something **extra** that it does: it forms fibers. Once molecules are locked in fibers they hold oxygen less well, but that follows from the sticking.

**Test to apply:** ask "What can the mutant do less of?" and also "What can it now do that the normal one could not?"

#### Misconception Repair 2: "A mutation has the same effect everywhere"

**Why it is tempting:** the DNA change is present all the time.

**Why it fails here:** the tube experiment changed only oxygen, and the cell shape changed. The **genotype** stayed fixed while the **phenotype** did not.

#### Boundaries of this model

- **Not every missense change behaves this way.** Some have little effect, some reduce function, and a few add a new property. You need to know the side chains, their location, and the protein's job.
- **Oxygen is not the only condition.** Dehydration (loss of body water) concentrates hemoglobin inside red cells, which makes fibers form more readily.
- **Time matters.** Fibers take a short while to form. A cell that regains oxygen quickly may not sickle at all.

---

### Exit Check (Production & Transfer)

Close the sections above and write your answers from memory.

> [!question] 1. Production: the whole chain  
> Start from "*HBB* codon GAG becomes GTG." Write every link to a symptom. Name the new harmful property, classify the change, and predict what lower oxygen does.

> [!check]- Answer & Why
>
> - **DNA → mRNA:** GTG in the coding strand gives GUG in mRNA.
> - **mRNA → protein:** valine replaces glutamate at position 6 of the β chain.
> - **Protein property:** a water-avoiding knob sits on the surface. After oxygen is released, it fits a pocket on a neighboring hemoglobin.
> - **Molecule → cell:** hemoglobin forms fibers, and the cell becomes stiff, sickled, and fragile.
> - **Cell → organism:** blocked capillaries cause pain and tissue damage, and early cell breakdown causes anemia.
> - **Classification:** gain of function (new ability to form fibers).
> - **Lower oxygen:** more hemoglobin without oxygen, so more fibers and more sickling.
>
> A complete answer gives a **cause** for each arrow. "Mutation → sickle cells → pain" skips the protein property that explains why it happens.

> [!question] 2. Transfer: one copy, high mountain  
> A person has one normal and one sickle copy of *HBB* (called **sickle cell trait**). Each red cell holds both kinds of hemoglobin, roughly 40% sickle. Normal molecules interrupt fiber growth. Predict the outcome at sea level at rest, and during extreme exercise at high altitude with little drinking water. Explain.

> [!check]- Answer & Why
>
> - **Sea level at rest:** usually no symptoms. Sickle hemoglobin is diluted, normal hemoglobin interrupts fibers, and oxygen is adequate.
> - **Extreme conditions:** risk of sickling rises. Less oxygen exposes more pockets, and dehydration concentrates hemoglobin. Most people with the trait still do not have a crisis, but serious problems can occur.
>
> **Why:** the knob is present in both settings. What changes is how often knobs meet available pockets. "Carries one copy" does not mean "always sick" or "can never be affected."

> [!question] 3. Transfer: the Siamese cat  
> Siamese cats carry a missense change in the gene for an enzyme needed to make dark pigment. The altered enzyme works in cool skin but not at warm core-body temperature. The ears, paws, and tail are cooler than the trunk.
>
> 1. Explain the fur pattern.
> 2. Is this loss or gain of function?
> 3. A small patch on the warm flank is shaved and kept cool while the fur regrows. What do you predict?

> [!check]- Answer & Why
>
> 1. In cool areas the enzyme keeps enough working shape to catalyze pigment production, so fur is dark. In warm areas it does not, so fur is pale.
> 2. **Loss of function** that depends on temperature. The enzyme does less of its normal job when warm and has no new harmful property.
> 3. The patch should regrow **darker**, because cooling restores enzyme activity. The DNA has not changed, so fur that later grows under warm conditions should be pale again.
>
> **Why this differs from sickle cell:** both are missense changes with environment-dependent phenotypes, yet one is a loss and the other a gain. The substitution type does not decide the functional type.

---

### Retention Anchors

**Core primitives**

- **Loss of function:** less of the normal job.
- **Gain of function:** a new property, or too much activity.
- **Environment-dependent phenotype:** same genotype, different outcome under different conditions.

**Causal edges to recall**

GAG → GTG → Glu → Val → surface knob → (oxygen released) → fibers → stiff sickled cell → blocked capillaries and early breakdown → pain, tissue damage, anemia

**Boundary conditions**

- Sickle hemoglobin **still binds oxygen**.
- Fibers need both the knob and the oxygen-free shape.
- One copy usually causes no symptoms, though extreme conditions can matter.
- This chain explains **this** missense change. Work out each new mutation from its own protein and conditions.

**One question to ask of any mutation:** *What changed in the protein, under which conditions does that matter, and how does it reach the cell and the body?*
