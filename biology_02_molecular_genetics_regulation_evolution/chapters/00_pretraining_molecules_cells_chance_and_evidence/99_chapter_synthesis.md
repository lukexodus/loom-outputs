## Chapter 0 Synthesis: Pre-training: Molecules, Cells, Chance, and Evidence

**Through-line:** Strong bonds build molecules, and weak bonds let them fit together. Fit makes shape, shape does work, and cells copy and share the instructions. Chance governs which collisions happen, and controlled tests tell us which explanations to keep.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  subgraph U1["Unit 1: Bonds"]
    A["Covalent bonds: strong, keep pieces whole"]
    B["Weak interactions: H-bonds, hydrophobic effect"]
    C["Specific binding: many weak contacts at once"]
  end

  subgraph U2["Unit 2: Chains"]
    D["Monomers"]
    E["Polymer with direction: two different ends"]
    F["Condensation releases water; hydrolysis uses water"]
  end

  subgraph U3["Unit 3: Proteins and enzymes"]
    G["Sequence of side-chain classes"]
    H["Fold"]
    I["Active site: shape and charge match"]
    J["Faster reaction; enzyme released and reused"]
    K["Heat or core mutation: fold lost, chain intact"]
  end

  subgraph U4["Unit 4: Cells"]
    L["DNA copied in S phase, shared in M phase"]
    M["Ribosomes build protein chains"]
    N["Unrepaired copy change passed to descendants"]
  end

  subgraph U5["Units 5 and 6: Chance, rates, samples"]
    O["Collisions are random, no memory"]
    P["Probability = long-run proportion"]
    Q["Rate x opportunities = expected count"]
    R["Small sample = big wobble, large sample = small wobble"]
  end

  subgraph U7["Unit 7: Testing models"]
    S["Hypothesis commits to a prediction"]
    T["Controls isolate cause or check a rival"]
    U["Outcome eliminates rivals; survivors stay provisional"]
  end

  A -->|"joins monomers"| E
  D --> F
  F --> E
  E -->|"order of side chains"| G
  B -->|"which contacts are possible"| H
  G --> H
  H --> I
  C -->|"same fit logic"| I
  I --> J
  B -->|"heat separates weak contacts"| K
  K -->|"activity lost"| H
  M -->|"builds"| E
  L -->|"copy errors are rare events"| N
  N -->|"changes sequence, maybe fold"| G
  O --> P
  P --> Q
  Q -->|"expected number of copy errors"| N
  C -->|"random collisions, fit decides stay"| O
  Q --> R
  R -->|"how far to trust a result"| U
  S --> T
  T --> U
  K -->|"testable prediction: chain length intact?"| S
