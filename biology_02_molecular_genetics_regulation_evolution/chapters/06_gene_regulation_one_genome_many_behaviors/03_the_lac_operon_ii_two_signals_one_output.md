## The lac Operon II: Two Signals, One Output

### Advance Organizer

**Where you are:** You know that gene expression is an adjustable *level*, and you have met one control on the lac operon.

**Refresher:** With no inducer, the lac repressor sits on the operator and hinders transcription; when the inducer (allolactose, made from lactose) binds it, the repressor changes shape and lets go.

**The problem:** *E. coli* given both glucose and lactose uses the glucose first, pauses, and only then uses the lactose. Lactose is there from the start, so a lactose sensor alone cannot explain the wait. The cell also needs information about **glucose**.

| Term | Plain meaning |
| --- | --- |
| β-galactosidase (made from *lacZ*) | Enzyme that splits lactose, and also converts a little of it into allolactose |
| Permease (made from *lacY*) | Membrane protein that carries lactose into the cell |
| Upstream | On the DNA before the transcription start, opposite to the direction of copying |

**By the end** you can fill in all four glucose/lactose conditions and justify each one.

> [!question] Entry Prediction  
> Three flasks of the same *E. coli* strain contain:
>
> - **A:** lactose only
> - **B:** glucose and lactose
> - **C:** neither sugar (the cells feed on glycerol, another carbon source)
>
> Which flask makes the most β-galactosidase? Does any flask make exactly none? Write down your reason.

> [!check]- Answer & Why  
> **A makes by far the most. None makes exactly zero.**
>
> - A has inducer (repressor lets go) and no glucose (a second protein helps transcription start).
> - B has lactose, but glucose removes that help and also limits lactose entry.
> - C keeps the repressor on the operator nearly all the time, but "nearly" matters: it still falls off now and then.

### Concrete-to-Abstract Model

#### Step 1: A weak promoter needs help

The lac promoter is a poor landing site for RNA polymerase. Even with the repressor gone, polymerase starts there only occasionally.

An **activator** is a protein that binds DNA and *raises* the rate of transcription. The lac activator is **CAP** (catabolite activator protein, also called CRP). It binds just upstream of the promoter and holds on to the polymerase, helping it stay and start.

```text
5'— [CAP site] — [promoter] — [operator] — lacZ — lacY — lacA —3'
```

CAP grips its DNA site well only when it is carrying a small molecule, **cAMP** (cyclic AMP), which is made from ATP by an enzyme called **adenylyl cyclase**.

#### Step 2: Glucose is read through cAMP

CAP never detects glucose itself. It detects cAMP:

1. Glucose is being imported.
2. Adenylyl cyclase is less active.
3. cAMP is low.
4. Most CAP has no cAMP, so it is not on the DNA.
5. Polymerase gets little help, so transcription is low.

When glucose runs out, each step reverses.

Both proteins change shape when a small molecule binds (allostery), but with opposite results:

| Protein | Small molecule | Effect on its DNA grip | Effect of the protein on transcription when bound to DNA |
| --- | --- | --- | --- |
| Repressor | Allolactose | Lets **go** | Lowers it |
| CAP | cAMP | Holds **on** | Raises it |

#### Step 3: Two signals converge

```mermaid
flowchart TD
    G["Glucose being imported"] -->|"lowers"| C["cAMP level"]
    C -->|"binds CAP"| CAP["CAP-cAMP on its DNA site"]
    CAP -->|"helps"| P["RNA polymerase starts at lac promoter"]
    L["Lactose inside the cell"] -->|"converted to"| A["Allolactose"]
    A -->|"releases"| R["Repressor on the operator"]
    R -->|"hinders"| P
    G -.->|"also blocks the permease"| L
    P --> M["mRNA for lacZ, lacY, lacA"]
```

#### Step 4: The four conditions

| Glucose | Lactose | Repressor on operator? | CAP–cAMP on DNA? | Expression |
| --- | --- | --- | --- | --- |
| Absent | Present | Mostly no | Mostly yes | **High** |
| Present | Present | Depends on how much lactose gets in | Less often | **Low** |
| Absent | Absent | Mostly yes | Mostly yes | **Very low** |
| Present | Absent | Mostly yes | Less often | **Lowest** |

