## Breaking the Switch: cis and trans Mutations

### Advance Organizer

**Where you are:** You know how the *lac* operon behaves when every part works. An **operon** is a set of genes transcribed together under one switch. Now you will break one part at a time and use the result to work out what kind of job that part does.

**Three refreshers:**

- **Testing models:** Two competing explanations are useful only if they predict different results, and a control tells you what happens without the change.
- **Regulatory sites:** A DNA change outside the coding sequence can change *how much* product is made while leaving the amino-acid sequence untouched.
- **Two signals:** The *lac* genes are strongly transcribed when the repressor is off the operator and CAP–cAMP (the low-glucose activator) is bound.

**The parts used here:**

| Symbol | Part | Job |
| --- | --- | --- |
| I | *lacI* gene | Makes the **repressor** protein |
| O | operator, a DNA stretch | Landing spot for the repressor |
| Z | *lacZ* gene | Makes **β-galactosidase**, an enzyme that splits lactose |

**Fixed conditions for this unit:** Glucose is absent, so CAP–cAMP is active. Promoters work unless stated otherwise. The inducer is **IPTG**, a lab molecule that releases the normal repressor and is not broken down by the cell. IPTG also works when *lacZ* is broken, whereas lactose needs working β-galactosidase to be converted into the natural inducer.

**Problem to solve:** A mutant makes the enzyme all the time. Did it lose a *protein* that normally shuts the gene off, or a *DNA landing spot* where that protein acts?

> [!question] Entry Prediction  
> Two mutant bacteria both make β-galactosidase even without IPTG.
>
> - Strain 1 has a broken repressor gene.
> - Strain 2 has a broken operator.
>
> Into each, you add a second small DNA circle carrying a working repressor gene, a working operator, and a broken *lacZ*. Which strain goes back to being off without IPTG: 1, 2, both, or neither? Write down your reason.

> [!check]- Answer & Why  
> **Only strain 1.** The repressor is a protein. Once made, it can drift through the cytoplasm and reach the operator on either DNA molecule. An operator is a stretch of DNA that is part of one particular molecule. The good operator on the added circle cannot move over and protect the genes on the original chromosome.

### Concrete-to-Abstract Model

#### The grounded case: two copies in one cell

A bacterium usually has one copy of its chromosome. A cell carrying an extra DNA circle with a second copy of *just a few genes* is a **partial diploid**: "diploid" (two copies) for that region only.

We write it with a slash:

$$
\text{I}^+\,\text{O}^+\,\text{Z}^-\ /\ \text{I}^-\,\text{O}^+\,\text{Z}^+
$$

The left side is the chromosome and the right side is the added circle. A `+` means the normal, working version (also called **wild-type**), and a `−` means broken.

In the late 1950s and early 1960s, François Jacob, Jacques Monod and their colleagues used cells like these to work out the logic of the *lac* switch.

#### Same one-letter change, two different kinds of damage

**Damage to a product.** Here are codons 11–14 of *lacZ*, shown on the coding strand, with one base changed:

```plaintext
normal:  5'- GTT TTA CAA CGT -3'
mutant:  5'- GTT TTA TAA CGT -3'
```

> [!question] Codon Trace  
> Write the mRNA and the amino acids for both versions. What happens to the enzyme?

> [!check]- Answer & Why
>
> - Normal: `GUU UUA CAA CGU` gives Val–Leu–Gln–Arg.
> - Mutant: `GUU UUA UAA` gives Val–Leu–**Stop**.
>
> The coding strand matches the mRNA except that T becomes U. UAA is a stop codon, so translation ends after only 12 amino acids of a protein that normally has more than 1,000. No working enzyme comes from this copy.

**Damage to a landing spot.** This is the main *lac* operator, with an illustrative one-base change:

```plaintext
normal:  5'- AATTGTGAGCGGATAACAATT -3'
mutant:  5'- AATTGTAAGCGGATAACAATT -3'
                   ^
```

The repressor recognizes this DNA by shape and charge. A changed base can weaken that fit, so the repressor no longer stays on. No protein's amino-acid sequence has to change.

An operator damaged this way is called **operator-constitutive** (Oᶜ). **Constitutive** means "expressed all the time, whatever the signal says."

#### The structural diagram

```mermaid
flowchart TB
    subgraph D1["DNA molecule 1: chromosome"]
        direction LR
        I1["lacI copy 1"]
        O1["operator 1"] -->|"controls its neighbor only"| Z1["lacZ copy 1"]
    end
    subgraph D2["DNA molecule 2: added circle"]
        direction LR
        I2["lacI copy 2"]
        O2["operator 2"] -->|"controls its neighbor only"| Z2["lacZ copy 2"]
    end
    R(("Shared repressor pool in cytoplasm"))
    E(("Shared enzyme pool in cytoplasm"))
    I1 -->|"makes"| R
    I2 -->|"makes"| R
    R -. "can bind" .-> O1
    R -. "can bind" .-> O2
    Z1 -->|"makes"| E
    Z2 -->|"makes"| E
```

