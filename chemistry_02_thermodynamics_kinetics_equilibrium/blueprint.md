# Course Blueprint: Chemistry 02 — Thermodynamics, Kinetics & Equilibrium

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen chemical system, predict reaction spontaneity (enthalpy, entropy, Gibbs free energy), rate-law mechanisms, equilibrium shifts, acid-base pH, and redox/electrochemical cell behavior from mechanism — unaided.
- **Assumed Prerequisites:** Arithmetic with decimals, fractions, percentages, and negative numbers, Rearranging a single equation to isolate one unknown, Reading values from a labeled table or x-y graph, Tracing a repeated update rule by hand (code-reading level)
- **Detected Pre-Training Gaps:** Particle picture of matter: atoms, molecules, ions, bonds, intermolecular attractions, and phases (Chemistry 01), Moles, molar mass, balanced equations, mole ratios, and limiting reactants (Chemistry 01), Particle kinetic and potential energy, energy conservation, and heat versus temperature (Physics 01), Molarity, dilution, partial pressure, and the ideal gas law, Scientific notation, exponentials, and base-10 and natural logarithms, Slope as rate of change, proportionality, and straight-line replots without calculus, Counting arrangements and probability as a fraction of equally likely outcomes, Electric charge, current, and voltage as energy per charge

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Chemistry | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Particles, Bonds, and Phases"]
    ch00_it02["ch00.it02: Counting Particles with Moles"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Balanced Equations and Limiting Reactants"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Energy, Temperature, and Heat at the Particle Scale"]
    ch00_it01 --> ch00_it04
    ch00_it05["ch00.it05: Concentration, Gases, and Pressure"]
    ch00_it02 --> ch00_it05
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Exponentials and Logarithms"]
    ch00_it07["ch00.it07: Slopes, Proportionality, and Straight-Line Plots"]
    ch00_it08["ch00.it08: Counting Arrangements and Likelihood"]
    ch00_it09["ch00.it09: Charge, Current, and Voltage"]
    ch00_it01 --> ch00_it09
    ch00_it04 --> ch00_it09
    ch01_it01["ch01.it01: System, Surroundings, and the First Law"]
    ch00_it04 --> ch01_it01
    ch00_it05 --> ch01_it01
    ch01_it02["ch01.it02: Calorimetry: Measuring Reaction Heat"]
    ch01_it01 --> ch01_it02
    ch00_it02 --> ch01_it02
    ch01_it03["ch01.it03: Enthalpy and Thermochemical Equations"]
    ch01_it02 --> ch01_it03
    ch00_it03 --> ch01_it03
    ch01_it04["ch01.it04: Bond Enthalpies: Where Reaction Heat Comes From"]
    ch01_it03 --> ch01_it04
    ch00_it01 --> ch01_it04
    ch01_it05["ch01.it05: State Functions and Hess's Law"]
    ch01_it03 --> ch01_it05
    ch01_it06["ch01.it06: Standard Enthalpies of Formation"]
    ch01_it05 --> ch01_it06
    ch02_it01["ch02.it01: Microstates: Why Spreading Out Wins"]
    ch00_it01 --> ch02_it01
    ch00_it08 --> ch02_it01
    ch02_it02["ch02.it02: Entropy and the Spreading of Energy"]
    ch02_it01 --> ch02_it02
    ch00_it06 --> ch02_it02
    ch01_it01 --> ch02_it02
    ch02_it03["ch02.it03: Predicting the Sign of the System's Entropy Change"]
    ch02_it02 --> ch02_it03
    ch00_it03 --> ch02_it03
    ch02_it04["ch02.it04: Standard Molar Entropies"]
    ch02_it03 --> ch02_it04
    ch01_it06 --> ch02_it04
    ch02_it05["ch02.it05: The Second Law: System Plus Surroundings"]
    ch02_it04 --> ch02_it05
    ch01_it03 --> ch02_it05
    ch03_it01["ch03.it01: Building Gibbs Free Energy from the Second Law"]
    ch02_it05 --> ch03_it01
    ch03_it02["ch03.it02: Temperature and the Four Sign Cases"]
    ch03_it01 --> ch03_it02
    ch00_it07 --> ch03_it02
    ch03_it03["ch03.it03: Standard Free Energy and Its Limits"]
    ch03_it02 --> ch03_it03
    ch01_it06 --> ch03_it03
    ch02_it04 --> ch03_it03
    ch03_it04["ch03.it04: Coupled Reactions"]
    ch03_it03 --> ch03_it04
    ch01_it05 --> ch03_it04
    ch04_it01["ch04.it01: Measuring Reaction Rate"]
    ch00_it03 --> ch04_it01
    ch00_it05 --> ch04_it01
    ch00_it07 --> ch04_it01
    ch04_it02["ch04.it02: The Collision Model"]
    ch04_it01 --> ch04_it02
    ch00_it04 --> ch04_it02
    ch04_it03["ch04.it03: Rate Laws from Initial-Rate Experiments"]
    ch04_it01 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch00_it06 --> ch04_it03
    ch04_it04["ch04.it04: Concentration over Time and Half-Life"]
    ch04_it03 --> ch04_it04
    ch00_it06 --> ch04_it04
    ch00_it07 --> ch04_it04
    ch05_it01["ch05.it01: Activation Energy and Energy Profiles"]
    ch04_it02 --> ch05_it01
    ch01_it03 --> ch05_it01
    ch01_it04 --> ch05_it01
    ch05_it02["ch05.it02: Temperature and the Arrhenius Equation"]
    ch05_it01 --> ch05_it02
    ch04_it03 --> ch05_it02
    ch00_it06 --> ch05_it02
    ch00_it07 --> ch05_it02
    ch00_it08 --> ch05_it02
    ch05_it03["ch05.it03: Elementary Steps and Mechanisms"]
    ch04_it03 --> ch05_it03
    ch05_it01 --> ch05_it03
    ch05_it04["ch05.it04: The Rate-Determining Step"]
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Fast Pre-Equilibrium Mechanisms"]
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: Catalysis"]
    ch05_it02 --> ch05_it06
    ch05_it04 --> ch05_it06
    ch06_it01["ch06.it01: Dynamic Equilibrium"]
    ch05_it05 --> ch06_it01
    ch04_it04 --> ch06_it01
    ch06_it02["ch06.it02: Writing and Transforming K"]
    ch06_it01 --> ch06_it02
    ch00_it05 --> ch06_it02
    ch06_it03["ch06.it03: Reaction Quotient and Direction"]
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: ICE Tables"]
    ch06_it03 --> ch06_it04
    ch00_it03 --> ch06_it04
    ch06_it05["ch06.it05: Disturbing Equilibrium: Le Châtelier as Q versus K"]
    ch06_it04 --> ch06_it05
    ch00_it05 --> ch06_it05
    ch06_it06["ch06.it06: Free Energy Meets Equilibrium"]
    ch06_it03 --> ch06_it06
    ch03_it03 --> ch06_it06
    ch00_it06 --> ch06_it06
    ch06_it07["ch06.it07: Temperature, Catalysts, and the Position of Equilibrium"]
    ch06_it05 --> ch06_it07
    ch06_it06 --> ch06_it07
    ch05_it06 --> ch06_it07
    ch00_it07 --> ch06_it07
    ch06_it08["ch06.it08: Kinetic versus Thermodynamic Control"]
    ch06_it07 --> ch06_it08
    ch05_it02 --> ch06_it08
    ch03_it01 --> ch06_it08
    ch07_it01["ch07.it01: Proton Transfer and Conjugate Pairs"]
    ch00_it01 --> ch07_it01
    ch06_it01 --> ch07_it01
    ch07_it02["ch07.it02: Water's Equilibrium and the pH Scale"]
    ch07_it01 --> ch07_it02
    ch06_it02 --> ch07_it02
    ch06_it07 --> ch07_it02
    ch00_it06 --> ch07_it02
    ch07_it03["ch07.it03: Strong, Weak, and Acid Constants"]
    ch07_it02 --> ch07_it03
    ch06_it03 --> ch07_it03
    ch07_it04["ch07.it04: pH of Acid, Base, and Salt Solutions"]
    ch07_it03 --> ch07_it04
    ch06_it04 --> ch07_it04
    ch07_it05["ch07.it05: Buffers"]
    ch07_it04 --> ch07_it05
    ch06_it05 --> ch07_it05
    ch00_it03 --> ch07_it05
    ch07_it06["ch07.it06: Titration Curves"]
    ch07_it05 --> ch07_it06
    ch00_it05 --> ch07_it06
    ch08_it01["ch08.it01: Oxidation Numbers and Electron Bookkeeping"]
    ch00_it01 --> ch08_it01
    ch00_it03 --> ch08_it01
    ch08_it02["ch08.it02: Balancing with Half-Reactions"]
    ch08_it01 --> ch08_it02
    ch07_it01 --> ch08_it02
    ch08_it03["ch08.it03: Galvanic Cells"]
    ch08_it02 --> ch08_it03
    ch00_it09 --> ch08_it03
    ch03_it01 --> ch08_it03
    ch08_it04["ch08.it04: Standard Cell Potentials"]
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Linking Voltage, Free Energy, and K"]
    ch08_it04 --> ch08_it05
    ch06_it06 --> ch08_it05
    ch03_it03 --> ch08_it05
    ch08_it06["ch08.it06: The Nernst Equation"]
    ch08_it05 --> ch08_it06
    ch06_it05 --> ch08_it06
    ch08_it07["ch08.it07: Electrolysis"]
    ch08_it06 --> ch08_it07
    ch00_it02 --> ch08_it07
    ch00_it09 --> ch08_it07
    ch08_it08["ch08.it08: Transfer I: Can It Go, How Far, How Fast?"]
    ch03_it02 --> ch08_it08
    ch05_it06 --> ch08_it08
    ch06_it08 --> ch08_it08
    ch08_it09["ch08.it09: Transfer II: Coupled Acid–Base and Redox Systems"]
    ch08_it08 --> ch08_it09
    ch08_it07 --> ch08_it09
    ch07_it06 --> ch08_it09