**Invariant:** Expression is high only when the repressor is off **and** the activator is on. This is **two-signal combinatorial logic**: the output depends on the *combination* of inputs, not on either one alone.

The DNA is identical in all four rows. Lactose does not teach the cell a new ability or rewrite a gene. It changes how often existing genes are transcribed.

#### Where the clean table bends

- **Levels are graded, not on/off.** Binding is reversible, so each "yes" or "no" really means *what fraction of the time* a site is occupied. Intermediate sugar levels give intermediate expression.
- **Glucose has a second route.** While glucose is being imported, a protein of the glucose import system blocks the lactose permease. This is **inducer exclusion**: less lactose enters, less allolactose forms, and the repressor stays on more often.
- **The cAMP story is not the whole story.** Measurements in *E. coli* show that inducer exclusion accounts for much of the glucose–lactose delay, and that cAMP differences are often more modest than textbook diagrams suggest.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: put numbers on the four rows

These are **invented teaching values**, not measurements. They also assume the two controls act independently and ignore inducer exclusion.

- Full expression (repressor off, CAP on) = 100 units
- Repressor on the operator: multiply by $0.001$
- No CAP help: multiply by $0.02$

| Condition | Reasoning | Calculation | Units |
| --- | --- | --- | --- |
| No glucose, lactose | No penalty applies | $100$ | 100 |
| Glucose, lactose | Lose CAP help only | $100 \times 0.02$ | 2 |
| No glucose, no lactose | Repressor penalty only | $100 \times 0.001$ | 0.1 |
| Glucose, no lactose | Both penalties | $100 \times 0.001 \times 0.02$ | 0.002 |

**Read the result:** Removing CAP help costs a factor of $100 / 2 = 50$. Leaving the repressor in place costs a factor of $100 / 0.1 = 1000$. Each control matters even when the other is already working against expression.

#### Faded example: add cAMP

> [!question] Complete steps 2 to 4  
> Cells are in glucose **and** lactose. You add enough cAMP to the medium that it enters the cells and loads CAP.
>
> 1. Repressor: for this simple model, assume enough lactose gets in to release it. No penalty.
> 2. CAP–cAMP on the DNA? ______
> 3. Predicted units: ______
> 4. In a real cell, would you expect more or less than this? Why? ______

> [!check]- Answer & Why  
> 2. **Yes.** cAMP was supplied directly, so it no longer matters that glucose lowers the cell's own production.  
> 3. **100 units**, because neither penalty applies.  
> 4. **Less.** Added cAMP does not unblock the permease. Inducer exclusion still limits lactose entry, so the repressor is on the operator more often than step 1 assumed.

#### Sequence trace: where CAP lands

One strand of the DNA just upstream of the lac promoter reads:

```text
5'- TAA TGTGA GTTAGC TCACT CAT -3'
        half 1        half 2
```

CAP is a pair of identical protein chains, and each grips one half. Pair half 2 with its complementary strand and read that strand 5'→3': you get `AGTGA`, which closely resembles `TGTGA` in half 1. The same shape is presented twice, facing opposite ways.

> [!question] Predict the mutation  
> A base change turns half 1 from `TGTGA` into `TATGA`. Suppose this stops CAP from binding.
>
> 1. Using the model, give the new units for all four conditions.
> 2. Does the amino-acid sequence of β-galactosidase change?

> [!check]- Answer & Why
>
> 1. Every condition now lacks CAP help: **2** (no glucose, lactose), **2** (glucose, lactose), **0.002** (no glucose, no lactose), **0.002** (glucose, no lactose). The two glucose-present rows do not change, since they already lacked CAP help in the model.
> 2. **No.** The change is in a control sequence, not in the codons. It is a regulatory mutation: same enzyme, different amount.

#### Misconception repair

**Misconception 1: "Glucose represses the operon by binding the lac repressor."**

- **Why it is wrong:** Glucose is not the repressor's signal. It acts through cAMP (affecting CAP) and through the permease (affecting how much inducer exists).
- **Test:** A strain lacking adenylyl cyclase, given an inducer but **no glucose**, still makes little enzyme. If glucose worked only by acting on the repressor, removing glucose would be enough.
- **Second test:** In glucose-grown cells given an inducer, adding cAMP raises enzyme production while glucose is still present.
- **Say instead:** "Glucose reduces the activator's help and restricts inducer entry."

