# Course Blueprint: Biology 01 — Cell Biology, Biochemistry & Metabolism

- **Expertise Level:** `novice`
- **Learning Goal:** Explain membrane transport, enzyme kinetics, and cellular energy pathways (glycolysis, citric acid cycle, oxidative phosphorylation, photosynthesis) as physical-chemical mechanisms and predict the system effect of an inhibitor or perturbation — unaided.
- **Assumed Prerequisites:** Atomic structure and valence electrons (Chemistry 01), Covalent and ionic bonding, Lewis structures, and molecular geometry (Chemistry 01), Electronegativity, bond polarity, and molecular polarity (Chemistry 01), Intermolecular forces: hydrogen bonding, dipole-dipole, ion-dipole, and London dispersion (Chemistry 01), Moles, molar mass, and balanced chemical equations (Chemistry 01), Arithmetic, ratios, percentages, scientific notation, and rearranging a single algebraic equation, Audit-level reading of short code: tracing loops, conditionals, and state updates (not unaided writing)
- **Detected Pre-Training Gaps:** Logarithms, orders of magnitude, SI prefixes, and concentration scales from M to nM, Rates as slopes and saturating (hyperbolic) curves, read without calculus, Thermal motion, activation-energy barriers, and what sets a reaction rate, Entropy as counting arrangements and Gibbs free energy (ΔG = ΔH - TΔS) as the spontaneity ledger, Chemical equilibrium, K versus Q, and ΔG under non-standard (cellular) conditions, Steady state versus equilibrium, flux versus concentration, and bottlenecks in open systems, Acids, bases, pH, pKa, ionization states, and buffering, Reading skeletal structures and functional groups, plus condensation and hydrolysis, Electric charge, voltage as energy per charge, and ion movement across a potential, Oxidation-reduction as electron transfer and reduction potential as electron pressure

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Chemistry | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)
Domain [Biology | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Orders of Magnitude, Logarithms, and Concentration Scales"]
    ch00_it02["ch00.it02: Rates, Slopes, and Saturating Curves (No Calculus)"]
    ch00_it03["ch00.it03: Thermal Motion, Activation Barriers, and Reaction Rate"]
    ch00_it01 --> ch00_it03
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Entropy and Free Energy: The ΔG Ledger"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Equilibrium, K versus Q, and ΔG Under Cell Conditions"]
    ch00_it01 --> ch00_it05
    ch00_it03 --> ch00_it05
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Open Systems: Steady State, Flux, and Bottlenecks"]
    ch00_it02 --> ch00_it06
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Acids, Bases, pH, and pKa"]
    ch00_it01 --> ch00_it07
    ch00_it05 --> ch00_it07
    ch00_it08["ch00.it08: Reading Biochemical Structures: Functional Groups and Skeletal Formulas"]
    ch00_it07 --> ch00_it08
    ch00_it09["ch00.it09: Charge, Voltage, and Moving Ions"]
    ch00_it04 --> ch00_it09
    ch00_it10["ch00.it10: Oxidation-Reduction: Electron Transfer and Reduction Potential"]
    ch00_it05 --> ch00_it10
    ch00_it08 --> ch00_it10
    ch00_it09 --> ch00_it10
    ch01_it01["ch01.it01: Amphiphiles and the Hydrophobic Effect"]
    ch00_it04 --> ch01_it01
    ch00_it08 --> ch01_it01
    ch01_it02["ch01.it02: The Phospholipid Bilayer: A Self-Sealing Fluid Sheet"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Selective Permeability: What Crosses a Bilayer Unaided"]
    ch01_it02 --> ch01_it03
    ch00_it01 --> ch01_it03
    ch01_it04["ch01.it04: Cells as Compartments: Sealed Spaces With Their Own State Variables"]
    ch01_it03 --> ch01_it04
    ch02_it01["ch02.it01: Amino Acids and the Polypeptide Chain"]
    ch00_it07 --> ch02_it01
    ch00_it08 --> ch02_it01
    ch02_it02["ch02.it02: Folding: Sequence to Structure by Free-Energy Minimization"]
    ch02_it01 --> ch02_it02
    ch01_it01 --> ch02_it02
    ch00_it04 --> ch02_it02
    ch02_it03["ch02.it03: Binding Sites and Molecular Recognition: Kd and Occupancy"]
    ch02_it02 --> ch02_it03
    ch00_it02 --> ch02_it03
    ch00_it05 --> ch02_it03
    ch02_it04["ch02.it04: Conformational Switching and Allostery"]
    ch02_it03 --> ch02_it04
    ch00_it05 --> ch02_it04
    ch03_it01["ch03.it01: Random Walks and Diffusion: Net Flux Without a Force"]
    ch00_it02 --> ch03_it01
    ch00_it03 --> ch03_it01
    ch00_it05 --> ch03_it01
    ch03_it02["ch03.it02: Osmosis and Tonicity: Water Across a Selective Membrane"]
    ch03_it01 --> ch03_it02
    ch01_it03 --> ch03_it02
    ch03_it03["ch03.it03: Channels and Carriers: Facilitated Diffusion"]
    ch02_it04 --> ch03_it03
    ch03_it01 --> ch03_it03
    ch01_it03 --> ch03_it03
    ch03_it04["ch03.it04: Transport Kinetics: Linear Diffusion, Saturable Carriers, and Competition"]
    ch03_it03 --> ch03_it04
    ch02_it03 --> ch03_it04
    ch00_it02 --> ch03_it04
    ch04_it01["ch04.it01: How Enzymes Catalyze: Transition-State Stabilization"]
    ch00_it03 --> ch04_it01
    ch00_it05 --> ch04_it01
    ch00_it07 --> ch04_it01
    ch02_it03 --> ch04_it01
    ch04_it02["ch04.it02: The Michaelis–Menten State Machine: E + S ⇌ ES → E + P"]
    ch04_it01 --> ch04_it02
    ch02_it03 --> ch04_it02
    ch00_it02 --> ch04_it02
    ch00_it06 --> ch04_it02
    ch04_it03["ch04.it03: Reading Kinetic Parameters: Vmax, Km, kcat, and Specificity"]
    ch04_it02 --> ch04_it03
    ch00_it01 --> ch04_it03
    ch04_it04["ch04.it04: Competitive Inhibition: Blocking the Active Site"]
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Noncompetitive, Uncompetitive, and Irreversible Inhibition"]
    ch04_it04 --> ch04_it05
    ch02_it04 --> ch04_it05
    ch04_it06["ch04.it06: Regulating Activity: Allostery, Feedback Inhibition, and Environment"]
    ch04_it05 --> ch04_it06
    ch02_it04 --> ch04_it06
    ch00_it06 --> ch04_it06
    ch00_it07 --> ch04_it06
    ch05_it01["ch05.it01: ATP: A Reservoir Held Far From Equilibrium"]
    ch00_it05 --> ch05_it01
    ch00_it06 --> ch05_it01
    ch00_it08 --> ch05_it01
    ch04_it01 --> ch05_it01
    ch05_it02["ch05.it02: Energy Coupling: Shared Intermediates and Summed ΔG"]
    ch05_it01 --> ch05_it02
    ch04_it01 --> ch05_it02
    ch00_it08 --> ch05_it02
    ch05_it03["ch05.it03: Electrochemical Gradients: Concentration Plus Voltage"]
    ch00_it05 --> ch05_it03
    ch00_it09 --> ch05_it03
    ch03_it03 --> ch05_it03
    ch05_it04["ch05.it04: Primary Active Transport: The Na+/K+-ATPase Cycle"]
    ch05_it02 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch03_it03 --> ch05_it04
    ch05_it05["ch05.it05: Pump–Leak Steady State and Membrane Potential"]
    ch05_it04 --> ch05_it05
    ch00_it06 --> ch05_it05
    ch03_it02 --> ch05_it05
    ch05_it06["ch05.it06: Secondary Active Transport and the Proton-Motive Force"]
    ch05_it03 --> ch05_it06
    ch05_it04 --> ch05_it06
    ch00_it07 --> ch05_it06
    ch06_it01["ch06.it01: Pathways and Electron Carriers: NAD+/NADH and FAD/FADH2"]
    ch00_it08 --> ch06_it01
    ch00_it10 --> ch06_it01
    ch04_it01 --> ch06_it01
    ch05_it02 --> ch06_it01
    ch06_it02["ch06.it02: Glycolysis I: The Investment Phase"]
    ch06_it01 --> ch06_it02
    ch05_it02 --> ch06_it02
    ch03_it03 --> ch06_it02
    ch06_it03["ch06.it03: Glycolysis II: The Payoff Phase and Substrate-Level Phosphorylation"]
    ch06_it02 --> ch06_it03
    ch05_it01 --> ch06_it03
    ch06_it04["ch06.it04: Keeping Glycolysis Running: NAD+ Regeneration and Fermentation"]
    ch06_it03 --> ch06_it04
    ch00_it05 --> ch06_it04
    ch06_it05["ch06.it05: Controlling Flux and Predicting Perturbations in a Pathway"]
    ch06_it04 --> ch06_it05
    ch04_it06 --> ch06_it05
    ch07_it01["ch07.it01: Pyruvate to Acetyl-CoA: Entering the Mitochondrion"]
    ch06_it03 --> ch07_it01
    ch05_it06 --> ch07_it01
    ch01_it04 --> ch07_it01
    ch07_it02["ch07.it02: The Citric Acid Cycle: A Regenerating Carbon-Oxidation Machine"]
    ch07_it01 --> ch07_it02
    ch06_it01 --> ch07_it02
    ch00_it10 --> ch07_it02
    ch07_it03["ch07.it03: Regulating the Cycle and Linking It to the Rest of Metabolism"]
    ch07_it02 --> ch07_it03
    ch06_it05 --> ch07_it03
    ch04_it04 --> ch07_it03
    ch07_it04["ch07.it04: The Electron Transport Chain: A Redox Ladder in the Inner Membrane"]
    ch07_it02 --> ch07_it04
    ch00_it10 --> ch07_it04
    ch05_it03 --> ch07_it04
    ch01_it04 --> ch07_it04
    ch07_it05["ch07.it05: Proton-Motive Force and ATP Synthase: Chemiosmotic Coupling"]
    ch07_it04 --> ch07_it05
    ch05_it06 --> ch07_it05
    ch05_it01 --> ch07_it05
    ch07_it06["ch07.it06: Predicting Inhibitors and Uncouplers: Respiratory Control"]
    ch07_it05 --> ch07_it06
    ch06_it05 --> ch07_it06
    ch04_it05 --> ch07_it06
    ch07_it07["ch07.it07: Energy Accounting: ATP per Glucose and Where Estimates Come From"]
    ch07_it05 --> ch07_it07
    ch06_it03 --> ch07_it07
    ch07_it02 --> ch07_it07
    ch08_it01["ch08.it01: Photosynthesis as Reversed Redox: Energy Overview and Light Capture"]
    ch07_it04 --> ch08_it01
    ch00_it10 --> ch08_it01
    ch01_it04 --> ch08_it01
    ch08_it02["ch08.it02: The Light Reactions: Photosystems and the Z-Scheme"]
    ch08_it01 --> ch08_it02
    ch07_it04 --> ch08_it02
    ch08_it03["ch08.it03: Thylakoid Proton Gradient and Photophosphorylation"]
    ch08_it02 --> ch08_it03
    ch07_it05 --> ch08_it03
    ch05_it06 --> ch08_it03
    ch08_it04["ch08.it04: The Calvin–Benson Cycle: Fixing, Reducing, Regenerating"]
    ch08_it03 --> ch08_it04
    ch05_it02 --> ch08_it04
    ch08_it05["ch08.it05: Rubisco's Weak Spot: Photorespiration and Environmental Perturbations"]
    ch08_it04 --> ch08_it05
    ch04_it04 --> ch08_it05
    ch08_it06["ch08.it06: Shared Pools and Supply–Demand Coupling Across Pathways"]
    ch08_it05 --> ch08_it06
    ch07_it06 --> ch08_it06
    ch06_it05 --> ch08_it06
    ch08_it07["ch08.it07: Capstone: A Unified Perturbation-Prediction Method, Applied Unaided"]
    ch08_it06 --> ch08_it07
    ch07_it06 --> ch08_it07
    ch05_it05 --> ch08_it07
    ch04_it05 --> ch08_it07
```

## Chapter 0: Pre-training: The Quantitative and Physical-Chemical Toolkit *(Pre-Training)*

Ten tools that every later mechanism consumes, each built from a concrete worked instance before any biology appears.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Orders of Magnitude, Logarithms, and Concentration Scales | `mixed` | Logarithm as the exponent answering how many tens (or halvings, as in binary search) separate two numbers; ln and log10 differ only by base, Equal steps on a log scale mean equal ratios (10x per unit), including semi-log axes, SI prefixes and concentration scales from M down to nM | Arithmetic, ratios, percentages, scientific notation, and rearranging a single algebraic equation | Equal distances on a log axis mean equal differences (they mean equal ratios); log(a + b) equals log a + log b (only products turn into sums) |
| `ch00.it02` | Rates, Slopes, and Saturating Curves (No Calculus) | `mixed` | Rate as change per unit time, read as rise over run from a table or graph, Proportional versus linear versus saturating response curves, Half-maximal point and plateau of y = ymax·x/(K + x), evaluated by plugging in numbers | Arithmetic, ratios, percentages, scientific notation, and rearranging a single algebraic equation | A plateau means the process has stopped (the response has hit capacity while input continues); Doubling the input doubles the output at every level (true only in the near-linear region) |
| `ch00.it03` | Thermal Motion, Activation Barriers, and Reaction Rate | `conceptual` | Temperature as average molecular kinetic energy with a spread: a few molecules carry far more than average, Activation energy as a barrier height on an energy-versus-progress diagram, separate from the net energy change, Rate depends exponentially on barrier height and linearly on collision frequency (concentration) | ch00.it01, ch00.it02, Covalent and ionic bonding, Lewis structures, and molecular geometry (Chemistry 01) | Downhill (energy-releasing) reactions are fast (barrier height, not net energy change, sets speed); Warming speeds reactions only because molecules move faster on average (the high-energy tail that clears the barrier grows most) |
| `ch00.it04` | Entropy and Free Energy: The ΔG Ledger | `conceptual` | Entropy as the count of ways to arrange matter and energy (microstates), shown by counting coin-flip or bit-string outcomes, Enthalpy as net bond-energy change, combined as ΔG = ΔH - TΔS in one spontaneity ledger that includes the surroundings, The sign of ΔG sets direction, never speed | ch00.it03, Covalent and ionic bonding, Lewis structures, and molecular geometry (Chemistry 01) | Entropy means messiness (it counts accessible arrangements of matter and energy, surroundings included); Spontaneous means fast (negative ΔG permits a reaction; the barrier decides whether it happens in useful time) |
| `ch00.it05` | Equilibrium, K versus Q, and ΔG Under Cell Conditions | `mixed` | Dynamic equilibrium as equal forward and reverse rates, with K as the ratio of rate constants, Reaction quotient Q compared with K predicts the direction of net change, ΔG = ΔG°' + RT ln Q as a plug-in rule, where ΔG°' is the biochemical standard state (1 M, pH 7), not the cell | ch00.it01, ch00.it03, ch00.it04, Moles, molar mass, and balanced chemical equations (Chemistry 01) | At equilibrium nothing happens or concentrations are equal (both directions continue and K fixes the ratio); A positive ΔG°' means the reaction can never go forward (a low Q can make the actual ΔG negative) |
| `ch00.it06` | Open Systems: Steady State, Flux, and Bottlenecks | `conceptual` | Steady state as constant level with inflow equal to outflow (a leaky bucket), distinct from equilibrium, Flux (amount per time) versus concentration (amount per volume), Bottleneck: in a one-way chain the slowest stage sets throughput and the stage before it piles up | ch00.it02, ch00.it05 | A constant concentration means equilibrium (steady state is actively maintained and far from equilibrium); Speeding up any stage speeds up the whole chain (only the bottleneck matters) |
| `ch00.it07` | Acids, Bases, pH, and pKa | `mixed` | Acid as proton donor and base as proton acceptor; water self-ionization sets neutral at [H+] = 10^-7 M (25 °C), pH = -log10[H+], so each unit is a tenfold change, pKa as the pH at half protonation; charge state flips around it (Henderson–Hasselbalch as a plug-in), Buffering: resistance to pH change within about one unit of a pKa | ch00.it01, ch00.it05, Electronegativity, bond polarity, and molecular polarity (Chemistry 01) | pH 6 is only slightly more acidic than pH 7 (it has ten times the H+); A weak acid is mostly undissociated at every pH (it is half dissociated at its pKa and mostly dissociated above it) |
| `ch00.it08` | Reading Biochemical Structures: Functional Groups and Skeletal Formulas | `mixed` | Skeletal (line-angle) formulas: each vertex is a carbon with implied hydrogens, Functional groups as the reactive vocabulary: hydroxyl, carbonyl, carboxyl, amino, phosphate, thioester, with polarity and charge at pH 7, Condensation (join, remove water) and hydrolysis (split, add water) as the two generic reactions for building and breaking polymers | Covalent and ionic bonding, Lewis structures, and molecular geometry (Chemistry 01), Electronegativity, bond polarity, and molecular polarity (Chemistry 01), ch00.it07 | An unlabeled vertex in a skeletal formula is empty (it is carbon with enough hydrogens to make four bonds); Condensation and hydrolysis are equally easy in water (hydrolysis is favored in water and condensation needs coupling) |
| `ch00.it09` | Charge, Voltage, and Moving Ions | `conceptual` | Coulomb's law: like charges repel and opposites attract; ions are charged atoms or molecules, Voltage as energy per unit charge, so moving charge q across ΔV costs qΔV, Molar form ΔG = zFΔψ (F is about 96.5 kJ per volt per mole of charge) for ions crossing a voltage | Atomic structure and valence electrons (Chemistry 01), ch00.it04 | Voltage is something that flows (it is a difference in energy per charge; current is the flow); 0.1 V is negligible (across a 5 nm membrane it is a field near 2×10^7 V/m, worth about 10 kJ/mol per unit charge) |
| `ch00.it10` | Oxidation-Reduction: Electron Transfer and Reduction Potential | `mixed` | Oxidation and reduction as paired electron-transfer half-reactions, with oxidation-state bookkeeping by electronegativity (C-H is more reduced than C-O), Reduction potential E°' as electron pressure: electrons flow toward the more positive E°', ΔG°' = -nFΔE°' converts a voltage gap into free energy per electron pair | ch00.it05, ch00.it08, ch00.it09, Atomic structure and valence electrons (Chemistry 01), Electronegativity, bond polarity, and molecular polarity (Chemistry 01) | Oxidation always involves oxygen (it is loss of electrons; oxygen is just a common electron taker); Electrons flow toward more negative potentials (they flow toward the more positive E°', where they are held more tightly) |

## Chapter 1: Membranes: Self-Assembled Barriers

Hydrophobic-effect thermodynamics makes amphiphiles assemble into sealed bilayers, and the chemistry of the bilayer decides what crosses unaided.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Amphiphiles and the Hydrophobic Effect | `conceptual` | Amphiphile: a molecule with a polar or charged head and a nonpolar hydrocarbon tail, Hydrophobic effect: nonpolar surfaces force nearby water into ordered cages, so clustering them frees water and raises total entropy, Self-assembly as free-energy minimization: micelles, droplets, and bilayers form spontaneously | ch00.it04, ch00.it08, Electronegativity, bond polarity, and molecular polarity (Chemistry 01), Intermolecular forces: hydrogen bonding, dipole-dipole, ion-dipole, and London dispersion (Chemistry 01) | Oil and water repel each other (water's hydrogen-bond network and entropy drive the separation; no special repulsion exists); Self-assembly needs a template or energy input (it is spontaneous, driven by the entropy gain of released water) |
| `ch01.it02` | The Phospholipid Bilayer: A Self-Sealing Fluid Sheet | `conceptual` | Packing geometry: two-tailed phospholipids favor flat bilayers over micelles, Self-sealing: an open edge exposes tails to water, so sheets curve closed into vesicles, Fluidity: lipids diffuse sideways quickly but flip between leaflets rarely; tail saturation, chain length, and temperature tune it | ch01.it01 | The membrane is a rigid wall with holes (it is a two-dimensional fluid whose lipids move sideways); Lipids swap leaflets as easily as they move sideways (flip-flop is rare without enzymes) |
| `ch01.it03` | Selective Permeability: What Crosses a Bilayer Unaided | `conceptual` | Solubility-diffusion picture: a solute leaves water, dissolves in the hydrocarbon core, crosses it, and re-enters water, Permeability ranking by polarity, charge, and size: nonpolar gases, then small uncharged polar molecules, then large polar molecules, then ions, Permeabilities span many orders of magnitude, so barely permeable is not impermeable | ch01.it02, ch00.it01, Intermolecular forces: hydrogen bonding, dipole-dipole, ion-dipole, and London dispersion (Chemistry 01) | Smaller always means more permeable (small ions are blocked because they must shed their water shell); A bilayer is a sieve with fixed-size pores (it is a continuous oily barrier that solutes must dissolve into) |
| `ch01.it04` | Cells as Compartments: Sealed Spaces With Their Own State Variables | `mixed` | Compartment as a sealed volume whose concentrations, pH, and voltage can differ from its neighbors, Prokaryote versus eukaryote layout: plasma membrane, cytosol, and membrane-bound organelles, Mitochondrion and chloroplast topology: matrix, intermembrane space, stroma, thylakoid lumen, and the endosymbiotic reason for two membranes | ch01.it03 | Organelles are labeled parts to memorize (they are membrane-bounded chemical environments whose differences transport maintains); Only eukaryotes use membranes for energy conversion (bacteria run the same electron-transport chemistry in their plasma membrane) |

## Chapter 2: Proteins: Machines Built From Sequence

A linear chemical sequence folds under free-energy minimization into a flexible machine whose binding sites and conformational states do the work.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Amino Acids and the Polypeptide Chain | `mixed` | Amino acid as a shared backbone plus a variable side chain (R group), Side chains sorted into four chemical behaviors: nonpolar, polar uncharged, positive, and negative (classify rather than memorize 20 structures), Peptide bond formed by condensation and split by hydrolysis; the chain has direction (N to C) and the sequence is a string over a 20-letter alphabet | ch00.it07, ch00.it08, Electronegativity, bond polarity, and molecular polarity (Chemistry 01) | Learning proteins means memorizing 20 structures (four chemical classes plus derivation cover most reasoning); Peptide bonds form spontaneously when amino acids meet in water (condensation is uphill in water and needs coupling; hydrolysis is favored but slow) |
| `ch02.it02` | Folding: Sequence to Structure by Free-Energy Minimization | `conceptual` | Hydrophobic collapse: nonpolar side chains cluster inward while polar and charged ones face water, Secondary structure (α-helix, β-sheet) as repeating backbone hydrogen-bond patterns packed into a tertiary fold, Native state as a marginally stable ensemble (tens of kJ/mol), so heat or extreme pH unfolds it without breaking covalent bonds | ch02.it01, ch01.it01, ch00.it04 | Heat breaks the peptide backbone when proteins denature (it disrupts weak non-covalent interactions and the sequence stays intact); A template or chaperone dictates the fold (the sequence encodes it; chaperones mainly prevent aggregation) |
| `ch02.it03` | Binding Sites and Molecular Recognition: Kd and Occupancy | `mixed` | Binding-site complementarity of shape, charge, hydrogen-bond pattern, and hydrophobic contact, where many weak contacts sum to specific binding, Reversible binding P + L ⇌ PL with dissociation constant Kd, the ligand concentration giving half occupancy (smaller Kd means tighter binding), Occupancy curve: fraction bound = [L]/([L] + Kd), the same hyperbola as ch00.it02 | ch02.it02, ch00.it02, ch00.it05 | Binding is permanent once a ligand locks in (it is a rapid on-off equilibrium with Kd = koff/kon); A larger Kd means tighter binding (it means weaker binding) |
| `ch02.it04` | Conformational Switching and Allostery | `conceptual` | Protein as a state machine: a few conformations in rapid exchange, each with its own binding properties and population, Ligand binding shifts the population toward the state it binds best (conformational selection and induced fit), Allostery: binding at one site shifts state populations and so activity at a distant site; cooperativity makes the response sigmoidal | ch02.it03, ch00.it05 | A protein has one fixed shape that a ligand fits like a rigid lock (it samples several states and the ligand stabilizes one); Allosteric regulators bind the active site (they bind elsewhere and change conformational populations) |

## Chapter 3: Passive Transport: Diffusion, Osmosis, and Facilitated Movement

Random thermal motion plus a gradient yields net flux with no pushing, and transport proteins only open the door and set the rate.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Random Walks and Diffusion: Net Flux Without a Force | `mixed` | Diffusion as the net result of unbiased random thermal steps (a random walk), Fick's first law as a plug-in rule: flux is proportional to the concentration gradient, read as a slope, Diffusion time grows with the square of distance (t scales as L²/D) | ch00.it02, ch00.it03, ch00.it05, Audit-level reading of short code: tracing loops, conditionals, and state updates (not unaided writing) | Molecules move downhill because something pulls them or wants equal concentrations (each step is unbiased; net flux is statistics); At equilibrium particles stop moving (motion continues; only net flux is zero) |
| `ch03.it02` | Osmosis and Tonicity: Water Across a Selective Membrane | `conceptual` | Osmosis as net water diffusion toward the side with more dissolved particles (lower water availability), Osmolarity counts particles, so a dissociating salt counts once per ion, Tonicity depends only on solutes the membrane cannot cross: isotonic, hypotonic, and hypertonic predict swelling or shrinking | ch03.it01, ch01.it03 | Osmosis needs energy or a pump (it is passive, driven by water's own gradient); Tonicity is just total solute concentration (only impermeant solutes set it; permeant ones equilibrate) |
| `ch03.it03` | Channels and Carriers: Facilitated Diffusion | `conceptual` | Channel as a gated pore with a selectivity filter (size plus charge and dehydration matching, as in K+ channels), Carrier (uniporter) as an alternating-access state machine: binding site open to one side, then the other, Both only lower the barrier; direction follows the gradient and never runs uphill without coupling | ch02.it04, ch03.it01, ch01.it03 | Channels pump ions (they only provide a pathway; flux follows the gradient); A facilitated-diffusion transporter can build a gradient (it can only speed equilibration; building one requires energy coupling) |
| `ch03.it04` | Transport Kinetics: Linear Diffusion, Saturable Carriers, and Competition | `mixed` | Simple diffusion and channel flux rise linearly with the concentration difference, while carrier-mediated flux saturates at Jmax when every carrier is busy, Half-saturation constant Kt as the carrier's analog of Kd, read from a flux-versus-concentration curve, Competition: a similar molecule using the same binding site raises apparent Kt without changing Jmax | ch03.it03, ch02.it03, ch00.it02 | Raising concentration always raises transport proportionally (saturable carriers plateau when all are busy); Saturation means the gradient has been used up (the carriers are at capacity while the gradient remains) |

## Chapter 4: Enzymes: Catalysis, Kinetics, and Inhibition

An enzyme is a binding-site state machine that lowers a barrier without moving equilibrium, and its rate law and inhibitor patterns follow from which states exist.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | How Enzymes Catalyze: Transition-State Stabilization | `conceptual` | A catalyst lowers activation energy by stabilizing the transition state, leaving ΔG and K unchanged and speeding forward and reverse equally, Active-site mechanisms: proximity and orientation, strain, and acid-base or covalent catalysis using side-chain chemistry, Specificity from binding-site complementarity, extended by cofactors and coenzymes (metal ions, NAD+, vitamin-derived groups) | ch00.it03, ch00.it05, ch00.it07, ch02.it03 | Enzymes make unfavorable reactions go (they change only speed, never K); Enzymes supply energy or are used up (they are regenerated unchanged each cycle) |
| `ch04.it02` | The Michaelis–Menten State Machine: E + S ⇌ ES → E + P | `mixed` | Three-state cycle: free enzyme E, enzyme-substrate complex ES, and product release regenerating E, Steady-state ES: formation rate equals breakdown rate, so the ES level stays constant while substrate is plentiful, Rate law v = Vmax[S]/(Km + [S]): linear when [S] is much less than Km, half-maximal at [S] = Km, plateau when all enzyme is in ES | ch04.it01, ch02.it03, ch00.it02, ch00.it06, Audit-level reading of short code: tracing loops, conditionals, and state updates (not unaided writing) | The plateau means substrate is exhausted (the enzyme is saturated while substrate remains); Km is simply the binding Kd (it equals Kd only when catalysis is much slower than unbinding) |
| `ch04.it03` | Reading Kinetic Parameters: Vmax, Km, kcat, and Specificity | `procedural` | Vmax = kcat × [E]total, so kcat is per-enzyme turnover and Vmax scales with enzyme amount, Km as the substrate level for half-maximal rate, a rough inverse measure of apparent affinity, Specificity constant kcat/Km compares substrates and has a diffusion ceiling near 10^8 to 10^9 per molar per second | ch04.it02, ch00.it01 | A lower Km always means a faster enzyme (Km marks half-saturation; top speed is kcat); Doubling substrate always doubles rate (only when [S] is much less than Km) |
| `ch04.it04` | Competitive Inhibition: Blocking the Active Site | `conceptual` | Inhibitor I binds free enzyme at the active site (EI state), competing with substrate, Raising [S] outcompetes I, so Vmax is unchanged while apparent Km rises by the factor (1 + [I]/Ki), Ki as the inhibitor's dissociation constant; the effect depends on [I]/Ki and fades at high [S] | ch04.it03 | A competitive inhibitor lowers Vmax (it raises apparent Km; Vmax returns at high [S]); Inhibitor binding is permanent (competitive inhibition is reversible and concentration-dependent) |
| `ch04.it05` | Noncompetitive, Uncompetitive, and Irreversible Inhibition | `mixed` | Noncompetitive inhibitors bind a different site on E and ES, removing active enzyme: Vmax falls and Km stays (pure case), Uncompetitive inhibitors bind only ES, so Vmax and apparent Km both fall and more substrate deepens inhibition, Irreversible inhibitors (covalent or suicide) permanently remove enzyme, acting like less [E]total, with effects that grow with time | ch04.it04, ch02.it04 | More substrate always overcomes an inhibitor (true only for competitive inhibition); Irreversible inhibitors are just very tight reversible ones (covalent bonds make the loss permanent and time-dependent, not rescued by substrate or dilution) |
| `ch04.it06` | Regulating Activity: Allostery, Feedback Inhibition, and Environment | `conceptual` | Allosteric enzymes give sigmoidal v versus [S], shifted by activators and inhibitors that change T and R state populations, Feedback inhibition: an end product inhibits an early committed step, matching supply to demand through negative feedback, pH and temperature as global modulators: bell-shaped pH curves from catalytic-group ionization, and activity rising then collapsing with temperature as denaturation removes enzyme | ch04.it05, ch02.it04, ch00.it06, ch00.it07 | Feedback inhibition shuts a pathway off completely (it throttles flux in a graded way to match demand); Higher temperature always means a faster enzyme (rate rises until denaturation removes active enzyme) |

## Chapter 5: Free-Energy Coupling: ATP, Gradients, and Driven Transport

Cells run uphill processes by coupling them to a far-from-equilibrium ATP pool or ion gradient through machines with defined state cycles.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | ATP: A Reservoir Held Far From Equilibrium | `conceptual` | ATP hydrolysis is strongly favorable in cells because [ADP][Pi]/[ATP] is held about 10^9-fold below its equilibrium value, not because one P-O bond is special, ΔG°' (about -30 kJ/mol) versus actual cell ΔG (about -50 to -60 kJ/mol), computed with ΔG = ΔG°' + RT ln Q, ATP is thermodynamically unstable but kinetically stable, and its pool turns over in seconds to minutes, so it is a flux currency, not a store | ch00.it05, ch00.it06, ch00.it08, ch04.it01 | Energy is stored in the high-energy phosphate bond and released when it breaks (breaking bonds costs energy; the favorability comes from product stabilization and the maintained disequilibrium); ATP is a long-term energy store (it turns over in minutes; fat and glycogen store energy) |
| `ch05.it02` | Energy Coupling: Shared Intermediates and Summed ΔG | `mixed` | Coupled reactions add: an uphill step (positive ΔG) proceeds when paired with ATP hydrolysis so the summed ΔG is negative, Mechanism: coupling needs a shared intermediate (phosphoryl transfer to substrate or enzyme), not a free-floating release of energy, Stoichiometry and ceiling: n ATP can drive a reaction only up to about n × |ΔG of ATP|, shown with glucose + ATP → glucose-6-phosphate | ch05.it01, ch04.it01, ch00.it08 | Hydrolyzing ATP near an uphill reaction drives it automatically (without a shared intermediate the free energy dissipates as heat); Coupling transfers energy as a discrete packet (only the summed ΔG of the overall process matters) |
| `ch05.it03` | Electrochemical Gradients: Concentration Plus Voltage | `mixed` | Electrochemical potential has a chemical term (RT ln of the concentration ratio) and an electrical term (zFΔψ), Nernst equilibrium potential: the voltage at which the two terms cancel and net flux of that ion is zero (about 60 mV per tenfold ratio for a monovalent ion at body temperature), Driving force on an ion is the membrane voltage minus its Nernst potential; the sign gives the direction | ch00.it05, ch00.it09, ch03.it03 | An open channel moves ions until concentrations are equal (it moves them until chemical and electrical terms balance, leaving unequal concentrations); At the Nernst potential ions stop crossing (individual ions still cross; only net flux is zero) |
| `ch05.it04` | Primary Active Transport: The Na+/K+-ATPase Cycle | `conceptual` | P-type pump as an alternating-access cycle: phosphorylation by ATP switches site orientation and affinity (E1 binds Na+ inside; E2-P releases Na+ outside and binds K+), Stoichiometry of 3 Na+ out, 2 K+ in, 1 ATP per cycle, making the pump electrogenic, Thermodynamic ceiling and reversibility: the pump stalls when the gradients' ΔG equals ATP's ΔG, and can run backward if the gradient is large enough | ch05.it02, ch05.it03, ch03.it03 | Pumps defy thermodynamics by moving ions uphill for free (a larger downhill ATP hydrolysis pays, so the summed ΔG is negative); ATP hydrolysis just heats the pump (its energy is captured as a phosphorylated intermediate that changes affinity and orientation) |
| `ch05.it05` | Pump–Leak Steady State and Membrane Potential | `conceptual` | Steady state versus equilibrium for a cell: leaks down gradients balanced by pump work, Membrane voltage as a permeability-weighted compromise among Nernst potentials (the most permeable ion dominates; resting K+ permeability pulls toward E_K), Perturbations: pump block runs gradients down slowly, depolarizes the cell, and lets it swell; opening a Na+ channel moves voltage toward E_Na | ch05.it04, ch00.it06, ch03.it02 | The resting potential is the equilibrium potential of one ion (it is a steady state with continuing fluxes balanced by the pump); Blocking the pump instantly collapses the voltage (large gradients run down over minutes or longer through leaks) |
| `ch05.it06` | Secondary Active Transport and the Proton-Motive Force | `conceptual` | Cotransporters (symport and antiport) use the downhill flow of one ion to drive another solute uphill, as in Na+-glucose SGLT, Energy accounting: the summed ΔG of the downhill ion and uphill solute must be negative, which caps the achievable concentration ratio and grows exponentially with coupling stoichiometry, Proton-motive force Δp combines a voltage term and a pH term (about 60 mV per pH unit at 25 °C) into one currency that can power ATP synthase, flagella, and transporters | ch05.it03, ch05.it04, ch00.it07 | Secondary active transport uses no energy (it spends the stored gradient that a primary pump built with ATP); Δp is only a voltage or only a pH difference (it is the sum of both free-energy terms) |

## Chapter 6: Glycolysis and Fermentation: A Pathway as a Causal State Machine

Glucose breakdown is a chain of enzyme-catalyzed state changes that invests ATP, harvests ATP and electrons, and is throttled by feedback, so perturbations propagate predictably up and down the chain.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Pathways and Electron Carriers: NAD+/NADH and FAD/FADH2 | `mixed` | A pathway is a chain in which most steps sit near equilibrium (reversible) and a few strongly downhill steps fix direction and serve as control points, NAD+/NADH and FAD/FADH2 as reusable electron shuttles (hydride or electron-pair transfer) whose oxidized-to-reduced ratio is a measurable state variable, Carbon oxidation bookkeeping: tracking C-H versus C-O shows where electrons leave a fuel | ch00.it08, ch00.it10, ch04.it01, ch05.it02 | NADH is a fuel that gets burned (it is a reusable shuttle, and dehydrogenase steps stall if NAD+ is not regenerated); Every pathway step is irreversible (most are near equilibrium; a few far-from-equilibrium steps set direction) |
| `ch06.it02` | Glycolysis I: The Investment Phase | `mixed` | Hexokinase phosphorylation traps glucose inside (charged phosphate sugars cannot leak out) and keeps the inward GLUT gradient favorable, Phosphofructokinase-1 as the committed, strongly downhill, regulated step (second ATP investment), Aldolase splits the six-carbon bisphosphate into two three-carbon phosphates, and triose phosphate isomerase interconverts them so both continue | ch06.it01, ch05.it02, ch03.it03 | Glucose uptake is ATP-driven transport (GLUT is passive; hexokinase phosphorylation keeps free intracellular glucose low); Early ATP spending is wasted (the phosphates trap intermediates and set up the energy-capturing steps) |
| `ch06.it03` | Glycolysis II: The Payoff Phase and Substrate-Level Phosphorylation | `mixed` | The GAPDH step: aldehyde oxidation coupled to NAD+ reduction and to phosphate capture in an acyl-phosphate intermediate, Substrate-level phosphorylation: transfer of phosphate from 1,3-bisphosphoglycerate and phosphoenolpyruvate to ADP, Net ledger per glucose: 2 ATP spent, 4 made (net 2), 2 NADH, and 2 pyruvate | ch06.it02, ch05.it01 | Glycolysis needs oxygen (it runs anaerobically; oxygen matters downstream for regenerating NAD+); Glycolysis yields four ATP per glucose (it spends two and makes four, netting two) |
| `ch06.it04` | Keeping Glycolysis Running: NAD+ Regeneration and Fermentation | `conceptual` | NAD+ is the limiting carrier: without regeneration the GAPDH step stalls and glycolysis stops once the NAD+ pool is reduced, Fermentation (lactate, ethanol) regenerates NAD+ by dumping electrons onto pyruvate or acetaldehyde, making no extra ATP, Aerobic alternative: hand NADH electrons to the respiratory chain so pyruvate can be oxidized further | ch06.it03, ch00.it05 | Fermentation itself produces ATP (all net ATP comes from glycolysis; fermentation only regenerates NAD+); Lactate is a useless dead-end waste (it is a redox-balancing product that can be reoxidized to pyruvate and used as fuel) |
| `ch06.it05` | Controlling Flux and Predicting Perturbations in a Pathway | `mixed` | Allosteric control of PFK-1 by energy state (inhibited by ATP and citrate; activated by AMP, ADP, and fructose-2,6-bisphosphate) matches flux to demand, Crossover rule: block step k and the metabolites before it accumulate, those after it fall, and flux drops to the new bottleneck, Control is shared among steps and by ATP demand, not owned by one rate-limiting enzyme | ch06.it04, ch04.it06 | One rate-limiting enzyme controls a pathway (control is shared and depends on distance from equilibrium and on demand); Inhibiting an enzyme depletes every metabolite (upstream substrates pile up while downstream products fall) |

## Chapter 7: Citric Acid Cycle and Oxidative Phosphorylation

Fuel carbons are fully oxidized to CO2 in a regenerating cycle that loads electron carriers, and those electrons fall down a membrane redox ladder whose proton pumping drives ATP synthase.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Pyruvate to Acetyl-CoA: Entering the Mitochondrion | `mixed` | Pyruvate crosses the inner membrane on a proton-coupled carrier (secondary active transport), Pyruvate dehydrogenase complex: oxidative decarboxylation releases CO2, makes NADH, and attaches the acetyl group to coenzyme A, committing carbon irreversibly, Coenzyme A as an activated-group carrier whose thioester bond carries high group-transfer potential | ch06.it03, ch05.it06, ch01.it04 | Pyruvate simply diffuses into the matrix (a charged molecule needs a dedicated carrier); Acetyl-CoA can be converted back to pyruvate in animals (the PDH step is irreversible, so animals cannot make net glucose from acetyl-CoA) |
| `ch07.it02` | The Citric Acid Cycle: A Regenerating Carbon-Oxidation Machine | `mixed` | Cycle logic: acetyl-CoA (2 C) joins oxaloacetate (4 C) to form citrate (6 C), two decarboxylations release 2 CO2, and oxaloacetate regenerates, Per turn: 3 NADH, 1 FADH2 (from succinate dehydrogenase), 1 GTP or ATP by substrate-level phosphorylation, and 2 CO2, Oxidation bookkeeping: the cycle's real output is electrons on carriers, so its throughput depends on NAD+ and FAD being regenerated | ch07.it01, ch06.it01, ch00.it10 | The cycle uses oxygen directly (no step consumes O2; oxygen matters because the chain regenerates NAD+ and FAD); The cycle makes most of the ATP directly (it makes about one ATP-equivalent per turn; most energy leaves as NADH and FADH2) |
| `ch07.it03` | Regulating the Cycle and Linking It to the Rest of Metabolism | `conceptual` | Energy-state feedback: NADH and ATP inhibit key dehydrogenases (PDH, isocitrate dehydrogenase, α-ketoglutarate dehydrogenase) while ADP and Ca2+ activate them, Intermediates are shared: withdrawal for biosynthesis (cataplerosis) is balanced by replenishment (anaplerosis, such as pyruvate to oxaloacetate), so the cycle is a hub, not an isolated loop, Inhibitor patterns: malonate competes with succinate at succinate dehydrogenase (succinate piles up); fluoroacetate becomes fluorocitrate and blocks aconitase (citrate piles up) | ch07.it02, ch06.it05, ch04.it04 | The cycle runs at a fixed speed once started (energy-state feedback throttles it to demand); Draining an intermediate for biosynthesis simply stops the cycle (anaplerosis replenishes the carrier pool) |
| `ch07.it04` | The Electron Transport Chain: A Redox Ladder in the Inner Membrane | `conceptual` | Complexes I to IV and mobile carriers (ubiquinone, cytochrome c) ordered by rising reduction potential, so electrons fall from NADH (-0.32 V) to O2 (+0.82 V), Redox-driven proton pumping: complexes I, III, and IV use part of each step's ΔG to move H+ from matrix to intermembrane space (about 10 H+ per NADH, 6 per FADH2; Complex II pumps none), Oxygen as terminal acceptor: O2 + 4e- + 4H+ → 2H2O, and if electrons cannot leave the chain it backs up and the carriers become fully reduced | ch07.it02, ch00.it10, ch05.it03, ch01.it04 | The chain makes ATP directly at the complexes (it pumps protons; ATP synthase makes ATP); The O2 we breathe becomes the CO2 we exhale (CO2 comes from carbon oxidation in PDH and the cycle; O2 ends up in water at Complex IV) |
| `ch07.it05` | Proton-Motive Force and ATP Synthase: Chemiosmotic Coupling | `conceptual` | Chemiosmotic coupling: the chain converts redox free energy into Δp across a sealed inner membrane and ATP synthase converts Δp into ATP, with the two machines linked only by the gradient, ATP synthase as a rotary state machine: H+ flow through the F0 c-ring turns a shaft that forces conformational changes in F1 (binding-change mechanism), with about 8 H+ per 3 ATP in mammalian mitochondria, Reversibility and ceiling: synthesis needs Δp × (H+ per ATP) to exceed the cell's ATP ΔG, the synthase runs backward as an ATPase if Δp collapses, and membrane area (cristae folds) limits capacity | ch07.it04, ch05.it06, ch05.it01 | ATP synthase is an ordinary enzyme fed by energy released from the chain (it is a rotary motor driven by proton flow, linked to the chain only through Δp); More protons pumped always means proportionally more ATP (yield depends on H+-per-ATP stoichiometry and on leaks) |
| `ch07.it06` | Predicting Inhibitors and Uncouplers: Respiratory Control | `mixed` | Respiratory control: ADP availability sets ATP synthase flux, which sets proton return, which sets Δp, which sets electron flow and O2 use (tight coupling), Site-specific inhibitors (rotenone: Complex I; antimycin A: Complex III; cyanide and CO: Complex IV; oligomycin: ATP synthase) with predictable shifts in O2 use, NADH/NAD+, Δp, and ATP, Uncouplers (2,4-dinitrophenol, UCP1) carry protons across the membrane, collapsing Δp so respiration speeds up while ATP synthesis falls and heat rises | ch07.it05, ch06.it05, ch04.it05 | Every respiratory poison simply stops oxygen use (oligomycin slows it by blocking proton return, and uncouplers speed it up); Uncouplers break the electron transport chain (the chain runs faster; the link to ATP synthesis is lost and energy leaves as heat) |
| `ch07.it07` | Energy Accounting: ATP per Glucose and Where Estimates Come From | `procedural` | Electrons to protons to ATP: about 10 H+ per NADH and 6 per FADH2, then about 2.7 H+ per ATP at the synthase plus about 1 for transport, Fractional yields: P/O ratios, cytosolic NADH shuttle choice (malate-aspartate or glycerol phosphate), and proton leak make about 30 to 32 ATP per glucose an estimate, not a constant, Overall balance C6H12O6 + 6O2 → 6CO2 + 6H2O, with capture efficiency depending on whether ΔG°' or cell ΔG is used for ATP | ch07.it05, ch06.it03, ch07.it02 | Glucose oxidation yields exactly 36 or 38 ATP (current estimates are about 30 to 32 because stoichiometries are fractional and leaks occur); All the energy in glucose becomes ATP (a large share is released as heat and part of Δp is spent on transport) |

## Chapter 8: Photosynthesis and Integrated Perturbation Analysis

Light drives electrons uphill to charge the same carriers and proton-motive force that respiration drains, and one perturbation-prediction method then unifies every pathway in the course.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Photosynthesis as Reversed Redox: Energy Overview and Light Capture | `conceptual` | Overall logic: photosynthesis runs respiration's redox in reverse (H2O oxidized to O2, CO2 reduced to sugar), an uphill process paid for by light, Light capture: a photon lifts a chlorophyll electron to a high-energy state (photon energy set by wavelength), and antenna pigments funnel the excitation to a reaction center, Two stages and two places: light reactions in the thylakoid membrane (ATP, NADPH, O2) and carbon reactions in the stroma (sugar from CO2) | ch07.it04, ch00.it10, ch01.it04 | The released O2 comes from CO2 (it comes from water; CO2 carbon ends up in sugar); Plants only photosynthesize and do not respire (plant cells run mitochondria too, and both processes operate together) |
| `ch08.it02` | The Light Reactions: Photosystems and the Z-Scheme | `conceptual` | Photosystem II: excited P680 passes electrons to plastoquinone and is refilled by splitting water in the oxygen-evolving complex, releasing O2 and H+ into the lumen, Cytochrome b6f and plastocyanin carry electrons downhill (like Complex III and cytochrome c) while pumping protons into the lumen, Photosystem I re-excites the electron to reduce ferredoxin and then NADP+ to NADPH (Z-scheme: two photon boosts with one downhill chain between) | ch08.it01, ch07.it04 | Light directly makes ATP (light makes a high-energy electron, and ATP forms later from the proton gradient); Photosystems I and II are parallel independent chains (they work in series, linked by a shared electron path) |
| `ch08.it03` | Thylakoid Proton Gradient and Photophosphorylation | `conceptual` | Thylakoid Δp is mostly ΔpH (acidic lumen) because counter-ion movement dissipates Δψ, unlike the mitochondrial inner membrane where Δψ dominates, Chloroplast ATP synthase faces the stroma, so H+ flow from lumen to stroma makes ATP where the carbon reactions use it, Linear versus cyclic electron flow tunes the ATP:NADPH ratio, since cyclic flow around PSI makes ATP only | ch08.it02, ch07.it05, ch05.it06 | ATP formation needs light itself (it needs Δp, and an artificial pH jump makes ATP in the dark in thylakoids); Chloroplast and mitochondrial ATP synthases work differently (the rotary mechanism is the same; the dominant Δp term and orientation differ) |
| `ch08.it04` | The Calvin–Benson Cycle: Fixing, Reducing, Regenerating | `mixed` | Fixation: Rubisco attaches CO2 to the five-carbon acceptor RuBP, giving two three-carbon 3-phosphoglycerate molecules, Reduction: ATP and NADPH convert 3-phosphoglycerate to glyceraldehyde-3-phosphate (G3P), reversing the glycolytic payoff logic, Regeneration and ledger: 5 of every 6 G3P rebuild RuBP, so 3 CO2 yield 1 net G3P at a cost of 9 ATP and 6 NADPH | ch08.it03, ch05.it02 | The dark reactions work at night (they depend on ATP, NADPH, and light-activated enzymes, so they stall without light); Light reduces CO2 directly (light first makes ATP and NADPH, which then reduce 3-phosphoglycerate) |
| `ch08.it05` | Rubisco's Weak Spot: Photorespiration and Environmental Perturbations | `conceptual` | O2 competes with CO2 at Rubisco's active site (competitive-substrate logic), so a high O2:CO2 ratio diverts carbon into photorespiration, which wastes fixed carbon and energy, Heat and stomatal closure raise the effective O2:CO2 ratio at Rubisco, increasing photorespiration, C4 and CAM as mechanisms that concentrate CO2 near Rubisco in space or time rather than changing Rubisco's chemistry | ch08.it04, ch04.it04 | Photorespiration is an unrelated side process (it is Rubisco's oxygenase reaction, a direct result of two substrates sharing one active site); Closing stomata helps photosynthesis (it saves water but lowers internal CO2, raising the O2:CO2 ratio and photorespiration) |
| `ch08.it06` | Shared Pools and Supply–Demand Coupling Across Pathways | `conceptual` | Shared state pools (ATP/ADP, NADH/NAD+, NADPH/NADP+, Δp) couple pathways that never touch chemically, Demand-driven control cascade: ATP use raises ADP, which speeds the chain, which oxidizes NADH, which speeds the cycle and glycolysis, Source and sink roles shift: in a photosynthetic cell, light supplies electrons and Δp by day while respiration supplies them at night | ch08.it05, ch07.it06, ch06.it05 | Pathway flux is set by supply alone (demand sets flux through ADP and carrier ratios as much as supply does); Glycolysis, the cycle, and the chain are independent machines (they are coupled through shared pools, so a block anywhere shifts flux everywhere) |
| `ch08.it07` | Capstone: A Unified Perturbation-Prediction Method, Applied Unaided | `procedural` | State-variable inventory and local rule: list the pools, gradients, and states, then ask which state the perturbation touches and apply that pattern (inhibition type, pump block, uncoupling, light change), Propagation rules: crossover accumulation and depletion, carrier redox shifts, gradient run-down, and feedback, ordered by time scale, Validation: conservation checks (carbon, electrons, charge), thermodynamic ceilings, and a statement of the model's boundary conditions | ch08.it06, ch07.it06, ch05.it05, ch04.it05 | Predicting means recalling a textbook list of effects (effects follow from state variables and rules, so unseen cases are predictable); Perturbation effects stay local to the blocked step (they spread through shared carriers, gradients, and feedback) |
