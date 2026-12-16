## How We Know DNA Carries Heredity

### Advance Organizer

**Heredity** is the passing of traits from parents to offspring. A bacterium copies itself and splits, and its two daughter cells resemble it. Something physical must be handed over that carries the instructions for that resemblance. This unit asks **which molecule it is, and what evidence would convince a skeptic.**

This is Unit 8 of 49 and the opening of Chapter 1. Later units explain how this molecule is built, copied, read and changed. All of that depends on first knowing which molecule to study.

| You already know | One-sentence refresher |
| --- | --- |
| Chains from parts | Small units (monomers) link into long, directional chains (polymers). |
| Shape does the work | An enzyme is usually a protein whose folded shape lets it act on particular molecules. |
| Copy, then split | A cell copies its contents, including its instructions, and then divides. |
| Testing models | Rival explanations are separated by finding a case where they predict different results. |

**Words you will need**

| Term | Plain meaning |
| --- | --- |
| Genetic material | The substance that carries heritable instructions |
| Strain | A family line of bacteria sharing heritable traits |
| Capsule | A slippery sugar-polymer coat around some bacteria |
| Colony | A visible mound of cells descended from one cell |
| DNA, RNA | Two related kinds of long-chain molecule found in cells |

Two words organize everything that follows:

- **Genotype:** the heritable instructions a cell or organism carries.
- **Phenotype:** the traits you can observe, such as shape, color or ability to cause disease.

> [!question] Entry Prediction  
> One strain of pneumonia bacteria has a capsule and kills mice. Call it **S**, for its smooth colonies. Another has no capsule and is harmless. Call it **R**, for rough.
>
> You heat the S bacteria until they are dead, mix them with living R bacteria, and inject the mixture into a mouse. Does the mouse live or die? Write down your answer and your reason before opening the box.

> [!check]- Answer & Why  
> **The mouse dies, and living S bacteria can be recovered from it.** Each ingredient is harmless alone, so "harmless plus harmless gives harmless" is a natural guess. It fails because the two ingredients are not independent: something in the dead S cells can change some of the living R cells.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Griffith's mice (1928)

Frederick Griffith ran four injections.

| Injection | Mouse | Living bacteria recovered |
| --- | --- | --- |
| Living R | Lives | No disease-causing cells |
| Living S | Dies | S |
| Heat-killed S | Lives | None |
| Heat-killed S **+** living R | **Dies** | **Living S** |

The first three rows are **controls**. They show what each ingredient does alone, so the fourth result can only come from the combination.

The recovered S bacteria divided and produced more S bacteria. The change was therefore **heritable**: the genotype had changed, and the phenotype (capsule, smooth colonies, lethality) followed.

This is **bacterial transformation**: a living cell takes up genetic material from its surroundings and gains a new heritable trait.

```mermaid
flowchart LR
    A["Dead S cell breaks open"] --> B["Its genetic material is released"]
    B --> C["A few living R cells take some up"]
    C --> D["Those cells can now build a capsule"]
    D --> E["Capsule shields them from mouse defenses"]
    E --> F["They multiply, daughters also have capsules"]
    F --> G["Mouse dies"]
```

Only a few R cells are transformed. The mouse's defenses remove unprotected cells, so the rare encapsulated ones are the ones that multiply.

Griffith showed that *something* was transferred. He did not identify it.

#### Step 2: Avery's enzyme knock-outs (1944), worked example

Oswald Avery, Colin MacLeod and Maclyn McCarty moved the experiment into test tubes. They broke open heat-killed S cells to make an **extract**, a soup of their molecules. Added to living R cells, the extract produced some S colonies.

Then they destroyed one kind of molecule at a time. Each enzyme's active site fits only certain targets, and these enzymes cut their targets apart by hydrolysis.

| Enzyme | Destroys |
| --- | --- |
| Protease | Protein |
| RNase | RNA |
| DNase | DNA |
| Capsule-digesting enzyme | The capsule sugar polymer |

**Worked reasoning.** The manipulated variable is which enzyme is added. The measured outcome is whether S colonies appear.

