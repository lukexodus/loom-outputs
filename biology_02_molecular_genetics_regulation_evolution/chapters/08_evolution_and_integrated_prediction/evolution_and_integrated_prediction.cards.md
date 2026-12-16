---
deck: Learning::biology_02_molecular_genetics_regulation_evolution
tags: [weave, ch08]
status: draft
---

Q: [Ch8 / Variation First, Selection Second] After antibiotic treatment, why does the resistant fraction of a bacterial population rise?
A: The antibiotic stops sensitive cells, so pre-existing resistant cells make up a larger share of the survivors and go on to divide.
Extra: The drug filters existing variants. It does not cause the resistance mutation.

---

Q: [Ch8 / Variation First, Selection Second] Contrast: "mutation is undirected" vs "the environment can never affect mutation." Which is correct?
A: Only the first. Usefulness does not cause a particular change, but the environment can alter the rate of mutation or the expression of a gene.
Extra: Undirected means the direction of change is not steered by need, not that the rate is fixed.

---

Q: [Ch8 / Variation First, Selection Second] Why does building muscle not make a person's children more muscular?
A: Use-driven body changes do not write matching instructions into the DNA of egg or sperm, so only germline sequence changes are inherited.
Extra: Boundary: CRISPR spacer acquisition is a specific mechanism that records acquired DNA, not a general rule of inheritance.

---

Q: [Ch8 / Natural Selection and Relative Fitness] How is relative fitness of a genotype defined?
A: Its average reproductive success divided by that of the best genotype in the same environment.
Extra: Fitness belongs to a genotype in a particular environment, so it can change when the environment changes.

---

Q: [Ch8 / Natural Selection and Relative Fitness] Why can a DNA difference change allele frequency only if it is heritable and linked to unequal reproduction?
A: A DNA difference changes the trait, the trait changes reproductive success, and unequal success means unequal gamete contribution, which shifts the allele frequency.
Extra: Break any link in this chain and selection produces no frequency change.

---

Q: [Ch8 / Natural Selection and Relative Fitness] What is the procedure for predicting the next-generation allele frequency under selection?
A: Compute zygote frequencies, multiply each by its fitness, divide by mean fitness, count alleles among the results, then compare q' with q.
Extra: Dividing by mean fitness renormalizes the weighted frequencies so they sum to 1.

---

Q: [Ch8 / Natural Selection and Relative Fitness] Transfer: two genotypes have equal fitness in a population. What does selection do to allele frequencies?
A: Nothing. With equal fitnesses, q' = q from selection alone.
Extra: Boundary: the one-generation prediction also assumes constant fitness and a large population.

---

Q: [Ch8 / Shapes of Selection] Contrast directional, stabilizing and disruptive selection.
A: Directional favors one extreme, stabilizing favors the middle, and disruptive favors both extremes over the middle.
Extra: Each shape is defined by which part of the trait distribution has the highest fitness.

---

Q: [Ch8 / Shapes of Selection] Why does heterozygote advantage keep a harmful recessive allele (such as S) in the population?
A: When S is rare it sits mostly in favored AS carriers and rises. When S is common, more copies sit in SS and S falls, so frequency settles at a balance.
Extra: Selection acts on genotypes, and the heterozygote cannot breed true, so the fittest genotype is not fixed.

---

Q: [Ch8 / Shapes of Selection] Transfer: malaria is eliminated from a region where the S allele was maintained by carrier advantage. How does S frequency change?
A: It declines, quickly at first and then slowly.
Extra: Once carrier advantage is gone, selection acts against SS, but the allele hidden in carriers is removed only slowly.

---

Q: [Ch8 / Shapes of Selection] Why are rare recessive harmful alleles removed so slowly by selection?
A: Under Hardy–Weinberg proportions most copies sit in heterozygous carriers, where they are hidden from selection.
Extra: The share of recessive copies carried in heterozygotes is p, which approaches 1 as the allele becomes rare.

---

Q: [Ch8 / Genetic Drift] Why does drift change allele frequency faster in a small population than in a large one?
A: The next generation is a random sample of n gene copies, and the typical one-generation miss is √(p(1−p)/n), so small n gives large sampling error.
Extra: Growing n by 100× shrinks the typical miss by 10×.

---

Q: [Ch8 / Genetic Drift] Why can drift not reverse fixation or loss of an allele?
A: At p = 1 or p = 0 only one allele remains to be sampled, so these states are absorbing, and variation returns only through new mutation.
Extra: This is why drift tends to erase variation over time.

---

