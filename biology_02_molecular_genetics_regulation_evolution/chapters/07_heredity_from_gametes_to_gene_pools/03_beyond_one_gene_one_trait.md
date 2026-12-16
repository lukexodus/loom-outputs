## Beyond One Gene, One Trait

### Advance Organizer

So far you have followed one chain: a DNA change alters a protein, the protein alters a cell, and the cell alters the organism. In crosses, you then predicted a trait from two alleles.

That is a good first model, but it leaves a puzzle. **Why can two organisms with the same variant, or even the same genotype, end up different?** This unit adds what the simple model leaves out: other genes, other traits, chance and environment.

**Refreshers**

- **Segregation and dominance (ch07.it02):** each parent passes on one of its two alleles, and a recessive trait typically appears when both copies have reduced function.
- **Regulation (ch06.it07):** cells can change how much working protein they have in response to signals, even after an mRNA has been made.

**Words for the main example**

| Term | Plain meaning |
| --- | --- |
| Phenylalanine (Phe) | An amino acid you must get from food |
| Tyrosine (Tyr) | Another amino acid, which the body can make from Phe |
| PAH | The liver enzyme that turns Phe into Tyr, and the name of its gene |
| PKU (phenylketonuria) | The condition in which PAH works too poorly, so Phe builds up |
| Variant | A DNA sequence that differs from a reference sequence |
| Newborn screening | Testing a few drops of each baby's blood for certain conditions |

> [!question] Entry Prediction  
> Two newborns both have two copies of the same PAH variant, which leaves the enzyme almost useless. One eats a usual diet. The other starts a carefully controlled low-Phe diet in the first days of life.
>
> Predict for each: (a) blood Phe, (b) brain development, (c) whether the DNA differs between them after a year.

> [!check]- Answer & Why  
> (a) Usual diet: very high blood Phe. Low-Phe diet: far lower.  
> (b) Usual diet: severe harm to brain development. Controlled diet: development is largely protected.  
> (c) The diet does not change the PAH variant. Both babies still have it.
>
> **Why:** the enzyme problem only causes a large buildup when there is a large supply of Phe to build up. The diet changes the supply, not the gene.

---

### Intuition to Formalism

#### Step 1: Concrete. Trace one variant from DNA to person

**Worked example: the PAH variant called R408W.** It changes one DNA letter, C to T, in codon 408.

Mini codon table (mRNA, 5'→3'):

| Codon | Meaning |
| --- | --- |
| CGG, CGA | Arg (arginine) |
| UGG | Trp (tryptophan) |
| UAU, UAC | Tyr (tyrosine) |
| UGU, UGC | Cys (cysteine) |
| UGA, UAG, UAA | Stop |

| Level | Reference | R408W | Reason for this step |
| --- | --- | --- | --- |
| Coding strand | 5'-CGG-3' | 5'-**T**GG-3' | The variant is one C→T swap |
| Template strand | 3'-GCC-5' | 3'-**A**CC-5' | Complementary and antiparallel |
| mRNA | 5'-CGG-3' | 5'-**U**GG-3' | Copied from the template; U replaces T |
| Amino acid 408 | Arg | Trp | Looked up in the table |

This is a **missense** substitution: one amino acid is swapped for another. Arg is charged, while Trp is bulky and mostly hydrophobic. The altered protein folds badly and has very little activity.

Now continue up the chain: little PAH activity → Phe from food is not converted → Phe builds up in blood → excess Phe disturbs the developing brain.

Notice the third arrow. **"From food" is where the environment enters the causal chain.**

> [!question] Faded Example: the variant Y414C  
> Codon 414 changes on the coding strand from 5'-TAC-3' to 5'-TGC-3'. The altered enzyme keeps **some** activity.
>
> Fill in: (1) the new template strand, (2) the new mRNA codon, (3) the amino-acid change and substitution type, (4) whether you expect milder or more severe Phe buildup than with two R408W copies, on the same diet.

> [!check]- Answer & Why
>
> 1. 3'-ACG-5' (complementary and antiparallel to TGC).
> 2. 5'-UGC-3'.
> 3. Tyr → Cys, a missense substitution.
> 4. Milder, assuming two Y414C copies. Some working enzyme still converts some Phe.
>
> **Why it matters:** "has PKU variants" is not one single situation. Different alleles can leave different amounts of enzyme activity.

#### Step 2: Representational. Cross genotype with environment

|  | Usual diet | Controlled low-Phe diet from early life |
| --- | --- | --- |
| **Functional PAH** | Typical blood Phe and development | No need for this diet |
| **PKU genotype** | High Phe, severe harm | Much lower Phe, development largely protected |

