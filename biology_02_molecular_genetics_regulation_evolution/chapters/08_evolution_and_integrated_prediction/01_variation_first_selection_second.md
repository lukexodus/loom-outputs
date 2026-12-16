## Variation First, Selection Second

### Advance Organizer

**Where this fits.** You have followed a change in DNA through transcription and translation to a change in a protein. This chapter asks what happens to such changes in a whole group of cells or organisms over generations. The first question is about **timing and cause**:

> When an environment makes a trait useful, does the environment *produce* the needed DNA change, or does it only *sort* cells that already differ?

**Three refreshers**

- **Testing models:** a good test is one where competing hypotheses predict *different* results, with controls to rule out other explanations.
- **Mutation sources:** copying errors and DNA damage can become permanent changes in DNA if repair does not correct them.
- **Signals and stress:** a cell can change which gene products it makes or activates without changing its DNA sequence.

**Words you need**

| Word | Plain meaning |
| --- | --- |
| Antibiotic | A chemical that kills bacteria or stops their growth |
| Sensitive / resistant | Stopped by the antibiotic / able to grow despite it |
| Agar plate | A dish of firm, nutrient-containing gel on which bacteria grow |
| Colony | A visible mound of cells descended from one starting cell |
| Lawn | Growth so dense that it covers the plate in a continuous sheet |
| Selection (in this unit) | The environment stops some cells and leaves others |

**Three new ideas:** (1) mutation is not directed by need, (2) two rival explanations make different predictions, and (3) replica plating can tell them apart.

> [!question] Entry Prediction  
> A plate carries a lawn of bacteria that have **never met** the antibiotic streptomycin. You press a sterile piece of velvet onto it, then press that velvet onto three fresh plates that contain streptomycin. Orientation is kept the same each time.
>
> After incubation, a few resistant colonies appear. Where will they be?
>
> - (a) In unrelated places on the three plates
> - (b) In matching places on all three plates
> - (c) Nowhere, because these bacteria have never met the drug
>
> Choose one and write down your reason before reading on.

> [!check]- Answer & Why  
> **(b)** is what this kind of experiment shows. The velvet copies the *layout* of the first plate. If a few resistant cells were already sitting at certain spots, their relatives are carried to those same spots on every copy.
>
> **(a)** is what you would expect if each plate's cells became resistant separately, after touching the drug.
>
> **(c)** can happen by chance if no resistant cell happens to be present. The stated reason is wrong, though: a DNA change does not require earlier contact with the drug.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1. The concrete scene

In 1952, Esther and Joshua Lederberg used this method with the bacterium *E. coli*.

1. Grow bacteria on a **master plate** with no antibiotic.
2. Press sterile velvet onto it. The tiny fibers pick up cells from each region.
3. Press the velvet onto **replica plates** that contain the antibiotic.
4. Incubate, then compare where colonies appear.

The velvet works like a rubber stamp: a cell from the upper left of the master lands in the upper left of each replica.

#### Step 2. Two rival hypotheses

**Hypothesis A: induced by need** (often called **Lamarckian**, after Jean-Baptiste Lamarck). Contact with the drug causes cells to make the change that helps them, and they pass it on.

**Hypothesis B: already present** (often called **Darwinian**, after Charles Darwin). DNA changes occur without regard to whether they will be useful. The drug arrives later and only determines which cells can grow.

These labels are shortcuts. Darwin did not know about DNA, and he also allowed that some acquired traits might be inherited.

```mermaid
flowchart TD
    subgraph A["Hypothesis A: induced by need"]
        A1["All cells sensitive"] --> A2["Drug arrives"]
        A2 --> A3["Need causes a helpful DNA change in a few cells"]
        A3 --> A4["Resistant colonies"]
    end
    subgraph B["Hypothesis B: already present"]
        B1["Copying error during earlier growth"] --> B2["A few resistant cells exist, unnoticed"]
        B2 --> B3["Drug arrives and stops sensitive cells"]
        B3 --> B4["Resistant colonies"]
    end
```

Both routes end with resistant colonies. **Seeing resistance after treatment cannot decide between them.** You need an observation where they disagree.

