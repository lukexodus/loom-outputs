## The Polymerase Rulebook: Primers and 5'→3' Growth

### Advance Organizer

**Where we are.** Chapter 2 asks how a cell copies its DNA. In the last unit (*Semiconservative Replication*), the Meselson–Stahl density-labeling experiment showed that each new DNA molecule keeps one old strand and gets one newly built strand. That tells us *what* the copy looks like. It does not tell us *how a single strand actually gets built*.

**Quick refreshers (one line each).**

- *Proteins and enzymes:* an enzyme's folded shape forms an active site that holds specific molecules and speeds up one chemical reaction.
- *Nucleotides and the directional backbone:* a nucleotide is a phosphate, a sugar, and a base. Nucleotides link into a chain whose two ends differ: a **5' end** (a phosphate) and a **3' end** (a hydroxyl group, written –OH).
- *Semiconservative replication:* each old strand serves as a template for one new strand, using complementary base pairing (A with T, G with C).

**The problem this unit solves.** The enzyme that builds the new strand is **DNA polymerase**. It follows two strict rules that produce odd-looking consequences:

1. It can only **extend** a strand that already exists, and only at one specific end.
2. It cannot begin a strand from nothing.

If both rules are true, something else must supply a starting strand. By the end of this unit you will be able to build a new strand on a short template, one base at a time, and explain why the polymerase needs help to start.

**New terms, in plain words**

| Term | Plain meaning |
| --- | --- |
| **Template** | The existing strand whose bases are read to decide what to add |
| **Primer** | A short starter strand, already paired to the template, that the polymerase can extend |
| **Primase** | The enzyme that builds the primer |
| **Extension** | Adding one nucleotide to the end of a growing strand |

> [!question] Entry Prediction  
> A test tube contains a single 12-nucleotide DNA template strand, DNA polymerase, and a plentiful supply of all four kinds of free nucleotides, with everything else the polymerase needs.
>
> **Tube A** contains only this. **Tube B** also contains a short 4-nucleotide strand already paired to one end of the template.
>
> Predict what happens in each tube, and why. Commit to your prediction before opening the answer.
>
> > [!check]- Answer & Why  
> > **Tube A:** essentially nothing. The polymerase can only extend a strand that already exists, and Tube A has no paired strand to extend.   
> > **Tube B:** the short strand is extended base by base until the template is fully paired, adding $12 - 4 = 8$ nucleotides.   
> > **Why:** the polymerase's chemistry needs a specific chemical group, a free 3' hydroxyl, already sitting at the end of a paired strand. Tube B supplies one; Tube A does not. The sections below show exactly what that group does.

### Concrete-to-Abstract Model

#### Step 1: The concrete case (the chemistry of one addition)

Picture the growing strand. Its last nucleotide ends in a **3' hydroxyl** (–OH).

Meanwhile, a free nucleotide floats nearby. Free nucleotides come in a special form: the sugar's 5' carbon carries **three phosphates in a row** (a *triphosphate*). This form does two jobs:

- It is the **monomer** (the building block) that gets added to the chain.
- It is also the **energy source**. The bond holding the outer two phosphates to the rest is high in energy. When the polymerase breaks it, the released energy pays for forming the new backbone bond. The two outer phosphates leave as a pair, and the innermost phosphate stays and becomes part of the backbone.

The addition is a **condensation** reaction (building a polymer by joining monomers and releasing a small piece): the –OH at the chain's 3' end attacks the innermost phosphate of the incoming nucleotide and forms a new covalent bond.

Notice what the new nucleotide brings with it: a **fresh 3' –OH** at its own far end. So after every addition, the chain once again ends in a free 3' –OH, ready for the next one.

#### Step 2: The structural diagram

```mermaid
flowchart TD
    A["Primer paired to template, ending in a free 3' OH"] --> B["Polymerase active site holds template, primer end, and an incoming triphosphate nucleotide"]
    B --> C["Incoming nucleotide pairs with the next template base (A-T, G-C)"]
    C --> D["3' OH attacks the innermost phosphate, forming a new backbone bond"]
    D --> E["Outer two phosphates leave as a pair, releasing the energy that pays for the bond"]
    E --> F["Strand is one nucleotide longer, and its new end has a fresh 3' OH"]
    F --> B
```

The loop from F back to B is the whole mechanism: **each addition recreates the very group needed for the next one.** That is why the strand grows in only one direction.

#### Step 3: The 12-nucleotide anchor, written out