**Misconception 2: "Without lactose there is exactly zero expression."**

- **Why it is wrong:** The repressor is held by weak interactions, so it comes off briefly now and then, and polymerase can slip through.
- **Why it matters:** Lactose needs permease to get in and β-galactosidase to become allolactose. With truly zero expression, the cell would have neither, and lactose could not switch the operon on efficiently, if at all.
- **Say instead:** "Without lactose, expression is very low but not zero. This is **basal** (leaky) expression."

### Exit Check (Production & Transfer)

> [!question] 1. Rebuild the table from memory  
> For each of the four glucose/lactose conditions, state the repressor's position, CAP's position, and the expression level. Add one causal sentence per row. Then explain which row changes most from the two-factor prediction once you include inducer exclusion.

> [!check]- Answer & Why
>
> - **No glucose, lactose → high.** Allolactose releases the repressor, and high cAMP puts CAP on the DNA.
> - **Glucose, lactose → low.** Low cAMP reduces CAP help, and restricted lactose entry leaves the repressor on more often.
> - **No glucose, no lactose → very low.** CAP is ready, but the repressor hinders transcription.
> - **Glucose, no lactose → lowest.** The repressor is on and CAP help is reduced.
>
> **The glucose-plus-lactose row changes most.** A model with only cAMP assumes the repressor is fully released. Inducer exclusion removes that assumption, pushing expression closer to the uninduced level.

> [!question] 2. Transfer: two strains, one symptom  
> Two mutant strains make very little β-galactosidase with lactose and no glucose.
>
> - **Strain X** has no working adenylyl cyclase.
> - **Strain Y** has a change early in the CAP gene: a coding-strand codon goes from `CAG` to `TAG`.
>
> (a) Trace strain Y's change to its effect on the protein. (b) Design one experiment, with a control, that tells X from Y. (c) Predict the result and explain it.

> [!check]- Answer & Why  
> **(a)** The mRNA codon changes from `CAG` (glutamine) to `UAG` (stop). This nonsense mutation, early in the gene, gives a shortened CAP that we expect to have lost its function.
>
> **(b)** Grow X, Y and the normal strain with lactose and no glucose, each with and without added cAMP. Measure β-galactosidase. The normal strain shows what full expression looks like; the no-cAMP flasks are the baseline.
>
> **(c)** **X recovers** because it has working CAP and was missing only the small molecule. **Y stays low** because cAMP has no functional protein to act on. The symptom is the same, but the broken step differs.

> [!question] 3. Transfer: an inducer with its own way in  
> IPTG is a laboratory inducer that releases the repressor and, at high concentration, enters cells without the permease. You give it to cells growing on glucose. Compare expression with glucose plus lactose, and explain.

> [!check]- Answer & Why  
> **Expression is higher with IPTG.** IPTG bypasses inducer exclusion, so the repressor is released despite the glucose. CAP help may still be reduced, so expression can remain below the no-glucose level. How far below depends on how much cAMP actually falls. The invented model gives 2 units, but the real reduction is often much smaller than 50-fold.

### Retention Anchors

**Core primitives**

- **Repressor:** lowers transcription; inducer makes it let go.
- **Activator (CAP):** raises transcription; cAMP makes it hold on.
- **Basal expression:** the small output that remains when the operon is "off."

**Causal edges**

- Glucose import → less cAMP → less CAP on DNA → less transcription.
- Glucose import → permease blocked → less inducer → more repressor on operator.
- Lactose inside → allolactose → repressor released → transcription allowed.

**The rule:** High expression needs repressor off **and** activator on.

**Boundary conditions**

- The four-row table summarizes graded levels; it is not a digital switch.
- "Lactose present outside" does not guarantee "inducer present inside."
- The numbers 100, 2, 0.1 and 0.002 are teaching values only.
- This wiring describes the *E. coli* lac operon; do not assume other genes or organisms are controlled the same way.

**Next:** You will break individual parts of this switch and use the resulting behavior to work out which part failed.