| Tube (all receive living R) | S colonies? | Reasoning | Conclusion |
| --- | --- | --- | --- |
| 1. Untreated extract | Yes | The system works | Positive control |
| 2. No extract | No | R does not noticeably turn into S by itself | Negative control |
| 3. Extract + protease | Yes | Protein was destroyed, activity remained | Protein is not the carrier |
| 4. Extract + RNase | Yes | RNA was destroyed, activity remained | RNA is not the carrier |
| 5. Extract + capsule digester | Yes | Capsule sugar was destroyed, activity remained | Capsule sugar is not the carrier |
| 6. Extract + DNase | **No** | DNA was destroyed, activity vanished | **DNA is required** |

The table is a simplified teaching version. In 1944 the DNA-destroying preparations were not fully pure, and tests with purified DNase followed in 1946.

Tube 6 shows that DNA is **necessary**. A second line of evidence pointed to DNA being **enough**: highly purified material that behaved chemically like DNA could transform R cells by itself.

#### Step 3: Hershey and Chase's labels (1952), worked example

Alfred Hershey and Martha Chase used a different strategy: instead of destroying candidates, **follow them**.

A **bacteriophage** (phage) is a virus that infects bacteria. A virus is a tiny particle that can make more of itself only inside a host cell. The phage they used is essentially DNA inside a protein coat. It sticks to the outside of a bacterium and sends material in.

A **radioactive label** is a radioactive version of an atom. It behaves chemically like the ordinary atom, but a detector can find it.

- DNA contains phosphorus (in its phosphate groups) and no sulfur. Radioactive phosphorus, **³²P**, therefore tags DNA.
- Some amino acids contain sulfur, and these phage proteins carry essentially no phosphorus. Radioactive sulfur, **³⁵S**, therefore tags protein.

They made two separate batches of phage, one with each label. After the phage attached to bacteria, a kitchen blender knocked the empty coats off. A **centrifuge** (a fast spinner) then pushed the heavy bacteria into a lump at the bottom, the **pellet**, leaving the light coats in the liquid.

```mermaid
flowchart TD
    A["Labeled phage attach to bacteria"] --> B["Blender shakes off outer coats"]
    B --> C["Centrifuge separates by weight"]
    C --> D["Pellet: bacteria plus whatever entered them"]
    C --> E["Liquid: stripped-off phage coats"]
    D -.-> F["Mostly 32P, the DNA label"]
    E -.-> G["Mostly 35S, the protein label"]
```

**Worked calculation** (round, illustrative numbers that follow the reported pattern):

| Batch | Total counts | In liquid | In pellet | Share that stayed with cells |
| --- | --- | --- | --- | --- |
| ³²P (DNA) | 10,000 | 2,500 | 7,500 | $7{,}500 / 10{,}000 = 75\%$ |
| ³⁵S (protein) | 10,000 | 8,000 | 2,000 | $2{,}000 / 10{,}000 = 20\%$ |

Most of the DNA label stayed with the cells, and most of the protein label came off. The infected cells went on to make new phage. Some of the parents' ³²P turned up in those offspring, while almost none of the ³⁵S did.

**Faded example.** Complete the next run yourself.

> [!question] Fill in the blanks
>
| Batch | Total counts | In liquid | In pellet | Share with cells |
| --- | --- | --- | --- | --- |
| ³²P | 6,000 | 1,500 | ___ | ___ |
| ³⁵S | 4,000 | 3,000 | ___ | ___ |
>
> Which molecule mainly entered the cells? If you skipped the blender, where would most of the ³⁵S end up?

> [!check]- Answer & Why
>
> - ³²P: $6{,}000 - 1{,}500 = 4{,}500$ in the pellet, so $4{,}500 / 6{,}000 = 75\%$.
> - ³⁵S: $4{,}000 - 3{,}000 = 1{,}000$ in the pellet, so $1{,}000 / 4{,}000 = 25\%$.
>
> **DNA mainly entered.** Compare percentages, not raw counts, because the two batches started with different totals.
>
> **Without the blender, most ³⁵S would be in the pellet.** The coats would still be stuck to the bacteria and would sink with them. You could not tell "outside, attached" from "inside", so the two molecules would look alike.

#### The invariant rule

Stripped of mice, enzymes and blenders, the logic is this:

> A candidate is supported as genetic material when **destroying it** stops the heritable change, or when **it is what gets transferred** into cells that then produce the new instructions. A candidate is ruled out as the carrier when you can remove it and the change still happens.

### First-Principles Mechanism & Misconceptions

**Why does this logic work?** Heritable instructions are stored in the structure of a physical molecule. Break that structure and the instructions are lost. Move that molecule into another cell and the instructions can move with it. Because the recipient copies them before dividing, its descendants have them too.

