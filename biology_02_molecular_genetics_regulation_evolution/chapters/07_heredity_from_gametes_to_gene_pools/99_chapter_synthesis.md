## Chapter 7 Synthesis: Heredity: From Gametes to Gene Pools

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    MUT["Mutation: a new DNA version"] --> PAR["Diploid parent: two versions of each autosomal gene"]
    PAR --> MEI["Meiosis: copy once, divide twice"]
    MEI --> IA["Independent assortment of chromosome pairs"]
    MEI --> CO["Crossing over between homologs"]
    IA --> GAM["Haploid gametes: one version of each gene, new combinations"]
    CO --> GAM
    GAM --> FERT["Fertilization: two gametes pair"]
    FERT --> GENO["Offspring genotype: probabilities from the cross"]
    GENO --> PHEN["Phenotype"]
    DOSE["Gene dose and threshold: dominance"] --> PHEN
    CTX["Environment, other genes, regulation, chance"] --> PHEN
    PHEN --> VAR["Penetrance, expressivity, one or many traits affected"]
    GENO --> POP["Population: count genotypes and allele copies"]
    POP --> HW["Hardy-Weinberg baseline: p², 2pq, q²"]
    HW --> CHECK{"Observed matches expected?"}
    CHECK -->|"Yes"| CONS["Consistent with baseline, not proof that nothing acts"]
    CHECK -->|"No, beyond sampling wobble"| BROKE["At least one assumption is broken"]
    POP --> TIME["Allele frequencies compared across generations"]
    TIME -->|"They change"| EVO["Evolution"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** sister copies / **B:** two versions on homologs | Describing the two products of DNA copying (separated in Division II) | Describing the maternal and paternal chromosomes (separated in Division I) | Treating an unchanged sister copy as a second version |
| **A:** independent assortment / **B:** crossing over | Genes are on different chromosomes | Genes are on the same chromosome and you need a new combination | Multiplying 1/2 × 1/2 for linked genes |
| **A:** new combination / **B:** mutation | Every base traces back to one of the parents | A base matches neither parent | Calling every recombinant a mutation |
| **A:** genotype ratio 1:2:1 / **B:** phenotype ratio 3:1 | Asked which versions offspring carry | Asked what offspring show (complete dominance, two heterozygous parents) | Saying 3/4 of children are heterozygous |
| **A:** AND rule / **B:** OR rule | All events must happen together | Any one of several exclusive routes will do | Forgetting the different birth orders in a family |
| **A:** penetrance / **B:** expressivity | Asking *what fraction* show the trait at all | Asking *how strongly* or in what form it shows | Calling a mild case "non-penetrant" |
| **A:** pleiotropy / **B:** polygenic | One gene affects many traits | Many genes affect one trait | Reversing the direction of the arrow |
| **A:** genotype frequency / **B:** allele frequency | Counting individuals | Counting gene copies (2 per diploid individual) | Dividing allele copies by the number of people |
| **A:** direct allele count / **B:** Hardy–Weinberg estimate | All genotypes are known | Only the recessive phenotype share is known *and* the assumptions are reasonable | Taking a square root and calling it a measured value |
| **A:** dominant / **B:** common | Describing what a heterozygote shows | Describing how frequent an allele is | Assuming dominant alleles spread by themselves |

### Interleaved Practice Set

> [!question] Problem 1: One family, three questions  
> A healthy couple are both carriers of a *PAH* variant that causes PKU when two copies are present (assume full penetrance on a normal diet).
>
> 1. What is the probability that **exactly one** of their three children has the PKU genotype?
> 2. An affected son follows a low-Phe diet and stays healthy. What fraction of his sperm carry the variant?
> 3. His partner has two typical copies. What do you expect for their children?

> [!check]- Answer & Why
>
> 1. Each child has a 1/4 chance of two variant copies. There are three possible positions for the affected child, so $3 \times \tfrac14 \times \tfrac34 \times \tfrac34 = \tfrac{27}{64} \approx 0.42$. Use AND within one birth order, then OR across the three orders.
> 2. **All of them** (barring a rare new mutation). Diet changes the Phe supply and therefore the phenotype. It does not change his DNA.
> 3. Every child gets one variant copy from him and one typical copy from his partner, so all are expected to be **healthy carriers**.

> [!question] Problem 2: Linked or not?  
> One parent has genes *A* and *B* on one chromosome and *a* and *b* on its homolog. A crossover falls between the two genes in 40% of meioses. The other parent is *aabb*.
>
> 1. Give the share of each gamete type from the first parent.
> 2. What is the chance a child shows both recessive traits (assume complete dominance)? How would this differ if the genes were on different chromosomes?
> 3. Is an *Ab* gamete evidence of mutation?

> [!check]- Answer & Why
>
> 1. Recombinant share $= 0.40 \times \tfrac12 = 0.20$. So *Ab* = 0.10, *aB* = 0.10, *AB* = 0.40, *ab* = 0.40.
> 2. The *aabb* parent always gives *ab*, so the child is *aabb* with probability **0.40**. On different chromosomes, each gamete type would be 1/4, giving **0.25**.
> 3. **No.** It is a new combination of versions the parent already had.

> [!question] Problem 3: Reading a survey  
> A sample of 200 people has 90 *AA*, 60 *Aa* and 50 *aa*.
>
> 1. Find the allele frequencies.
> 2. Compare the observed counts with Hardy–Weinberg expectations.
> 3. A classmate says, "This proves the population is evolving by selection." Evaluate the claim.

> [!check]- Answer & Why
>
> 1. *A* copies $= 2(90) + 60 = 240$ out of 400, so $p = 0.60$ and $q = 0.40$.
> 2. Expected: *AA* $= 0.36 \times 200 = 72$, *Aa* $= 0.48 \times 200 = 96$, *aa* $= 0.16 \times 200 = 32$. There are far fewer heterozygotes and more of both homozygotes than expected, a gap too large to put down to ordinary sampling wobble.
> 3. **Not supported.** The mismatch suggests at least one assumption fails, but does not say which. Non-random mating or a sample that mixes two separate groups could produce this pattern. To show evolution, you need allele frequencies from more than one generation.

> [!question] Problem 4: Dominant, but not always seen  
> A dominant allele *D* has 80% penetrance. A *Dd* parent and a *dd* parent have a child.
>
> 1. What is the probability that the child shows the trait?
> 2. If the child does **not** show it, what is the probability the child still carries *D*?

> [!check]- Answer & Why
>
> 1. $\tfrac12 \times 0.8 = 0.40$. The child must inherit *D* **and** express it.
> 2. Picture 100 children: 40 carry *D* and show the trait, 10 carry *D* without showing it, and 50 are *dd*. Among the 60 who do not show it, 10 carry *D*, so the answer is $\tfrac{10}{60} = \tfrac16$. An unaffected child is less likely to carry *D*, but the possibility is not ruled out.

### Novel Transfer Challenge

> [!question] The flowers that "lost" their red  
> In an invented plant species, *rr* plants have red flowers **only in acidic soil**. All other plants, and all plants in neutral soil, have white flowers.
>
> - **Year 1:** In a large, randomly mating field on acidic soil, 90 of 1,000 plants are red.
> - **Year 2:** The farmer neutralizes the soil. No plant in the new generation is red. A DNA test of 100 of these plants finds 49 *RR*, 42 *Rr* and 9 *rr*.
>
> The farmer concludes, "The red allele is gone, so the population evolved."
>
> 1. Estimate the frequency of *r* in Year 1, and state what your estimate depends on.
> 2. Test the farmer's conclusion using the Year 2 data.
> 3. Two *Rr* plants from Year 2 are crossed. What share of offspring should be red in neutral soil, and in acidic soil?

> [!check]- Answer & Why
>
> 1. $q^2 = 0.09$, so $q = 0.30$. This depends on the Hardy–Weinberg assumptions holding reasonably well, and on every *rr* plant showing red in acidic soil.
> 2. Count copies: $r = 42 + 2(9) = 60$ out of 200, so $q = 0.30$. The sample gives **no evidence** that the allele frequency changed. The colour disappeared because the environment changed, which is a norm of reaction. The 9 *rr* plants are white but still carry two copies of *r*.
> 3. Neutral soil: **0**. Acidic soil: **1/4**, because segregation gives 1/4 *rr* offspring. The genotype probabilities are the same in both soils; only the phenotype differs.
>
> **The chain to remember:** meiosis and fertilization set genotype probabilities, the environment can affect what a genotype shows, and evolution is judged from allele frequencies across generations.