#### The invariant (the rule that stays true)

- A **cis-acting DNA site** affects only genes on the **same DNA molecule**. *Cis* means "on this side." The operator and promoter are examples.
- A **trans-acting diffusible product** is a protein or functional RNA that can move through the cell and act on **any matching target, on either DNA molecule**. *Trans* means "across." The repressor is an example.
- The **partial-diploid test** puts a broken version and a working version in one cell, then asks whether the working one can rescue the defect.

"cis" and "trans" describe **how something acts**, not where its gene sits. *lacI* lies right beside the operon, yet its protein acts in trans.

#### Why this is a real test

| Hypothesis about the operator | Prediction for Strain 2 plus a good operator |
| --- | --- |
| It makes a diffusible product | Rescued: off without IPTG |
| It is a site that works on its own DNA | Not rescued: still on without IPTG |

The hypotheses disagree, so the result can separate them. The observed result is that Oᶜ is **not** rescued for the genes next to it.

### Worked -> Faded Practice + Misconception Repair

#### A three-step method

1. **Pool the products.** What kinds of repressor float in the cytoplasm?
2. **Read each DNA molecule separately.** Given that pool, its own operator, and the presence or absence of IPTG, is it transcribed?
3. **Collect the enzyme.** Count only molecules that are transcribed **and** carry Z⁺.

#### Worked example: same parts, different arrangement

**Cell A:** I⁺ Oᶜ Z⁺ / I⁺ O⁺ Z⁻

**Cell B:** I⁺ Oᶜ Z⁻ / I⁺ O⁺ Z⁺

**Step 1.** Both cells have working repressor. *Why it matters:* every normal operator can be occupied.

**Step 2.** In both cells, the chromosome has Oᶜ, so it is transcribed with or without IPTG. The circle has O⁺, so it is transcribed only with IPTG. *Why:* each operator controls its own molecule.

**Step 3.** Find Z⁺.

| Cell | Z⁺ sits next to | Enzyme without IPTG | Enzyme with IPTG | Behavior |
| --- | --- | --- | --- | --- |
| A | Oᶜ | Yes | Yes | Constitutive |
| B | O⁺ | No (very low) | Yes | **Inducible** (turns on when signaled) |

*Why they differ:* The parts list is identical. What changed is **which operator is physically joined to the working gene**.

#### Faded example: you finish it

> [!question] Complete steps 2 and 3  
> Cell: **I⁻ O⁺ Z⁺ / I⁺ Oᶜ Z⁻**
>
> Step 1 (done for you): The circle makes working repressor, which reaches both DNA molecules.
>
> Step 2: Chromosome without IPTG: ____. With IPTG: ____. Circle without IPTG: ____. With IPTG: ____.
>
> Step 3: Enzyme without IPTG: ____. With IPTG: ____. Behavior: ____.

> [!check]- Answer & Why
>
> - **Chromosome:** off without IPTG, on with IPTG. Its operator is normal, and repressor made on the circle acts on it in trans.
> - **Circle:** on in both conditions, because Oᶜ holds repressor poorly.
> - **Enzyme:** none (very low) without IPTG, present with IPTG. The behavior is **inducible**.
>
> The always-on circle contributes nothing because its *lacZ* is broken. The only working enzyme gene is under a normal operator.

#### Misconception repair 1: "A good operator elsewhere can fix a bad one"

**Refuted by Cell A.** It contains a perfectly good operator and plenty of good repressor, yet it still makes enzyme without IPTG. The good operator controls only the broken *lacZ* beside it.

Do not confuse this with rescue of Z⁻. A Z⁺ copy *can* supply missing enzyme, because the enzyme is a diffusible product. But whether that Z⁺ copy is transcribed still depends on **its own** operator and promoter.

#### Misconception repair 2: "Regulatory mutations always turn genes off"

The direction depends on **what the broken part normally did**.

| Mutation | What breaks | Result in a one-copy cell |
| --- | --- | --- |
| I⁻ | Repressor cannot do its job | **Always on** |
| Oᶜ | Operator holds repressor poorly | **Always on** (often only partly) |
| P⁻ | Promoter cannot recruit RNA polymerase well | **Off or very low** |
| Iˢ | Repressor cannot respond to inducer | **Stuck off** |

Losing a brake turns expression up. Losing a starting point turns it down.

#### Boundary: when the working copy does *not* win

A simple rescue happens when the broken product is merely **absent or idle**. It can fail when the broken product **actively interferes**.

**Super-repressor (Iˢ).** This repressor binds the operator but cannot be released by IPTG. In **Iˢ / I⁺**, the normal repressor lets go when IPTG arrives, but Iˢ repressor can still occupy both operators. The cell stays largely **uninducible**, meaning the signal fails to turn the genes on.

**Dominant-negative (I⁻ᵈ).** The working repressor is built from four protein chains. Some faulty chains join with good ones and spoil the whole complex. The name means that the faulty product overrides the good one.

