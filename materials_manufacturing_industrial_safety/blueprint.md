# Course Blueprint: Materials, Manufacturing & Industrial Safety

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen structural failure, fabrication process choice, tolerance spec, or industrial-accident report, judge the material limits, process-volume economics, and safety-barrier gaps unaided.
- **Assumed Prerequisites:** basic arithmetic with fractions and percentages, rearranging a single equation, evaluating squares and square roots with a calculator, everyday experience of bending, snapping and heating objects
- **Detected Pre-Training Gaps:** Force, load, cross-sectional area and MPa units, Proportional, squared and square-root scaling, Reading slope, area under a curve and powers-of-ten axes without calculus, Work, stored elastic energy and energy release, Atoms, electrons, bonds, temperature (°C and kelvin) and states of matter, Stored hazards: flammable vapor, runaway reaction, toxic exposure and pressure

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Why a Stiletto Dents the Floor: Load Shared over Area"]
    ch00_it02["ch00.it02: Double It, Square It, Root It"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Reading a Curve Without Calculus"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Work and Stored Energy: What a Stretched Spring Holds"]
    ch00_it01 --> ch00_it04
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Atoms on Springs: Bonds, Heat and States of Matter"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: What Is Stored and What Lets It Out"]
    ch00_it04 --> ch00_it06
    ch00_it05 --> ch00_it06
    ch01_it01["ch01.it01: Broken Below the Limit: A Split Tanker, a Jetliner and a Paperclip"]
    ch00_it01 --> ch01_it01
    ch01_it02["ch01.it02: Pulling a Bar: Stress, Strain and Stiffness"]
    ch00_it01 --> ch01_it02
    ch00_it03 --> ch01_it02
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: The Point of No Return: Yield, Strength and Ductility"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Strong Is Not Tough"]
    ch00_it04 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Why a Spoon Bends and a Mug Shatters"]
    ch00_it05 --> ch01_it05
    ch01_it03 --> ch01_it05
    ch01_it06["ch01.it06: Tuning a Metal: Alloying, Working and Heat Treatment"]
    ch01_it04 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch01_it07["ch01.it07: Snapping Clips and Layered Fibers: Polymers and Composites"]
    ch00_it05 --> ch01_it07
    ch01_it04 --> ch01_it07
    ch02_it01["ch02.it01: Reading the Break: Ductile Tear or Brittle Snap?"]
    ch01_it03 --> ch02_it01
    ch01_it04 --> ch02_it01
    ch01_it05 --> ch02_it01
    ch02_it02["ch02.it02: Why Cracks Start at Corners and Holes"]
    ch00_it02 --> ch02_it02
    ch01_it02 --> ch02_it02
    ch01_it03 --> ch02_it02
    ch02_it03["ch02.it03: The Critical Crack: Energy Bookkeeping and Fracture Toughness"]
    ch00_it02 --> ch02_it03
    ch00_it04 --> ch02_it03
    ch01_it04 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Cold Steel and Welded Hulls: The Wartime Ship Fractures"]
    ch00_it05 --> ch02_it04
    ch01_it05 --> ch02_it04
    ch02_it01 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch03_it01["ch03.it01: The Comet's Hidden Clock: Fatigue"]
    ch01_it03 --> ch03_it01
    ch02_it02 --> ch03_it01
    ch02_it03 --> ch03_it01
    ch03_it02["ch03.it02: Counting Cycles: Fatigue Life and Inspection Intervals"]
    ch00_it03 --> ch03_it02
    ch02_it03 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Slow Flow Under Load: Creep"]
    ch00_it05 --> ch03_it03
    ch01_it03 --> ch03_it03
    ch01_it07 --> ch03_it03
    ch03_it04["ch03.it04: Metal Going Back to Ore: Corrosion"]
    ch00_it05 --> ch03_it04
    ch01_it02 --> ch03_it04
    ch01_it05 --> ch03_it04
    ch03_it05["ch03.it05: Stress Plus Environment: Corrosion Cracking and Hydrogen"]
    ch01_it06 --> ch03_it05
    ch02_it03 --> ch03_it05
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: Failure Detective: Diagnose an Unseen Break"]
    ch02_it01 --> ch03_it06
    ch02_it04 --> ch03_it06
    ch03_it02 --> ch03_it06
    ch03_it03 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch04_it01["ch04.it01: One Bracket, Three Routes"]
    ch00_it05 --> ch04_it01
    ch04_it02["ch04.it02: Pay Once or Pay Every Time: Unit Cost"]
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: The Crossover Volume: When a Mold Pays for Itself"]
    ch00_it03 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Why 3D Printing Does Not Scale Like Injection Molding"]
    ch01_it07 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: The Costs the Quote Leaves Out"]
    ch04_it03 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch05_it01["ch05.it01: Freezing Metal: Why Castings Hide Voids"]
    ch00_it05 --> ch05_it01
    ch02_it02 --> ch05_it01
    ch03_it01 --> ch05_it01
    ch04_it01 --> ch05_it01
    ch05_it02["ch05.it02: Squeezed or Cut: Forging, Machining and Surface History"]
    ch01_it06 --> ch05_it02
    ch03_it01 --> ch05_it02
    ch04_it01 --> ch05_it02
    ch05_it03["ch05.it03: Weak Between Layers: Printed Parts Under Load"]
    ch01_it07 --> ch05_it03
    ch03_it01 --> ch05_it03
    ch04_it04 --> ch05_it03
    ch05_it01 --> ch05_it03
    ch05_it04["ch05.it04: Welds and Joints: The Zone Beside the Seam"]
    ch01_it06 --> ch05_it04
    ch02_it04 --> ch05_it04
    ch03_it05 --> ch05_it04
    ch05_it02 --> ch05_it04
    ch05_it05["ch05.it05: Finding Flaws Before They Find You"]
    ch02_it03 --> ch05_it05
    ch05_it01 --> ch05_it05
    ch05_it03 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch06_it01["ch06.it01: Why the Lid Will Not Close: Variation and Tolerance"]
    ch04_it01 --> ch06_it01
    ch06_it02["ch06.it02: Shaft Meets Hole: Fits and Thermal Growth"]
    ch00_it05 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Stack-Up: Small Errors Along a Chain"]
    ch06_it01 --> ch06_it03
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Can the Process Hold It? Spread and Centering"]
    ch00_it03 --> ch06_it04
    ch06_it01 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: The Price of Precision"]
    ch04_it05 --> ch06_it05
    ch05_it01 --> ch06_it05
    ch05_it02 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch06_it06["ch06.it06: Process Verdicts: Screen, Cost, Then Stress-Test"]
    ch03_it06 --> ch06_it06
    ch05_it05 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch07_it01["ch07.it01: Bhopal: The Night the Safeguards Were Down"]
    ch00_it06 --> ch07_it01
    ch07_it02["ch07.it02: Swiss Cheese: Active Errors and Latent Holes"]
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Piper Alpha: The Valve No One on Shift Knew Was Gone"]
    ch00_it06 --> ch07_it03
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Flixborough: The Temporary Pipe"]
    ch03_it05 --> ch07_it04
    ch07_it02 --> ch07_it04
    ch07_it05["ch07.it05: Texas City: Good Injury Numbers, Deadly Process"]
    ch07_it02 --> ch07_it05
    ch07_it03 --> ch07_it05
    ch08_it01["ch08.it01: Which Safeguard Is Stronger?"]
    ch07_it04 --> ch08_it01
    ch07_it05 --> ch08_it01
    ch08_it02["ch08.it02: Independent or Illusory? Shared Causes and Dormant Failures"]
    ch07_it02 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: The Bow-Tie: Before and After Loss of Control"]
    ch07_it02 --> ch08_it03
    ch08_it01 --> ch08_it03
    ch08_it04["ch08.it04: Why Ticked Boxes Do Not Stop a Blast"]
    ch07_it05 --> ch08_it04
    ch08_it02 --> ch08_it04
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Challenger and the Cold Seal: Drifting into Danger"]
    ch01_it07 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Audit an Unseen Accident Report"]
    ch08_it01 --> ch08_it06
    ch08_it02 --> ch08_it06
    ch08_it03 --> ch08_it06
    ch08_it04 --> ch08_it06
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: Capstone: One Case, Every Lens"]
    ch03_it06 --> ch08_it07
    ch06_it06 --> ch08_it07
    ch08_it06 --> ch08_it07
