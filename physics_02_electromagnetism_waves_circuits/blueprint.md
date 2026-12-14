# Course Blueprint: Physics 02 — Electromagnetism, Waves & Circuits

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen electrostatics, DC/AC circuit, magnetic-induction, or wave-optics problem, reason from fields, conservation of charge/energy, and Maxwell-Faraday causality to compute circuit/field behavior unaided.
- **Assumed Prerequisites:** Arithmetic with signed numbers, fractions and ratios, Rearranging a single equation to isolate one unknown, Reading values and trends from an x-y graph, Squares, square roots and whole-number powers, Running and reading a short Python script
- **Detected Pre-Training Gaps:** SI units, metric prefixes, scientific notation and scaling, Right-triangle trigonometry, radians and sphere/cylinder geometry, Vectors, dot and cross products, torque, Velocity, acceleration, Newton's laws and circular motion, Derivatives as rates of change and the derivative rules used here, Integrals as accumulation and basic antiderivatives, Exponentials, natural logarithms and first-order rate equations, Work, path sums, potential energy and energy conservation, Sinusoids and simple harmonic motion, Simultaneous linear equations

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Physics | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Units, Prefixes & Scaling Sense"]
    ch00_it02["ch00.it02: Triangles, Radians & Round-Object Geometry"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Vectors: Arrows You Can Add"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Rates of Change: Derivatives from a Stopwatch"]
    ch00_it01 --> ch00_it04
    ch00_it05["ch00.it05: Force, Acceleration & Circular Motion"]
    ch00_it03 --> ch00_it05
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Dot Product, Cross Product & Torque"]
    ch00_it03 --> ch00_it06
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: The Derivative Rules This Course Uses"]
    ch00_it02 --> ch00_it07
    ch00_it04 --> ch00_it07
    ch00_it08["ch00.it08: Accumulation: Integrals as Sums of Slivers"]
    ch00_it04 --> ch00_it08
    ch00_it09["ch00.it09: Exponentials & Natural Logarithms"]
    ch00_it07 --> ch00_it09
    ch00_it10["ch00.it10: Undoing Rates: The Antiderivatives You Need"]
    ch00_it07 --> ch00_it10
    ch00_it08 --> ch00_it10
    ch00_it09 --> ch00_it10
    ch00_it11["ch00.it11: Self-Limiting Change: First-Order Rate Equations"]
    ch00_it09 --> ch00_it11
    ch00_it10 --> ch00_it11
    ch00_it12["ch00.it12: Work, Path Sums & Energy Conservation"]
    ch00_it05 --> ch00_it12
    ch00_it06 --> ch00_it12
    ch00_it10 --> ch00_it12
    ch00_it13["ch00.it13: Oscillation: Sinusoids & Simple Harmonic Motion"]
    ch00_it05 --> ch00_it13
    ch00_it07 --> ch00_it13
    ch00_it12 --> ch00_it13
    ch00_it14["ch00.it14: Simultaneous Equations Without Guesswork"]
    ch01_it01["ch01.it01: Charge: Two Signs, Counted & Conserved"]
    ch00_it01 --> ch01_it01
    ch01_it02["ch01.it02: Conductors, Insulators & Induced Charge"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Coulomb's Law & Superposition of Forces"]
    ch00_it03 --> ch01_it03
    ch00_it05 --> ch01_it03
    ch01_it01 --> ch01_it03
    ch01_it04["ch01.it04: The Electric Field: A Property of Each Point in Space"]
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Adding Fields: Field Maps & the Dipole"]
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Charged Rings & Rods: Slice, Then Integrate"]
    ch00_it10 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch01_it07["ch01.it07: Electric Flux: Field Through a Surface"]
    ch00_it06 --> ch01_it07
    ch00_it08 --> ch01_it07
    ch01_it05 --> ch01_it07
    ch01_it08["ch01.it08: Gauss's Law: Enclosed Charge Fixes Net Flux"]
    ch00_it02 --> ch01_it08
    ch01_it07 --> ch01_it08
    ch01_it09["ch01.it09: Symmetry Shortcuts: Sphere, Line & Plane"]
    ch01_it06 --> ch01_it09
    ch01_it08 --> ch01_it09
    ch02_it01["ch02.it01: Voltage: Electric Energy per Unit Charge"]
    ch00_it12 --> ch02_it01
    ch01_it04 --> ch02_it01
    ch02_it02["ch02.it02: Field and Potential: Sum Forward, Slope Back"]
    ch00_it10 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Potential from Many Charges & Assembly Energy"]
    ch01_it06 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Conductors in Electrostatic Equilibrium"]
    ch01_it02 --> ch02_it04
    ch01_it08 --> ch02_it04
    ch02_it02 --> ch02_it04
    ch02_it05["ch02.it05: Capacitance: Holding Separated Charge"]
    ch01_it09 --> ch02_it05
    ch02_it02 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: Energy Stored in the Field"]
    ch00_it10 --> ch02_it06
    ch02_it05 --> ch02_it06
    ch02_it07["ch02.it07: Dielectrics: Matter Inside the Gap"]
    ch01_it02 --> ch02_it07
    ch02_it06 --> ch02_it07
    ch02_it08["ch02.it08: Capacitors in Series & Parallel"]
    ch02_it04 --> ch02_it08
    ch02_it05 --> ch02_it08
    ch03_it01["ch03.it01: Current: Charge in Motion"]
    ch00_it04 --> ch03_it01
    ch01_it02 --> ch03_it01
    ch02_it04 --> ch03_it01
    ch03_it02["ch03.it02: Resistance, Resistivity & Ohm's Law"]
    ch02_it02 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Sources, EMF & Power"]
    ch00_it12 --> ch03_it03
    ch02_it01 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Junction Rule: Charge Does Not Pile Up at a Node"]
    ch01_it01 --> ch03_it04
    ch03_it01 --> ch03_it04
    ch03_it05["ch03.it05: Loop Rule: Voltage Changes Sum to Zero"]
    ch02_it02 --> ch03_it05
    ch03_it03 --> ch03_it05
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: Series, Parallel & Dividers Derived"]
    ch03_it04 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: Multi-Loop Circuits, Systematically"]
    ch00_it14 --> ch03_it07
    ch03_it05 --> ch03_it07
    ch03_it06 --> ch03_it07
    ch03_it08["ch03.it08: Thévenin Equivalents & Real Meters"]
    ch03_it07 --> ch03_it08
    ch03_it09["ch03.it09: RC Charging: A Circuit with Memory"]
    ch00_it11 --> ch03_it09
    ch02_it05 --> ch03_it09
    ch03_it05 --> ch03_it09
    ch03_it10["ch03.it10: Discharge, Switching & Energy Accounting"]
    ch02_it06 --> ch03_it10
    ch03_it08 --> ch03_it10
    ch03_it09 --> ch03_it10
    ch03_it11["ch03.it11: RC Delay in Digital Logic"]
    ch00_it09 --> ch03_it11
    ch02_it08 --> ch03_it11
    ch03_it10 --> ch03_it11
    ch04_it01["ch04.it01: Magnetic Force on a Moving Charge"]
    ch00_it06 --> ch04_it01
    ch00_it12 --> ch04_it01
    ch01_it04 --> ch04_it01
    ch04_it02["ch04.it02: Circles, Helices & Crossed Fields"]
    ch00_it05 --> ch04_it02
    ch02_it01 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Forces & Torques on Current Loops"]
    ch00_it06 --> ch04_it03
    ch03_it01 --> ch04_it03
    ch04_it01 --> ch04_it03
    ch04_it04["ch04.it04: Currents Make Fields: Biot–Savart"]
    ch00_it10 --> ch04_it04
    ch01_it06 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Ampère's Law & Solenoids"]
    ch00_it12 --> ch04_it05
    ch01_it09 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch04_it06["ch04.it06: Magnetic Flux, No Monopoles & Magnets"]
    ch01_it07 --> ch04_it06
    ch04_it03 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch05_it01["ch05.it01: Faraday's Law: Change Makes EMF"]
    ch00_it07 --> ch05_it01
    ch03_it03 --> ch05_it01
    ch04_it06 --> ch05_it01
    ch05_it02["ch05.it02: Lenz's Law: Direction from Energy Conservation"]
    ch04_it03 --> ch05_it02
    ch04_it04 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Motional EMF & Generators"]
    ch00_it13 --> ch05_it03
    ch04_it01 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Induced Electric Fields: When the Loop Rule Breaks"]
    ch02_it02 --> ch05_it04
    ch03_it05 --> ch05_it04
    ch05_it02 --> ch05_it04
    ch05_it05["ch05.it05: Inductance & Magnetic Energy"]
    ch02_it06 --> ch05_it05
    ch04_it05 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: RL Transients & the Inductive Kick"]
    ch00_it11 --> ch05_it06
    ch03_it10 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch05_it07["ch05.it07: LC Oscillation & Damped RLC"]
    ch00_it13 --> ch05_it07
    ch03_it10 --> ch05_it07
    ch05_it05 --> ch05_it07
    ch06_it01["ch06.it01: Alternating Sources & RMS"]
    ch00_it10 --> ch06_it01
    ch00_it13 --> ch06_it01
    ch03_it03 --> ch06_it01
    ch06_it02["ch06.it02: Phasors: Sinusoids as Rotating Arrows"]
    ch00_it03 --> ch06_it02
    ch00_it13 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Reactance: R, C & L Under AC"]
    ch00_it07 --> ch06_it03
    ch03_it09 --> ch06_it03
    ch05_it05 --> ch06_it03
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Series RLC: Impedance & Phase Angle"]
    ch00_it02 --> ch06_it04
    ch03_it05 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Parallel AC Branches: Add Current Arrows"]
    ch03_it04 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch06_it06["ch06.it06: Resonance, Quality Factor & Power Factor"]
    ch05_it07 --> ch06_it06
    ch06_it01 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch06_it07["ch06.it07: RC & RL Filters"]
    ch03_it06 --> ch06_it07
    ch03_it11 --> ch06_it07
    ch06_it04 --> ch06_it07
    ch06_it08["ch06.it08: Transformers & Power Delivery"]
    ch03_it03 --> ch06_it08
    ch05_it05 --> ch06_it08
    ch06_it01 --> ch06_it08
    ch07_it01["ch07.it01: Displacement Current: Repairing Ampère"]
    ch01_it07 --> ch07_it01
    ch02_it05 --> ch07_it01
    ch03_it09 --> ch07_it01
    ch04_it05 --> ch07_it01
    ch07_it02["ch07.it02: Maxwell's Four Laws as One System"]
    ch01_it08 --> ch07_it02
    ch04_it06 --> ch07_it02
    ch05_it04 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Traveling Waves: Shapes That Move"]
    ch00_it07 --> ch07_it03
    ch00_it13 --> ch07_it03
    ch07_it04["ch07.it04: From Maxwell to Light"]
    ch07_it02 --> ch07_it04
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Sources of Radiation & the Spectrum"]
    ch05_it07 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Energy Flow: Intensity & the Poynting Vector"]
    ch02_it06 --> ch07_it06
    ch05_it05 --> ch07_it06
    ch06_it01 --> ch07_it06
    ch07_it04 --> ch07_it06
    ch07_it07["ch07.it07: Polarization"]
    ch00_it06 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch08_it01["ch08.it01: Superposition & Coherence"]
    ch06_it02 --> ch08_it01
    ch07_it03 --> ch08_it01
    ch07_it06 --> ch08_it01
    ch08_it02["ch08.it02: Reflection & Refraction from Wavefronts"]
    ch00_it02 --> ch08_it02
    ch07_it04 --> ch08_it02
    ch08_it03["ch08.it03: Young's Double Slit"]
    ch00_it02 --> ch08_it03
    ch08_it01 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Thin-Film Colors"]
    ch08_it01 --> ch08_it04
    ch08_it02 --> ch08_it04
    ch08_it05["ch08.it05: Single-Slit Diffraction"]
    ch06_it02 --> ch08_it05
    ch08_it03 --> ch08_it05
    ch08_it06["ch08.it06: Gratings & the Limit of Resolution"]
    ch08_it03 --> ch08_it06
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: Capstone: Diagnose the Regime, Then Solve"]
    ch02_it04 --> ch08_it07
    ch03_it07 --> ch08_it07
    ch05_it04 --> ch08_it07
    ch06_it06 --> ch08_it07
    ch07_it02 --> ch08_it07
    ch08_it06 --> ch08_it07
```

## Chapter 0: Pre-training: Measurement, Vectors, Rates, Energy & Oscillation *(Pre-Training)*

Build the geometric, rate, accumulation and energy tools in which every field and circuit law is written.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Units, Prefixes & Scaling Sense | `mixed` | SI units and metric prefixes, Scientific notation, Dimensional consistency check, Linear and inverse-square scaling | Arithmetic with signed numbers, fractions and ratios, Squares, square roots and whole-number powers | A prefix is decoration, so 5 µs can be entered as 5; If the units match, the formula must be right |
| `ch00.it02` | Triangles, Radians & Round-Object Geometry | `procedural` | Sine, cosine and tangent as side ratios, Radian as arc length over radius, Sphere and cylinder areas and volumes | ch00.it01, Rearranging a single equation to isolate one unknown | Cosine always gives the x-component, wherever the angle is measured from; Degrees and radians can be swapped freely in formulas |
| `ch00.it03` | Vectors: Arrows You Can Add | `procedural` | Vector components, Vector addition, Magnitude and direction, Unit vector | ch00.it02 | The magnitude of a sum equals the sum of the magnitudes; A negative component means a negative magnitude |
| `ch00.it04` | Rates of Change: Derivatives from a Stopwatch | `conceptual` | Average rate of change, Instantaneous rate as a shrinking-interval limit, Derivative as tangent slope, Velocity and acceleration | ch00.it01, Reading values and trends from an x-y graph | A large value implies a large rate of change; Zero velocity implies zero acceleration |
| `ch00.it05` | Force, Acceleration & Circular Motion | `conceptual` | Free-body diagram, Newton's second and third laws, Centripetal acceleration | ch00.it03, ch00.it04 | Motion needs a force in the direction of motion; An outward centrifugal force acts on the ball in the ground frame |
| `ch00.it06` | Dot Product, Cross Product & Torque | `procedural` | Dot product as aligned amount, Cross product and right-hand rule, Torque | ch00.it03, ch00.it05 | A × B equals B × A; A cross product lies in the same plane as its two inputs |
| `ch00.it07` | The Derivative Rules This Course Uses | `procedural` | Power rule, Derivatives of sine and cosine, Chain rule for a scaled input | ch00.it02, ch00.it04 | The derivative of sin(kt) is cos(kt), dropping k; Adding a constant to a function changes its derivative |
| `ch00.it08` | Accumulation: Integrals as Sums of Slivers | `conceptual` | Riemann sum, Signed area under a curve, Definite integral with limits | ch00.it04 | An integral is only a symbol rule, not a sum; Area below the axis counts as positive |
| `ch00.it09` | Exponentials & Natural Logarithms | `mixed` | e^x as the function equal to its own rate, Natural logarithm as the inverse, Derivative of e^(kt) | ch00.it07, Squares, square roots and whole-number powers | The power rule applies to e^(kt); ln(a + b) equals ln a + ln b |
| `ch00.it10` | Undoing Rates: The Antiderivatives You Need | `procedural` | Integrated rate equals net change, Antiderivatives of powers including 1/r², Integral of 1/r as ln r, Antiderivatives of sine, cosine and exponential | ch00.it07, ch00.it08, ch00.it09 | The integral of 1/r² is ln(r²); Limits can be dropped once the antiderivative is written |
| `ch00.it11` | Self-Limiting Change: First-Order Rate Equations | `mixed` | Rate proportional to the remaining gap, Time constant, Initial and final values, Euler time-stepping | ch00.it09, ch00.it10, Running and reading a short Python script | The final value is reached exactly after one or five time constants; Each time constant removes the same absolute amount |
| `ch00.it12` | Work, Path Sums & Energy Conservation | `conceptual` | Work as a sum of F·Δl along a path, Kinetic energy and the work-energy theorem, Conservative force and potential energy | ch00.it05, ch00.it06, ch00.it10 | Work is force times distance regardless of direction; Potential energy belongs to one object rather than an interacting system |
| `ch00.it13` | Oscillation: Sinusoids & Simple Harmonic Motion | `conceptual` | Amplitude, angular frequency and phase, Rate of a sinusoid leads by a quarter cycle, Equation x'' = −ω²x | ch00.it05, ch00.it07, ch00.it12 | Speed is greatest where displacement is greatest; A larger amplitude gives a higher frequency |
| `ch00.it14` | Simultaneous Equations Without Guesswork | `procedural` | Substitution, Elimination, Independent equations, Back-substitution check | Rearranging a single equation to isolate one unknown | Any N equations fix N unknowns, even if one repeats another; A negative answer signals an algebra mistake |

## Chapter 1: Charge, Electric Field & Gauss's Law

Charges set up a field in space that superposition builds piece by piece and Gauss's law shortcuts when symmetry allows.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Charge: Two Signs, Counted & Conserved | `conceptual` | Positive and negative charge, Conservation of charge, Quantization in units of e | ch00.it01 | Rubbing creates charge; A neutral object contains no charges |
| `ch01.it02` | Conductors, Insulators & Induced Charge | `conceptual` | Mobile versus bound charge, Polarization, Charging by induction and grounding | ch01.it01 | Only charged objects can be attracted by a charged rod; Positive charges flow through a metal toward the rod |
| `ch01.it03` | Coulomb's Law & Superposition of Forces | `procedural` | Inverse-square force between point charges, Coulomb constant and ε₀, Vector superposition of forces | ch00.it03, ch00.it05, ch01.it01 | The larger charge pushes harder on the smaller one; Doubling the separation halves the force |
| `ch01.it04` | The Electric Field: A Property of Each Point in Space | `conceptual` | Field as force per unit test charge, Field of a point charge, Force F = qE | ch01.it03 | The field exists only while a test charge is present; A released charge's velocity always points along the field |
| `ch01.it05` | Adding Fields: Field Maps & the Dipole | `mixed` | Superposition of fields, Field lines, Electric dipole | ch01.it04, Running and reading a short Python script | Field lines are the trajectories of released charges; Field lines can cross where two charges' fields overlap |
| `ch01.it06` | Charged Rings & Rods: Slice, Then Integrate | `procedural` | Line and surface charge density, Charge element dq, Symmetry cancellation of components, Field integral | ch00.it10, ch01.it05 | dE magnitudes can be integrated without resolving components; Any spread-out charge acts like a point charge at its center |
| `ch01.it07` | Electric Flux: Field Through a Surface | `conceptual` | Area vector, Flux as E·ΔA, Surface integral over patches, Outward sign convention for closed surfaces | ch00.it06, ch00.it08, ch01.it05 | Flux is the field strength at the surface; Zero net flux means zero field everywhere on the surface |
| `ch01.it08` | Gauss's Law: Enclosed Charge Fixes Net Flux | `conceptual` | Gauss's law, Gaussian surface as an imaginary boundary, Link to the inverse-square law | ch00.it02, ch01.it07 | Outside charges have no effect on E at the surface; Changing the surface's shape changes the net flux |
| `ch01.it09` | Symmetry Shortcuts: Sphere, Line & Plane | `procedural` | Spherical symmetry, Cylindrical symmetry, Planar symmetry, Choosing a surface that makes the flux trivial | ch01.it06, ch01.it08 | E equals Q/(ε₀ × area) for any shape; A large charged sheet's field weakens with distance like a point charge's |

## Chapter 2: Electric Potential, Conductors & Capacitance

Energy per unit charge turns vector field problems into scalar bookkeeping and explains how capacitors store energy.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Voltage: Electric Energy per Unit Charge | `conceptual` | Electric potential energy, Potential difference ΔV = ΔU/q, Volt and electron-volt | ch00.it12, ch01.it04 | Voltage and potential energy are the same thing; A point has a voltage independent of any reference |
| `ch02.it02` | Field and Potential: Sum Forward, Slope Back | `procedural` | ΔV = −∫E·dl, E as the negative slope of V, Equipotential surfaces, Path independence | ch00.it10, ch02.it01 | V = 0 at a point implies E = 0 there; Every charge is pushed toward lower potential |
| `ch02.it03` | Potential from Many Charges & Assembly Energy | `procedural` | Point-charge potential kq/r, Scalar superposition, Configuration energy counted by pairs | ch01.it06, ch02.it02 | Potentials add as vectors; System energy is Σ qV, overlooking that this counts every pair twice |
| `ch02.it04` | Conductors in Electrostatic Equilibrium | `conceptual` | Zero field inside conducting material, Excess charge resides on surfaces, Conductor as an equipotential, Electrostatic shielding | ch01.it02, ch01.it08, ch02.it02 | E = 0 inside because a metal contains no charges; An ungrounded metal shell hides an enclosed charge from the outside |
| `ch02.it05` | Capacitance: Holding Separated Charge | `mixed` | Capacitance C = Q/V, Parallel-plate field, C = ε₀A/d | ch01.it09, ch02.it02, ch02.it04 | A charged capacitor holds a large net charge; Capacitance rises when more voltage is applied |
| `ch02.it06` | Energy Stored in the Field | `conceptual` | Stored energy from accumulating V dq, U = ½CV², Electric energy density | ch00.it10, ch02.it05 | Stored energy is QV; The energy sits on the metal plates rather than in the field |
| `ch02.it07` | Dielectrics: Matter Inside the Gap | `conceptual` | Polarization reduces the internal field, Dielectric constant κ, Fixed-charge versus fixed-voltage conditions | ch01.it02, ch02.it06 | A dielectric always increases stored energy; Polarization means charge flows across the gap |
| `ch02.it08` | Capacitors in Series & Parallel | `procedural` | Parallel shares voltage, Series shares charge, Equivalent capacitance | ch02.it04, ch02.it05 | Series capacitances simply add; Series capacitors always have equal voltages |

## Chapter 3: DC Circuits, Kirchhoff's Rules & RC Transients

A circuit is charge conservation at nodes plus energy conservation around loops, with capacitors adding memory and delay.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Current: Charge in Motion | `conceptual` | Current I = dq/dt, Conventional current direction, Drift velocity, Current density | ch00.it04, ch01.it02, ch02.it04 | Current is used up as it passes through a bulb; Electrons race from switch to bulb at near light speed |
| `ch03.it02` | Resistance, Resistivity & Ohm's Law | `mixed` | Resistance R = V/I, Resistivity and R = ρL/A, Ohmic versus non-ohmic behavior | ch02.it02, ch03.it01 | Every device obeys V = IR with a constant R; Raising the voltage raises an ohmic resistor's resistance |
| `ch03.it03` | Sources, EMF & Power | `conceptual` | EMF as energy supplied per charge, Internal resistance, Power P = VI, Sign of delivered versus absorbed power | ch00.it12, ch02.it01, ch03.it02 | A battery supplies the same current to any load; EMF is a force measured in newtons |
| `ch03.it04` | Junction Rule: Charge Does Not Pile Up at a Node | `procedural` | Schematic node and branch, Assumed current direction, Kirchhoff's current law | ch01.it01, ch03.it01 | Current splits equally at every junction; The first branch reached takes its share before the others are considered |
| `ch03.it05` | Loop Rule: Voltage Changes Sum to Zero | `procedural` | Rises and drops when traversing elements, Kirchhoff's voltage law, Ground reference and node voltage | ch02.it02, ch03.it03, ch03.it04 | Crossing a resistor is always a drop, whatever the direction; Ground soaks up current regardless of the rest of the circuit |
| `ch03.it06` | Series, Parallel & Dividers Derived | `procedural` | Series equivalence, Parallel equivalence, Voltage and current dividers, Short and open circuits | ch03.it04, ch03.it05 | Resistors drawn side by side are in parallel; Adding a parallel branch increases total resistance |
| `ch03.it07` | Multi-Loop Circuits, Systematically | `procedural` | Branch-current method, Node-voltage method, Power-balance check | ch00.it14, ch03.it05, ch03.it06 | Every visible loop adds an independent equation; A negative current means the solution failed |
| `ch03.it08` | Thévenin Equivalents & Real Meters | `procedural` | Thévenin voltage and resistance, Ideal ammeter and voltmeter, Loading effect | ch03.it07 | To find Thévenin resistance, voltage sources become open circuits; A real meter reads a circuit without affecting it |
| `ch03.it09` | RC Charging: A Circuit with Memory | `mixed` | Capacitor current i = C dv/dt, Charging equation from the loop rule, Time constant RC, Initial and final circuit behavior | ch00.it11, ch02.it05, ch03.it05 | Electrons cross the capacitor gap to complete the current; The capacitor fills at a constant rate until full |
| `ch03.it10` | Discharge, Switching & Energy Accounting | `procedural` | Continuity of capacitor voltage, Initial-final-τ method, Energy dissipated while charging | ch02.it06, ch03.it08, ch03.it09 | Capacitor voltage jumps the instant a switch flips; All energy drawn from the battery ends up in the capacitor |
| `ch03.it11` | RC Delay in Digital Logic | `mixed` | Logic threshold crossing, Half-swing delay t = τ ln 2, Capacitive load from fan-out | ch00.it09, ch02.it08, ch03.it10 | Digital signals switch instantaneously; Propagation delay always equals one time constant |

## Chapter 4: Magnetic Forces & Sources of Magnetic Field

Moving charges feel sideways magnetic forces and also produce circulating magnetic fields.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Magnetic Force on a Moving Charge | `conceptual` | Magnetic field B, Lorentz force q(E + v×B), Magnetic force does no work on a point charge | ch00.it06, ch00.it12, ch01.it04 | Magnetic force pushes charges along B toward a pole; A stationary charge feels a force from a steady magnetic field |
| `ch04.it02` | Circles, Helices & Crossed Fields | `procedural` | Cyclotron radius, Cyclotron period, Velocity selector | ch00.it05, ch02.it01, ch04.it01 | Faster particles take longer to complete an orbit; The magnetic field speeds the particle up |
| `ch04.it03` | Forces & Torques on Current Loops | `mixed` | Force on a wire IL×B, Magnetic dipole moment, Torque on a loop, Commutator in a DC motor | ch00.it06, ch03.it01, ch04.it01 | A current loop in a uniform field accelerates as a whole; A DC motor keeps spinning without reversing its loop current |
| `ch04.it04` | Currents Make Fields: Biot–Savart | `procedural` | Field of a current element, Long straight wire field, Field at a loop center, Force between parallel currents | ch00.it10, ch01.it06, ch04.it03 | B points radially from a wire like E from a line charge; Parallel currents repel because like things repel |
| `ch04.it05` | Ampère's Law & Solenoids | `procedural` | Circulation ∮B·dl, Signed enclosed current, Symmetric Amperian loop, Solenoid field | ch00.it12, ch01.it09, ch04.it04 | Currents outside the loop contribute nothing to B on the loop; Ampère's law can be solved for B for any wire shape |
| `ch04.it06` | Magnetic Flux, No Monopoles & Magnets | `conceptual` | Magnetic flux, Zero net magnetic flux through closed surfaces, Ferromagnets as aligned atomic dipoles | ch01.it07, ch04.it03, ch04.it05 | Cutting a magnet isolates a north pole; Field lines stop at the poles instead of continuing through the magnet |

## Chapter 5: Induction, Inductance & RL/LC Transients

Changing magnetic flux drives an EMF whose direction respects energy conservation, giving circuits inertia and oscillation.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Faraday's Law: Change Makes EMF | `conceptual` | EMF from the rate of flux change, Flux linkage over N turns, Changing field, area or angle | ch00.it07, ch03.it03, ch04.it06 | A strong steady field through a coil induces current; Induction happens only when a magnet moves |
| `ch05.it02` | Lenz's Law: Direction from Energy Conservation | `conceptual` | Opposition to the change in flux, Induced-direction procedure, Eddy-current braking | ch04.it03, ch04.it04, ch05.it01 | The induced field always opposes the external field; Energy removed by magnetic braking simply vanishes |
| `ch05.it03` | Motional EMF & Generators | `procedural` | Motional EMF Bℓv, Charge separation by magnetic force, Rotating-loop generator | ch00.it13, ch04.it01, ch05.it02 | Any loop moving through a uniform field has a net EMF; A rotating loop naturally outputs constant voltage |
| `ch05.it04` | Induced Electric Fields: When the Loop Rule Breaks | `conceptual` | Maxwell-Faraday law ∮E·dl = −dΦ_B/dt, Non-conservative electric field, Path-dependent voltmeter readings | ch02.it02, ch03.it05, ch05.it02 | No wire means no induced electric field; Voltage between two points stays path-independent while flux changes |
| `ch05.it05` | Inductance & Magnetic Energy | `mixed` | Self-inductance and v = L di/dt, Mutual inductance, Stored energy ½LI², Magnetic energy density | ch02.it06, ch04.it05, ch05.it04 | An inductor opposes current itself, even when steady; An air-core coil's inductance grows with current |
| `ch05.it06` | RL Transients & the Inductive Kick | `procedural` | Continuity of inductor current, Time constant L/R, Flyback voltage and diode protection | ch00.it11, ch03.it10, ch05.it05 | Opening the switch stops inductor current instantly; A larger resistance makes an RL circuit respond more slowly |
| `ch05.it07` | LC Oscillation & Damped RLC | `conceptual` | Natural frequency 1/√(LC), Energy exchange between electric and magnetic stores, Damping by resistance | ch00.it13, ch03.it10, ch05.it05 | Current is zero when the capacitor is fully discharged; Resistance only shrinks the amplitude and can never stop oscillation |

## Chapter 6: AC Circuits, Phasors & Resonance

In sinusoidal steady state, circuit rate equations become the addition of rotating arrows.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Alternating Sources & RMS | `mixed` | Sinusoidal source, Root-mean-square value, Average power in a resistor | ch00.it10, ch00.it13, ch03.it03 | A 230 V mains rating is the peak voltage; Average power is zero because average voltage is zero |
| `ch06.it02` | Phasors: Sinusoids as Rotating Arrows | `procedural` | Phasor and its projection, Phase lead and lag, Adding same-frequency sinusoids as vectors | ch00.it03, ch00.it13, ch06.it01 | Peak values of series voltages add arithmetically; A phasor points in a real direction in space |
| `ch06.it03` | Reactance: R, C & L Under AC | `conceptual` | Resistor current in phase, Capacitive reactance with current leading, Inductive reactance with current lagging | ch00.it07, ch03.it09, ch05.it05, ch06.it02 | Reactance dissipates heat like resistance; A capacitor blocks AC just as it blocks steady DC |
| `ch06.it04` | Series RLC: Impedance & Phase Angle | `procedural` | Common-current reference phasor, Impedance magnitude, Source phase angle | ch00.it02, ch03.it05, ch06.it03 | Z = R + X_L + X_C; No element voltage can exceed the source voltage |
| `ch06.it05` | Parallel AC Branches: Add Current Arrows | `procedural` | Common-voltage reference phasor, Phasor form of the junction rule, Cancellation of opposed L and C currents | ch03.it04, ch06.it04 | Source current is the sum of branch current amplitudes; Parallel impedances add directly |
| `ch06.it06` | Resonance, Quality Factor & Power Factor | `mixed` | Resonant frequency, Quality factor and bandwidth, Power factor cos φ | ch05.it07, ch06.it01, ch06.it05 | At resonance the individual L and C voltages are zero; V_rms × I_rms is always the power consumed |
| `ch06.it07` | RC & RL Filters | `procedural` | Frequency-dependent voltage divider, Cutoff frequency, Low-pass versus high-pass | ch03.it06, ch03.it11, ch06.it04 | A low-pass filter removes everything above cutoff; The RC divider ratio is X_C/(R + X_C) |
| `ch06.it08` | Transformers & Power Delivery | `mixed` | Turns ratio, Ideal power balance, Line loss I²R and high-voltage transmission | ch03.it03, ch05.it05, ch06.it01 | A transformer works on steady DC; Stepping voltage up creates extra power |

## Chapter 7: Maxwell's Equations & Electromagnetic Waves

Completing Ampère's law closes a set of four field laws that predicts light.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Displacement Current: Repairing Ampère | `conceptual` | Two-surface capacitor paradox, Displacement current ε₀ dΦ_E/dt, Ampère-Maxwell law | ch01.it07, ch02.it05, ch03.it09, ch04.it05 | Displacement current is charge crossing the gap; Magnetic fields arise only where charges flow |
| `ch07.it02` | Maxwell's Four Laws as One System | `conceptual` | Flux laws versus circulation laws, Charges and currents as the underlying sources, Charge conservation built into the laws | ch01.it08, ch04.it06, ch05.it04, ch07.it01 | A changing field creates the other field a moment later, leapfrog style; Each law applies only to its own textbook setup |
| `ch07.it03` | Traveling Waves: Shapes That Move | `conceptual` | Waveform f(x − vt), Wavelength, frequency and v = λf, Wave number and phase kx − ωt, Rate in x versus rate in t | ch00.it07, ch00.it13 | The medium travels along with the wave; Raising the source frequency makes the wave travel faster |
| `ch07.it04` | From Maxwell to Light | `mixed` | Thin-loop use of the two circulation laws, Speed c = 1/√(μ₀ε₀), Mutually perpendicular E, B and travel direction, E = cB, in phase | ch07.it02, ch07.it03 | E and B are a quarter cycle apart and take turns; Electromagnetic waves need a material medium |
| `ch07.it05` | Sources of Radiation & the Spectrum | `factual` | Accelerating charges radiate, Dipole antenna, Spectrum ordered by frequency and wavelength | ch05.it07, ch07.it04 | Radio waves and visible light are different kinds of phenomena; A steady current in a straight wire radiates |
| `ch07.it06` | Energy Flow: Intensity & the Poynting Vector | `procedural` | Poynting vector, Time-averaged intensity, Radiation pressure, Inverse-square spreading | ch02.it06, ch05.it05, ch06.it01, ch07.it04 | Intensity is proportional to field amplitude, not its square; Circuit energy is carried inside the wire by the moving electrons |
| `ch07.it07` | Polarization | `conceptual` | Polarization direction, Malus's law, Unpolarized light through a polarizer | ch00.it06, ch07.it06 | Adding a polarizer can only reduce the transmitted light; Transmitted intensity is I cos θ |

## Chapter 8: Wave Optics & Course Integration

Phase differences decide interference and diffraction, and choosing the right physical model ties the course together.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Superposition & Coherence | `conceptual` | Superposition of waves, Phase difference from path difference, Constructive and destructive interference, Coherence | ch06.it02, ch07.it03, ch07.it06 | Destructive interference destroys energy; Two sources always give twice the intensity of one |
| `ch08.it02` | Reflection & Refraction from Wavefronts | `mixed` | Index of refraction, Frequency fixed while wavelength changes, Huygens wavelets, Snell's law | ch00.it02, ch07.it04 | Light's frequency changes on entering glass; Light bends away from the normal when it slows down |
| `ch08.it03` | Young's Double Slit | `procedural` | Path difference d sin θ, Bright and dark fringe conditions, Small-angle fringe spacing | ch00.it02, ch08.it01, ch08.it02 | Each slit casts its own bright stripe; Moving the slits closer packs the fringes closer |
| `ch08.it04` | Thin-Film Colors | `procedural` | Optical path length, Half-cycle shift on reflection from a higher index, Film interference conditions | ch08.it01, ch08.it02 | Path difference alone decides bright or dark; The vacuum wavelength applies inside the film |
| `ch08.it05` | Single-Slit Diffraction | `conceptual` | Wavelets across an aperture, Dark condition a sin θ = mλ, Central maximum width | ch06.it02, ch08.it03 | a sin θ = mλ marks bright fringes as in the double slit; A narrower slit gives a narrower pattern |
| `ch08.it06` | Gratings & the Limit of Resolution | `mixed` | Grating principal maxima, Single-slit envelope over multi-slit fringes, Rayleigh criterion | ch08.it03, ch08.it05 | Adding more slits moves the principal maxima; Enough magnification reveals arbitrarily fine detail |
| `ch08.it07` | Capstone: Diagnose the Regime, Then Solve | `procedural` | Static, quasi-static or wave regime selection, Charge and energy audit, Limiting-case verification | ch02.it04, ch03.it07, ch05.it04, ch06.it06, ch07.it02, ch08.it06 | Choose whichever formula contains the given symbols; Circuit rules apply at any size and frequency |
