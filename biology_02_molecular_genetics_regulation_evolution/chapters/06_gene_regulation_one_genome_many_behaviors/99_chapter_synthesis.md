## Chapter 6 Synthesis: Gene Regulation: One Genome, Many Behaviors

Every cell in your body carries the same genome, yet cells behave very differently. This chapter's answer is that **a gene's product level is a controllable balance of production and removal**, and many layers of control can tilt that balance. The synthesis below ties those layers together, then asks you to use them on mixed problems.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  GENOME["Same DNA in every cell"] --> IDENT["Cell identity: which factors are present plus which chromatin marks exist"]
  SIGNAL["Signal: sugar, heat, low oxygen, hormone"] --> SENSOR["Sensor protein changes shape or is freed"]
  SENSOR --> FACTOR["Repressor or activator or transcription factor changes activity"]
  IDENT --> FACTOR
  IDENT --> CHROM["Chromatin open or closed"]
  REPL["Replication plus maintenance enzyme copies marks"] --> MARKS["DNA methylation and histone marks"]
  MARKS --> CHROM
  CHROM -->|"site reachable or hidden"| SITE["Operator or enhancer, a cis site on the same DNA"]
  FACTOR -->|"trans: diffuses and binds"| SITE
  SITE -->|"repressor off and activator on, or enhancer loops to promoter"| TX["Transcription rate"]
  TX --> MRNA["mRNA level"]
  MRNA -->|"translation"| PROT["Protein level"]
  POST["microRNA pairing and mRNA half-life"] -->|"removal up or translation down"| MRNA
  DEG["Protein marking and destruction, plus dilution"] -->|"removal"| PROT
  PROT --> BEHAV["Change in cell behavior"]
  MUTREG["Regulatory mutation: changes how much, where, when"] -.-> SITE
  MUTCOD["Coding mutation: changes which protein"] -.-> PROT
  BALANCE["Steady level N = s over k: production s against removal k"] -.-> PROT
