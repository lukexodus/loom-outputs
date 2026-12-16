## Chapter 1 Synthesis: Membranes: Self-Assembled Barriers

This chapter builds one story in four steps:

1. Water pushes nonpolar tails together.
2. The tails form a two-dimensional fluid sheet.
3. That sheet's oily core decides what can cross it.
4. Closed sheets create compartments whose differences do work.

Each step depends on the one before, so errors tend to travel down the chain.

### Cross-Unit Mental Model Map

```mermaid
graph TD
  A["Amphiphile: polar head + nonpolar tail"] --> B["Tail in water: ordered cage water, lower water entropy"]
  B --> C["Clustering tails frees cage water: total entropy up, dG negative"]
  A --> D["Head bonds with water: heads stay on water side"]
  C --> E["Spontaneous self-assembly in water"]
  D --> E
  E --> F{"Packing ratio: tail cross-section / head footprint"}
  F -->|"about 0.5, cone"| G["Micelle"]
  F -->|"about 1, cylinder"| H["Bilayer sheet: heads out, dry tail core"]
  H --> I["Open rim exposes tails: entropy cost, sheet bends closed"]
  I --> J["Vesicle: sealed shell, no rim"]
  H --> K["Fluid sheet: fast sideways motion, slow flip-flop"]
  H --> L["Solubility-diffusion: leave water, dissolve in core, cross, re-enter water"]
  L --> M["Cost dG_in sets permeability: gases, then small polar, then large polar, then ions"]
  J --> N["Compartments with own concentration, pH, voltage"]
  M --> O["Barely permeable is not impermeable: slow leak"]
  N --> P["Steady state: transport in = leak + use"]
  O --> P
  P --> Q["New leak route: smaller difference, less stored energy"]
```

**How to read it:** follow any arrow as "because". A new leak route (bottom of the map) matters only because the sheet was sealed (middle) by tails clustering in water (top).

### Side-by-Side Discrimination Table

| Confusable pair | Use **A** when… | Use **B** when… | Common failure mode |
| --- | --- | --- | --- |
| **A:** Hydrophobic effect / **B:** "oil and water repel" | You explain why nonpolar parts cluster *in water* (cage water freed, total entropy up). | Never as a cause. There is no special repulsion. | Predicting that nonpolar groups attract each other in vacuum or in oil. The effect is about water. |
| **A:** Micelle / **B:** Bilayer | Packing ratio ≈ 0.5: a cone-shaped molecule (large head, one thin tail). | Packing ratio ≈ 1: a cylinder-shaped molecule (two tails). | Judging by head charge instead of shape. |
| **A:** Flat bilayer sheet / **B:** Vesicle | You describe the local structure: two leaflets, dry core. | You describe the whole object: a closed shell with no rim. | Forgetting that an open edge exposes tails and costs entropy, so sheets seal. |
| **A:** Lateral diffusion / **B:** Flip-flop | A lipid moves within its own leaflet (fast). | A lipid switches leaflets, its head crossing the dry core (very slow). | Treating the membrane as a rigid wall, or as freely mixing between leaflets. |
| **A:** Permeability (speed) / **B:** ΔG from Q vs K (direction) | You ask *how fast* a solute crosses. | You ask *which way* net movement goes. | Assuming a highly permeable solute must flow inward. Direction comes from concentrations, not permeability. |
| **A:** "Small means permeable" / **B:** "Polarity and charge decide" | Not reliable. | Rank by hydrogen bonds or charge to abandon, plus how oil-like the solute is. | Calling Na⁺ permeable because it is tiny. It must shed its water shell and has an unscreened charge in the core. |
| **A:** Barely permeable / **B:** Impermeable | A tiny permeability still gives a finite crossing time, so gradients need upkeep. | Reserve for cases where crossing time is effectively unlimited. | Assuming a gradient can last forever with no energy input. |
| **A:** Mitochondrion (2 aqueous spaces) / **B:** Chloroplast (3 aqueous spaces) | Intermembrane space + matrix. | Intermembrane space + stroma + thylakoid lumen. | Miscounting spaces, then misidentifying which difference a disruption destroys. |

### Interleaved Practice Set

These problems deliberately mix units, so decide *which idea applies* before you calculate.

> [!question] Problem 1: Shape, Water, and Sealing  
> Molecule X has a charged head and **one** hydrocarbon tail. Molecule Y has a similar head and **two** tails of the same length, and its packing ratio is close to 1.  
> (a) Which one is more likely to form a bilayer, and which a micelle?  
> (b) A bilayer patch from Y has an open edge. Explain, in terms of water, why the patch curls up.  
> (c) Why does no template or energy source need to be supplied for all this?

> [!check]- Answer & Why  
> (a) **Y forms the bilayer**, since a packing ratio near 1 means a cylinder shape. **X is cone-shaped** (large head, thin single tail, ratio about 0.5), so it favors **micelles**.  
> (b) At the open edge, tails touch water. Water forms **ordered cages** around them, which lowers water entropy. Bending the sheet closed hides the tails in a **vesicle with no rim**, so total entropy rises.  
> (c) Clustering tails **frees cage water**, which raises total entropy so that ΔG < 0. The process pays for itself, so it is spontaneous.

