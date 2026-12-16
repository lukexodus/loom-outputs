---
deck: Learning::biology_02_molecular_genetics_regulation_evolution
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / Lesion vs Mutation] What separates a lesion from a mutation?
A: A lesion is damage whose outcome is still undecided. A mutation is a sequence change that is locked in and can be copied onward.
Extra: Repair can still restore a lesion to the original sequence, but once a change is locked in, copying passes it on.

---

Q: [Ch5 / Damage and Copying] Why does copying DNA before a lesion is repaired give one unchanged daughter molecule and one that can carry a mutation?
A: The damaged strand can template a wrong base, while the undamaged strand templates the correct one.
Extra: Each daughter molecule inherits one parental strand, so the lesion's effect lands in only one of them.

---

Q: [Ch5 / Repair Direction] Can a mutation arise without any DNA copying?
A: Yes. Repair that works in the wrong direction can lock in a changed base.
Extra: Repair is not automatically protective. It protects only when it restores the original sequence.

---

Q: [Ch5 / Mutagen vs Mutation] What is the relationship between a mutagen and a mutation?
A: A mutagen is an agent that raises the mutation rate. A mutation is the locked-in sequence change itself.
Extra: A mutagen changes how often changes occur, not which specific change occurs.

---

Q: [Ch5 / Misconception: Need-Directed Mutation] Bacteria in a new environment gain a helpful variant. Did the environment's "need" direct the mutation?
A: No. The environment can affect mutation rates and which variants survive, but it does not tell mutations what to change.
Extra: Selection sorts variants that already exist, while mutation supplies them without regard to need.

---

Q: [Ch5 / Somatic vs Germline] A new mutation arises in one of your skin cells. Why won't your children inherit it?
A: It is somatic. It does not lead to gametes, so it passes only to descendant skin cells.
Extra: Only germline mutations, which lead to gametes, offer a route to offspring.

---

Q: [Ch5 / Germline Inheritance] What makes a mutation inheritable by offspring?
A: It occurs in the germline, so it can be carried into a gamete.
Extra: Possible, not guaranteed: only the gametes that carry the change pass it on.

---

Q: [Ch5 / Classifying Substitutions] What does a substitution label compare?
A: The meaning of the old codon against the meaning of the new codon. The same amino acid is synonymous, a different amino acid is missense, and a stop is nonsense.
Extra: The label describes the sequence change only. Phenotype is a separate prediction.

---

Q: [Ch5 / Third-Base Trap] Why is "it's a third-base change, so it must be silent" unreliable?
A: Third-base changes are often silent but not always, so you must look up the codons. For example, UGG (Trp) to UGA is a nonsense change.
Extra: The code's redundancy is uneven, and some third-base changes change the amino acid or create a stop.

---

Q: [Ch5 / Template Strand Trap] A template-strand change is given. What should you do before classifying it?
A: Write the old and new mRNA codons first, then look them up.
Extra: The template is the complement of the mRNA, so reading it directly gives the wrong codon.

---

Q: [Ch5 / Transfer: Template to Verdict] The template strand changes from 3'-ACC-5' to 3'-ACT-5'. Classify the change.
A: Nonsense. The mRNA codon changes from 5'-UGG-3' (Trp) to 5'-UGA-3' (stop).
Extra: Routine: locate, rewrite as mRNA, look up, classify, then justify severity.

---

Q: [Ch5 / Substitution Invariant] Why does a substitution never cause a frameshift?
A: It swaps one base for another, so the DNA length and the downstream codon grouping stay the same.
Extra: Only one codon can change, whereas an indel can regroup everything downstream.

---

Q: [Ch5 / Silent Is Not Harmless] Why can a synonymous change still affect phenotype?
A: The amino-acid sequence is unchanged, but the base change may still alter splicing or regulation of the mRNA.
Extra: Synonymous describes the protein sequence only. An exon base can also be part of a splice signal.

---

Q: [Ch5 / Nonsense vs Missense Severity] Why isn't "nonsense always beats missense" a safe rule?
A: Severity depends on where the change falls. A nonsense change near the end may leave a mostly functional protein, while a missense change at a critical site can abolish function.
Extra: Check both the position and what the missense change hits.

---

Q: [Ch5 / First Indel Question] You see an insertion or deletion. What is the first thing to ask?
A: Is it in the coding sequence?
Extra: Frame only matters for translated sequence. Outside the coding sequence, check splicing and regulation instead.

---

Q: [Ch5 / In-Frame Logic] Why does a net change of 3, 6, or 9 bases preserve the downstream reading frame?
A: Codons are triplets, so a net change in multiples of three keeps the downstream bases grouped the same way.
Extra: Bases upstream of the edit are never regrouped in any case.

---

Q: [Ch5 / Frameshift Scope] Why does a frameshift change much more than one amino acid?
A: It regroups every downstream codon until a stop is reached.
Extra: Only the sequence before the edit keeps its original grouping.

---

Q: [Ch5 / In-Frame vs Frameshift] How do the protein consequences of an in-frame indel and a frameshift differ?
A: An in-frame indel adds or removes whole amino acids but keeps the downstream sequence. A frameshift scrambles the downstream sequence.
Extra: This is why a net change that is not a multiple of three is usually more disruptive.

---

Q: [Ch5 / In-Frame Is Not Mild] What does F508del show about in-frame deletions?
A: A 3-base in-frame deletion can still cause severe disease. F508del removes one phenylalanine from CFTR and causes cystic fibrosis.
Extra: Preserving the frame protects the downstream sequence, but losing one critical residue can still ruin folding or function.

---