#### Step 3. Draw what each one predicts

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 420" role="img" aria-label="Plate patterns predicted by two hypotheses (svg_diagram)" style="max-width:100%;height:auto;color:inherit;font-family:sans-serif">  
 <title>Plate patterns predicted by two hypotheses (svg_diagram)</title>  
 <text x="310" y="20" text-anchor="middle" font-size="15" font-weight="bold" fill="currentColor">Plate patterns predicted by two hypotheses (svg_diagram)</text>  
 <text x="20" y="55" font-size="13" font-weight="bold" fill="currentColor">A. Induced by need: positions differ between replicas</text>  
 <g fill="none" stroke="currentColor" stroke-width="2">  
 <circle cx="75" cy="125" r="52" fill="currentColor" fill-opacity="0.15" />  
 <circle cx="235" cy="125" r="52" />  
 <circle cx="380" cy="125" r="52" />  
 <circle cx="525" cy="125" r="52" />  
 <path d="M75 68 V80 M235 68 V80 M380 68 V80 M525 68 V80" />  
 <path d="M133 125 H175 M168 119 L176 125 L168 131" />  
 </g>  
 <g fill="currentColor">  
 <circle cx="210" cy="140" r="7" /><circle cx="253" cy="101" r="7" />  
 <circle cx="402" cy="133" r="7" /><circle cx="375" cy="95" r="7" />  
 <circle cx="515" cy="153" r="7" /><circle cx="555" cy="113" r="7" />  
 </g>  
 <g fill="currentColor" font-size="12" text-anchor="middle">  
 <text x="75" y="195">Master, no drug</text>  
 <text x="235" y="195">Replica 1 + drug</text>  
 <text x="380" y="195">Replica 2 + drug</text>  
 <text x="525" y="195">Replica 3 + drug</text>  
 </g>  
 <text x="20" y="232" font-size="13" font-weight="bold" fill="currentColor">B. Already present: positions match</text>  
 <g fill="none" stroke="currentColor" stroke-width="2">  
 <circle cx="75" cy="300" r="52" fill="currentColor" fill-opacity="0.15" />  
 <circle cx="235" cy="300" r="52" />  
 <circle cx="380" cy="300" r="52" />  
 <circle cx="525" cy="300" r="52" />  
 <path d="M75 243 V255 M235 243 V255 M380 243 V255 M525 243 V255" />  
 <path d="M133 300 H175 M168 294 L176 300 L168 306" />  
 <circle cx="53" cy="282" r="8" stroke-dasharray="3 3" /><circle cx="95" cy="322" r="8" stroke-dasharray="3 3" />  
 </g>  
 <g fill="currentColor">  
 <circle cx="213" cy="282" r="7" /><circle cx="255" cy="322" r="7" />  
 <circle cx="358" cy="282" r="7" /><circle cx="400" cy="322" r="7" />  
 <circle cx="503" cy="282" r="7" /><circle cx="545" cy="322" r="7" />  
 </g>  
 <g fill="currentColor" font-size="12" text-anchor="middle">  
 <text x="75" y="370">Master, no drug</text>  
 <text x="235" y="370">Replica 1 + drug</text>  
 <text x="380" y="370">Replica 2 + drug</text>  
 <text x="525" y="370">Replica 3 + drug</text>  
 <text x="310" y="402">Solid dot = resistant colony. Dashed ring = resistant cells present but invisible in the lawn.</text>  
 </g>  
</svg>

The observed pattern was **B: matching positions**.

#### Step 4. Worked example: could the match be luck?

Suppose Hypothesis A is true. Divide each plate into 100 equal zones, and suppose each replica gets one resistant colony in a random zone.

1. Replica 1 has its colony in some zone. **Why start here:** it sets the target.
2. The chance that Replica 2's colony lands in that zone is $1/100$. **Why:** under A, the plates act independently.
3. The chance that Replicas 2 **and** 3 both match is found with the AND rule:

$$
\frac{1}{100}\times\frac{1}{100}=\frac{1}{10{,}000}
$$

**Conclusion:** such agreement would be very unlikely under A, but it is expected under B.

#### Step 5. The strongest evidence: go back to the master

The Lederbergs then used the replica as a **map**.

