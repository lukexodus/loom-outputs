## Where Mutations Come From: Errors, Damage, and Repair

**Two refreshers**

- **Copy, then split:** a dividing cell copies its DNA and then separates into two daughter cells, each receiving a full set.
- **Fidelity:** proofreading and mismatch repair make DNA copying errors very rare, but not zero.

### Advance Organizer

You have traced information from DNA to RNA to protein. This chapter asks what happens when the DNA sequence itself changes.

This unit answers two questions:

1. **Does a change become permanent?**
2. **Who can inherit it?**

The next unit asks what particular single-base changes do to a protein.

Two words are needed first:

- A **lesion** is damage or an abnormality in DNA, such as an altered base or a broken backbone. It may still be fixable.
- A **mutation** is a change in DNA sequence that can be passed on when DNA is copied.

A lesion is a problem waiting for an outcome. A mutation is one possible outcome.

> [!question] Entry Prediction  
> Two human skin cells suffer the same damage: water knocks a chemical group off one C, turning it into U.
>
> - **Cell A** has hours before it next copies its DNA.
> - **Cell B** copies its DNA almost immediately, before any repair.
>
> Which cell is likely to give rise to a permanent change? Could either change reach this person's children? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Cell A** will probably restore the C, because the opposite strand still holds a G that records what belongs there.
>
> **Cell B** will produce one daughter cell whose DNA molecule has lost the original information, leading to a permanent change in that cell line.
>
> **Neither change reaches the children.** Skin cells are not ancestors of eggs or sperm.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one damaged letter

Here is a short stretch from the start of an invented gene. The top strand is the **coding strand** (it matches the mRNA, with T in place of U).

```text
position           123  456  789  101112
coding    5'→      ATG  GCA  CGT  AAA     →3'
template  3'←      TAC  CGT  GCA  TTT     ←5'
```

Look at position 7: a **C paired with G**.

Cytosine carries an amino group. A reaction with water can remove it, leaving **uracil (U)**. This loss is called **deamination**.

```text
coding    5'→      ATG  GCA  UGT  AAA     →3'
template  3'←      TAC  CGT  GCA  TTT     ←5'
                             ↑ U facing G: not a proper pair
```

#### Worked example 1: Cell A repairs it

| Step | What happens | Why it works |
| --- | --- | --- |
| 1. Detect | An enzyme finds U in the DNA | U is normal in RNA, but DNA uses T, so U stands out |
| 2. Remove | The U is removed and the backbone is opened | This clears the damaged spot |
| 3. Fill | DNA polymerase extends from the free 3′ hydroxyl and adds **C** | The partner strand has G, and G specifies C |
| 4. Seal | Ligase joins the backbone | The strand is continuous again |

**Result:** C·G is restored. There was a lesion, but **no mutation**.

#### Worked example 2: Cell B copies first

**First copying.** The two old strands separate, and each serves as a template.

| Daughter cell | Old strand it received | Pair at position 7 | Why |
| --- | --- | --- | --- |
| B1 | Top strand, with U | **U·A** | U pairs like T, so polymerase adds A |
| B2 | Bottom strand, with G | C·G | G specifies C, as usual |

B1's DNA molecule no longer contains the original information. If repair now removes the U, it reads the partner **A** and inserts **T**. Repair would lock in the change.

**Second copying of B1.** The A-containing strand specifies T, giving a normal-looking **T·A** pair in one of B1's daughters. No single-base repair system has any clue that C·G was once there.

**Trace it to protein.** Only these codons are needed:

| Codon | Amino acid |
| --- | --- |
| AUG | Met |
| GCA | Ala |
| CGU | Arg |
| UGU | Cys |
| AAA | Lys |

| DNA | mRNA | Protein segment |
| --- | --- | --- |
| Original | AUG GCA **CGU** AAA | Met–Ala–**Arg**–Lys |
| Changed | AUG GCA **UGU** AAA | Met–Ala–**Cys**–Lys |

This base change swaps an amino acid. Because codons are redundant, some base changes do not.

#### Representational: two fates of one lesion