Here is a simplified model. Suppose good and bad chains are equally common, mix at random, and one bad chain disables a complex. By the AND rule, the chance that all four chains are good is:

$$
\left(\tfrac{1}{2}\right)^4=\tfrac{1}{16}\approx 6\%
$$

Only about 6% of complexes would work, even though half of the chains are normal. Repression largely fails. Real faulty alleles differ in how severe they are.

### Exit Check (Production & Transfer)

Answer all four without looking back. Open each key only after writing your answer.

> [!question] 1. Explain the cause  
> Why can a good *lacI* copy compensate for an I⁻ copy, while a good operator cannot compensate for Oᶜ?

> [!check]- Answer & Why  
> *lacI* produces a protein that diffuses and can bind operators on either DNA molecule. The ordinary I⁻ product is missing or idle, so the good protein does the work. The operator performs its job as part of the DNA itself. A good operator cannot leave its molecule, so the genes joined to Oᶜ remain poorly repressed.
>
> A complete answer names both **what moves** and **what stays attached**.

> [!question] 2. Predict three new cells  
> For each, state whether enzyme is made without IPTG and with IPTG.
>
> - (a) I⁻ O⁺ Z⁻ / I⁺ Oᶜ Z⁺
> - (b) I⁻ Oᶜ Z⁻ / I⁻ O⁺ Z⁺
> - (c) Iˢ O⁺ Z⁻ / I⁺ Oᶜ Z⁺

> [!check]- Answer & Why
>
| Cell | Without IPTG | With IPTG | Why |
| --- | --- | --- | --- |
| a | Yes | Yes | The only Z⁺ is joined to Oᶜ. |
| b | Yes | Yes | No working repressor exists, so even the normal operator stays unoccupied. |
| c | Yes | Yes | Iˢ repressor is present, but the only Z⁺ is joined to Oᶜ, which holds repressor poorly. |
>
> These answers assume a fully constitutive Oᶜ. A partial one would still make some enzyme without IPTG, but Iˢ or normal repressor could lower the amount.

> [!question] 3. Challenge a conclusion  
> A mutation *m* makes a cell constitutive. You add an **I⁺ O⁺ Z⁻** circle, and the cell remains constitutive. A classmate concludes, "*m* must be in the operator." Is that justified? The original chromosome carries Z⁺. Design a test.

> [!check]- Answer & Why  
> **Not yet.** Both Oᶜ and an interfering repressor such as I⁻ᵈ would give this result.
>
> Move the working reporter to the other molecule. Build a cell whose chromosome carries *m* and Z⁻, then add **I⁺ O⁺ Z⁺**.
>
> - If *m* is **Oᶜ**, enzyme becomes **inducible**, because Oᶜ cannot affect the circle.
> - If *m* is **I⁻ᵈ**, enzyme remains **constitutive**, because the faulty protein interferes in trans.
>
> Run the normal one-copy strain as a control to confirm that your conditions allow proper induction. Failure to rescue alone does not prove that a mutation acts in cis.

> [!question] 4. Transfer to a new switch  
> In an invented operon, gene **R** makes an **activator**. When a sugar is present, the activator binds DNA site **S** and switches on neighboring enzyme gene **E**. Without that binding, E stays off.
>
> Predict the behavior with sugar present for:
>
> - (a) R⁻ S⁺ E⁺ alone
> - (b) R⁻ S⁺ E⁺ / R⁺ S⁺ E⁻
> - (c) R⁺ S⁻ E⁺ / R⁺ S⁺ E⁻
>
> Here R⁻ makes no activator, and S⁻ cannot bind it.

> [!check]- Answer & Why
>
> - **(a) Off.** No activator is available.
> - **(b) On.** R⁺ supplies activator in trans, and it binds S⁺ beside E⁺.
> - **(c) Off.** S⁻ is a cis defect. The good S site is beside a broken E gene and cannot activate the E⁺ on the other molecule.
>
> Here, losing the regulatory protein turns the gene **off**, while losing the repressor turned *lac* **on**. Predict from the part's normal job.

### Retention Anchors

**Core primitives**

- **cis-acting DNA site:** works on the DNA molecule it belongs to.
- **trans-acting diffusible product:** can act on matching targets on either molecule.
- **Partial-diploid test:** put two versions in one cell and see which behavior results.

**Causal edges**

- *lacI* → repressor → diffuses → can bind any normal operator.
- Operator change → weaker repressor binding → more transcription of the **linked** genes.
- Enzyme output → requires a copy that is both transcribed and Z⁺.
- To predict: **pool the products, read each DNA molecule, collect the output**.

**Boundary conditions**

- "A working copy rescues" applies when the faulty product is absent or idle. Iˢ and I⁻ᵈ interfere and break that shortcut.
- No rescue suggests a cis defect **or** an interfering product. Swap which molecule carries the reporter to tell them apart.
- These predictions assume no glucose, IPTG as the signal, two DNA molecules that do not swap pieces, and a simplified single operator (the real *lac* region has additional ones).
- "On" and "off" are shorthand for high and very low expression.