1. Find where a resistant colony grew on a replica.
2. Go to the matching spot on the **master**, which never touched the drug.
3. Take cells from that spot and grow them without drug. This sample is still mixed, but has a larger share of resistant cells than the original lawn.
4. Spread, replicate, locate, and pick again. Repeat.

Eventually they obtained a resistant line whose **direct ancestors had never been exposed**. Only copies of its relatives, on the replicas, had met the drug.

Hypothesis A cannot explain this, because it says the drug is what creates resistance.

#### Step 6. Was there enough opportunity for a mutation?

Use expected count = opportunities × rate. These numbers are rounded for illustration.

- Growing about $10^{10}$ cells takes about $10^{10}$ cell divisions.
- Let the chance of a new resistance mutation be $10^{-10}$ per division.

$$
10^{10}\times10^{-10}=1
$$

So about **one** new resistance event is expected, on average, during growth with no drug at all. Some cultures would get none and others more. A mutant that arises early also divides and leaves many resistant descendants.

#### The invariant rule

> **A mutation's usefulness in an environment does not cause that particular mutation to happen.** Changes arise from errors and damage. The environment then affects which cells can grow.

> [!question] Faded Example: a virus instead of a drug  
> A **phage** is a virus that infects bacteria. A lawn that has never met a certain phage is replica plated onto three plates coated with it.
>
> Step 1 is done for you: **A** says contact with the phage causes resistance. **B** says resistant cells already exist on the master.
>
> - Step 2: Predict the colony positions under A and under B.
> - Step 3: Predict what you find at the matching master spot under each.
> - Step 4: All three replicas show colonies at the same two positions. Which hypothesis do you keep, and why?

> [!check]- Answer & Why
>
> - **Step 2:** A predicts unrelated positions, because each plate's cells change separately. B predicts matching positions, because the velvet copies where mutant cells already were.
> - **Step 3:** A predicts that the matching master spot is no richer in resistant cells than anywhere else, since resistance had not arisen there. B predicts that it is richer.
> - **Step 4:** Keep B. Independent events after contact would rarely line up across three plates. Going back to the unexposed master would give a further test.

---

### First-Principles Mechanism & Misconceptions

#### Why need does not steer the change: a codon trace

Streptomycin binds the bacterial ribosome and disrupts accurate translation. Ribosomal protein **S12** is coded by the gene *rpsL*. Certain changes at one lysine in S12 (numbered 42 or 43, depending on whether the first methionine is counted) make the cell resistant.

Below is a short practice excerpt based on that region, followed by the part of the codon table you need.

|  | Original | Mutant |
| --- | --- | --- |
| DNA coding strand, 5'→3' | CCG **AAA** AAA | CCG **AGA** AAA |
| DNA template strand, 3'→5' | GGC **TTT** TTT | GGC **TCT** TTT |
| mRNA, 5'→3' | CCG **AAA** AAA | CCG **AGA** AAA |
| Protein | Pro – **Lys** – Lys | Pro – **Arg** – Lys |

| Codon | CCG | AAA, AAG | AAC | ACA | AGA |
| --- | --- | --- | --- | --- | --- |
| Amino acid | Pro | Lys | Asn | Thr | Arg |

**Worked trace**

1. During DNA replication, an A·T pair is replaced by a G·C pair. **Why it persists:** proofreading and mismatch repair missed the error.
2. The mRNA codon changes from AAA to AGA. **Why:** RNA polymerase copies whatever the template now says.
3. Lys becomes Arg, a **missense** substitution.
4. The altered S12 changes the drug's interaction with the ribosome, so translation can continue well enough for growth.

Notice what is **missing** from step 1. DNA polymerase has no information saying "streptomycin is coming, change this codon." The error can happen with no drug anywhere.

> [!question] Faded trace  
> Another mutant has the coding strand 5'-CCG **ACA** AAA-3'. Write the mRNA and the amino acids, then classify the change. Does the sequence alone tell you *when* it arose?

> [!check]- Answer & Why  
> The mRNA is 5'-CCG ACA AAA-3', giving Pro – Thr – Lys. It is a **missense** substitution (Lys to Thr). Changes of this kind at this position have been linked to resistance.
>
> The sequence does **not** tell you when it arose. It shows *what* changed. Timing needs an experiment such as replica plating.

