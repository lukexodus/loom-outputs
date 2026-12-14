# Course Blueprint: Chemistry 01 — Atomic Structure, Bonding & Stoichiometry

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen chemical reaction or molecular formula, predict bonding geometry, polarity, intermolecular forces, and exact stoichiometric yields/limiting-reagent outcomes from atomic structure and conservation of mass — unaided.
- **Assumed Prerequisites:** Basic arithmetic (whole numbers, fractions, decimals) with a calculator, Reading values from tables and simple x-y graphs, Everyday familiarity with heating, boiling, dissolving, and burning, Reading technical English and writing answers by hand with units
- **Detected Pre-Training Gaps:** Scientific notation, exponent rules, and SI prefixes (an atom is about 10⁻¹⁰ m across; a mole is about 6 × 10²³ entities), Unit-factor (dimensional-analysis) chains, including squared and cubed units, Ratio, proportion, percent, and relative-frequency reasoning; isolating one unknown in a single formula, Significant figures and rounding discipline for measured versus exact numbers, Solving small linear systems (2–3 unknowns) by substitution, needed for algebraic equation balancing, Electric charge and Coulomb's law as proportional reasoning, Potential energy, stability, and reading energy-versus-distance curves, Vector (arrow) addition, symmetry cancellation, and angles in degrees, needed for dipole sums and molecular shape, Wave basics and light (wavelength, frequency, c = λν), needed for spectra and standing-wave quantization

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Chemistry | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Scientific Notation, Exponent Rules, and SI Prefixes"]
    ch00_it02["ch00.it02: Unit-Factor Method: Units That Cancel"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Ratio, Proportion, Percent, and Isolating One Unknown"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Measured vs Exact Numbers: Significant Figures and Rounding"]
    ch00_it01 --> ch00_it04
    ch00_it05["ch00.it05: Solving Small Linear Systems by Substitution"]
    ch00_it03 --> ch00_it05
    ch00_it06["ch00.it06: Electric Charge and Coulomb's Law"]
    ch00_it03 --> ch00_it06
    ch00_it07["ch00.it07: Potential Energy, Stability, and Energy-versus-Distance Curves"]
    ch00_it06 --> ch00_it07
    ch00_it08["ch00.it08: Arrows That Add: Vectors, Symmetry, and Angles"]
    ch00_it09["ch00.it09: Waves and Light: Wavelength, Frequency, and the Speed Relation"]
    ch00_it02 --> ch00_it09
    ch00_it03 --> ch00_it09
    ch01_it01["ch01.it01: Matter, Change, and the Closed-System Mass Ledger"]
    ch01_it02["ch01.it02: Fixed Mass Ratios: Definite and Multiple Proportions"]
    ch01_it01 --> ch01_it02
    ch00_it03 --> ch01_it02
    ch01_it03["ch01.it03: Dalton's Atomic Model: Explaining the Mass Laws"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Reading Formulas and Counting Atoms"]
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Evidence for Subatomic Structure: Electron, Nucleus, Proton, Neutron"]
    ch01_it03 --> ch01_it05
    ch00_it06 --> ch01_it05
    ch00_it01 --> ch01_it05
    ch01_it06["ch01.it06: Atomic Number, Mass Number, and Nuclear Notation"]
    ch01_it05 --> ch01_it06
    ch01_it04 --> ch01_it06
    ch01_it07["ch01.it07: Isotopes, Ions, and Average Atomic Mass"]
    ch01_it06 --> ch01_it07
    ch00_it03 --> ch01_it07
    ch00_it04 --> ch01_it07
    ch02_it01["ch02.it01: Counting by Weighing: The Mole and Avogadro's Constant"]
    ch01_it07 --> ch02_it01
    ch00_it01 --> ch02_it01
    ch00_it02 --> ch02_it01
    ch02_it02["ch02.it02: Molar Mass and the Mass ↔ Mole Bridge"]
    ch02_it01 --> ch02_it02
    ch01_it04 --> ch02_it02
    ch00_it02 --> ch02_it02
    ch00_it04 --> ch02_it02
    ch02_it03["ch02.it03: Conversion Chains: Mass, Moles, Particles, and Atoms Within a Formula"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Percent Composition, Empirical Formulas, and Molecular Formulas"]
    ch02_it03 --> ch02_it04
    ch01_it02 --> ch02_it04
    ch03_it01["ch03.it01: Balancing by Inspection: The Atom Ledger"]
    ch01_it04 --> ch03_it01
    ch01_it01 --> ch03_it01
    ch03_it02["ch03.it02: Balancing by Algebra: Solving the Conservation System"]
    ch03_it01 --> ch03_it02
    ch00_it05 --> ch03_it02
    ch03_it03["ch03.it03: Mole Ratios and Mass-to-Mass Stoichiometry"]
    ch03_it01 --> ch03_it03
    ch02_it03 --> ch03_it03
    ch03_it04["ch03.it04: Limiting Reagent and Excess Reactant"]
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: Theoretical, Actual, and Percent Yield"]
    ch03_it04 --> ch03_it05
    ch00_it03 --> ch03_it05
    ch04_it01["ch04.it01: Line Spectra and Energy Levels: The Evidence for Quantization"]
    ch01_it05 --> ch04_it01
    ch00_it07 --> ch04_it01
    ch00_it09 --> ch04_it01
    ch02_it01 --> ch04_it01
    ch04_it02["ch04.it02: Confinement Makes Quantization: Standing Waves, Orbitals, and n"]
    ch04_it01 --> ch04_it02
    ch00_it06 --> ch04_it02
    ch00_it03 --> ch04_it02
    ch04_it03["ch04.it03: Subshells and Orbitals: l, mₗ, mₛ and the 2n² Capacity"]
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Many-Electron Atoms: Shielding, Penetration, and Effective Nuclear Charge"]
    ch04_it03 --> ch04_it04
    ch00_it06 --> ch04_it04
    ch04_it05["ch04.it05: Building Ground-State Configurations: Aufbau, Pauli, Hund"]
    ch04_it04 --> ch04_it05
    ch05_it01["ch05.it01: The Periodic Table as a Map of Electron Configurations"]
    ch04_it05 --> ch05_it01
    ch05_it02["ch05.it02: Effective Nuclear Charge Across Periods and Down Groups"]
    ch05_it01 --> ch05_it02
    ch04_it04 --> ch05_it02
    ch05_it03["ch05.it03: Atomic and Ionic Radius"]
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Ionization Energy and Electron Affinity"]
    ch05_it03 --> ch05_it04
    ch00_it07 --> ch05_it04
    ch02_it01 --> ch05_it04
    ch05_it05["ch05.it05: Electronegativity and Metallic Character"]
    ch05_it04 --> ch05_it05
    ch06_it01["ch06.it01: Why Bonds Form: Attraction, Repulsion, and the Energy Minimum"]
    ch00_it07 --> ch06_it01
    ch05_it01 --> ch06_it01
    ch02_it01 --> ch06_it01
    ch06_it02["ch06.it02: Ionic Bonding: Electron Transfer, Ion Charges, and the Lattice"]
    ch06_it01 --> ch06_it02
    ch05_it04 --> ch06_it02
    ch05_it05 --> ch06_it02
    ch06_it03["ch06.it03: Ionic Formulas and Lattice Energy: Charge Neutrality and Coulomb Scaling"]
    ch06_it02 --> ch06_it03
    ch01_it04 --> ch06_it03
    ch06_it04["ch06.it04: Covalent Bonding: Shared Pairs, Bond Order, and the Octet Heuristic"]
    ch06_it01 --> ch06_it04
    ch05_it05 --> ch06_it04
    ch06_it05["ch06.it05: Drawing Lewis Structures: A Deterministic Procedure"]
    ch06_it04 --> ch06_it05
    ch05_it01 --> ch06_it05
    ch01_it04 --> ch06_it05
    ch06_it06["ch06.it06: Formal Charge, Resonance, and Octet Exceptions"]
    ch06_it05 --> ch06_it06
    ch07_it01["ch07.it01: Bond Polarity and the Ionic–Covalent–Metallic Spectrum"]
    ch05_it05 --> ch07_it01
    ch06_it02 --> ch07_it01
    ch06_it04 --> ch07_it01
    ch07_it02["ch07.it02: VSEPR Part 1: Electron-Domain Geometry"]
    ch06_it05 --> ch07_it02
    ch00_it08 --> ch07_it02
    ch07_it03["ch07.it03: VSEPR Part 2: Molecular Geometry with Lone Pairs (Up to Four Domains)"]
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: VSEPR Part 3: Five and Six Domains and Lone-Pair Placement"]
    ch07_it03 --> ch07_it04
    ch06_it06 --> ch07_it04
    ch07_it05["ch07.it05: Molecular Polarity: Summing Bond Dipoles by Symmetry"]
    ch07_it01 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch00_it08 --> ch07_it05
    ch08_it01["ch08.it01: London Dispersion Forces: Fluctuating Charge Clouds and Polarizability"]
    ch00_it06 --> ch08_it01
    ch05_it03 --> ch08_it01
    ch07_it05 --> ch08_it01
    ch08_it02["ch08.it02: Dipole–Dipole Forces and Hydrogen Bonding"]
    ch08_it01 --> ch08_it02
    ch07_it05 --> ch08_it02
    ch08_it03["ch08.it03: Ion–Dipole Forces, Ranking Intermolecular Forces, and Predicting Properties"]
    ch08_it02 --> ch08_it03
    ch06_it03 --> ch08_it03
    ch08_it04["ch08.it04: Capstone: From an Unseen Formula or Reaction to Structure and Yield"]
    ch08_it03 --> ch08_it04
    ch03_it05 --> ch08_it04
```

## Chapter 0: Pre-training: Numbers, Units, and the Physical Ideas Beneath Chemistry *(Pre-Training)*

Install the quantitative tools (powers of ten, unit factors, ratios, small linear systems) and the physical ideas (charge, energy, vector sums, waves) that every later chapter calls on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Scientific Notation, Exponent Rules, and SI Prefixes | `procedural` | Scientific notation (a × 10ⁿ), Exponent rules for multiplying and dividing powers of ten, SI prefixes from pico to kilo | Basic arithmetic (whole numbers, fractions, decimals) with a calculator, Reading technical English and writing answers by hand with units | A negative exponent makes the number negative (10⁻³ is 0.001); Adding two numbers in scientific notation means adding their exponents (exponents combine only under multiplication and division) |
| `ch00.it02` | Unit-Factor Method: Units That Cancel | `procedural` | Units as algebraic quantities that multiply and cancel, Conversion factor as a fraction equal to 1, Chained conversions, including squared and cubed units | ch00.it01 | Multiply or divide by whichever gives a plausible-looking number (unit cancellation decides the setup); 1 m³ = 100 cm³ (the factor must be cubed: 10⁶ cm³) |
| `ch00.it03` | Ratio, Proportion, Percent, and Isolating One Unknown | `procedural` | Ratio and proportion (scaling a recipe), Percent and relative frequency as part ÷ whole × 100, Isolating one unknown in a single formula | ch00.it02 | A ratio can be flipped without changing meaning (3 g A per 1 g B is not 3 g B per 1 g A); Any convenient whole can serve as the percent base (the base is the quantity the question names) |
| `ch00.it04` | Measured vs Exact Numbers: Significant Figures and Rounding | `procedural` | Measured numbers carry uncertainty; counted and defined numbers are exact, Counting significant figures, Carry extra digits, round once at the end | ch00.it01 | Trailing zeros after a decimal point carry no information (5.00 g has three significant figures); Rounding every intermediate result keeps answers cleaner and equally accurate (it compounds error) |
| `ch00.it05` | Solving Small Linear Systems by Substitution | `procedural` | Unknown coefficients as variables, one equation per constraint, Substitution to eliminate one unknown at a time, Anchor one variable at 1, then clear fractions to smallest whole numbers | ch00.it03 | Fewer equations than unknowns means no answer (it means a proportional family); A fractional solution means the setup is wrong (multiply through by the common denominator) |
| `ch00.it06` | Electric Charge and Coulomb's Law | `conceptual` | Positive and negative charge: like repel, unlike attract, Coulomb's law: force ∝ q₁q₂ / r², Net charge as signed addition | ch00.it03 | Force grows as charges move apart (it falls as 1/r²); A neutral object has no charge (it holds equal positive and negative charge, which can be unevenly arranged and still attract) |
| `ch00.it07` | Potential Energy, Stability, and Energy-versus-Distance Curves | `conceptual` | Potential energy as energy stored in an arrangement (joules, kilojoules), Systems tend toward lower potential energy (stability), Energy-versus-separation curve: position and depth of the minimum | ch00.it06, Reading values from tables and simple x-y graphs | Stable means unreactive (it means lower in energy than the alternative); Pulling attracted objects apart releases energy (it must be supplied) |
| `ch00.it08` | Arrows That Add: Vectors, Symmetry, and Angles | `mixed` | Vector: magnitude and direction, with angles in degrees, Head-to-tail addition; opposite equal arrows cancel, Equal arrows in a symmetric arrangement sum to zero | Basic arithmetic (whole numbers, fractions, decimals) with a calculator, Reading values from tables and simple x-y graphs | Adding arrows means adding lengths (direction matters; opposite arrows subtract); Any symmetric-looking arrangement cancels (magnitudes must also be equal) |
| `ch00.it09` | Waves and Light: Wavelength, Frequency, and the Speed Relation | `mixed` | Wavelength, frequency, and period, Speed relation c = λν for light, Electromagnetic spectrum ordering from radio to gamma | ch00.it02, ch00.it03 | Higher-frequency light has longer wavelength (at fixed speed they are inversely related); Colours travel at different speeds in a vacuum (they share c and differ in λ and ν) |

## Chapter 1: Conservation of Mass and the Nuclear Atom

Start from measurable facts (mass is conserved, compounds have fixed mass ratios, charged beams deflect) and let the atomic and nuclear models emerge as the simplest explanations.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Matter, Change, and the Closed-System Mass Ledger | `conceptual` | Element, compound, and mixture, Physical versus chemical change (new substances form), Conservation of mass in a closed system | Everyday familiarity with heating, boiling, dissolving, and burning, Basic arithmetic (whole numbers, fractions, decimals) with a calculator | Burning destroys matter (ash weighs less because gases escaped; steel wool gains oxygen); Gases weigh nothing, so they cannot change a balance reading |
| `ch01.it02` | Fixed Mass Ratios: Definite and Multiple Proportions | `mixed` | Law of definite proportions, Mass ratio as a compound's fingerprint, Law of multiple proportions (small whole-number ratios) | ch01.it01, ch00.it03 | A compound is just its elements mixed (mixtures vary, compounds do not); A compound's mass ratio depends on how it was made |
| `ch01.it03` | Dalton's Atomic Model: Explaining the Mass Laws | `conceptual` | Atoms are rearranged, never created or destroyed, in chemical change, Compounds as fixed small whole-number atom ratios, Model limits: indivisible, identical-per-element atoms (revisited later) | ch01.it02 | In a reaction atoms change into other elements (they only regroup); Atoms blend into a new substance inside a compound (each atom is retained; only the grouping changes) |
| `ch01.it04` | Reading Formulas and Counting Atoms | `mixed` | Element symbols, subscripts, parentheses, and state labels (s, l, g, aq), Coefficient multiplies the whole formula, Atom-tally table for one side of an equation | ch01.it03 | Changing a subscript is another way to fix an imbalance (it changes the substance); A coefficient multiplies only the first symbol (it multiplies every atom in the formula) |
| `ch01.it05` | Evidence for Subatomic Structure: Electron, Nucleus, Proton, Neutron | `conceptual` | Electron from cathode-ray deflection (negative, tiny mass), Nucleus from alpha-particle scattering (tiny, dense, positive), Proton and neutron: charges and relative masses | ch01.it03, ch00.it06, ch00.it01 | The atom is a solid ball (it is mostly empty space around a tiny nucleus); Electrons orbit like planets on fixed paths (classical orbits would radiate energy away) |
| `ch01.it06` | Atomic Number, Mass Number, and Nuclear Notation | `procedural` | Atomic number Z sets element identity, Mass number A = protons + neutrons, Neutral atom: electrons = protons | ch01.it05, ch01.it04 | An element is defined by its electrons or neutrons (it is defined by Z); Mass number is the atom's mass in grams |
| `ch01.it07` | Isotopes, Ions, and Average Atomic Mass | `mixed` | Isotopes: same Z, different neutron count, Ion charge = protons − electrons, Abundance-weighted average atomic mass | ch01.it06, ch00.it03, ch00.it04 | Isotopes are different elements with different chemistry (same Z means same electron structure); The table's atomic mass is one typical atom's mass (it is a weighted average, rarely whole) |

## Chapter 2: The Mole and Chemical Formulas

The mole turns countable atoms into weighable grams, so mass measurements translate into atom-count ratios and back.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Counting by Weighing: The Mole and Avogadro's Constant | `conceptual` | Mole as a counting unit: 6.022 × 10²³ entities, Atomic mass in u equals molar mass in g/mol (one number, two scales), Naming the entity counted (atoms, molecules, formula units, ions) | ch01.it07, ch00.it01, ch00.it02 | A mole is a mass or volume (it is a count); A mole of any substance has the same mass (the count matches, the mass per entity differs) |
| `ch02.it02` | Molar Mass and the Mass ↔ Mole Bridge | `procedural` | Molar mass from the atom tally, Grams ↔ moles by unit factor, Magnitude sanity check | ch02.it01, ch01.it04, ch00.it02, ch00.it04 | Always multiply by molar mass to get moles (set it up as a unit factor so units cancel); Subscripts inside parentheses can be skipped when summing mass (multiply through) |
| `ch02.it03` | Conversion Chains: Mass, Moles, Particles, and Atoms Within a Formula | `procedural` | Moles ↔ particles via Avogadro's constant, Atoms per formula as a multiplier, Multi-step unit-factor chains with significant-figure discipline | ch02.it02 | Avogadro's constant converts grams straight to particles (grams need molar mass first); Formula units and atoms are interchangeable (one Al₂(SO₄)₃ unit holds 17 atoms) |
| `ch02.it04` | Percent Composition, Empirical Formulas, and Molecular Formulas | `procedural` | Percent composition by mass, forward and reverse (assume 100 g), Empirical formula: moles, divide by smallest, scale to whole numbers, Molecular formula = n × empirical formula, n from molar mass | ch02.it03, ch01.it02 | Round 1.5 to 2 (a half-integer ratio means doubling every ratio); The empirical formula is the molecular formula (the latter is a whole-number multiple) |

## Chapter 3: Balanced Equations and Stoichiometry

A balanced equation is an atom ledger whose coefficients are mole ratios, and the scarcest reactant sets the ceiling on every yield.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Balancing by Inspection: The Atom Ledger | `procedural` | Balanced equation as atom conservation, Inspection order: most complex species first, free elements last, Verification by recounting atoms (and net charge for ions) | ch01.it04, ch01.it01 | Change a subscript to make counts match (subscripts define the substance); Balanced means equal numbers of molecules on both sides (atoms are conserved, molecule counts can change) |
| `ch03.it02` | Balancing by Algebra: Solving the Conservation System | `procedural` | One unknown coefficient per species, one equation per element, Anchor one coefficient at 1 and solve by substitution, Clear fractions to smallest whole numbers and verify | ch03.it01, ch00.it05 | Algebra can predict a reaction's products (it only balances stated species); No unique answer means unsolvable (anchor one coefficient) |
| `ch03.it03` | Mole Ratios and Mass-to-Mass Stoichiometry | `procedural` | Coefficients are mole ratios, not mass ratios, Four-step bridge: mass A → mol A → mol B → mass B, Whole-reaction mass-conservation check | ch03.it01, ch02.it03 | Coefficients are mass ratios (2 H₂ : 1 O₂ is 2:1 in moles, 1:8 in grams); Mass is not conserved when mole totals change |
| `ch03.it04` | Limiting Reagent and Excess Reactant | `mixed` | Limiting reagent as the reactant that runs out first, Identify by moles ÷ coefficient, or by product computed from each reactant, Excess remaining = initial − consumed | ch03.it03 | The reactant with less mass is limiting (compare moles against coefficients); The excess reactant is used up too (some remains; the amount follows from the limiting reagent) |
| `ch03.it05` | Theoretical, Actual, and Percent Yield | `procedural` | Theoretical yield from the limiting reagent, Percent yield = actual ÷ theoretical × 100, Why actual yield falls short: incomplete reaction, side reactions, losses | ch03.it04, ch00.it03 | Theoretical yield can come from any reactant (it must come from the limiting reagent); A yield above 100% means extra product formed (mass is conserved; suspect impurities or error) |

## Chapter 4: Electron Shells and Orbitals: Quantization and Filling Rules from Electrostatics

From line spectra to quantum numbers, electrons occupy discrete energy states set by electrostatic attraction and confinement, and a few filling rules build every ground-state configuration.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Line Spectra and Energy Levels: The Evidence for Quantization | `conceptual` | Emission line spectrum as an element's fingerprint, Photons: E = hν = hc/λ equals the gap between two levels, Bohr energy levels for hydrogen (n = 1, 2, 3, …) | ch01.it05, ch00.it07, ch00.it09, ch02.it01 | Electrons can have any energy, so atoms should emit a continuous rainbow; Any downward jump emits the same colour whichever levels are involved |
| `ch04.it02` | Confinement Makes Quantization: Standing Waves, Orbitals, and n | `conceptual` | Confined waves allow only discrete standing-wave modes (string analogy), Orbital as a probability-density map built from repeated position snapshots, Principal quantum number n sets shell energy and size | ch04.it01, ch00.it06, ch00.it03 | An orbital is the path the electron travels (it is a probability distribution); The 90% boundary is a hard wall (probability fades smoothly) |
| `ch04.it03` | Subshells and Orbitals: l, mₗ, mₛ and the 2n² Capacity | `mixed` | Subshell quantum number l (s, p, d, f shapes), Magnetic quantum number mₗ: 2l + 1 orbitals per subshell, Spin mₛ: two values | ch04.it02 | Spin is literal rotation of the electron (it is an intrinsic two-valued property); All subshells in a shell share one energy (true only for one-electron atoms) |
| `ch04.it04` | Many-Electron Atoms: Shielding, Penetration, and Effective Nuclear Charge | `conceptual` | Shielding of the nucleus by other electrons, Penetration: s reaches nearer the nucleus than p, d, f, Effective nuclear charge Zeff ≈ Z − shielding | ch04.it03, ch00.it06 | An outer electron feels the full nuclear charge Z (inner electrons screen much of it); Inner electrons shield fully and same-shell electrons not at all (a first approximation, not fact) |
| `ch04.it05` | Building Ground-State Configurations: Aufbau, Pauli, Hund | `procedural` | Aufbau: fill lowest-energy orbitals first, Pauli exclusion: no two electrons share all four quantum numbers, Hund's rule: fill degenerate orbitals singly with parallel spins, Orbital-box and noble-gas-core notation | ch04.it04 | Electrons fill one orbital fully before the next of the same subshell (Hund: singly first); Every element follows the filling order (Cr and Cu are exceptions) |

## Chapter 5: The Periodic Table as a Shell Map: Periodic Trends from Zeff and Distance

Every periodic trend answers one electrostatic question: how strongly is the outermost electron pulled, and from how far away?

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | The Periodic Table as a Map of Electron Configurations | `mixed` | Periods track the shell; blocks (s, p, d, f) track the subshell, Groups share a valence configuration, Valence versus core electrons | ch04.it05 | The table is an arbitrary mass-ordered layout (it is ordered by Z and its shape is the filling pattern); Elements in a period share valence count (groups do; periods share shell number) |
| `ch05.it02` | Effective Nuclear Charge Across Periods and Down Groups | `conceptual` | Zeff rises across a period (Z grows, same-shell shielding is weak), Zeff changes little down a group (added core shells shield), Outer-electron attraction scales as Zeff / r² | ch05.it01, ch04.it04 | More protons always means a stronger pull (core shielding offsets part of it); Zeff is the nuclear charge Z |
| `ch05.it03` | Atomic and Ionic Radius | `conceptual` | Radius shrinks across a period and grows down a group, Cations are smaller and anions larger than parent atoms, Isoelectronic series: radius falls as Z rises | ch05.it02 | More protons or electrons means a bigger atom (across a period added protons pull the shell inward); An atom is a hard sphere (it is a fuzzy cloud) |
| `ch05.it04` | Ionization Energy and Electron Affinity | `conceptual` | First ionization energy and its trend, Successive ionization energies jump at a core shell, Electron affinity: energy change on adding an electron | ch05.it03, ch00.it07, ch02.it01 | Removing an electron releases energy because atoms want full shells (it always costs; payback comes later, e.g. lattice formation); EA is IE with the sign flipped for the same atom (they describe different species) |
| `ch05.it05` | Electronegativity and Metallic Character | `conceptual` | Electronegativity as pull on shared electrons (relative scale), Trend: rises toward the upper right, excluding noble gases, Metallic versus nonmetallic character | ch05.it04 | Electronegativity is a fixed isolated-atom property like mass (it is relative to a bonding partner); Most electronegative means most negative electron affinity (F is most electronegative; Cl's EA is more negative) |

## Chapter 6: Chemical Bonding as Energy Minimization: Ionic, Covalent, and Lewis Structures

A bond is an energy minimum reached when nuclear–electron attraction outweighs repulsion, and ionic and covalent bonding are two limits of the same electrostatic trade-off.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Why Bonds Form: Attraction, Repulsion, and the Energy Minimum | `conceptual` | Bond as a potential-energy minimum between atoms, Bond length and bond energy (kJ/mol) as well position and depth, Lewis dot symbols for valence electrons | ch00.it07, ch05.it01, ch02.it01 | Breaking a bond releases energy (breaking costs, forming releases); A bond is a physical stick (it is shared electron density that lowers energy) |
| `ch06.it02` | Ionic Bonding: Electron Transfer, Ion Charges, and the Lattice | `conceptual` | Main-group ion charge from the nearest stable valence configuration, Ionic solid as an extended alternating lattice, not molecules, Net energy: ionization cost against electron gain and lattice attraction | ch06.it01, ch05.it04, ch05.it05 | NaCl exists as discrete NaCl molecules (it is an extended lattice; the formula is a ratio); Atoms transfer electrons because they want full shells (net energy, including lattice attraction, favours it) |
| `ch06.it03` | Ionic Formulas and Lattice Energy: Charge Neutrality and Coulomb Scaling | `procedural` | Charge-neutrality rule for ionic formulas, Formula unit as the smallest repeating ratio, Lattice-energy scaling with q₁q₂ / r | ch06.it02, ch01.it04 | Swap charges into subscripts without reducing (Mg²⁺ with O²⁻ is MgO, not Mg₂O₂); Larger ions give stronger ionic bonds (bigger radius weakens attraction) |
| `ch06.it04` | Covalent Bonding: Shared Pairs, Bond Order, and the Octet Heuristic | `conceptual` | A shared pair lowers energy by attracting both nuclei, Single, double, triple bonds: bond order sets length and strength, Octet and duet rules as a stability heuristic | ch06.it01, ch05.it05 | Covalent bonds always share equally (the split depends on electronegativity); The octet rule is a law every atom obeys |
| `ch06.it05` | Drawing Lewis Structures: A Deterministic Procedure | `procedural` | Total valence-electron count, adjusted for ion charge, Skeleton: central atom joined by single bonds, Lone-pair placement and promoting lone pairs to multiple bonds | ch06.it04, ch05.it01, ch01.it04 | Hydrogen can be central or form more than one bond (it takes a duet, one bond); Count all electrons of each atom (only valence electrons, adjusted for charge) |
| `ch06.it06` | Formal Charge, Resonance, and Octet Exceptions | `mixed` | Formal charge = valence − nonbonding − bonds, Resonance: one delocalized hybrid drawn as several contributors, Octet exceptions: incomplete, expanded, odd-electron | ch06.it05 | Resonance forms are separate molecules flipping back and forth (the real species is one hybrid); Formal charge is the real charge on an atom |

## Chapter 7: Molecular Geometry and Polarity

Electron-pair repulsion fixes molecular shape, and shape combined with bond polarity decides whether bond dipoles cancel or add.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Bond Polarity and the Ionic–Covalent–Metallic Spectrum | `conceptual` | Bond dipole from electronegativity difference (δ⁺/δ⁻, arrow), Continuum from nonpolar covalent to polar covalent to ionic, Metallic bonding: delocalized valence electrons shared among many nuclei | ch05.it05, ch06.it02, ch06.it04 | Bonds are purely ionic or purely covalent (they form a continuum); The more electronegative atom becomes partially positive (it pulls density toward itself and becomes δ⁻) |
| `ch07.it02` | VSEPR Part 1: Electron-Domain Geometry | `mixed` | Electron domain: a bonding region (single, double, or triple) or a lone pair, Repulsion gives maximum separation (linear to octahedral), Reading wedge-and-dash 3D drawings | ch06.it05, ch00.it08 | A double or triple bond counts as several domains (each multiple bond is one domain); Geometry follows the number of attached atoms (it follows domains, lone pairs included) |
| `ch07.it03` | VSEPR Part 2: Molecular Geometry with Lone Pairs (Up to Four Domains) | `procedural` | Lone pairs take more space than bonding pairs, compressing angles, AXE notation maps domain counts to shapes (bent, trigonal pyramidal, …), Electron geometry versus molecular geometry | ch07.it02 | Water and ammonia are tetrahedral in shape (electron geometry is tetrahedral; shapes are bent and pyramidal); Lone pairs do not affect angles because they are not atoms |
| `ch07.it04` | VSEPR Part 3: Five and Six Domains and Lone-Pair Placement | `procedural` | Axial versus equatorial positions in trigonal bipyramidal geometry, Lone pairs prefer equatorial sites (see-saw, T-shaped, linear), Six domains: square pyramidal and square planar | ch07.it03, ch06.it06 | All sites in a trigonal bipyramid are equivalent (axial and equatorial differ); Two lone pairs on an octahedral centre sit adjacent (they sit opposite, giving square planar) |
| `ch07.it05` | Molecular Polarity: Summing Bond Dipoles by Symmetry | `mixed` | Molecular dipole as vector sum of bond dipoles, Symmetric equal dipoles cancel (CO₂, BF₃, CCl₄, SF₆, XeF₄), Lone pairs and unlike substituents break symmetry (H₂O, NH₃, CHCl₃, SF₄) | ch07.it01, ch07.it04, ch00.it08 | Polar bonds always make a polar molecule (symmetry can cancel them); Polarity follows from the formula alone (CO₂ and SO₂ share a pattern but differ in shape) |

## Chapter 8: Intermolecular Forces, Bulk Properties, and the Integrated Capstone

Intermolecular forces are Coulomb attractions between partial charges and fluctuating charge clouds, and ranking them predicts bulk properties before a capstone joins structure and stoichiometry on unseen reactions.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | London Dispersion Forces: Fluctuating Charge Clouds and Polarizability | `conceptual` | Instantaneous dipole induces a dipole in a neighbour, Polarizability grows with electron-cloud size, Dispersion acts between all molecules; contact area (shape) matters | ch00.it06, ch05.it03, ch07.it05 | Nonpolar molecules do not attract each other (instantaneous dipoles give every molecule dispersion); Boiling water breaks covalent bonds (it overcomes intermolecular forces only) |
| `ch08.it02` | Dipole–Dipole Forces and Hydrogen Bonding | `conceptual` | Dipole–dipole attraction between permanent partial charges, Hydrogen bonding: H on N, O, or F with a lone pair on N, O, or F nearby, Counting donors and acceptors explains why water outdoes HF | ch08.it01, ch07.it05 | A hydrogen bond is a covalent bond to hydrogen (it is an intermolecular attraction); Any molecule containing hydrogen can hydrogen-bond (H must be bonded to N, O, or F) |
| `ch08.it03` | Ion–Dipole Forces, Ranking Intermolecular Forces, and Predicting Properties | `procedural` | Ion–dipole attraction explains dissolving ionic solids in polar solvents, Decision procedure: ions, polarity, N/O/F–H, size, shape, Boiling point and solubility ('like dissolves like') from the force ranking | ch08.it02, ch06.it03 | Polar always boils higher than nonpolar (a heavy nonpolar molecule can outboil a light polar one); Ionic compounds are always water-soluble (AgCl and CaCO₃ are not) |
| `ch08.it04` | Capstone: From an Unseen Formula or Reaction to Structure and Yield | `mixed` | End-to-end workflow: formula → structure → geometry → polarity → forces → balanced equation → limiting reagent → yield, Self-audit by conservation of atoms, charge, and mass, Flagging species or reactions outside the model | ch08.it03, ch03.it05 | Structure and stoichiometry are separate toolkits (the formula, atom tally, and molar mass feed both); A plausible final number proves the setup is right (compensating errors can still look plausible) |