#### Misconception 1: "Protein must carry heredity because it is more varied"

> [!question] Predict  
> Proteins use 20 kinds of amino acid. DNA uses only 4 kinds of monomer. Can a 4-letter chain store enough variety to be genetic material?

> [!check]- Answer & Why  
> **Yes.** Variety comes from **order** and **length**, not only from the number of letter types.

**Refute.** A chain of length $n$ built from 4 kinds of monomer has $4^n$ possible orders.

| Chain length | Possible orders |
| --- | --- |
| 2 | $4^2 = 16$ |
| 10 | $4^{10} = 1{,}048{,}576$ |
| 100 | $4^{100} \approx 10^{60}$ |

Morse code spells any English message using mainly two signals, dots and dashes, plus pauses.

**Repair.** Chemical variety shows what a molecule *could* do. Only an experiment shows what it *does*. Protein was a reasonable hypothesis, and many scientists favored it, partly because DNA was thought to be a dull repeating chain. Avery's knock-outs and the Hershey–Chase labels counted against it.

#### Misconception 2: "The heat-killed bacteria came back to life"

> [!question] Predict  
> Living S bacteria came out of a mouse that received dead S and living R. Name three possible explanations.

> [!check]- Answer & Why  
> (1) The dead S cells revived. (2) Some R cells changed into S on their own. (3) Living R cells acquired something from the dead S cells.

**Refute.** Each explanation predicts something different.

| Hypothesis | Prediction | Test |
| --- | --- | --- |
| Dead S revived | Heat-killed S alone should sometimes kill | It did not |
| R changed back on its own | New capsule should match R's ancestral capsule type | Griffith's R came from a type II line, but the recovered S had **type III** capsules, like the dead donor |
| Living R was transformed | Recovered cells are R's descendants carrying a donor trait | See below |

"Type II" and "type III" are two chemically different capsules.

A modern-style test makes the last point visible. Give the R cells an extra heritable tag, such as resistance to a particular antibiotic (a bacteria-killing drug), that the S donor lacks. Smooth cells recovered after mixing carry the resistance. They must descend from the **living R** cells.

**Repair.** The dead cells stayed dead. Their **molecules** survived the gentle heating (about 60 °C) well enough to be taken up. Death of a cell and destruction of its information are different events.

#### Where the model stops

- **Some viruses use RNA, not DNA, as their genetic material**, including influenza viruses and tobacco mosaic virus. Cells use DNA. The testing logic stays the same even when the answer differs.
- **Not every bacterium takes up DNA.** Many species do so poorly or only under certain conditions. A failed transformation does not show that DNA is not the genetic material.
- **No single run was airtight.** Enzymes and extracts can be impure, and some protein label stayed with the cells in the blender experiment. The case is strong because independent methods agree.

This unit traces evidence, not DNA letter sequences. Sequence and codon reading needs ideas introduced in later units.

### Contrasting Cases

#### Three ways to identify a carrier

|  | Griffith | Avery and colleagues | Hershey and Chase |
| --- | --- | --- | --- |
| Strategy | Mix and observe | **Destroy** one candidate at a time | **Label** and follow candidates |
| System | Bacteria in mice | Bacteria in tubes | Phage and bacteria |
| Shows | Something heritable transfers | DNA is needed for transfer | DNA mainly enters the cell |
| Does not show by itself | Which molecule | That every organism uses DNA | That no protein at all enters |

**Non-example.** "Chemical analysis finds DNA inside cells, so DNA carries heredity." Cells also contain protein, RNA, sugars and fats. **Presence is not evidence of function.** Nothing was destroyed or transferred, so no rival was ruled out.

#### Genotype change or phenotype change?

| Case | Phenotype changes? | Genotype changes? | Passed to offspring? |
| --- | --- | --- | --- |
| R cell transformed to S | Yes | Yes | Yes |
| S cell's capsule digested off by an added enzyme | Yes, briefly looks capsule-free | No | No, daughters build capsules |
| Siamese cat with darker fur on cooler body parts | Varies with temperature | No | The darkening itself is not passed on |

The Siamese cat carries instructions for a heat-sensitive version of a pigment-making enzyme. It works on cool ears and paws and poorly on the warm body. So **genotype alone does not fix phenotype**: the environment matters too.