#### Misconception 1: "Bacteria mutate in order to resist the antibiotic"

> [!question] Predict  
> A patient takes an antibiotic. Afterwards, most of the bacteria found are resistant, although resistant ones were hard to detect before. A friend says, "The bacteria adapted their DNA to survive." What else could produce the same observation?

> [!check]- Answer & Why  
> **Refute:** "Hard to detect" does not mean absent. A few resistant cells among billions can be missed. Replica plating shows that resistant cells can exist before any exposure.
>
> **Repair:** The drug stops sensitive cells. Resistant cells keep dividing, so they make up a much larger share afterwards. The **population** changed; this does not mean each cell rewrote itself on demand.

#### Misconception 2: "Built muscle is inherited"

> [!question] Predict  
> A person lifts weights for ten years and then has a child. Will the child be born with that added muscle? Name the cells that changed and the cells that connect parent to child.

> [!check]- Answer & Why  
> **Refute:** No. Training changes protein production and breakdown in **muscle cells**, which are somatic (body) cells. The child starts from an **egg and a sperm**, which are germline cells. Larger muscles do not write a matching instruction into their DNA.
>
> **Repair:** A child may still build muscle easily because of inherited alleles or a shared training environment. That is different from inheriting the muscle the parent built.

#### Boundary conditions: what "not directed" does *not* mean

| Tempting overstatement | More accurate statement |
| --- | --- |
| "The environment cannot affect mutation." | Mutagens and some stresses, including some antibiotics, can **raise mutation rates**. Raising the rate is not the same as aiming at the helpful change. |
| "Every change is equally likely." | Some DNA sites and some types of change occur more often than others. |
| "Acquired information can never enter DNA." | **CRISPR immunity** in some bacteria and archaea can insert a short piece of an invading virus's DNA into the cell's own DNA. Daughter cells inherit it and can use it against that virus. |
| "Only DNA sequence can carry effects to offspring." | Some chemical marks or small RNAs can carry effects across generations in certain organisms, notably some plants and roundworms. How much this happens in mammals is still debated. |

CRISPR is a real exception with **dedicated machinery** that captures and stores DNA. It does not show that any need can write any useful mutation. It does not explain the *rpsL* change above.

---

### Contrasting Cases

| Case | What changes? | Does need choose a DNA change? | Passed to offspring or daughter cells? | Verdict |
| --- | --- | --- | --- | --- |
| *rpsL* mutation before streptomycin | DNA sequence | No | Yes | Undirected mutation, later sorted by the drug |
| Ultraviolet light on a lawn | DNA damage, leading to more mutations | No; changes may help, harm, or have no visible effect | Permanent mutations are | Rate rises without being aimed |
| Tetracycline switches on a resistance pump | **Gene expression**: the drug binds a repressor, which releases the DNA | No new DNA change | The gene is passed on; the "on" state fades after the drug is gone | **Non-example** of mutation: a regulated response |
| Weightlifter's muscle | Protein amounts and cell size | No | Built muscle is not | **Non-example** of inherited change |
| CRISPR spacer capture | A piece of viral DNA is added | A specific system records an encounter | Yes | A special-case boundary |

The tetracycline case is easy to confuse with Hypothesis A. In both, the drug appears first and resistance follows. The difference is that the pump gene **was already in the cell**.

> [!question] Discriminate  
> Bacteria become resistant within an hour of meeting a drug. Almost every cell does so. After several generations without the drug, their descendants are sensitive again, but can switch back quickly. Is this more likely a new mutation or regulated expression?

> [!check]- Answer & Why  
> **Regulated expression.** A fast response in nearly all cells, which fades and returns, fits a gene being switched on and off. A particular new mutation would usually occur in only rare cells and would persist in their descendants after the drug is removed. DNA sequencing and measurements of the gene's RNA could test this explanation.

---

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Explain to a beginner why matching colony positions on several replicas support pre-existing mutation. Include the role of the velvet.