```

### Side-by-Side Discrimination Table

**Molecules and cells**

| Pair | Use / meaning of A | Use / meaning of B | Failure mode when confused | Fast check |
| --- | --- | --- | --- | --- |
| **Covalent bond** vs **hydrogen bond** | A: shared electron pair, strong, keeps a molecule whole | B: weak δ+ H to δ− O or N attraction, helps fit and fold | Thinking H-bonds hold a chain together as strongly as peptide bonds, so heat should "snap" the chain | Ask: is this holding the piece together or deciding how pieces fit? |
| **Condensation** vs **hydrolysis** | A: joins monomers, releases water | B: breaks a bond, uses water | Saying breaking releases water | Water made means building; water needed means breaking |
| **Peptide bond breaking** vs **denaturation** | A: cuts the chain into smaller pieces (hydrolysis) | B: loses weak interactions and the fold, with every peptide bond intact | Saying heat chops proteins into amino acids | Chain length unchanged but activity gone means denaturation |
| **Enzyme** vs **substrate** | A: pocket-bearing protein, released unchanged and reused | B: the molecule that is changed or consumed | Saying the enzyme is used up | Who is still there, unchanged, at the end? |
| **S phase copying** vs **M phase sharing** | A: DNA copied before division | B: mitosis shares the already-copied DNA into two complete sets | Thinking DNA is copied during the split | Copy first, share evenly, then split |
| **Prokaryote or bacterium** vs **eukaryote** | A: no nucleus, DNA in a nucleoid, divides by binary fission | B: nucleus holds most DNA, divides by mitosis | Applying mitosis to bacteria, or forgetting exceptions such as DNA-free red blood cells | Is there a nucleus? Is it the exception case? |

**Chance, numbers, and evidence**

| Pair | Use / meaning of A | Use / meaning of B | Failure mode when confused | Fast check |
| --- | --- | --- | --- | --- |
| **Multiply** vs **add** | A: "both" or "and" with independent events | B: "either" or "or" with mutually exclusive events | Multiplying when the first outcome changes the second, or adding overlapping events and double-counting | Unsure? Count cells in a grid |
| **Rate** vs **expected count** vs **actual count** | A: chance per opportunity | B: rate × opportunities, a long-run average | Treating a tiny rate as a tiny count, or an expected count as a guarantee | Multiply first, then allow scatter of about √expected |
| **Count wobble** vs **fraction wobble** | A: the raw count strays more in absolute terms as the sample grows | B: the fraction strays less (100× the sample gives about 10× less stray) | Trusting a small sample's fraction as the true mix | Small sample means big wobble in the fraction |
| **Control** vs **replicate** | A: isolates a cause or checks a rival | B: repeats the same condition to check consistency | Thinking a repeat is a control | Does it change something on purpose, or just run again? |
| **Fits** vs **proves** | A: a result that matches the prediction, so the hypothesis survives provisionally | B: eliminating rivals | Saying a fitting result proves the hypothesis | Could another hypothesis predict the same result? |

### Interleaved Practice Set

> [!question] **Problem 1: The overheated enzyme**  
> A student warms an enzyme solution from 25 °C to 70 °C. Its activity drops to nearly zero. A gel then shows the protein chain is still the same length as before. Two rival hypotheses:
>
> - **H1:** heat cut the peptide bonds into fragments.
> - **H2:** heat disrupted the weak interactions, so the fold and active site were lost.
>
> (a) What does each hypothesis predict the gel will show? (b) Which survives, and how firmly? (c) Which control would best support a claim that *heat* caused the loss?

> [!check]- Answer & Why  
> **(a)** H1 predicts shorter fragments. H2 predicts one intact chain of the original length, because it says only weak contacts were lost.  
> **(b)** The gel shows an intact chain, so H1 is eliminated and H2 survives. It survives provisionally, because a fitting result does not prove it.  
> **(c)** An identical enzyme tube kept at 25 °C, with the same buffer and time, is the best control. Only one variable differs, so the activity difference can be traced to heat. Extra tubes at each temperature would be replicates, which check consistency but not cause.  
> **Why:** Warmer means harder jostles, so weak interactions separate. Peptide bonds are covalent and far stronger. The fold is lost while the chain stays intact, and the activity goes with it.

> [!question] **Problem 2: Building and breaking a chain**  
> A ribosome builds a protein chain of 120 amino acid residues. (a) How many peptide bonds does it have, and how many water molecules are released during assembly? (b) If the chain is later fully broken back into amino acids, how much water is used? (c) A growing cell is treated with a drug that blocks its ribosomes. Predict what happens to growth and to progress through the cell cycle, and explain why.

> [!check]- Answer & Why  
> **(a)** A chain of *n* residues has *n* − 1 peptide bonds, so 119 bonds. Each condensation releases one water, so 119 waters are released.  
> **(b)** Hydrolysis uses water. Breaking all 119 bonds takes 119 water molecules, because each broken bond needs both ends to get a piece back.  
> **(c)** Growth and division stall. With ribosomes blocked, no new proteins are built, and the cell needs new proteins to grow and to carry out the cycle.  
> **Why:** The covalent peptide bond is built by condensation and broken by hydrolysis, which is the reverse. Ribosomes are what tie chain-building (Unit 2) to the cell's ability to grow and divide (Unit 4).

> [!question] **Problem 3: Rare errors, many copies**  
> A culture holds 10⁸ cells, and each cell copies a particular gene once. The chance of an unrepaired change in that gene per copy is 10⁻⁷. (a) How many changes do you expect in the culture? (b) Roughly how far from that number would you not be surprised to see the actual count? (c) For a tube of just 100 cells, what is the expected count, and what does it mean? (d) A change occurs in one cell. Will it appear in all 10⁸ cells?

> [!check]- Answer & Why  
> **(a)** Expected count = opportunities × rate = 10⁸ × 10⁻⁷ = 10¹ = **10**. Multiplying powers of ten adds exponents.  
> **(b)** Actual counts scatter by about √10 ≈ 3, so anything from roughly 7 to 13 would not be surprising.  
> **(c)** 100 × 10⁻⁷ = 10⁻⁵, so you would almost surely see none. That does not mean the rate is zero or that changes cannot happen. It means few opportunities were available.  
> **(d)** No. An unrepaired change is passed only to that cell's descendants, since DNA is copied before division and each daughter receives a copy of whatever was copied.  
> **Why:** A tiny rate is not a tiny expected count when opportunities are enormous, and an expected count is a long-run average, not a guarantee.

> [!question] **Problem 4: The impatient collision**  
> A signalling molecule collides at random with a receptor. In any single collision, there is a 1-in-10 chance it arrives in an orientation that *could* bind, and each collision is independent. (a) Using a 10 × 10 grid of equally likely cells (rows = collision 1, columns = collision 2), find the chance that *either* of the first two collisions has a bindable orientation. (b) After 10 failed collisions, a student says "the 11th must be due." What is the chance for the 11th, and why? (c) The student also claims molecules "seek the receptor on purpose." Say what actually decides whether a bindable collision lasts.

> [!check]- Answer & Why  
> **(a)** Collision 1 bindable fills 10 cells and collision 2 bindable fills 10 cells. One cell is shared, so 10 + 10 − 1 = 19 cells, giving **19/100**. Adding 1/10 + 1/10 = 20/100 double-counts the shared cell.  
> **(b)** Still **1/10**. Independent trials have no memory, and restricting the grid to the "failed" rows leaves the same proportion.  
> **(c)** Molecules do not seek anything. They collide at random. A bindable collision lasts if the shapes and charges match, because then many weak contacts form at once. Better fit means more simultaneous contacts and a longer stay, while one clash or bump means less hold and a shorter stay.  
> **Why:** This problem combines "either/or with overlap" (count cells) with the no-memory invariant and the specific-binding picture.

### Novel Transfer Challenge

> [!question] **Does "Strain B" cut the plastic?**  
> A lab studies a long chain polymer made of 50 identical monomers joined by condensation bonds. They claim a soil bacterium, *Strain B*, makes an enzyme that cuts this polymer back into monomers. They set up four tubes, each with the same polymer, buffer, and time at 30 °C:
>
| Tube | Added | Result: free monomers? |
| --- | --- | --- |
| 1 | Strain B extract | Yes |
| 2 | Buffer only (nothing added) | No |
| 3 | Strain B extract, boiled first | No |
| 4 | A known polymer-cutting enzyme | Yes |
>
> Strain B is thought to have arisen from one cell in a culture that went through 10⁹ divisions, with a rate of 1 in 10⁸ per division for the key gene change.
>
> **(a)** What question does each of Tubes 2, 3, and 4 answer? **(b)** Why does boiling remove the activity even though no covalent bonds in the enzyme need to break? **(c)** If Tube 1 completely breaks the polymer, how much water is consumed per polymer chain? **(d)** The team says finding such a strain is miraculous. Is it? And will its descendants carry the change? **(e)** They ran each tube only once. State one reason that limits how firmly they should conclude.

> [!check]- Answer & Why  
> **(a)**
>
> - **Tube 2 (buffer only):** checks whether the polymer breaks down on its own. If it did, Tube 1's result would prove nothing about the extract.
> - **Tube 3 (boiled extract):** checks a rival, that something heat-stable in the extract does the cutting. Because the polymer survives it, the cutting depends on something that heat destroys, consistent with a folded enzyme.
> - **Tube 4 (known enzyme):** a positive control. It shows the polymer can be cut and that the setup can detect monomers, so a "No" elsewhere is meaningful.
>
> **(b)** Heat separates the weak interactions that hold the fold, so the active-site shape and charge are lost. The chain stays intact, but substrate binding fails and the activity is lost.
>
> **(c)** A chain of 50 monomers has 49 bonds. Hydrolysis uses one water per bond, so **49 water molecules** per chain.
>
> **(d)** Expected count = 10⁹ × 10⁻⁸ = 10, so roughly ten such changes are expected, with scatter of about √10 ≈ 3. That is not miraculous. It is a rare rate with huge opportunities. A change is copied before division, so the descendants of the cell where it arose inherit it, but cells that are not its descendants do not.
>
> **(e)** One run per tube gives no replicates, so a random fluke or a handling slip cannot be ruled out. Replicates would check consistency, and the controls already check cause.
>
> **Synthesis:** The match between the results and the prediction means the hypothesis survives, provisionally, and does not mean it is proven. This ties together hydrolysis (Unit 2), fold and heat (Unit 3), copy-then-split inheritance (Unit 4), rate × opportunities (Units 5–6), and controls and replicates (Unit 7).