This also answers a common error, that traits acquired during life are automatically inherited. A cat kept in the cold may grow darker fur, but this does not rewrite what its kittens inherit. Transformation is different because the **instructions themselves** were changed. R cells did not grow capsules because they needed them.

### Exit Check (Unassisted Production)

Answer each from memory, in writing, before opening its box.

> [!question] 1. Mechanism recall  
> Explain, in causal steps, why heat-killed S plus living R kills a mouse when neither does alone.

> [!check]- Answer & Why  
> Heating kills the S cells but leaves enough of their DNA usable. A few living R cells take up some of it. They gain the instructions for a capsule, so they evade the mouse's defenses, multiply and pass the trait to daughters. Dead S cells cannot multiply, and unchanged R cells are cleared, which is why each is harmless alone.

> [!question] 2. Predict the tubes  
> Every tube starts with living R cells. Predict whether S colonies appear and say what each result tells you.
>
> - **Tube A:** extract treated with protease **and** RNase together.
> - **Tube B:** extract treated with DNase that was first heated until permanently unfolded.
> - **Tube C:** untreated extract is added, transformation occurs, and **afterward** DNase is added to the growing S cells.

> [!check]- Answer & Why
>
> - **A: S appears.** Neither protein nor RNA is required, even when both are destroyed. This excludes the idea that either could substitute for the other.
> - **B: S appears.** An unfolded enzyme has no working active site. The loss of activity with working DNase therefore comes from its DNA-cutting action, not merely from adding that substance.
> - **C: S remains.** The transfer has already happened, and the DNA is now inside intact cells, where DNase added outside does not reach it. Their daughters are still S.

> [!question] 3. Discriminate  
> An S cell suffers a **mutation** (a heritable change in its instructions) that ruins an enzyme needed to build the capsule. Separately, another S culture is grown with a chemical that blocks that same enzyme without altering any instructions. Both look rough. What happens to each after they grow for many generations in fresh medium with nothing added?

> [!check]- Answer & Why
>
> - **Mutant: stays rough.** Its genotype changed, so descendants inherit the faulty instructions (barring a rare reversing change).
> - **Chemically blocked: returns to smooth.** The instructions were intact all along. Once the blocker is diluted away, the enzyme activity and capsule return.
>
> Identical phenotypes can have different causes. Looking at descendants under normal conditions separates them.

> [!question] 4. Novel transfer  
> Two strains of a plant virus, X and Y, each consist of RNA inside a protein coat, and their coats are distinguishable. You assemble hybrid particles with **X's coat** and **Y's RNA**, then infect a leaf. What coat do the offspring viruses have? Which candidate does this rule out, and what does it say about DNA?

> [!check]- Answer & Why  
> **The offspring have Y's coat.** The instructions came from Y's RNA. X's coat protein was present in the infecting particle but did not determine the offspring, which rules it out as the carrier here.
>
> **It does not undo the DNA results.** It marks their boundary: this virus uses RNA. An experiment like this was carried out with tobacco mosaic virus in the 1950s.

> [!question] 5. Spiral link: testing models  
> A critic says: "DNase did not destroy the instructions. It just killed the R cells, so no S colonies could form." Design a control, and state what each explanation predicts.

> [!check]- Answer & Why  
> Add DNase to R cells **without any extract**, and compare their growth with untreated R cells. Keep the number of cells, food and temperature the same.
>
> - If the critic is right, far fewer R colonies appear with DNase.
> - If DNase acts on the extract's DNA and spares the cells, R colony numbers are about the same.
>
> The control works because the two explanations predict **different observations**. Similar growth rejects the critic's account.

### Retention Anchors

**Primitives**

- **Genotype:** heritable instructions. **Phenotype:** observable traits.
- **Transformation:** uptake of genetic material that produces a heritable change.
- **Identification:** destroy a candidate, or label it and follow it.

**Causal edges**

- Genotype + environment → phenotype
- Dead S material → taken up by living R → capsule → S descendants
- DNase destroys DNA → transformation is lost
- Phage infects → mostly DNA enters → new phage are made

**Refuted**

- ✗ "More chemical variety means protein must be the carrier." Order and length give DNA enormous capacity, and experiments decide.
- ✗ "Dead bacteria revived." Living R cells were changed.
- ✗ "Genotype alone fixes every trait." Environment can change phenotype.

**Boundary:** cells use DNA, while some viruses use RNA.

**Next:** what DNA is built from, and why its chain has a direction.
