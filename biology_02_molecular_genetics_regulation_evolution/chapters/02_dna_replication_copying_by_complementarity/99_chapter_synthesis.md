## Chapter 2 Synthesis: DNA Replication: Copying by Complementarity

The chapter in one sentence: **complementary pairing lets each old strand serve as a template, and a polymerase that can only extend a free 3′ –OH, one 5′→3′ step at a time, turns that into a copy that is accurate, complete, and semiconservative.**

### Cross-Unit Mental Model Map

```mermaid
graph TD
    A["Complementary pairing"] --> B["Each old strand is a template"]
    B --> C["Semiconservative: each daughter = 1 old + 1 new strand"]
    C --> D["Meselson-Stahl: gen 1 all hybrid, gen 2 half hybrid and half light"]

    B --> E["Polymerase rulebook: needs a primer with free 3' -OH, grows 5' to 3' only"]
    P["Primase supplies the primer"] --> E
    T["Triphosphate nucleotides: building block and energy"] --> E

    E --> F["Replication fork: antiparallel templates + one fork direction"]
    F --> G["Leading strand: continuous"]
    F --> H["Lagging strand: Okazaki fragments"]
    H --> I["Each fragment: primer removed, nick sealed by ligase"]

    E --> J["Chromosome end: last primer removed, no 3' end to extend"]
    J --> K["Strand and chromosome get shorter each round"]
    K --> L["Telomeres buffer the loss; telomerase can extend the 3' end"]
    O["Many origins: many forks, long chromosomes copied in time"] --> F

    E --> M["Fidelity filter 1: base selection, about 1 error in 100,000"]
    M --> N["Filter 2: proofreading, about 100x better"]
    N --> Q["Filter 3: mismatch repair, about 1,000x better"]
    Q --> R["Errors per division = bases copied x final per-base rate"]
    R --> S["Escaped error copied next round: permanent mutation"]
```