```

## Chapter 0: Foundations: Loads, Curves, Energy, Atoms and Hazards *(Pre-Training)*

The minimum physics, graph-reading and hazard vocabulary needed to reason about any failure, process or accident.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Why a Stiletto Dents the Floor: Load Shared over Area | `mixed` | Force and the newton, Cross-sectional area, Load per area (N/mm² = MPa) | basic arithmetic with fractions and percentages, rearranging a single equation | A bigger force always means harsher loading, whatever area carries it | - |
| `ch00.it02` | Double It, Square It, Root It | `procedural` | Proportional scaling, Square-law scaling, Square-root scaling | ch00.it01, evaluating squares and square roots with a calculator | Doubling a dimension doubles everything that depends on it | - |
| `ch00.it03` | Reading a Curve Without Calculus | `procedural` | Slope as rise over run, Area under a curve by counting squares, Powers-of-ten axis | ch00.it02 | A curve's highest point is the only thing it tells you; Equal spacing on any axis means equal additions | - |
| `ch00.it04` | Work and Stored Energy: What a Stretched Spring Holds | `conceptual` | Work (force × distance), Stored elastic energy, Energy release | ch00.it01, ch00.it03 | Energy stored in a loaded part simply vanishes when it breaks | - |
| `ch00.it05` | Atoms on Springs: Bonds, Heat and States of Matter | `conceptual` | Atoms, electrons and ions, Atomic bonds as springs, Temperature as atomic motion (°C and kelvin), Melting, solidifying and boiling | ch00.it04 | Atoms in a solid sit perfectly still | - |
| `ch00.it06` | What Is Stored and What Lets It Out | `mixed` | Fire triangle and flammable vapor, Runaway heat-releasing reaction, Toxic exposure (concentration and duration), Stored pressure | ch00.it04, ch00.it05 | An apparently empty tank holds no hazard; Only the liquid matters for fire risk, not the vapor above it | - |

## Chapter 1: Bend or Snap: What a Material Limit Is

Start from parts that broke, then name which limit each one crossed and why its atoms allowed it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Broken Below the Limit: A Split Tanker, a Jetliner and a Paperclip | `conceptual` | Design load, Failure below the design load, Sudden vs. warning-giving failure | ch00.it01, everyday experience of bending, snapping and heating objects | Anything that broke must have been loaded past what it was built for | - |
| `ch01.it02` | Pulling a Bar: Stress, Strain and Stiffness | `mixed` | Stress, Strain, Elastic modulus (stiffness) | ch00.it01, ch00.it03, ch01.it01 | A stiffer material is necessarily a stronger one | - |
| `ch01.it03` | The Point of No Return: Yield, Strength and Ductility | `conceptual` | Yield strength, Tensile strength, Ductility | ch01.it02 | Yielding and breaking happen at the same stress; A yielded part returns to its original shape once unloaded | - |
| `ch01.it04` | Strong Is Not Tough | `conceptual` | Toughness (energy absorbed before breaking), Hardness, Strength–toughness trade-off | ch00.it04, ch01.it03 | Stronger materials are always tougher; A harder part is harder to break | `comparison`: Two same-size steel bars after the same hammer blow: a hardened, high-strength one snapped with no visible bend, and a softer one deeply bent but still in one piece. |
| `ch01.it05` | Why a Spoon Bends and a Mug Shatters | `conceptual` | Crystal grains and boundaries, Dislocation slip, Brittleness where slip cannot occur | ch00.it05, ch01.it03 | Metals bend because their atomic bonds are weak | `metaphor_illustration`: A heavy rug moved by pushing a small ruck across it, beside a crystal lattice where an extra half-row of atoms migrates so that slip happens one row at a time. |
| `ch01.it06` | Tuning a Metal: Alloying, Working and Heat Treatment | `mixed` | Alloying, Work hardening, Quench and temper, Grain refinement | ch01.it04, ch01.it05 | Heat treatment makes steel better in every property at once | - |
| `ch01.it07` | Snapping Clips and Layered Fibers: Polymers and Composites | `mixed` | Polymer chains, Glass transition temperature, Direction-dependent strength (anisotropy) | ch00.it05, ch01.it04 | A plastic behaves the same at every temperature; A fiber composite is equally strong in all directions | - |

## Chapter 2: Without Warning: Cracks and Brittle Fracture

Flaws, sharp corners and cold can let a crack race through steel while the average stress still looks safe.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Reading the Break: Ductile Tear or Brittle Snap? | `mixed` | Ductile fracture signature, Brittle fracture signature, Fracture origin | ch01.it03, ch01.it04, ch01.it05 | Once a part is in two pieces, all breaks look alike | `comparison`: Close-ups side by side: a necked cup-and-cone ductile break with a dull fibrous center, and a flat glinting brittle break with chevron ridges pointing back to the origin. |
| `ch02.it02` | Why Cracks Start at Corners and Holes | `conceptual` | Force-flow crowding, Stress concentration factor (peak ÷ average), Notch sharpness | ch00.it02, ch01.it02, ch01.it03 | A hole weakens a part only by the material it removes | - |
| `ch02.it03` | The Critical Crack: Energy Bookkeeping and Fracture Toughness | `mixed` | Energy released vs. energy to extend a crack, Critical crack size, Fracture toughness | ch00.it02, ch00.it04, ch01.it04, ch02.it02 | A tiny flaw is harmless whatever the stress; High yield strength guarantees crack tolerance | - |
| `ch02.it04` | Cold Steel and Welded Hulls: The Wartime Ship Fractures | `conceptual` | Ductile-to-brittle transition temperature, Impact (Charpy) test, Welded vs. riveted crack paths | ch00.it05, ch01.it05, ch02.it01, ch02.it03 | A steel that is tough in a warm lab is tough in any service | - |

## Chapter 3: Slow Killers: Fatigue, Creep and Corrosion

Repetition, heat and environment quietly eat the margin, so the final load is rarely the whole story.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | The Comet's Hidden Clock: Fatigue | `conceptual` | Cyclic loading, Crack initiation and stepwise growth, Sudden final fracture | ch01.it03, ch02.it02, ch02.it03 | A load below yield can be repeated forever without damage | `annotated_object`: A broken shaft face showing a tiny origin at a keyway corner, beach marks spreading from it, and the rough final zone that gave way in one cycle. |
| `ch03.it02` | Counting Cycles: Fatigue Life and Inspection Intervals | `procedural` | S–N curve, Endurance limit, Damage-tolerant inspection interval | ch00.it03, ch02.it03, ch03.it01 | Every metal has a stress below which it never fatigues | - |
| `ch03.it03` | Slow Flow Under Load: Creep | `conceptual` | Creep, Service temperature relative to melting or glass transition | ch00.it05, ch01.it03, ch01.it07 | A constant load that a part survives today it will survive indefinitely | - |
| `ch03.it04` | Metal Going Back to Ore: Corrosion | `conceptual` | Corrosion cell (anode, cathode, electrolyte), Galvanic couple, Section loss raises stress | ch00.it05, ch01.it02, ch01.it05 | Rust is only cosmetic; Stainless steel cannot corrode | - |
| `ch03.it05` | Stress Plus Environment: Corrosion Cracking and Hydrogen | `mixed` | Stress corrosion cracking, Hydrogen embrittlement, Susceptibility rising with strength | ch01.it06, ch02.it03, ch03.it04 | Upgrading to a higher-strength bolt is always safer | - |
| `ch03.it06` | Failure Detective: Diagnose an Unseen Break | `procedural` | Evidence-to-mechanism matching, Root cause vs. final trigger, Discriminating evidence still needed | ch02.it01, ch02.it04, ch03.it02, ch03.it03, ch03.it05 | Whatever load was on the part when it broke is the root cause | - |

## Chapter 4: Carve, Pour or Stack: Process–Volume Economics

The cheapest route depends on how many you need, because tooling is paid once and machine time is paid on every part.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | One Bracket, Three Routes | `conceptual` | Machining (subtractive), Casting (formative), Additive manufacturing | ch00.it05, everyday experience of bending, snapping and heating objects | The best process is set by the part's shape, whatever the quantity | `comparison`: The same L-bracket three ways: carved from a solid block amid a pile of chips, lifted from a split mold with its feed stub attached, and growing layer by layer on a print bed with supports. |
| `ch04.it02` | Pay Once or Pay Every Time: Unit Cost | `procedural` | Fixed cost (tooling, setup, programming), Variable cost per part, Unit cost = fixed ÷ quantity + variable | rearranging a single equation, ch04.it01 | Each process has one price per part | - |
| `ch04.it03` | The Crossover Volume: When a Mold Pays for Itself | `procedural` | Crossover quantity, Tooling premium ÷ saving per part | ch00.it03, ch04.it02 | The route with the lower per-part cost is cheaper at any quantity | - |
| `ch04.it04` | Why 3D Printing Does Not Scale Like Injection Molding | `conceptual` | Injection molding cycle and cavities, Per-part machine time, Extra machines add capacity, not savings | ch01.it07, ch04.it03 | 3D printing scales like injection molding; No tooling means cheapest at every volume | `comparison`: One printer nozzle still tracing a single part beside an injection mold opening to drop a whole multi-cavity shot onto a pile of identical parts. |
| `ch04.it05` | The Costs the Quote Leaves Out | `mixed` | Material utilization (buy-to-fly ratio), Secondary finishing operations, Lead time and design-change risk | ch04.it03, ch04.it04 | The quoted process price is the whole cost of the part | - |

## Chapter 5: What Making Leaves Behind: Defects, Grain and Joints

Every process writes voids, grain direction, layers or heat-altered zones into a part, so choosing a process also chooses its material limits.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Freezing Metal: Why Castings Hide Voids | `conceptual` | Solidification shrinkage, Porosity at hot spots, Risers and even section thickness | ch00.it05, ch02.it02, ch03.it01, ch04.it01 | A casting that looks sound outside is sound inside | - |
| `ch05.it02` | Squeezed or Cut: Forging, Machining and Surface History | `conceptual` | Forging and grain flow, Surface finish, Residual (locked-in) stress | ch01.it06, ch03.it01, ch04.it01 | Same shape and alloy means same fatigue life | - |
| `ch05.it03` | Weak Between Layers: Printed Parts Under Load | `conceptual` | Build-direction anisotropy, Lack-of-fusion flaws, Post-processing (heat treatment, hot isostatic pressing) | ch01.it07, ch03.it01, ch04.it04, ch05.it01 | A printed metal part matches a machined one in every direction | - |
| `ch05.it04` | Welds and Joints: The Zone Beside the Seam | `conceptual` | Fusion weld and heat-affected zone, Weld-toe flaws and residual stress, Bolted and riveted alternatives | ch01.it06, ch02.it04, ch03.it05, ch05.it02 | A weld is as tough as the parent metal everywhere | `annotated_object`: Weld cross-section showing deposited weld metal, the band of altered grains on each side, untouched parent plate, and a small crack starting at the weld toe. |
| `ch05.it05` | Finding Flaws Before They Find You | `mixed` | Non-destructive testing methods, Detection limit, Margin between detectable and critical flaw | ch02.it03, ch05.it01, ch05.it03, ch05.it04 | A part that passed inspection has no flaws | - |

## Chapter 6: No Two Parts Alike: Tolerances, Fits and Capability

A tolerance is a demand that the process must be able to meet and the budget must be willing to pay for.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Why the Lid Will Not Close: Variation and Tolerance | `conceptual` | Manufacturing variation, Nominal size and tolerance limits, Measurement uncertainty | basic arithmetic with fractions and percentages, ch04.it01 | A correctly set machine makes identical parts; A dimension written as 20.00 mm is exact | - |
| `ch06.it02` | Shaft Meets Hole: Fits and Thermal Growth | `mixed` | Clearance fit, Interference fit, Thermal expansion | ch00.it05, ch06.it01 | A tolerance matters only for its own part, not for how parts mate | - |
| `ch06.it03` | Stack-Up: Small Errors Along a Chain | `procedural` | Dimension chain, Worst-case stack-up, Random cancellation vs. one-sided drift | ch06.it01, ch06.it02 | If every part is in tolerance, the assembly must be; Errors reliably cancel out | - |
| `ch06.it04` | Can the Process Hold It? Spread and Centering | `mixed` | Histogram of measured parts, Capability (tolerance width ÷ process spread), Centering (room to the nearest limit) | ch00.it03, ch06.it01, ch06.it03 | If the average part is on target, the process meets the spec | `metaphor_illustration`: Three dartboards with a ring marking the tolerance: a tight cluster off-center, a wide scatter centered, and a tight centered cluster. |
| `ch06.it05` | The Price of Precision | `conceptual` | Cost escalation with tighter tolerance, Achievable tolerance by process route, Function-driven tolerancing | ch04.it05, ch05.it01, ch05.it02, ch06.it04 | Tighter tolerances always make a better product | - |
| `ch06.it06` | Process Verdicts: Screen, Cost, Then Stress-Test | `procedural` | Must-meet screening (limits, geometry, tolerance), Cost ranking of surviving routes, Flip conditions | ch03.it06, ch05.it05, ch06.it05 | The lowest unit cost decides the process | - |

## Chapter 7: Holes in the Cheese: How Process Disasters Happen

Catastrophes happen when a hazard finds gaps lined up across several safeguards, many opened long before the day itself.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Bhopal: The Night the Safeguards Were Down | `conceptual` | Hazard, Barrier (safeguard), Several barriers failing together | ch00.it06 | A disaster has one cause, usually the last person who touched something | `annotated_object`: Simplified plant layout around the reacting storage tank, each safeguard drawn in place and tagged: refrigeration shut off, flare disconnected, scrubber on standby, water spray falling short of the release height. |
| `ch07.it02` | Swiss Cheese: Active Errors and Latent Holes | `conceptual` | Swiss cheese model, Active failure, Latent condition | ch07.it01 | Accidents are caused by careless front-line operators; The holes in safeguards are fixed and visible | `metaphor_illustration`: Upright cheese slices standing for safeguards, holes of differing size that drift or grow, and a hazard arrow passing only where holes momentarily align. |
| `ch07.it03` | Piper Alpha: The Valve No One on Shift Knew Was Gone | `mixed` | Permit to work, Energy isolation and lockout, Shift handover | ch00.it06, ch07.it02 | A signed permit means the equipment is safe | - |
| `ch07.it04` | Flixborough: The Temporary Pipe | `conceptual` | Management of change, Temporary modification, Competent independent review | ch03.it05, ch07.it02 | A temporary fix needs less engineering review than a permanent change | - |
| `ch07.it05` | Texas City: Good Injury Numbers, Deadly Process | `conceptual` | Process safety vs. personal safety, Lagging injury metrics, Facility siting | ch07.it02, ch07.it03 | A low injury rate shows the plant is safe from catastrophe | - |

## Chapter 8: Judging Barriers: From Checklists to Real Protection

Rank safeguards by strength, independence and health, then audit unseen cases for the gaps a compliant paper trail can hide.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Which Safeguard Is Stronger? | `conceptual` | Hierarchy of controls, Inherently safer design, Passive, active and procedural barriers | ch07.it04, ch07.it05 | Training and protective equipment are as good as removing the hazard | - |
| `ch08.it02` | Independent or Illusory? Shared Causes and Dormant Failures | `conceptual` | Barrier independence, Common-cause failure, Proof testing of dormant safeguards | ch07.it02, ch08.it01 | Every added safeguard multiplies protection | - |
| `ch08.it03` | The Bow-Tie: Before and After Loss of Control | `procedural` | Top event, Preventive barriers, Mitigating barriers | ch07.it02, ch08.it01 | Every safeguard prevents the event; none merely limits the harm | - |
| `ch08.it04` | Why Ticked Boxes Do Not Stop a Blast | `conceptual` | Compliance vs. barrier health, Leading indicators, Field verification of critical barriers | ch07.it05, ch08.it02, ch08.it03 | Compliance checklists prevent catastrophic industrial accidents | `comparison`: An audit binder with every box ticked beside the same plant's control panel with a taped-over warning lamp and a jumper wire bypassing an interlock. |
| `ch08.it05` | Challenger and the Cold Seal: Drifting into Danger | `conceptual` | Normalization of deviance, Reversed burden of proof, Stop-work authority | ch01.it07, ch08.it04 | A deviation that has not hurt anyone yet is acceptable | - |
| `ch08.it06` | Audit an Unseen Accident Report | `procedural` | Barrier-gap reconstruction, Immediate vs. systemic causes, Testing recommendation strength | ch08.it01, ch08.it02, ch08.it03, ch08.it04, ch08.it05 | Retraining the operator is an adequate corrective action | - |
| `ch08.it07` | Capstone: One Case, Every Lens | `procedural` | Cross-domain causal chain, Stated confidence and evidence gaps | ch03.it06, ch06.it06, ch08.it06 | Each failure belongs to exactly one discipline | - |