Q: [Ch5 / Fewer Bases, Worse Damage] Why can a 1-base deletion be worse than a 3-base deletion?
A: One base shifts the frame for everything downstream, while three bases preserve it.
Extra: Damage depends on net change mod 3, not on how many bases were lost.

---

Q: [Ch5 / No Stop in View] After a frameshift you see no stop codon in the region shown. Does that mean no problem?
A: No. Keep translating in the new frame until the first stop.
Extra: The shifted frame may run on for a long stretch of wrong amino acids before it reaches a stop.

---

Q: [Ch5 / Compensating Indels] A +1 insertion is followed later in the same coding sequence by a −1 deletion. What happens downstream of the second edit?
A: The original frame is restored, so only the stretch between the two edits is read out of frame.
Extra: Net change downstream is zero, but the out-of-frame stretch can still produce wrong amino acids or an early stop.

---

Q: [Ch5 / Worked Frameshift] The mRNA is AUG GCA UUC GAA UAA. The first U of UUC is deleted. What do the later codons become?
A: AUG GCA UCG AAU AA… The Phe and Glu codons become Ser and Asn, and the original UAA is no longer read in frame.
Extra: Keep reading in the new frame to find the next stop.

---

Q: [Ch5 / Splice-Site Mutation] What does a splice-site mutation change, and how can that alter the protein?
A: It changes a cut-and-join signal, so the mRNA's contents can change through a skipped exon, a retained intron, or a cryptic site.
Extra: The protein sequence can change even though no codon was directly edited.

---

Q: [Ch5 / Regulatory Mutation] What does a regulatory mutation change?
A: The amount of product, not the amino-acid instructions.
Extra: A promoter edit can alter transcription, which can alter protein amount.

---

Q: [Ch5 / Regulatory vs Missense] How does a promoter mutation differ from a missense mutation in what it alters?
A: A promoter mutation can change how much product is made, while a missense mutation changes which amino acid is in the product.
Extra: Both can reduce function, but through different links in the chain from gene to protein.

---

Q: [Ch5 / Exon Edits] A point mutation falls inside an exon. Which two effects must you check?
A: The effect on the codon and the effect on splicing.
Extra: Exon bases can double as splice signals, so a codon-only reading can miss the real effect.

---

Q: [Ch5 / Order of Checks] Why check splicing before reading codons?
A: Splicing determines which mRNA gets translated, and codons are read from that final mRNA.
Extra: Checklist: making RNA, splicing, codons, verdict, evidence.

---

Q: [Ch5 / Noncoding Boundary] Why is "untranslated means unimportant" wrong, and why is "noncoding means harmful" also wrong?
A: Untranslated regions can control transcription or splicing, so they matter. But most noncoding changes have no effect, so harm needs evidence.
Extra: Neither assumption replaces checking the signal's actual role.

---

Q: [Ch5 / Predictions vs Evidence] Why is a DNA-level map only a prediction of a mutation's effect?
A: The effect appears at the RNA and protein level, so RNA and protein measurements are what confirm or refute it.
Extra: A DNA-level prediction can miss processing or regulatory consequences.

---

Q: [Ch5 / Loss vs Gain of Function] How does loss of function differ from gain of function?
A: Loss of function means less of the normal job. Gain of function means a new property or too much activity.
Extra: Both can come from the same kind of sequence change, depending on what the change does to the protein.

---

Q: [Ch5 / Sickle-Cell Chain] Why does the GAG→GTG change lead to sickled cells?
A: Glu becomes Val, creating a surface knob. When oxygen is released, the knob lets hemoglobin form fibers, which make the red cell stiff and sickled.
Extra: The chain runs from DNA change to amino acid to protein surface to fibers to cell shape.

---

Q: [Ch5 / Classifying the Sickle Change] How is GAG→GTG classified, and what does that label leave out?
A: It is a missense substitution, Glu to Val. The label leaves out the protein-level effect, the new surface knob.
Extra: The label describes the sequence change, while the harm comes from what the knob does under certain conditions.

---

Q: [Ch5 / Sickle Misconception] Does sickle hemoglobin fail to bind oxygen?
A: No, it still binds oxygen. The problem is fiber formation, which needs both the knob and the oxygen-free shape.
Extra: Neither the knob nor oxygen release alone is enough to cause fibers.

---

Q: [Ch5 / Environment-Dependent Phenotype] Why does the sickle genotype produce different outcomes under different conditions?
A: Fibers form only when hemoglobin is in its oxygen-free shape, so conditions that lower oxygen availability trigger sickling.
Extra: This is an environment-dependent phenotype: the same genotype can give different outcomes.

---

Q: [Ch5 / From Cell to Body] How do sickled cells lead to pain, tissue damage, and anemia?
A: Stiff cells block capillaries, causing pain and tissue damage, and they break down early, causing anemia.
Extra: Two separate cell-level problems produce two different body-level symptoms.

---

Q: [Ch5 / Carrier Boundary] Why does one copy of the sickle allele usually cause no symptoms?
A: Normal hemoglobin from the other copy keeps enough cells working, though extreme conditions can still matter.
Extra: The effect scales with how much sickle hemoglobin is present and how low the oxygen gets.

---

Q: [Ch5 / Label vs Phenotype] Why doesn't "missense" tell you how severe a mutation is?
A: The label only compares codon meanings. Severity depends on which residue changed, what the protein does, and the conditions.
Extra: Sickle cell is one worked example, not a template that applies to every missense change.

---

Q: [Ch5 / Transfer: Any New Mutation] What one question should you ask of any new mutation?
A: What changed in the protein, under which conditions does it matter, and how does it reach the cell and the body?
Extra: Work out each new mutation from its own protein and conditions rather than copying the sickle-cell chain.