The template is drawn **3'→5'** (left to right). The new strand pairs **antiparallel**, meaning it runs the opposite way, so it reads 5'→3' left to right.

```
Template   3'- T  A  C  G  C  T  A  G  G  T  C  A -5'
Primer     5'- A  T  G  C                          3'   (4 nt, already paired)
                          ->  ->  ->  ->  ->  ->  ->  ->   growth: new nucleotides
                                                           join at the primer's 3' end
```

Growth moves rightward because the primer's 3' end is on the right, pointing toward the template's 5' end.

#### Step 4: The abstract invariant

> **Rule 1 (direction):** DNA polymerase adds each new nucleotide to the **3' end** of the growing strand. So new DNA is always built **5'→3'**.  
> **Rule 2 (start):** it needs a **free 3' –OH** already in place, so it **cannot begin a strand from nothing**.

#### Step 5: Where the starter comes from

Primase is a different enzyme that can begin a chain from scratch, with no pre-existing end. It lays down a short **RNA primer**, typically around 10 nucleotides, though the length varies by organism. Here you only need to know that RNA is a chemical relative of DNA, built from nucleotides that link in the same 5'→3' way, and that the primer ends in a free 3' –OH. Primase supplies the end the polymerase requires. (What RNA is, and what happens to the primer afterward, are topics for later units.)

### Worked → Faded Practice + Misconception Repair

#### Worked example (fully annotated)

Extend the primer on the anchor template from the diagram.

**Template:** 3'-T A C G C T A G G T C A-5'   
**Primer:** 5'-A T G C-3'

| Step | What we do | Why |
| --- | --- | --- |
| 1 | Confirm the primer is paired: T–A, A–T, C–G, G–C. | Pairing by complementarity holds the primer on the template in the antiparallel arrangement. |
| 2 | Locate the primer's 3' end (the right-hand C). | Extension happens only here. |
| 3 | Read the next template base: **C** (position 5). | The new base must be its complement, **G**. Add G to the 3' end. |
| 4 | Next template bases: T, A, G, G, T, C, A. Complements: **A, T, C, C, A, G, T**. | Apply A↔T and G↔C to each template base in order, always adding at the new 3' end. |
| 5 | Final strand: **5'-A T G C G A T C C A G T-3'**. | The primer's 4 nucleotides plus 8 added = 12, matching the template length. |

**Check by counting:** additions = template length − primer length $= 12 - 4 = 8$. Our added segment GATCCAGT has 8 letters, so the count agrees.

#### Faded example (you complete it)

**Template:** 3'-G G A T C C G A T T A C-5'   
**Primer:** 5'-C C T-3'

The first step is done for you: the primer pairs with the first three template bases (G–C, G–C, A–T). The next template base is T, so the first added nucleotide is **A**.

> [!question]  
> Write the full new 12-nucleotide strand (primer included), 5'→3'. Then state how many nucleotides were added after the primer.
>
> > [!check]- Answer & Why  
> > Remaining template bases after the first three: T C C G A T T A C. Complements: **A G G C T A A T G**.   
> > Full strand: **5'-C C T A G G C T A A T G-3'**.   
> > Nucleotides added: $12 - 3 = 9$.   
> > **Why each letter:** each added base is the complement of the template base opposite it, and each is attached to the 3' end of the strand built so far. A common slip is to write the new strand 3'→5' to "line up" with the template. Antiparallel pairing means the new strand reads 5'→3' only when the template is drawn 3'→5'.

#### Misconception repair

**Misconception 1: "DNA polymerase can start a new strand from nothing."**

*Why it feels plausible:* the polymerase is "the enzyme that makes DNA," so it seems it should be able to make DNA from scratch.

*Refutation:* the polymerase's reaction is *a free 3' –OH attacking an incoming nucleotide's phosphate*. With no existing strand, there is no 3' –OH to do the attacking, so the reaction has nothing to start from. That is why primase and its primer are needed.

**Misconception 2: "The polymerase can add nucleotides to either end of a strand."**

*Refutation:* the 5' end of a strand is a phosphate, not a hydroxyl, so it has no –OH to attack an incoming triphosphate. Adding at the 5' end would require a different chemistry. And because each new nucleotide is delivered with its energy-carrying triphosphate on its 5' side, the polymerase has only one way to link it. New DNA is always built 5'→3'.