```

**How to read it:** follow any arrow chain from a signal to a behavior. At each arrow, ask whether *production* or *removal* is changing. The dotted lines are the places a mutation or the steady-level rule can alter the outcome.

### Side-by-Side Discrimination Table

| Pair to separate | Use **A** when… | Use **B** when… | Failure mode (what goes wrong) |
| --- | --- | --- | --- |
| **A: Repressor** vs **B: Activator** (lac) | The protein *lowers* transcription and the inducer makes it let go | The protein *raises* transcription and cAMP makes it hold on | Forgetting that high lac expression needs repressor off **and** activator on. Lactose alone is not enough. |
| **A: Lactose / allolactose** vs **B: IPTG** | You mean the natural inducer: allolactose, made from lactose inside the cell | You mean the lab substitute used in experiments | Assuming lactose *outside* means inducer *inside*. Glucose can block entry. |
| **A: cis-acting site** vs **B: trans-acting product** | A DNA site (operator, enhancer) that works only on its own DNA molecule | A diffusible product (LacI repressor, transcription factors) that can act on either copy | Predicting that a normal copy "rescues" a broken operator or enhancer. It cannot, because the site acts only on linked genes. |
| **A: Promoter** vs **B: Enhancer** | A fixed site at the gene's start that sets direction | A cluster of factor sites that works at a distance, in either orientation, by DNA looping | Insisting a regulatory sequence must sit right next to its gene. |
| **A: Regulatory mutation** vs **B: Coding mutation** | The change alters *how much, where, or when* the product is made | The change alters *which protein* (its sequence) is made | Treating a promoter change as if it altered the protein itself. |
| **A: Chromatin marks** vs **B: DNA sequence change** | Marks (methyl on C, histone tags) change accessibility. Letters stay the same. | Mutation or rearrangement changes the letters | Saying a specialized cell "lost" genes. Marks do not rewrite DNA. |
| **A: Transcriptional control** vs **B: Post-transcriptional / turnover control** | A factor changes how often the gene is *copied into RNA* | microRNA, mRNA half-life, or protein destruction changes how fast product is *removed or translated* | Assuming every level change starts at transcription. Low oxygen raises HIF-1α by reducing its destruction. |
| **A: Production change** vs **B: Removal change** | Level changes because synthesis rate *s* changed | Level changes because removal rate *k* changed (decay, destruction, dilution) | Ignoring removal. Longer half-life means a higher steady level **and** a slower approach to it. |

### Interleaved Practice Set

> [!question] Problem 1: Sugar switch, steady level, and speed  
> *E. coli* grown with lactose as the only sugar has high *lacZYA* mRNA. Use the teaching value **100** for this state. You then add glucose, and the teaching value for the new steady state is **2**.  
> (a) Name the two routes by which glucose lowers expression.  
> (b) Will the mRNA level drop instantly to the new value? What sets how quickly it approaches it?  
> (c) Now repeat the experiment in a *lacI⁻* strain, which makes no working repressor. Does glucose still lower expression? Can you say it falls to 2?

> [!check]- Answer & Why  
> **(a)** Route 1: glucose import means less cAMP, so less CAP on the DNA, so less transcription. Route 2: glucose import blocks the lactose permease, so less allolactose forms inside, so more repressor stays on the operator. Both lower synthesis. High expression needs the repressor off **and** the activator on.  
> **(b)** No. Glucose changes the synthesis rate *s*, which sets a new steady level *N = s/k*. The level then slides toward it at a speed set by the removal rate *k* (mRNA decay plus dilution as cells divide). A short-lived mRNA reaches the new level quickly. A long-lived one reaches it slowly.  
> **(c)** It still falls, but only through the activator route, because with no repressor the blocked permease no longer matters. You cannot say it reaches 2. The teaching values (100, 2, 0.1, 0.002) belong to the normal wiring and are not a rule for every mutant.

> [!question] Problem 2: Two copies in one cell, bacterial and human  
> (a) A partial-diploid *E. coli* has genotype **I⁺ O^c Z⁻ / I⁺ O⁺ Z⁺** (O^c is an operator that the repressor cannot grip; Z⁻ makes a non-working LacZ). There is no glucose. Predict working LacZ enzyme with **no IPTG** and with **IPTG**.  
> (b) A human diploid cell has gene G on both chromosomes. On one chromosome, an enhancer for G is deleted. The cell's transcription factors are normal. Predict the effect on each copy of G.

> [!check]- Answer & Why  
> **(a)** Pool the products, then read each DNA molecule.
>
> - **No IPTG:** the O^c Z⁻ molecule is transcribed freely but makes a non-working enzyme. The O⁺ Z⁺ molecule is held by the repressor, so it gives only a very low, leaky output. Working enzyme is **very low**, not zero.
> - **With IPTG:** the repressor lets go of the O⁺ operator, so the O⁺ Z⁺ molecule is transcribed and gives **high** working enzyme.
> - The O^c defect is a cis (DNA site) defect, and the Z⁻ defect is a coding change. Neither can be rescued across molecules, but LacI (a trans product) does reach the normal operator.  
>   **(b)** Transcription factors are trans-acting and diffuse to both copies. The enhancer deletion is cis-acting, so only the copy carrying the deletion loses that activation. The normal copy still works, so total output drops. It need not drop to exactly half, because real enhancers can be redundant.

> [!question] Problem 3: Right factors, wrong chromatin  
> Gene G has two enhancers. **E1** needs factors A **and** B bound. **E2** needs factor C bound. Cell X has A, B, and no C. Cell Y has A and C, and no B. Cell Z has A, B, and C, but both enhancers are wrapped in closed, methylated chromatin.  
> (a) Predict G in X, Y, and Z.  
> (b) Cell Z lacks the maintenance enzyme for methylation and divides 3 times. What fraction of the original marks remain if nothing restores them, and what could happen to G?  
> (c) Did cell Z lose gene G or change its DNA letters?

> [!check]- Answer & Why  
> **(a)** The rule is AND within an enhancer and OR across enhancers. **X: on**, because E1 is fully supplied (A and B). **Y: on**, because E2 is fully supplied (C) even though E1 is not. **Z: off (or very low)**, because factors cannot bind sites that are hidden in closed chromatin, even though all three factors are present.  
> **(b)** Without maintenance, the marked fraction is 1/2ⁿ, so after n = 3 divisions it is **1/8 (12.5%)**. As marks fade, the enhancers can open, and since A, B, and C are present, G *could* turn on.  
> **(c)** No. Cell Z still carries G with the same letters. Marks control accessibility, and methylated C pairs with G and reads as C in ordinary sequencing. Specialized cells keep their genes and use different selections of them.

> [!question] Problem 4: Low oxygen, a microRNA, and half-life  
> (a) A cell moves from normal to low oxygen, and HIF-1α protein rises within minutes. Is this mainly a change in synthesis or in removal? Is the DNA changed?  
> (b) A different gene's mRNA, *Q*, has a site that a microRNA can pair with. Its mRNA is made at 10 copies/min and removed with *k* = 0.1/min. What is the steady level? If microRNA pairing doubles the removal rate, what is the new level?  
> (c) A mutation destroys the microRNA's pairing site on *Q* mRNA but leaves the protein-coding sequence untouched. Is this a regulatory or a coding change? What happens to Q protein?

> [!check]- Answer & Why  
> **(a)** Mainly **removal**. In normal oxygen, HIF-1α is marked and destroyed. Low oxygen means less marking, so less destruction, so HIF-1α accumulates and turns on target genes. The DNA sequence is unchanged, and the response is reversible: when oxygen returns, marking and destruction resume.  
> **(b)** *N = s/k* = 10 ÷ 0.1 = **100 copies**. With *k* doubled to 0.2, *N* = 10 ÷ 0.2 = **50 copies**. The level halves, and it also approaches its new value faster, because the half-life (about 0.7/*k*) shortens from about 7 min to about 3.5 min.  
> **(c)** It is a **regulatory** change: it alters *how much*, not *which protein*. Without microRNA silencing, less translation block or mRNA loss occurs, so Q mRNA and protein levels rise. A level change does not guarantee an equal change in activity.

### Novel Transfer Challenge

> [!question] A designer reporter in cultured cells  
> A researcher builds a reporter gene for a fluorescent protein (GFP). Its design is as follows:
>
> - It has a normal, fixed promoter at the gene's start.
> - **Downstream** of the gene, and **flipped in orientation**, sits an enhancer made of binding sites for the heat-responsive factor HSF1.
> - The GFP mRNA includes a site that a microRNA can pair with. This microRNA is made in **cell type M** but not in **cell type N**.
>
> In normal temperature, HSF1 is held by chaperones. Under heat, unfolded proteins occupy the chaperones and free HSF1.  
> (a) Predict GFP in cell type N at normal temperature and after heat.  
> (b) Predict GFP after heat in cell type M compared with N.  
> (c) In one clone the reporter inserted into a closed, methylated region. Predict GFP after heat, and say whether the DNA letters changed.  
> (d) The researcher swaps in a destabilized GFP with a much shorter half-life. How do the steady level and the speed of response change?  
> (e) Label each of these as cis or trans: the HSF1 sites, HSF1 itself.

> [!check]- Answer & Why  
> **(a)** Normal temperature: **low** GFP (a leaky baseline, since HSF1 is held back). After heat: **high** GFP. Chain: heat → unfolded proteins → occupied chaperones → free HSF1 → binds enhancer sites → DNA loops to the promoter → more transcription → more GFP. The enhancer's downstream position and reversed orientation do not matter, because enhancers work at a distance and in either orientation, through looping. The promoter stays fixed and sets the direction.  
> **(b)** GFP rises in M too, because transcription is activated the same way, but it rises **less** than in N. The microRNA lowers the mRNA's expression (less translation and/or faster mRNA loss), which means a higher removal side of the balance. It reduces the output but does not fully block it.  
> **(c)** GFP stays **low** even after heat. Free HSF1 cannot bind sites hidden in closed chromatin. The DNA letters are unchanged, since marks control accessibility, not sequence.  
> **(d)** A shorter half-life means a larger removal rate *k*, so the steady level is **lower** (*N = s/k*) and the level **approaches it faster**. The response to heat appears quickly and also fades quickly when the heat ends.  
> **(e)** The HSF1 binding sites are **cis** (a DNA site that works on its own DNA molecule). HSF1 is **trans** (a diffusible product that can act on matching sites on either molecule).