Treatment in real life is demanding. It usually combines a low-Phe diet with amino acid supplements that contain no Phe. The diet cannot contain zero Phe, because the body needs some to build proteins. One guideline says treatment must be lifelong, aiming for blood Phe of 120–360 µmol/L (a concentration unit). Targets for older children and adults differ between guidelines, and some people are also helped by medicines. [link.springer.com](https://link.springer.com/doi/10.1186/s13023-017-0685-2)[nature](https://www.nature.com/articles/gim2013157/email/correspondent/c1/new)

The same idea drawn as **environment versus outcome**:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" role="img" style="max-width:100%;height:auto">  
<title>Blood phenylalanine against dietary phenylalanine for two genotypes (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="370" fill="`#ffffff`" />  
<rect x="80" y="240" width="520" height="38" fill="`#dcefdc`" />  
<text x="592" y="256" font-size="12" text-anchor="end" fill="`#2f6b2f`">treatment target range</text>  
<line x1="80" y1="310" x2="600" y2="310" stroke="`#222222`" stroke-width="2" />  
<line x1="80" y1="310" x2="80" y2="40" stroke="`#222222`" stroke-width="2" />  
<line x1="80" y1="302" x2="600" y2="286" stroke="`#1f5fa8`" stroke-width="3" />  
<line x1="80" y1="285" x2="600" y2="60" stroke="`#b33a2b`" stroke-width="3" />  
<circle cx="170" cy="246" r="6" fill="`#b33a2b`" />  
<circle cx="540" cy="86" r="6" fill="`#b33a2b`" />  
<text x="175" y="222" font-size="13" fill="`#222222`">PKU genotype, low-Phe diet</text>  
<text x="528" y="82" font-size="13" text-anchor="end" fill="`#222222`">PKU genotype, usual diet</text>  
<text x="592" y="303" font-size="13" text-anchor="end" fill="`#1f5fa8`">functional PAH</text>  
<text x="340" y="340" font-size="14" text-anchor="middle" fill="`#222222`">Environment: Phe eaten (low → usual)</text>  
<text x="28" y="175" font-size="14" text-anchor="middle" fill="`#222222`" transform="rotate(-90 28 175)">Outcome: blood Phe</text>  
<text x="340" y="362" font-size="12" text-anchor="middle" fill="`#555555`">Schematic shapes, not measured data</text>  
</svg>

Read it in two directions:

- **Up and down** at one diet: the genotypes differ.
- **Along one line:** a single genotype gives different outcomes in different environments.

#### Step 3: Abstract. The norm of reaction

A **norm of reaction** is the pattern of phenotypes that **one genotype** produces across a range of environments. Each line in the graph is one.

$$
\text{phenotype} = f_{\text{genotype}}(\text{environment}) + \text{chance}
$$

In words: the genotype shapes *how* the organism responds, and the environment sets *where on that response* it ends up. The "+" is shorthand for "chance also matters", not a claim that the effects simply add.

---

### Three More Ways to Stretch "One Gene, One Trait"

#### Pleiotropy: one gene, many traits

**Pleiotropy** means variation in one gene affects several traits. Untreated PKU can involve severe intellectual disability, epilepsy and behavior problems, and often lighter skin and hair. Pigment is built starting from Tyr, and the PAH block disturbs that supply and process. [link.springer.com](https://link.springer.com/doi/10.1186/s13023-017-0685-2)

One enzyme step feeds into many parts of the body, so one defect shows up in many places.

#### Polygenic traits: many genes, one trait

A **polygenic** trait is affected by variants in many genes. Human height involves thousands of DNA positions, plus nutrition and health.

**Worked toy model** (invented to show the logic):

- Two genes, A and B, on different chromosomes.
- Base height is 160 cm. Each A or B allele adds 2 cm. Alleles a and b add nothing.
- Cross AaBb × AaBb.

Each gene separately gives 0, 1 or 2 "adding" alleles with chances 1/4, 1/2, 1/4. Independent assortment lets you multiply (AND), then add the different routes (OR).

| Adding alleles | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Chance | 1/16 | 4/16 | 6/16 | 4/16 | 1/16 |
| Height (cm) | 160 | 162 | 164 | 166 | 168 |

For example, four adding alleles requires AA **and** BB: $\frac14 \times \frac14 = \frac1{16}$.

Two lessons follow. Different genotypes (AAbb, aaBB, AaBb) give the same 164 cm. And if poor nutrition removed 4 cm from an AABB child, that child would also reach 164 cm.

#### Penetrance and expressivity: whether, and how much

- **Penetrance:** among individuals with a given genotype, the fraction who show the trait **at all**.
- **Expressivity:** among those who show it, **how strongly or in what form** it appears.

**Worked example** (illustrative numbers). Forty people carry the same dominant variant that can cause extra fingers or toes. Thirty have at least one extra digit.

1. Count who shows the trait at all: 30 of 40.
2. Penetrance = 30 ÷ 40 = 75%. Below 100% is called **incomplete penetrance**.
3. Look only at those 30: some have a small bump on one hand, others have full extra digits on hands and feet. This is **variable expressivity**.

> [!question] Faded Example  
> Fifty people have the same dominant variant, and 35 show the trait.
>
> (1) What is the penetrance? (2) A heterozygous person has a child with a partner who lacks the variant. Using that penetrance, what is the chance the child **shows** the trait? Assume only this variant can cause it.

> [!check]- Answer & Why
>
> 1. $35/50 = 70\%$.
> 2. The child must inherit the variant **and** show the trait: $\frac12 \times 0.70 = 0.35$, or 35%.
>
> **Why:** a Punnett square gives the chance of the *genotype*. Penetrance then links genotype to *phenotype*. The 70% is only an estimate, taken from a limited sample in particular environments.

---

### First-Principles Mechanism & Misconceptions

#### Why can identical genotypes differ?

A gene does not contain a finished trait. It contains information for a product that acts inside a busy chemical system.

```mermaid
flowchart LR
    G["Genotype at one gene"] --> P["Protein: amount and activity"]
    R["Gene regulation"] --> P
    E["Environment"] --> R
    E --> C["Cell chemistry"]
    P --> C
    O["Other genes"] --> C
    N["Chance events"] --> C
    C --> T1["Trait 1"]
    C --> T2["Trait 2"]
```

- **Environment** changes raw materials, temperature and signals.
- **Regulation** changes which genes are used and how much. Marks such as DNA methylation can differ between genetically identical individuals.
- **Other genes** change the system in which the protein works. (These make genotypes differ, so they cannot explain differences between truly identical ones.)
- **Chance** matters because cells contain limited numbers of molecules, and developmental events do not unfold identically every time.

#### Misconception 1: "Genes fix traits deterministically"

> [!question] Predict  
> Identical twins start with essentially the same genome. If one develops a disease that genes contribute to, must the other?

> [!check]- Answer & Why  
> **Refute:** no. For many such diseases, one twin is affected and the other is not.
>
> **Repair:** a genotype often changes the *chance* or *range* of outcomes. Some variants come close to fixing an outcome, but that has to be shown for each variant, not assumed.

#### Misconception 2: "If it is genetic, changing the environment cannot change it"

> [!question] Predict  
> A person with PKU has done well on treatment since birth. Has the treatment removed the genetic cause? What can this person pass to a child?

> [!check]- Answer & Why  
> **Refute:** PKU is genetic, **and** diet strongly changes its outcome. Both are true.
>
> **Repair:** "genetic" describes a cause of differences. It does not mean "unchangeable". The diet changes the phenotype, not the PAH sequence, so this person still passes one PKU allele to each child.

#### Boundary conditions

| Single-gene prediction works well when... | It weakens when... |
| --- | --- |
| One variant dominates the outcome | Many genes each contribute |
| Penetrance is near 100% | Penetrance is incomplete |
| Severity varies little | Expressivity varies widely |
| Relevant environments give similar results | Environments shift the outcome strongly |

The words **relevant environments** matter. A variant can predict very accurately where everyone eats a usual diet, and much less accurately once treatment exists.

---

### Contrasting Cases

| Case | Pattern | Can one genotype tell you the outcome? |
| --- | --- | --- |
| PKU | One main gene, pleiotropy, strong diet effect | Only if you also know the diet |
| Extra-digit variant above | Incomplete penetrance, variable expressivity | Gives a chance, not a certainty |
| Height | Polygenic plus environment | One gene tells you very little |
| Sickle-cell (ch05.it05) | One variant, many effects; low oxygen triggers sickling | Predicts the condition well, severity less well |
| **Non-example:** ABO blood type | One gene dominates, stable across ordinary environments | Usually yes (rare genetic and medical exceptions exist) |

**Do not swap these two:**

- Pleiotropy: **one** gene → **many** traits.
- Polygenic: **many** genes → **one** trait.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening its key.

> [!question] 1. Mechanism recall  
> Trace why two people with identical PKU genotypes can have very different brain outcomes. Include the enzyme, Phe and the environment.

> [!check]- Answer & Why  
> Both have little PAH activity, so both convert Phe poorly. How much Phe accumulates depends on how much they take in (and on other body processes). High Phe during development harms the brain, so early control of intake largely protects one person, while a usual diet harms the other. The genotype is the same, but they sit at different points on its norm of reaction.

> [!question] 2. Discrimination  
> Name the concept for each.
>
> - (a) One variant causes both heart and eye problems.
> - (b) Many genes influence skin color.
> - (c) 60% of people with a variant ever develop the condition.
> - (d) Everyone with a variant gets skin patches, from two patches to hundreds.

> [!check]- Answer & Why
>
> - (a) Pleiotropy: one gene, several traits.
> - (b) Polygenic: several genes, one trait.
> - (c) Incomplete penetrance: the question is *whether* the trait appears.
> - (d) Variable expressivity with complete penetrance: everyone shows it, to different degrees.

> [!question] 3. Codon trace and prediction  
> In the PAH variant R243X, coding-strand codon 243 changes from 5'-CGA-3' to 5'-TGA-3'. Use the codon table above.
>
> - (a) Give the template strand, mRNA codon and substitution type.
> - (b) Predict blood Phe for a person with two copies, on a usual diet and on a controlled diet.
> - (c) Predict it for a person with one copy and one functional allele.

> [!check]- Answer & Why
>
> - (a) Template 3'-ACT-5', mRNA 5'-UGA-3'. This is a **nonsense** substitution: an Arg codon becomes a stop, giving a shortened protein. You should expect essentially no activity from this allele.
> - (b) Very high on a usual diet, much lower with controlled intake.
> - (c) Typically no PKU. One functional allele supplies enough enzyme, so the variant is recessive for this phenotype.

> [!question] 4. Novel transfer: one genotype, two temperatures  
> Himalayan rabbits have a pigment-making enzyme that works only in cooler tissue. They are pale on the body and dark on the ears, nose and feet.
>
> Predict (a) the color of fur regrowing on a shaved back patch kept cool with an ice pack, (b) the ears of a rabbit whose ears stay warm while fur grows, and (c) whether either treatment changes its offspring's alleles.

> [!check]- Answer & Why
>
> - (a) Dark: cooling lets the enzyme work there.
> - (b) Pale: the enzyme stays inactive in warm tissue.
> - (c) No. Temperature changes enzyme activity, not the DNA sequence passed on.
>
> This is a norm of reaction: the same genotype, with fur color depending on skin temperature.

> [!question] 5. Novel transfer: whose genotype, whose environment?  
> A woman with two PKU alleles has high blood Phe during pregnancy. Her partner has two functional PAH alleles. Predict the fetus's genotype, its risk and what would change that risk.

> [!check]- Answer & Why  
> The fetus gets one PKU allele from her and one functional allele from him, so it is heterozygous. Yet it is still at **high risk** of harm to the brain and heart, because its environment is the mother's high-Phe blood. This is called maternal PKU.
>
> Outcomes are best when the mother's Phe is held at 120–360 µmol/L before pregnancy and throughout it. A genotype that usually gives no disease does not protect in every environment. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/24667081/)

> [!question] 6. Spiral link: sickle cells and regulation  
> Two adults have two sickle alleles each. One keeps making much more fetal hemoglobin (a form used mainly before birth, which hinders the sickle hemoglobin from forming fibers). Predict who tends to be less severely affected, and name the concept.

> [!check]- Answer & Why  
> The adult with more fetal hemoglobin tends to be less severely affected. Fewer fibers means less sickling, so fewer blocked vessels and broken red cells.
>
> This is **variable expressivity**: the same sickle genotype with different severity. Here the cause is a difference in *how much* of another gene's protein is made, which is gene regulation changing the outcome of a protein-sequence variant.

---

### Retention Anchors

**Primitives**

- **Pleiotropy:** one gene, many traits.
- **Polygenic:** many genes, one trait.
- **Penetrance:** what fraction show it at all.
- **Expressivity:** how much or in what form.
- **Norm of reaction:** one genotype across environments.

**Causal edges**

- PAH variant → less enzyme activity → Phe builds up, **if supply is high** → harm.
- Same genotype + different environment, regulation or chance → phenotypes can differ.
- Genotype probability × penetrance → probability of showing the trait.

**Refuted**

- "Genes fix traits." They often set chances and responses.
- "Genetic means unchangeable." PKU shows otherwise.
- "Changing the trait changes the gene." Diet leaves the PAH sequence as it was.