```mermaid
flowchart TD
    N["Normal pair C·G"] -->|"water removes amino group"| L["Lesion U·G"]
    L -->|"repair before copying"| R["C·G restored: no mutation"]
    L -->|"copied before repair"| S["Two daughter DNA molecules"]
    S -->|"from the G strand"| O["C·G: original"]
    S -->|"from the U strand"| U["U·A: original information lost"]
    U -->|"next copy or U replacement"| M["T·A: mutation"]
```

#### Abstract: the invariant rule

> **While the partner strand still holds the original information, one-strand damage can be correctly repaired. Once that information is gone from the DNA molecule, the change is locked in.**

Biologists often say the change has been **fixed** as a mutation. (Population genetics later uses "fixation" for something else: a variant spreading to an entire population.)

#### A mutation creates a new allele

An **allele** is one version of a gene. Your chromosomes come in homologous pairs, so you usually have two copies of a gene, and the two can be different alleles.

In the T·A cell above, one chromosome carries the original allele and its partner chromosome may still match it. The changed copy is now a new allele.

"New" or "different" does not automatically mean harmful, and an allele's name alone does not tell you what trait will result.

> [!question] Faded Example: you finish the trace
>
> 
>
```text
position           123  456  789
coding    5'→      ATG  GAA  TTT   →3'
template  3'←      TAC  CTT  AAA   ←5'
```
>
> The **C on the template strand** at position 4 deaminates to U. The cell copies its DNA before repair.
>
> Given: the starting pair was G·C, and the lesion is G·U (top·bottom).
>
> Complete the rest:
>
> 1. What pair does each daughter molecule have at position 4?
> 2. What pair results after the changed molecule is copied again?
> 3. What are the new mRNA and protein segments? (AUG = Met, GAA = Glu, AAA = Lys, UUU = Phe)

> [!check]- Answer & Why
>
> 1. The daughter built on the top strand has **G·C**, because the old G specifies C. The daughter built on the bottom strand has **A·U**, because the old U specifies A.
> 2. The new A on the top strand specifies T, giving **A·T**.
> 3. mRNA: **AUG AAA UUU**. Protein: **Met–Lys–Phe**, replacing Met–Glu–Phe.
>
> The damage was on the template strand, but copying carried its effect onto **both** strands.

### First-Principles Mechanism & Misconceptions

#### Why do changes happen at all?

DNA is a molecule in warm, watery, chemically active surroundings. It also has to be copied. That gives three routes to trouble.

| Source | Concrete example | Common response |
| --- | --- | --- |
| **Copying error** | Polymerase adds a wrong base and it escapes proofreading | Mismatch repair |
| **Spontaneous damage** (no outside agent needed) | Deamination; a whole A or G base breaking off | Cut out the damage and refill from the partner |
| **Mutagen** (an agent that raises the mutation rate) | Ultraviolet (UV) light bonding two neighboring T's together | Cut out a short stretch and refill |

Other mutagens include certain chemicals in tobacco smoke, which attach to bases, and X-rays, which can break the backbone.

Spontaneous damage is frequent: a human cell loses thousands of A and G bases per day, and many cytosines deaminate. Repair removes the great majority. The mutations are the small remainder.

#### Why is repair powerful but imperfect?

- **Backup:** complementary strands carry the same information in two forms.
- **Race:** repair must often act before copying reaches the lesion.
- **Disguise:** some damage looks like normal DNA.
- **Errors:** repair enzymes can miss a lesion or correct the wrong strand.

**Boundary: some sites change more often.** Some cytosines carry a small added tag called a **methyl group** (–CH₃). When a methylated C deaminates, it becomes **T**, a normal DNA base. The resulting T·G mismatch is harder to resolve correctly than U·G, so these sites are mutation "hotspots."

**Boundary: copying is not always required.** If repair of a T·G mismatch keeps the T and replaces the G with A, the change is fixed without any replication. Faulty rejoining of a broken chromosome can also remove bases without it.

#### Misconception 1: "Mutations arise because the organism needs them"

A **colony** is a visible cluster of cells descended from one cell. An **antibiotic** here means a drug that kills bacteria.

> [!question] Predict  
> Bacteria grow into many colonies on a drug-free "master" plate. A sterile cloth is pressed onto it and then onto three antibiotic plates, copying every colony **in the same positions**. This is called replica plating.
>
> Where will resistant colonies appear if (a) the drug causes the needed mutations, or (b) the mutations happened before drug exposure?