**Reading the map:** Three things sit on top of the polymerase rulebook: the fork (how both strands get built), the ends (what happens where the rules run out), and fidelity (how errors are caught). Pairing and the template idea feed everything. The rulebook explains the rest.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when… | Use B when… | Typical failure mode |
| --- | --- | --- | --- |
| **Template vs. primer** | A is the old strand whose bases dictate what is added. | B is the short paired starter strand that provides the free 3′ –OH. | Treating the primer as a template, or thinking the template supplies the 3′ –OH. Without a primer, polymerase cannot start. |
| **Primase vs. DNA polymerase** | A is the enzyme that can begin a chain from nothing and makes the primer. | B is the enzyme that extends a primer, 5′→3′, using triphosphate nucleotides. | Saying polymerase starts chains. It can only extend an existing 3′ –OH. |
| **Leading vs. lagging strand** | A's 3′ end faces the fork, so synthesis is continuous. | B's 3′ end faces away, so synthesis is in Okazaki fragments. | Assigning the labels permanently to a parental strand. They are set by the fork direction at that fork. |
| **Helicase vs. topoisomerase vs. ligase** | Helicase opens the helix to expose templates. Topoisomerase relieves twist ahead of the fork. | Ligase seals nicks between fragments after primers are replaced. | Helicase fails → fork stops. Ligase fails → fragments stay unjoined. |
| **Semiconservative vs. conservative vs. dispersive** | Semiconservative predicts gen 1 all hybrid, gen 2 half hybrid and half light. | Conservative predicts gen 1 heavy plus light bands. Dispersive predicts gen 2 all in one intermediate band. | Gen 1 rules out conservative. Gen 2 rules out dispersive. Gen 1 alone cannot decide between the other two. |
| **Band position vs. band thickness** | Position tells you the *type* of molecule (heavy, hybrid, light). | Thickness tells you its *share* of the DNA. | Reading thickness as molecule type, or concluding original strands vanished when the heavy-labeled band thins. |
| **Origin vs. telomere** | An origin is where copying starts, and it gives two forks going in opposite directions. | A telomere is a repeated, protein-bound cap at the chromosome end. | Expecting telomeres to speed up copying, or origins to protect ends. |
| **Telomerase vs. ordinary DNA polymerase** | Telomerase extends a 3′ end using its *own built-in template*, and is not equally active in all cells. | Ordinary polymerase needs a template strand and a primer, and builds the partner strand once the end is long again. | Assuming every cell has telomerase, or that shortening happens at internal primer gaps (it doesn't). |
| **Proofreading vs. mismatch repair** | Proofreading is the polymerase's own exonuclease site clipping a mispaired 3′ end *during* copying (about 100-fold). | Mismatch repair is a separate system *after* copying. It finds a distortion, identifies the *new* strand, removes a stretch, and refills it (about 1,000-fold). | Mismatch repair cannot act once a mispair has become a normal-looking pair after another round. That error is permanent. |
| **Replication error vs. outside damage** | A replication error is an accident of copying, unrelated to whether the change would be useful. | Damage comes from an outside agent acting on DNA. | Treating the two as the same thing, or assuming errors "aim" at helpful changes. |

### Interleaved Practice Set

> [!question] Problem 1: Reading a gel after three generations  
> *E. coli* are grown for many generations in $^{15}$N, then switched to $^{14}$N. Start from one original double helix and let the cells divide three times in $^{14}$N. (a) Out of the 8 resulting double helices, how many are hybrid and how many are light? (b) Describe the bands: how many, where, and how thick relative to each other? (c) A classmate says, "The original strands must have been used up by now." Respond using the numbers.

> [!check]- Answer & Why  
> **(a)** 2 hybrid and 6 light. Each original strand stays covalently intact and ends up in one daughter helix, paired with a new strand. Two original strands means two hybrid helices, and the other six are all new ($^{14}$N) strands.
>
> **(b)** Two bands: a hybrid band at the intermediate position and a light band above it, with no heavy band. Position shows the type of molecule, and thickness shows its share, so the light band is about three times as thick as the hybrid band (75% to 25%).
>
> **(c)** The classmate is wrong. Both original strands persist and are only diluted, since each sits in a different helix, together with a new partner. The hybrid band's share shrinks (50% → 25% → …) but never reaches zero. This matches the refuted misconception "original strands vanish after two rounds."

> [!question] Problem 2: Two lab tools at one fork  
> At a replication fork, a researcher adds (a) a nucleotide triphosphate analog that has *no* 3′ –OH, and separately (b) a drug that blocks ligase. For each: What happens to the strand that incorporates the analog? What would you see on the leading strand versus the lagging strand when ligase is blocked? Explain using the polymerase rules.

> [!check]- Answer & Why  
> **(a)** The analog can be added, because it is a triphosphate nucleotide that pairs correctly and supplies its own energy. But the next addition needs a free 3′ –OH to attack the incoming nucleotide's phosphate. With none present, no reaction occurs, so that chain stops growing. This is the same "no 3′ –OH → no reaction" rule that stops polymerase from starting without a primer.
>
> **(b)** The **leading strand** is made continuously, so it has no Okazaki fragments to join and is largely unaffected. The **lagging strand** is made as fragments. Each fragment's primer is replaced, leaving a nick, and without ligase those nicks stay open. You would see many short, unjoined fragments on the lagging side only.

> [!question] Problem 3: Error arithmetic and the 3′ end  
> (a) Base selection alone gives about $10^{-5}$ errors per base, proofreading improves this about 100-fold, and mismatch repair about 1,000-fold. Compute the final per-base rate. (b) A human cell copies about $6\times10^{9}$ bases per division. How many new errors do you expect with all three filters, and with mismatch repair lost? (c) Why is proofreading able to work *during* growth, given the 5′→3′ rule? (d) Why can't mismatch repair fix an error after the next round of copying?

> [!check]- Answer & Why  
> **(a)** The filters act in series, so the miss rates multiply: $10^{-5}\times10^{-2}\times10^{-3}=10^{-10}$ per base.
>
> **(b)** With all three filters: $6\times10^{9}\times10^{-10}=0.6$ new errors per division. Losing mismatch repair multiplies errors by exactly its factor of 1,000, so the rate is $10^{-7}$ per base and you expect $6\times10^{9}\times10^{-7}=600$ errors per division.
>
> **(c)** Growth always happens at the 3′ end, so a mispaired base sits right at the end that must be extended next. A mismatch there stalls extension, which moves the 3′ end into the polymerase's exonuclease site, where the wrong base is clipped. The 3′ –OH rule that limits where growth can occur is what makes proofreading possible.
>
> **(d)** After another round of copying, both strands carry matching bases (the error is now a normal-looking pair). There is no distortion to detect and no way to tell which strand is "new," so the mutation is permanent and undetectable.

> [!question] Problem 4: Ends, gaps, and origins  
> A student makes three claims. (1) "Every primer gap in the middle of a chromosome causes DNA loss, which is why telomeres exist." (2) "Telomerase is active in every cell, so no cell ever loses telomere length." (3) "A long chromosome is copied from just one origin, with one fork." Correct each claim, and say what actually happens at the chromosome end.

> [!check]- Answer & Why  
> **(1)** Wrong. An internal primer gap is filled because the neighboring fragment has a 3′ end the polymerase can extend. Loss happens only at the *end*, where, after the terminal primer is removed, there is no upstream 3′ end to extend. The new strand is short, and when it is used as a template, the chromosome gets shorter.
>
> **(2)** Wrong. Telomerase is not equally active in all cells. Where it is absent or low, telomeres shorten each division, and a critically short telomere makes the cell stop dividing or die. Telomeres act as a repeated buffer and cap, not as ordinary genes, so shortening does not instantly remove a needed protein.
>
> **(3)** Wrong. Many origins each give two forks in opposite directions, so a long chromosome can be copied in time.
>
> **At the end:** telomerase extends the long strand's 3′ end using its built-in template, and ordinary machinery then builds the partner strand, restoring length.

### Novel Transfer Challenge

> [!question] A circular synthetic chromosome  
> A lab builds a small circular DNA molecule of 100,000 base pairs with **one origin**. They copy it in a test tube with all the enzymes from this chapter, first in heavy $^{15}$N, then switching to $^{14}$N for two rounds of copying. Answer: (a) How many forks are active during one round, and how many leading and lagging strands are made in total? (b) What band pattern do you predict after generation 1 and generation 2? (c) Does this molecule need telomeres or telomerase to avoid shortening? (d) Using the final per-base rate of $10^{-10}$, how many new errors do you expect per copy of this molecule?

> [!check]- Answer & Why  
> **(a)** One origin gives **two forks** moving in opposite directions around the circle. Each fork has one leading strand (continuous) and one lagging strand (Okazaki fragments), so a round makes **2 leading and 2 lagging** strands. "Leading" and "lagging" are assigned per fork, not per parental strand.
>
> **(b)** Complementary pairing makes each strand a template, so replication is semiconservative: generation 1 is **all hybrid** (one band at the intermediate position), and generation 2 is **half hybrid, half light** (two equally thick bands). Gen 1 rules out conservative, and gen 2 rules out dispersive.
>
> **(c)** **No.** End shortening comes from the terminal primer gap at a *linear* end, where there is no upstream 3′ end to extend. A circle has no ends, so every primer gap, including the last one, has a neighboring 3′ end that polymerase can extend, and ligase seals the final nick. A circle needs no telomere or telomerase, which is the boundary condition behind "ends are a problem only for linear chromosomes."
>
> **(d)** Errors per copy = bases copied × per-base rate. Copying 100,000 bases (about $10^{5}$) at $10^{-10}$ gives about $10^{-5}$ expected errors, so roughly 1 error in 100,000 copies. This follows the pattern that more bases means more chances for errors (4.6 million bp → $4.6\times10^{-4}$; 6 billion bp → 0.6).