Q: [Ch8 / Genetic Drift] Transfer: a neutral allele has frequency 0.2 now. What is its probability of eventually becoming fixed?
A: 0.2, equal to its present frequency.
Extra: The expected change per generation is zero, so the current frequency is the fixation probability.

---

Q: [Ch8 / Genetic Drift] Contrast drift with selection as drivers of adaptation.
A: Selection gives a direction on average, favoring heritable traits that raise reproduction, while drift has no direction and no sense of need, so it does not produce adaptation.
Extra: Drift changes frequencies by chance and can even fix a mildly harmful allele or lose a beneficial one.

---

Q: [Ch8 / Genetic Drift] Why can a bottleneck or founder event change a population's alleles long after it regrows?
A: A small random sample of gene copies becomes the new starting point, which shifts or erases alleles, and regrowth does not restore what was lost.
Extra: Size recovery adds copies of the sampled alleles, not the missing ones.

---

Q: [Ch8 / Genetic Drift] Boundary: when can drift overpower selection?
A: When selection is weak relative to 1/n, especially in small populations, so even a new beneficial allele can be lost by chance.
Extra: Drift acts in every finite population. Size sets how fast, not whether.

---

Q: [Ch8 / Genetic Drift] Why is "silent substitution, so P(fix) = p" only an approximation?
A: A silent change keeps the amino acid, so fitness is approximately equal, but it can still affect things like expression or translation, so the neutrality assumption must be checked.
Extra: The formula P(fix) = p holds only for truly neutral alleles.

---

Q: [Ch8 / Gene Flow, Mating, Mutation] Why does gene flow make two populations more alike?
A: Breeding migrants bring a different allele mix into the pool, so p moves toward the source value according to p' = (1−m)p_resident + m·p_source.
Extra: The gap between the populations shrinks each generation by a factor tied to m.

---

Q: [Ch8 / Gene Flow, Mating, Mutation] Does inbreeding change allele frequency? Explain.
A: Not by itself. It leaves p unchanged but pairs copies more often, lowering heterozygotes and exposing recessive alleles in homozygotes.
Extra: It does not create harmful alleles. It brings existing ones together.

---

Q: [Ch8 / Gene Flow, Mating, Mutation] Contrast non-random mating tied to genotype with inbreeding.
A: Genotype-linked mating success makes transmission unequal and so changes p, while inbreeding changes only how copies are paired and leaves p unchanged.
Extra: The test question: did the process change which copies exist and how often, or only who holds them together?

---

Q: [Ch8 / Gene Flow, Mating, Mutation] Why is mutation pressure usually a slow force on allele frequency?
A: Germline mutation rates (μ, ν) are small per generation, so p' = p − μp + νq changes only slightly each time.
Extra: Mutation matters mainly as the ultimate source of new variation for selection and drift to act on.

---

Q: [Ch8 / Gene Flow, Mating, Mutation] Why does a Hardy–Weinberg departure not prove selection, and matching proportions not prove nothing changed?
A: Non-random mating, migration or drift can also shift genotype proportions, and processes that change p can leave proportions matching HW in a given generation.
Extra: HW proportions are a baseline for comparison, not a diagnostic test for one force.

---

Q: [Ch8 / Speciation] Why does a barrier alone not make two species?
A: A barrier only stops gene flow. Separate mutation, drift and selection then accumulate differences over time, and only when those differences cause isolation do species form.
Extra: Time and divergence do the work after the barrier.

---

Q: [Ch8 / Speciation] Trace how a barrier leads to reproductive isolation.
A: Barrier → no gene flow → separate mutation, drift and selection → accumulated differences → untested allele combinations on contact → mate mismatch or hybrid failure.
Extra: Hybrid failure arises from combinations never tested together by selection.

---

Q: [Ch8 / Speciation] How is reproductive isolation measured, and what is it a property of?
A: It is a property of organisms, measured as the product of the pass rates of successive stages (e.g. mating, fertilization, hybrid survival).
Extra: Multiplying means one strong barrier stage can dominate the total.

---

Q: [Ch8 / Speciation] Why do individuals not "become" a new species?
A: Species are defined by relationships among groups, since gene pools diverge, and no single organism can be isolated from its own gene pool.
Extra: Speciation is a population-level process.

---

Q: [Ch8 / Speciation] Contrast outcomes when two diverged populations come back into contact.
A: The result depends on effective gene flow versus the forces keeping the pools different. If gene flow dominates they merge, and if isolation is strong they stay distinct.
Extra: Under gene flow m, the gap between pools shrinks by (1−2m) per generation.

---