> [!check]- Answer & Why  
> **Refute.** Under (a), each antibiotic plate is a separate event, so survivors should appear in unrelated positions. Under (b), a resistant colony already on the master should survive at the **same position on every copy**. Matching positions are what is observed. Esther and Joshua Lederberg used replica plating in 1952 to show that resistance can exist before exposure.
>
> A rough check: with 200 equally likely positions and independent events, the chance that plates 2 and 3 both match plate 1's spot is $\frac{1}{200}\times\frac{1}{200}=\frac{1}{40{,}000}$.
>
> **Repair.** Mutations arise without regard to what would help. The antibiotic then determines **which existing cells survive and reproduce**. The drug changes which variants become common; it did not write the helpful one here.

The idea that need or use directs inherited changes is often called **Lamarckian**.

**Boundary:** mutagens and stress can raise mutation rates; some stressed bacteria switch on less accurate DNA polymerases. More mutations may include more helpful ones, but the cell does not choose them. Certain immune cells concentrate mutations in their antibody genes (antibodies are proteins that bind invaders). The **region** is targeted, but which change will help is not known in advance.

#### Misconception 2: "A new skin-cell mutation can be passed to children"

**Gametes** are eggs and sperm. The **germline** is the line of cells that leads to gametes. **Somatic** cells are all the other body cells.

> [!question] Predict  
> A UV-caused mutation occurs in one of a man's arm skin cells. A year later he conceives a child. Can the child inherit that mutation? Explain using cell ancestry.

> [!check]- Answer & Why  
> **Refute: no.** A child's starting DNA comes from one egg and one sperm. The arm cell is not an ancestor of any of his sperm, and ordinary body processes do not transfer its new DNA sequence into them.
>
> **Repair.** The mutation can pass to that skin cell's **daughter cells** through mitosis, forming a patch of related cells. "Inherited by cells" is different from "inherited by children."

```mermaid
flowchart TD
    Z["Fertilized egg"] --> E["Early embryo cells"]
    E --> G["Germline lineage"]
    E --> S["Somatic lineages"]
    G --> GA["Eggs or sperm"]
    GA --> C["Mutation can reach a child"]
    S --> B["Skin, liver, muscle"]
    B --> I["Mutation stays within this individual"]
```

**Boundaries of this model:**

- **Early embryo:** a mutation that occurs before the germline is set apart can end up in both body cells and gametes.
- **Many plants:** there is no early, permanent separation. A mutated shoot cell can give rise to a branch whose flowers make gametes carrying it.
- **Bacteria:** there is no germline–somatic split. A fixed mutation passes to that cell's descendants.
- **Possible is not guaranteed:** a germline mutation reaches a child only if a gamete carrying it takes part in fertilization.

### Contrasting Cases

| Case | DNA change locked in? | Can reach sexual offspring? | Deciding reason |
| --- | --- | --- | --- |
| UV-linked T's in skin are correctly repaired | No | No | Original sequence restored |
| Similar damage leads to a changed sequence in skin | Yes | No | Somatic mutation |
| Uncorrected copying error in a sperm-forming cell | Yes | Yes | Germline mutation |
| Change in a plant shoot cell that later forms flowers | Yes | Yes | That body lineage makes gametes |
| **Non-example:** wrong base in one mRNA | No | No | The DNA is unchanged |

A related subtlety: a lesion on a template strand can produce some faulty mRNA **before** any mutation exists. Faulty RNA alone does not show that the DNA sequence has permanently changed.

Ask the two questions in order:

```mermaid
flowchart TD
    A["DNA lesion or mismatch"] --> Q1{"Original information lost from the molecule?"}
    Q1 -->|"No"| P["Still pending or repairable"]
    Q1 -->|"Yes"| Q2{"Is this cell an ancestor of gametes?"}
    Q2 -->|"No"| S["Somatic: cell descendants only"]
    Q2 -->|"Yes"| G["Germline: offspring may inherit"]
```

### Exit Check (Unassisted Production)

Answer aloud or in writing before opening each key.

> [!question] 1. Mechanism recall  
> Why can one-strand damage usually be repaired accurately, and how can DNA copying remove that opportunity?