> [!check]- Answer & Why  
> The velvet carries cells from each place on the master to the same place on every replica. If resistant cells were already at one spot, each replica receives some there. If resistance arose separately after contact, there would be no reason for the positions to match repeatedly.

> [!question] 2. Predict both patterns  
> A lawn of yeast (a single-celled eukaryote) has never met a new antifungal drug. You replica plate it onto four plates containing the drug. Under **induced by need** and under **already present**, predict (i) colony positions and (ii) what you find at matching spots on the master.

> [!check]- Answer & Why  
> **Induced by need:** (i) positions are unrelated across plates; (ii) matching master spots are not enriched for resistant cells.
>
> **Already present:** (i) positions match across plates; (ii) matching master spots contain a larger share of resistant cells.
>
> The logic depends on copying positions and on timing of exposure, so it is not limited to bacteria.

> [!question] 3. Choose, with limits  
> All four plates show colonies at positions X and Y. Plate 3 also has one colony at position Z. What do you conclude?

> [!check]- Answer & Why  
> X and Y strongly support resistant cells that existed **before** exposure.
>
> Z is **ambiguous**. It could be a pre-existing cell transferred to only one plate, or a mutation that arose after transfer. Sampling the master at Z could help: finding resistant cells there would show they existed without exposure. Finding none would not fully prove absence, since rare cells can be missed.
>
> The result also does not show that the drug has no effect on mutation *rate*.

> [!question] 4. Novel sequence transfer  
> Starting from 5'-CCG **AAA** AAA-3', compare mutant M1, 5'-CCG **AAG** AAA-3', with mutant M2, 5'-CCG **AAC** AAA-3'. Classify each. Which could plausibly alter the drug's interaction with S12? Would adding streptomycin make M1 turn into M2?

> [!check]- Answer & Why  
> **M1** is **synonymous**: AAA and AAG both code for Lys. The protein sequence is unchanged, so this change is not expected to give resistance.
>
> **M2** is **missense**: Lys becomes Asn. It could alter the drug's interaction. Sequence alone suggests this; a growth test would confirm it.
>
> Streptomycin would **not** direct M1 to become M2. A further mutation could occur by chance, but its usefulness would not cause it.

> [!question] 5. Spiral link: testing and controls  
> Why should the experiment include orientation marks and one replica **without** antibiotic?

> [!check]- Answer & Why  
> **Orientation marks** let you compare the same positions. Without them, rotated plates could hide a match.
>
> The **drug-free replica** checks that the velvet transferred living cells and shows which regions were copied. Without it, an empty area might reflect failed transfer instead of sensitivity.

> [!question] 6. Spiral link: inheritance  
> In the late 1800s, August Weismann cut off the tails of mice over several generations. Offspring were still born with normal tails. Explain the result, and name one claim this experiment alone does not settle.

> [!check]- Answer & Why  
> Cutting a tail changes body tissue. It does not rewrite the tail-building instructions in egg or sperm DNA, so offspring still develop tails.
>
> By itself, it does not test every proposed kind of acquired inheritance. An injury imposed by an experimenter differs from change through use or need, and from special mechanisms such as CRISPR. A conclusion should match what was tested.

**Ready to move on if** you can draw both plate predictions from memory, say which observation separates them, and state why a rise in mutation rate is not the same as directed mutation.

---

### Retention Anchors

**Primitives**

- **Mutation:** a change in DNA sequence.
- **Undirected:** usefulness does not cause the particular change.
- **Replica plating:** copies the positions of cells from one plate to others.

**Causal edges**

- Copying error or damage → missed by repair → mutant cell
- Mutant cell divides → resistant relatives at one spot
- Antibiotic → sensitive cells stopped → resistant cells make up a larger share
- Velvet copies positions → pre-existing mutants appear in matching places

**Refuted misconceptions**

- ~~"Bacteria mutate because they need resistance."~~ Resistant cells can exist before exposure.
- ~~"Built muscle is inherited."~~ Body changes from use do not write matching instructions into egg or sperm DNA.

**Boundaries**

- Environment can change the **rate** of mutation or the **expression** of a gene.
- CRISPR can record acquired DNA through a specific mechanism.

**Next:** once cells already differ, how much does each kind contribute to the next generation? The next unit builds the tools to measure that.