Q: [Ch8 / Speciation] Boundary: when does the biological species concept fail, and what is a fast exception to gradual speciation?
A: It fails for asexual organisms and fossils, where no gene exchange can be tested. Plant polyploidy can isolate a lineage in a single generation.
Extra: Hybridization also blurs species lines.

---

Q: [Ch8 / Reading Common Descent] Why does a letter shared by two lineages support them being sister lineages?
A: A mutation in their common ancestor is inherited by all its descendants, so a shared derived letter is most simply explained by shared ancestry.
Extra: The letter must be derived, meaning changed from the ancestral state, to carry information.

---

Q: [Ch8 / Reading Common Descent] What role does an outgroup play in tree building?
A: It branched off earlier, so its letters stand in for the ancestral state and let you tell which letters are derived.
Extra: It is a proxy for ancestral letters, not a certain reading.

---

Q: [Ch8 / Reading Common Descent] Why do private changes (found in one lineage only) not help choose between trees?
A: A change in one lineage needs the same single mutation on every candidate tree, so it cannot favor one tree over another.
Extra: Only sites that group two or more lineages are informative.

---

Q: [Ch8 / Reading Common Descent] Transfer: you tally silent versus amino-acid-changing differences between two species and find far fewer amino-acid-changing ones than the roughly 3 in 4 expected. What does this suggest?
A: Constraint: mutations arise blindly, but selection removed many of those that change the protein.
Extra: This is a tendency, and small counts give only hints.

---

Q: [Ch8 / Reading Common Descent] Why can a tree built from short sequences be unreliable?
A: Few informative sites means one extra change can flip which tree needs the fewest changes. More agreeing informative sites make the tree more secure.
Extra: Repeated mutation at one site (only four letters) can also mimic shared ancestry.

---

Q: [Ch8 / Reading Common Descent] Boundary: how can horizontal gene transfer mislead a tree?
A: A transferred gene's history follows the transfer, not the species' descent, so its tree can differ from the species tree.
Extra: Gene histories and species histories are not always the same thing.

---

Q: [Ch8 / Capstone I] State the chain used to predict how one mutation affects a population.
A: DNA → molecule → cell → organism → fitness → inheritance → population.
Extra: Each link needs support. Location in DNA says which molecular question to ask, and expression connects molecule to trait.

---

Q: [Ch8 / Capstone I] Why is good evidence for what a variant does not automatically evidence for why it spread?
A: Function shows an effect on a trait, but spread depends on fitness in an environment, heritability, and chance, so selection versus drift must be tested separately.
Extra: A sequence change suggests an effect, and experiments test it.

---

Q: [Ch8 / Capstone I] What does a conditional prediction have to contain?
A: A statement that if these conditions hold, then this outcome is expected, plus what observation would lead you to revise it.
Extra: The one-generation calculation assumes random gamete union and, by itself, omits drift, migration and new mutation.

---

Q: [Ch8 / Capstone II] Contrast a physiological response with evolutionary change.
A: A physiological response changes the amount or activity of existing gene products in one cell with unchanged sequence and ends with the signal. Evolutionary change is a shift in heritable variant frequencies across generations.
Extra: The capacity to respond is heritable, but the response itself is not.

---

Q: [Ch8 / Capstone II] Why must you separate the cell clock from the generation clock when analyzing bacteria under a drug?
A: Cell responses run on the timescale of production minus removal of products, while selection acts per generation, and in bacteria the two overlap so they must be separated on paper.
Extra: Remembered expression marks are still not evolution unless they alter heritable variant frequencies.

---

Q: [Ch8 / Capstone II] Why does resistance rise fast under strong drug pressure but fall slowly after the drug is removed?
A: The fitness ratio w_A/w_B multiplies the variant ratio each generation, so a large advantage under the drug acts fast while a small cost without it acts slowly.
Extra: Reversal also depends on remaining variation, compensatory mutations, and gene flow or transfer such as resistance plasmids.

---

Q: [Ch8 / Capstone II] Transfer: a repressor gene loses function by a frameshift in one lineage and by a nonsense mutation in another. What is expected for target gene expression, and why?
A: Expression rises in both, since loss of the repressor removes the brake, even though the DNA changes differ.
Extra: Different DNA changes can lead to the same phenotype.

---

Q: [Ch8 / Capstone II] Why did resistant variants exist when the drug was applied?
A: Mutation is random and occurs before the drug, so variants are already present, and the drug sets their fitness and changes their frequency.
Extra: Mutation supply and the drug's selective pressure are separate steps in the protocol.