> [!check]- Answer & Why  
> The undamaged partner strand specifies the correct base by complementary pairing. Copying separates the strands. The daughter molecule built on the damaged strand receives a new partner chosen according to the damaged base, so both strands in that molecule have now lost the original information. The other daughter, built on the undamaged strand, keeps it.

> [!question] 2. Discrimination  
> For each, say whether a mutation is established and whether offspring could inherit it.
>
> - (a) A lost A base in a liver cell is correctly replaced.
> - (b) A copying error becomes fixed in a liver cell.
> - (c) An egg cell contains a fixed new base pair.
> - (d) An egg-forming cell has a U·G lesion that has not yet been repaired or copied.

> [!check]- Answer & Why
>
> - **(a)** No mutation: the original sequence was restored.
> - **(b)** Mutation, somatic: liver cells do not give rise to gametes.
> - **(c)** Mutation, germline: a child can inherit it if this egg is fertilized and develops.
> - **(d)** Not yet a mutation. Being in the germline does not make a lesion permanent. It could be repaired, or it could later be fixed and passed on.

> [!question] 3. Novel transfer  
> A methylated C deaminates in a long-lived nerve cell that no longer divides. Can this become a mutation? Describe the possible repair outcomes, and state whether the person's children could inherit the result.

> [!check]- Answer & Why  
> Deamination produces a **T·G** mismatch. If repair replaces T with C, the original C·G returns. If repair instead replaces G with A, the result is **T·A**, a mutation fixed without replication. If neither happens, the mismatch remains a lesion.
>
> Children cannot inherit it because a nerve cell is not an ancestor of gametes.

> [!question] 4. Evidence and reasoning  
> Two matching bacterial cultures are grown without antibiotic; one is also given a dose of UV. Later testing finds 3 resistant cells per $10^8$ survivors in the untreated culture and 300 per $10^8$ in the UV culture. A student says, "UV made the bacteria produce the mutations they needed to resist the drug." Evaluate this.

> [!check]- Answer & Why  
> The frequency is $300/3=100$ times higher after UV, consistent with UV acting as a mutagen. It does not show aiming: the bacteria had not met the drug when the changes arose. UV damage raises the chance of many kinds of change, a few of which happen to affect resistance. A useful further test is whether unrelated kinds of mutants also become more frequent.

> [!question] 5. Spiral link: fidelity arithmetic  
> A human cell copies about $6.4\times10^9$ base pairs per division. Assume $10^{-10}$ new mutations per base pair per division. How many are expected per division, and along one line of 50 successive divisions? Why might a real line differ?

> [!check]- Answer & Why  
> Per division: $6.4\times10^9\times10^{-10}=0.64$. Over 50 divisions: $50\times0.64=32$.
>
> These are averages, not exact counts. Chance causes variation, and rates differ by site, repair ability, and mutagen exposure. A count of 0.64 means some divisions add none and others add one or more.

> [!question] 6. Spiral link: DNA carries heredity  
> DNA is extracted from a resistant colony that never met the antibiotic and is added to sensitive bacteria able to take up DNA. Some become resistant. What does this support? What should happen if the extract is first treated with an enzyme that destroys DNA?

> [!check]- Answer & Why  
> It supports that the resistance information is carried in DNA and existed before the recipients encountered the drug. Destroying DNA should eliminate the transferred resistance above any background level. A control with no added DNA measures that background, since some recipients could acquire resistance through their own new mutations.

### Retention Anchors

**Primitives**

- **Lesion:** damage or abnormality with an outcome still to be decided.
- **Mutation:** a locked-in DNA sequence change that copying can pass on.
- **Mutagen:** an agent that raises the mutation rate.
- **Allele:** a version of a gene.
- **Germline / somatic:** leads to gametes / does not.

**Causal edges**

- Damage + correct repair → original sequence.
- Damage + copying before repair → one unchanged daughter molecule and one that can carry a mutation.
- Wrong-direction repair → a mutation, even without copying.
- Germline mutation → possible inheritance by offspring.
- Somatic mutation → inheritance by descendant cells.

**Refuted misconceptions**

- Need does not tell mutations what to change. An environment can affect mutation **rates** and which variants **survive**.
- A new skin-cell mutation does not pass to your children.