> [!question]  
> A student says: "If I want to lengthen a primer at its 5' end, I should just supply more nucleotides and the polymerase will add them there." Using the rulebook, say what will actually happen and why.
>
> > [!check]- Answer & Why  
> > Nothing will be added at the 5' end. The primer's 5' end has a phosphate, not a hydroxyl, so there is no group to attack an incoming nucleotide. If the primer's 3' end is free and paired, the polymerase will extend *that* end instead. The growth direction is fixed by the chemistry of the end, not by where we would like growth to happen.

#### Boundary conditions

- **Rule 1 holds even in unusual cases.** Telomerase and reverse transcriptase are enzymes (named here only so you recognize them later) that use templates that are not an ordinary DNA strand, but they still add nucleotides to a 3' end.
- **The rule does not say where the primer comes from or what it is made of.** It says only that a free 3' –OH must be present.

### Exit Check (Production & Transfer)

> [!question]  
> **Part 1 (causal explanation).** In your own words, explain why DNA polymerase cannot start a new strand alone and what supplies the missing piece. Your answer should use the terms *3' hydroxyl*, *primer*, and *primase*.
>
> > [!check]- Answer & Why  
> > DNA polymerase works by using a strand's free 3' –OH to attack the phosphate of an incoming nucleotide. A brand-new strand has no 3' –OH to begin with, so the polymerase has nothing to extend. Primase, a different enzyme, can start a chain from scratch and builds a short primer. The primer, paired to the template, ends in a free 3' –OH, which the polymerase can then extend. The key causal link is *no 3' –OH → no reaction → no start*.

> [!question]  
> **Part 2 (production).**   
> Template: 3'-A T G G C A T T C G A G-5'   
> Primer: 5'-T A C-3'   
> Write the complete new strand 5'→3' and state the number of nucleotides added.
>
> > [!check]- Answer & Why  
> > The primer pairs with A, T, G (T–A, A–T, C–G). Remaining template bases: G C A T T C G A G. Complements: **C G T A A G C T C**.   
> > Full strand: **5'-T A C C G T A A G C T C-3'**. Added: $12 - 3 = 9$.   
> > **Why:** same procedure as the worked example: complement each template base in order, always adding at the growing 3' end.

> [!question]  
> **Part 3 (novel application).** A researcher supplies a modified nucleotide that has *no hydroxyl* on its 3' carbon (the rest of the molecule is normal, including its triphosphate). The polymerase adds it to a growing strand as the 7th added nucleotide. Predict what happens to that strand next, and explain. Then predict what would happen if the researcher instead supplied *normal* nucleotides lacking two of their three phosphates.
>
> > [!check]- Answer & Why  
> > **Modified 3' end:** the strand stops growing. The modified nucleotide itself can be added, because its triphosphate and base pairing are normal. But once added, the strand's end has no 3' –OH, which breaks the loop in the diagram: there is no group to attack the next incoming nucleotide. So growth halts right after that nucleotide, leaving a strand 7 nucleotides longer than the primer.   
> > **Nucleotides lacking two phosphates:** very little or no extension. The energy that pays for each new bond comes from breaking the triphosphate's outer bond, so the monomer would be present but the energy supply would be missing. This shows that *both* roles of the triphosphate (monomer and energy) matter.

### Retention Anchors

**Core primitives**

- **Template:** the strand whose bases dictate what is added.
- **Primer:** a short paired starter strand ending in a free 3' –OH.
- **Primase:** the enzyme that can begin a chain from nothing and supplies the primer.
- **Triphosphate nucleotide:** the building block and the energy source for each addition.

**Causal edges**

- Free 3' –OH → attacks the incoming nucleotide's phosphate → new bond forms.
- Triphosphate bond breaks → energy released → pays for the new backbone bond.
- New nucleotide brings its own 3' –OH → the next addition is possible → growth repeats, always 5'→3'.
- No existing 3' –OH → no reaction → DNA polymerase cannot start alone.

**Boundary conditions**

- The rule is about the *chemistry of the ends*: 3' –OH is required, and 5' ends cannot be extended.
- Unusual templates (as in telomerase and reverse transcriptase) change what is *read*, not which end is *extended*.

**Spiral links**

- *Nucleotides and the directional backbone:* the 5' phosphate / 3' hydroxyl asymmetry is why growth has a direction at all.
- *Proteins and enzymes:* the polymerase's active site holds template, primer end, and incoming nucleotide together in the right positions, and the shape of the site is what makes the reaction happen only there.

**Next unit:** the replication fork, where these two rules are put to work on a full-length stretch of DNA.