> [!question] Problem 2: Speed vs Direction  
> At 37 °C, solute S has a ΔG_in that is **12 kJ/mol higher** than that of solute T. Use the rule of about 6 kJ/mol per tenfold change in permeability.  
> (a) How many times less permeable is S than T?  
> (b) S is much more concentrated outside the vesicle than inside. Does S's low permeability change which way it moves?  
> (c) S is also a *polar* molecule. Name one change to its structure that would raise its permeability, and say why.

> [!check]- Answer & Why  
> (a) 12 ÷ 6 = 2 tenfold steps, so S is about **100 times less permeable**.  
> (b) **No.** Permeability sets *speed*. The *direction* comes from ΔG calculated from Q versus K, so S still tends to move inward, just slowly.  
> (c) Add a **longer hydrocarbon portion**. This makes S more oil-like, so it costs less to dissolve in the core and permeability rises. Removing hydrogen-bonding groups would also help.

> [!question] Problem 3: A Lipid-Soluble Ion Carrier  
> A toxin has an oily outside and a cavity that holds Na⁺. It dissolves in the bilayer core of a mitochondrion's inner membrane and ferries Na⁺ across.  
> (a) Using solubility-diffusion, explain why Na⁺ normally crosses so poorly and why the toxin changes that.  
> (b) Which two spaces does the new leak route connect?  
> (c) Predict the effect on the difference between them and on stored energy, even if the cell's transport machinery keeps running.

> [!check]- Answer & Why  
> (a) Na⁺ must **shed its water shell** and has an **unscreened Coulomb cost** in a core with no polar groups, so ΔG_in is huge and permeability is tiny. The carrier hides the charge inside an oily shell. This **lowers ΔG_in**, and because permeability changes exponentially with ΔG_in, the leak rate jumps.  
> (b) The **intermembrane space and the matrix** (the two spaces on either side of the inner membrane).  
> (c) At steady state, transport in equals leak plus use. With a bigger leak, the machinery must work against more loss, so the **difference shrinks and less energy is stored**, unless transport can speed up enough to compensate.

> [!question] Problem 4: Counting Spaces and Moving Lipids  
> (a) How many distinct aqueous spaces does a chloroplast have, and how many does a mitochondrion have?  
> (b) A mature human red blood cell has a plasma membrane only. Which of these two organelles does it contain?  
> (c) A fluorescent lipid is placed in the **outer leaflet** of a vesicle. After a short time, it has spread all around the outer surface, but almost none is in the inner leaflet. Explain both observations.

> [!check]- Answer & Why  
> (a) **Three** for a chloroplast (intermembrane space, stroma, thylakoid lumen) and **two** for a mitochondrion (intermembrane space, matrix).  
> (b) **Neither.** Mature red blood cells lack mitochondria, and animal cells lack chloroplasts.  
> (c) **Lateral diffusion within a leaflet is fast**, so the lipid spreads around the outer surface. **Flip-flop is slow** because the polar head must cross the dry tail core, which has a high energy barrier. The membrane is a two-dimensional fluid, not a rigid wall.

### Novel Transfer Challenge

> [!question] Detergent Meets a Charged Vesicle  
> A researcher makes vesicles from a double-tailed lipid and fills them with an acidic solution, so the inside has a different pH from the outside. She then adds a single-tailed, cone-shaped detergent in two steps.  
> **Step 1:** a *small* amount of detergent. The pH difference slowly fades.  
> **Step 2:** a *large* amount. The solution turns clear and the pH difference vanishes completely.
>
> (a) Explain Step 1 using packing, leakiness, and what a leak does to a steady difference.  
> (b) Explain Step 2 using the packing ratio.  
> (c) A second detergent has the same head but a tail **four CH₂ units longer**. Predict how its tendency to leave water and join the membrane compares, with a rough number.  
> (d) In one sentence, use the chapter's key question: which two spaces did the disruption connect, and which difference was doing work?

> [!check]- Answer & Why  
> (a) Detergent molecules slip into the bilayer, and their cone shape fits poorly among cylinder-shaped lipids, so **local packing is disturbed** and leaks open up. A barely permeable membrane is still not impermeable, and **a new leak route shrinks the difference** because losses now exceed what the sealed state could hold. The fading is gradual rather than instant because only a few molecules have been added.  
> (b) Enough cone-shaped molecules shift the average packing ratio away from 1 toward about 0.5. The sheet can no longer stay a **closed bilayer** and rearranges into **micelles**. The vesicle's boundary is lost, so inside and outside merge into one space and the pH difference cannot persist. The exact amount needed depends on the detergent.  
> (c) Four extra CH₂ units mean more nonpolar surface, so the entropy gain from clustering is larger: roughly 4 × 3 = **12 kJ/mol more favorable**. The longer-tailed detergent joins the membrane (or forms micelles) more strongly. This is a rough scale, not an exact prediction.  
> (d) It connected the **vesicle interior and exterior**, destroying the **pH difference across the sealed membrane** that was storing energy.