```

## Chapter 0: Pre-training: Particles, Counting, Energy, and Math Tools *(Pre-Training)*

Rebuild the tools every later chapter runs on: what particles are, how to count them, where energy goes, and how to read logs, slopes, arrangements, and voltage.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Particles, Bonds, and Phases | `conceptual` | Atoms, molecules, and ions, Bonds within particles versus attractions between particles, Phase labels (s, l, g, aq) as particle arrangements | - | Boiling water breaks the O–H bonds; Dissolved NaCl drifts around as intact NaCl molecules |
| `ch00.it02` | Counting Particles with Moles | `procedural` | Mole as a counting unit, Molar mass, Unit-tracked conversion among mass, moles, and particles | ch00.it01, Arithmetic with decimals, fractions, percentages, and negative numbers | Equal masses of different substances hold equal numbers of particles; A mole is a unit of mass |
| `ch00.it03` | Balanced Equations and Limiting Reactants | `procedural` | Balancing as conservation of atoms and charge, Coefficients as mole ratios, Limiting reactant | ch00.it02 | Changing subscripts is a valid way to balance; The reactant with the smaller mass is always limiting |
| `ch00.it04` | Energy, Temperature, and Heat at the Particle Scale | `conceptual` | Kinetic and potential energy of particles, Conservation of energy, Kelvin temperature versus heat as energy in transit | ch00.it01 | Heat and temperature are the same quantity; Pulling attracting particles apart releases energy |
| `ch00.it05` | Concentration, Gases, and Pressure | `mixed` | Molarity and dilution, Ideal gas law PV = nRT, Partial pressure | ch00.it02, ch00.it04, Rearranging a single equation to isolate one unknown | Diluting a solution reduces the moles of solute; Heavier gas molecules exert more partial pressure than the same number of light ones at equal T and V |
| `ch00.it06` | Exponentials and Logarithms | `procedural` | Powers of ten and scientific notation, log10 and ln as inverses of exponentiation, Log rules: products add, powers multiply | Arithmetic with decimals, fractions, percentages, and negative numbers | log(a + b) equals log a + log b; Doubling a number doubles its logarithm |
| `ch00.it07` | Slopes, Proportionality, and Straight-Line Plots | `procedural` | Slope as change in y per change in x, Direct versus inverse proportionality, Replotting data to fit y = mx + b | Reading values from a labeled table or x-y graph, Rearranging a single equation to isolate one unknown | Any two quantities that rise together are directly proportional; A curve has the same slope everywhere |
| `ch00.it08` | Counting Arrangements and Likelihood | `mixed` | Listing equally likely outcomes, Multiplication rule for independent choices, Probability as a fraction of outcomes | Arithmetic with decimals, fractions, percentages, and negative numbers | HHHH is less likely than the specific sequence HTHT; After a run of heads, tails is due |
| `ch00.it09` | Charge, Current, and Voltage | `conceptual` | Electric charge in coulombs, Current as charge per time, Voltage as energy per unit charge | ch00.it01, ch00.it04 | Current is used up as it goes around a circuit; Voltage is the amount of charge stored |

## Chapter 1: Enthalpy: Keeping the Energy Books

Every reaction is an energy ledger: draw a boundary, track what crosses it, and trace the balance back to bonds broken and formed.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | System, Surroundings, and the First Law | `conceptual` | System versus surroundings, Heat (q) and work (w) with sign convention, Expansion work w = −PΔV, First law ΔU = q + w | ch00.it04, ch00.it05 | Exothermic reactions create energy; Positive q means the system gave off heat |
| `ch01.it02` | Calorimetry: Measuring Reaction Heat | `procedural` | Specific heat capacity, q = mcΔT, Heat balance q_reaction = −q_surroundings | ch01.it01, ch00.it02 | If the water warms, the reaction absorbed heat; Equal heat raises every substance's temperature equally |
| `ch01.it03` | Enthalpy and Thermochemical Equations | `mixed` | Enthalpy change as heat at constant pressure, Exothermic versus endothermic energy-level diagrams, ΔH scales with coefficients and flips sign on reversal | ch01.it02, ch00.it03 | Doubling an equation's coefficients leaves ΔH unchanged; An exothermic reaction needs no energy input to get started |
| `ch01.it04` | Bond Enthalpies: Where Reaction Heat Comes From | `mixed` | Bond breaking absorbs energy and bond forming releases it, Average bond enthalpy, ΔH ≈ Σ(bonds broken) − Σ(bonds formed) | ch01.it03, ch00.it01 | Breaking a bond releases energy; A fuel alone stores the combustion heat, independent of oxygen and the product bonds |
| `ch01.it05` | State Functions and Hess's Law | `procedural` | State versus path functions, Hess's law, Reversing, scaling, and adding equations | ch01.it03 | Heat q is a state function in every process; Hess's-law steps must be the real reaction mechanism |
| `ch01.it06` | Standard Enthalpies of Formation | `procedural` | Standard state, Formation enthalpy ΔHf° (zero for elements in reference form), ΔH°rxn as products minus reactants | ch01.it05 | ΔHf° = 0 means an element contains no energy; Standard state is the same as gas STP at 0 °C |

## Chapter 2: Entropy: Why Things Spread Out

Direction comes from counting: processes run toward outcomes that can happen in overwhelmingly more ways, counting both system and surroundings.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Microstates: Why Spreading Out Wins | `conceptual` | Microstate versus macrostate, Multiplicity W, Dominance of the likeliest macrostate at large numbers | ch00.it01, ch00.it08 | Gas expands because particles seek empty space; Unmixing is forbidden by a force rather than being overwhelmingly improbable |
| `ch02.it02` | Entropy and the Spreading of Energy | `conceptual` | Boltzmann entropy S = kB ln W, Sharing energy packets among particles, Multiplicities multiply while entropies add | ch02.it01, ch00.it06, ch01.it01 | Entropy just means visible messiness; Entropy is a form of energy |
| `ch02.it03` | Predicting the Sign of the System's Entropy Change | `conceptual` | Entropy ordering of solid, liquid, and gas, Net change in moles of gas, Effects of mixing, dissolving, and heating | ch02.it02, ch00.it03 | Dissolving always increases entropy; More moles of product always means more entropy, whatever the phases |
| `ch02.it04` | Standard Molar Entropies | `procedural` | Third-law zero point, Standard molar entropy S°, ΔS°rxn as products minus reactants | ch02.it03, ch01.it06 | Elements have S° = 0, just as they have ΔHf° = 0; An ordered crystal has zero entropy even at room temperature |
| `ch02.it05` | The Second Law: System Plus Surroundings | `conceptual` | Total entropy change of system and surroundings, ΔSsurr = −ΔHsys/T, Spontaneity as ΔStotal > 0 | ch02.it04, ch01.it03 | A spontaneous process must raise the system's own entropy; Water freezing violates the second law |

## Chapter 3: Gibbs Free Energy: One Test for Spontaneity

ΔG repackages the second law into system-only quantities, turning enthalpy, entropy, and temperature into one direction test.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Building Gibbs Free Energy from the Second Law | `conceptual` | Gibbs energy G = H − TS, ΔG = ΔH − TΔS, ΔG < 0 as the direction test | ch02.it05, Rearranging a single equation to isolate one unknown | ΔG < 0 means the reaction is fast; Every exothermic reaction is spontaneous |
| `ch03.it02` | Temperature and the Four Sign Cases | `mixed` | Four sign combinations of ΔH and ΔS, Crossover temperature T = ΔH/ΔS, ΔG versus T as a straight line | ch03.it01, ch00.it07 | Endothermic processes can never be spontaneous; ΔH in kJ and ΔS in J/K can be combined without conversion |
| `ch03.it03` | Standard Free Energy and Its Limits | `mixed` | ΔG° from ΔGf° values or from ΔH° − TΔS°, Standard versus actual conditions, −ΔG as maximum non-expansion work | ch03.it02, ch01.it06, ch02.it04 | ΔG° decides direction at any concentrations; A real device can extract all of −ΔG as useful work |
| `ch03.it04` | Coupled Reactions | `conceptual` | Additivity of ΔG, Coupling through a shared intermediate | ch03.it03, ch01.it05 | Any nearby favorable reaction will drive an unfavorable one; ATP releases energy because breaking its phosphate bond releases energy |

## Chapter 4: Reaction Rates and Rate Laws

How fast is a separate question from whether: measure rates, then let experiments reveal how concentration and time control them.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Measuring Reaction Rate | `mixed` | Rate as concentration change per time, Coefficient-normalized rate, Average, instantaneous, and initial rate | ch00.it03, ch00.it05, ch00.it07 | Rate stays constant from start to finish; All species change equally fast regardless of coefficients |
| `ch04.it02` | The Collision Model | `conceptual` | Collision frequency depends on concentration and surface area, Reaction requires enough energy and a suitable orientation | ch04.it01, ch00.it04 | Every collision produces a reaction; Molecules react because they want lower energy |
| `ch04.it03` | Rate Laws from Initial-Rate Experiments | `procedural` | Rate law: rate = k[A]^m[B]^n, Experimentally determined reaction order, Method of initial rates, Units of k follow overall order | ch04.it01, ch04.it02, ch00.it06 | Orders equal the coefficients of the balanced equation; k changes when concentrations change |
| `ch04.it04` | Concentration over Time and Half-Life | `procedural` | Time-stepping a rate law, Linear plots for zeroth, first, and second order, Half-life | ch04.it03, ch00.it06, ch00.it07, Tracing a repeated update rule by hand (code-reading level) | Half-life is constant for every reaction order; After two half-lives a first-order reactant is gone |

## Chapter 5: Barriers, Mechanisms, and Catalysis

A rate law is a fingerprint of the molecular steps and energy barriers a reaction actually passes through.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Activation Energy and Energy Profiles | `conceptual` | Transition state, Forward and reverse activation energy, Barrier difference approximately equals ΔH | ch04.it02, ch01.it03, ch01.it04 | A more exothermic reaction must be faster; The transition state is an intermediate you could isolate |
| `ch05.it02` | Temperature and the Arrhenius Equation | `mixed` | Fraction of molecules with energy above Ea, Arrhenius equation k = A·e^(−Ea/RT), Plot of ln k versus 1/T has slope −Ea/R | ch05.it01, ch04.it03, ch00.it06, ch00.it07, ch00.it08 | Heating speeds reactions mainly through more frequent collisions; Raising temperature lowers the activation energy |
| `ch05.it03` | Elementary Steps and Mechanisms | `mixed` | Elementary step and molecularity, Elementary-step rate law follows molecularity, Intermediates in steps that sum to the overall equation | ch04.it03, ch05.it01 | The balanced overall equation shows what actually collides; An intermediate and a transition state are the same thing |
| `ch05.it04` | The Rate-Determining Step | `procedural` | Rate-determining step, Rate law from a slow first step, Testing a mechanism against data | ch05.it03 | A mechanism matching the rate law is thereby proven; The first step is always rate-determining |
| `ch05.it05` | Fast Pre-Equilibrium Mechanisms | `procedural` | Reversible elementary step, Pre-equilibrium condition: forward rate equals reverse rate, Eliminating an intermediate from the rate law | ch05.it04, Rearranging a single equation to isolate one unknown | Intermediate concentrations may stay in the final rate law; A fast reversible step stops once its rates balance |
| `ch05.it06` | Catalysis | `conceptual` | Alternative pathway with lower activation energy, Catalyst consumed then regenerated, Saturation of surfaces and enzymes | ch05.it02, ch05.it04 | A catalyst takes no part in the reaction; A catalyst changes the overall ΔH or ΔG |

## Chapter 6: Chemical Equilibrium and Reaction Control

Equilibrium is a balance of opposing rates, located by K and reachable from either side, and it differs from what you observe when kinetics is in control.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Dynamic Equilibrium | `conceptual` | Dynamic equilibrium of a closed system, Approach from either direction, K = kf/kr for an elementary reaction | ch05.it05, ch04.it04, Tracing a repeated update rule by hand (code-reading level) | At equilibrium the reaction has stopped; At equilibrium reactant and product concentrations are equal |
| `ch06.it02` | Writing and Transforming K | `mixed` | Equilibrium constant expression, Pure solids and liquids have activity 1, K under reversing, scaling, and adding equations | ch06.it01, ch00.it05 | A large K means the reaction is fast; Adding more solid shifts the equilibrium |
| `ch06.it03` | Reaction Quotient and Direction | `mixed` | Reaction quotient Q, Comparing Q with K to set direction | ch06.it02 | K changes when you start with different amounts; One value of K means one unique set of equilibrium concentrations |
| `ch06.it04` | ICE Tables | `procedural` | Initial–change–equilibrium table, One change variable scaled by coefficients, Small-x shortcut with a check, and successive approximation | ch06.it03, ch00.it03, Rearranging a single equation to isolate one unknown, Tracing a repeated update rule by hand (code-reading level) | Every species changes by the same x regardless of coefficients; Initial concentrations can go straight into K |
| `ch06.it05` | Disturbing Equilibrium: Le Châtelier as Q versus K | `conceptual` | Disturbances move Q while K holds at fixed T, Adding or removing species, Volume changes and inert gases | ch06.it04, ch00.it05 | Adding reactant changes K; The system always shifts until the disturbance is completely undone |
| `ch06.it06` | Free Energy Meets Equilibrium | `mixed` | ΔG = ΔG° + RT ln Q, ΔG° = −RT ln K, Equilibrium as the minimum of G along reaction progress | ch06.it03, ch03.it03, ch00.it06 | ΔG° = 0 at equilibrium; A positive ΔG° means no product forms at all |
| `ch06.it07` | Temperature, Catalysts, and the Position of Equilibrium | `mixed` | Temperature changes K in a direction set by ΔH, van 't Hoff plot of ln K versus 1/T, Catalysts speed the approach without changing K | ch06.it05, ch06.it06, ch05.it06, ch00.it07 | Heating raises yield because it raises rate; A catalyst shifts equilibrium toward products |
| `ch06.it08` | Kinetic versus Thermodynamic Control | `conceptual` | Kinetic control: the lowest barrier wins, Thermodynamic control: the lowest G dominates, Reversibility, time, and temperature select the regime, Metastability | ch06.it07, ch05.it02, ch03.it01 | The most stable product is always the major one; A mixture that shows no change must be at equilibrium |

## Chapter 7: Acids, Bases, and pH

Acid–base chemistry is equilibrium applied to proton transfer: find the dominant donor and acceptor, then solve.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Proton Transfer and Conjugate Pairs | `conceptual` | Acids donate and bases accept protons, Conjugate acid–base pairs, Amphoteric species | ch00.it01, ch06.it01 | A base must contain OH−; Bare H+ ions drift freely in water |
| `ch07.it02` | Water's Equilibrium and the pH Scale | `mixed` | Water autoionization and Kw, pH and pOH as negative logs, Neutrality as equal H3O+ and OH− | ch07.it01, ch06.it02, ch06.it07, ch00.it06 | Neutral always means pH 7; pH 2 is twice as acidic as pH 4 |
| `ch07.it03` | Strong, Weak, and Acid Constants | `conceptual` | Essentially complete ionization of strong acids and bases, Ka, Kb, and pKa, Ka × Kb = Kw for a conjugate pair | ch07.it02, ch06.it03 | Strong means concentrated; Every weak acid has a strong conjugate base |
| `ch07.it04` | pH of Acid, Base, and Salt Solutions | `procedural` | Finding the dominant equilibrium, Percent ionization and dilution, Acidic and basic salts | ch07.it03, ch06.it04 | Every salt solution is neutral; Diluting a weak acid lowers its percent ionization |
| `ch07.it05` | Buffers | `mixed` | Buffer as a weak conjugate pair, Henderson–Hasselbalch equation, Stoichiometry first, then equilibrium, Buffer capacity and range | ch07.it04, ch06.it05, ch00.it03 | A buffer holds pH perfectly constant; Any acid mixed with any base makes a buffer |
| `ch07.it06` | Titration Curves | `procedural` | Equivalence and half-equivalence points, Choosing the method by titration region, Indicator selection | ch07.it05, ch00.it05 | The equivalence point is always at pH 7; A weak acid needs less base than an equal number of moles of strong acid |

## Chapter 8: Redox, Electrochemistry, and Whole-System Transfer

Separating electron loss from gain turns free energy into voltage, and the final units demand every model at once on unseen systems.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Oxidation Numbers and Electron Bookkeeping | `mixed` | Oxidation as electron loss and reduction as gain, Oxidation numbers assigned by electronegativity, Oxidizing and reducing agents | ch00.it01, ch00.it03 | Oxidation requires oxygen; The oxidizing agent is the species that gets oxidized |
| `ch08.it02` | Balancing with Half-Reactions | `procedural` | Half-reactions, Balancing atoms and charge with H2O and H+ or OH−, Matching electrons lost and gained | ch08.it01, ch07.it01 | Balancing atoms alone is enough; Electrons may remain in the overall equation |
| `ch08.it03` | Galvanic Cells | `conceptual` | Separated half-cells route electrons through a wire, Anode for oxidation and cathode for reduction, Salt bridge and ion migration, Cell notation | ch08.it02, ch00.it09, ch03.it01 | Electrons travel through the salt bridge; The anode is always the positive terminal |
| `ch08.it04` | Standard Cell Potentials | `mixed` | Reduction potential relative to the hydrogen electrode, E°cell = E°cathode − E°anode, Potential does not scale with coefficients | ch08.it03 | Doubling a half-reaction doubles its E°; A single half-cell has an absolute, directly measurable voltage |
| `ch08.it05` | Linking Voltage, Free Energy, and K | `mixed` | Faraday constant, ΔG° = −nFE°, Converting E° to K | ch08.it04, ch06.it06, ch03.it03 | A positive E°cell marks a nonspontaneous reaction; n is the electrons of both half-reactions added together |
| `ch08.it06` | The Nernst Equation | `procedural` | Nernst equation E = E° − (RT/nF) ln Q, Concentration cells, Zero voltage at equilibrium | ch08.it05, ch06.it05 | A dead battery has run out of electrons; E° = 0 means a concentration cell can give no voltage |
| `ch08.it07` | Electrolysis | `mixed` | External voltage drives a nonspontaneous reaction, Charge to moles of electrons to mass, Competing reactions and overpotential | ch08.it06, ch00.it02, ch00.it09 | Electrode signs match those of a galvanic cell; Electrolyzing any aqueous salt plates out its metal |
| `ch08.it08` | Transfer I: Can It Go, How Far, How Fast? | `mixed` | Diagnostic order: direction, extent, then speed, Matching each question to a model and checking its conditions | ch03.it02, ch05.it06, ch06.it08 | Thermodynamics alone predicts what you will observe; A formula applies whether or not its conditions hold |
| `ch08.it09` | Transfer II: Coupled Acid–Base and Redox Systems | `mixed` | pH enters Q and shifts cell potential, Ordering simultaneous equilibria by dominance | ch08.it08, ch08.it07, ch07.it06 | pH has no effect on redox direction; A favorable cell potential guarantees rapid corrosion |
