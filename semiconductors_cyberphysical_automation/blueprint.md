# Course Blueprint: Semiconductors & Cyber-Physical Automation

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen chip-roadmap claim, fab investment thesis, or factory-automation pitch, evaluate lithography/packaging bottlenecks, sensing/control limits, and automation ROI trade-offs unaided.
- **Assumed Prerequisites:** Basic arithmetic with whole numbers, fractions and decimals, Rearranging a single equation for one unknown, Using a basic calculator, Everyday familiarity with phones, ovens, showers and thermostats
- **Detected Pre-Training Gaps:** Metric length units down to nanometers, powers of ten, and how area scales with side length, Ratios, percent change and repeated multiplication, Reading graphs: change per step without calculus, and logarithmic axes, Chance as a count out of many, multiplying independent chances, averages and spread, Charge, voltage, current and resistance, Capacitance, energy, power and heating, The sine of an angle as a triangle ratio, wavelength and wave interference, One-time versus per-unit cost and break-even volume

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: From millimeters to nanometers"]
    ch00_it02["ch00.it02: Percentages that compound"]
    ch00_it03["ch00.it03: Reading curves without calculus"]
    ch00_it01 --> ch00_it03
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Chances that multiply, averages that steady"]
    ch00_it02 --> ch00_it04
    ch00_it05["ch00.it05: Charge, voltage, current and resistance"]
    ch00_it02 --> ch00_it05
    ch00_it06["ch00.it06: Charge buckets, energy, power and heat"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Waves that add and cancel"]
    ch00_it01 --> ch00_it07
    ch00_it03 --> ch00_it07
    ch00_it08["ch00.it08: One-time costs, per-unit costs and break-even"]
    ch00_it03 --> ch00_it08
    ch01_it01["ch01.it01: A wafer full of dead chips"]
    ch00_it01 --> ch01_it01
    ch00_it04 --> ch01_it01
    ch01_it02["ch01.it02: Square chips on a round wafer"]
    ch00_it01 --> ch01_it02
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Building the yield curve from tiny squares"]
    ch00_it02 --> ch01_it03
    ch00_it03 --> ch01_it03
    ch00_it04 --> ch01_it03
    ch01_it01 --> ch01_it03
    ch01_it04["ch01.it04: What a sellable chip costs"]
    ch00_it08 --> ch01_it04
    ch01_it02 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: The yield ramp, and where the simple curve breaks"]
    ch00_it03 --> ch01_it05
    ch01_it03 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Unaided: stress-test a yield claim"]
    ch01_it04 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch02_it01["ch02.it01: A switch with no moving parts"]
    ch00_it05 --> ch02_it01
    ch01_it01 --> ch02_it01
    ch02_it02["ch02.it02: What one flip costs in time and energy"]
    ch00_it06 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: The free lunch and why it ended"]
    ch00_it01 --> ch02_it03
    ch00_it02 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Wires and memory don't keep up"]
    ch00_it05 --> ch02_it04
    ch00_it06 --> ch02_it04
    ch02_it02 --> ch02_it04
    ch02_it05["ch02.it05: What '3 nm' actually names"]
    ch02_it03 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: Unaided: audit a next-node claim"]
    ch00_it08 --> ch02_it06
    ch01_it04 --> ch02_it06
    ch02_it05 --> ch02_it06
    ch03_it01["ch03.it01: Printing a chip layer by layer"]
    ch01_it01 --> ch03_it01
    ch02_it01 --> ch03_it01
    ch03_it02["ch03.it02: Why fine lines blur"]
    ch00_it07 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Three ways to print smaller"]
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Sharper has a price: focus and randomness"]
    ch00_it04 --> ch03_it04
    ch00_it07 --> ch03_it04
    ch01_it03 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: The scanner as a factory bottleneck"]
    ch00_it02 --> ch03_it05
    ch03_it03 --> ch03_it05
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: Unaided: judge a lithography roadmap"]
    ch02_it06 --> ch03_it06
    ch03_it04 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch04_it01["ch04.it01: One big die or four small ones?"]
    ch01_it04 --> ch04_it01
    ch03_it01 --> ch04_it01
    ch04_it02["ch04.it02: Side by side or stacked"]
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: The toll on every bit"]
    ch00_it06 --> ch04_it03
    ch02_it04 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Heat and assembly losses"]
    ch00_it04 --> ch04_it04
    ch00_it05 --> ch04_it04
    ch00_it06 --> ch04_it04
    ch04_it02 --> ch04_it04
    ch04_it05["ch04.it05: When packaging sets supply and cost"]
    ch01_it04 --> ch04_it05
    ch03_it05 --> ch04_it05
    ch04_it03 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch04_it06["ch04.it06: Unaided: choose a package for a product brief"]
    ch04_it05 --> ch04_it06
    ch05_it01["ch05.it01: The heater that chased static"]
    ch00_it03 --> ch05_it01
    ch00_it04 --> ch05_it01
    ch05_it02["ch05.it02: Smoothing costs time"]
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Blind spots between samples"]
    ch00_it07 --> ch05_it03
    ch05_it01 --> ch05_it03
    ch05_it04["ch05.it04: Measuring what you cannot watch: fab metrology"]
    ch03_it01 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: When a sensor lies"]
    ch05_it01 --> ch05_it05
    ch05_it02 --> ch05_it05
    ch05_it06["ch05.it06: Unaided: audit a '99% accurate' inspector"]
    ch00_it04 --> ch05_it06
    ch05_it01 --> ch05_it06
    ch05_it04 --> ch05_it06
    ch06_it01["ch06.it01: Measure, compare, act"]
    ch00_it03 --> ch06_it01
    ch05_it01 --> ch06_it01
    ch06_it02["ch06.it02: The scalding shower: delay breeds oscillation"]
    ch05_it02 --> ch06_it02
    ch05_it03 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Noise, memory and hard limits"]
    ch05_it02 --> ch06_it03
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: When correcting makes things worse"]
    ch05_it04 --> ch06_it04
    ch06_it02 --> ch06_it04
    ch06_it05["ch06.it05: A model is a simplified stand-in"]
    ch01_it05 --> ch06_it05
    ch06_it01 --> ch06_it05
    ch06_it06["ch06.it06: A digital twin cannot invent missing physics"]
    ch05_it05 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch06_it07["ch06.it07: Unaided: cross-examine a smart-control pitch"]
    ch06_it03 --> ch06_it07
    ch06_it04 --> ch06_it07
    ch06_it06 --> ch06_it07
    ch07_it01["ch07.it01: The factory that took robots out"]
    ch00_it08 --> ch07_it01
    ch05_it01 --> ch07_it01
    ch06_it01 --> ch07_it01
    ch07_it02["ch07.it02: Bottlenecks, queues and waiting"]
    ch00_it02 --> ch07_it02
    ch03_it05 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Chains that break: uptime and effectiveness"]
    ch00_it04 --> ch07_it03
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Volume, variety and changeovers"]
    ch00_it08 --> ch07_it04
    ch07_it02 --> ch07_it04
    ch07_it05["ch07.it05: People in the loop"]
    ch07_it01 --> ch07_it05
    ch07_it03 --> ch07_it05
    ch07_it06["ch07.it06: Unaided: audit a lights-out factory pitch"]
    ch07_it04 --> ch07_it06
    ch07_it05 --> ch07_it06
    ch08_it01["ch08.it01: Payback and what it hides"]
    ch00_it08 --> ch08_it01
    ch07_it03 --> ch08_it01
    ch07_it04 --> ch08_it01
    ch08_it02["ch08.it02: A dollar later is worth less"]
    ch00_it02 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Idle capital: the economics of a fab"]
    ch01_it05 --> ch08_it03
    ch03_it05 --> ch08_it03
    ch08_it01 --> ch08_it03
    ch08_it04["ch08.it04: Find the assumption that flips the answer"]
    ch06_it05 --> ch08_it04
    ch08_it02 --> ch08_it04
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Unaided capstone: a fab investment thesis"]
    ch02_it06 --> ch08_it05
    ch03_it06 --> ch08_it05
    ch04_it05 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Final transfer: unlabeled pitches, your method"]
    ch05_it06 --> ch08_it06
    ch06_it07 --> ch08_it06
    ch07_it06 --> ch08_it06
    ch08_it05 --> ch08_it06
```

## Chapter 0: Toolkit: Scale, Chance, Electricity, Waves and Cost *(Pre-Training)*

Eight small tools that later chapters reuse, each grounded in an everyday case before any symbol or formula appears.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | From millimeters to nanometers | `mixed` | Powers of ten and metric prefixes (mm, µm, nm), Unit conversion, Area scales with the square of side length | Basic arithmetic with whole numbers, fractions and decimals | Halving a feature's width only doubles how many fit on a chip; A nanometer is only slightly smaller than a micrometer | - |
| `ch00.it02` | Percentages that compound | `procedural` | Ratio and percent change, Repeated multiplication, Exponent as a repeat count | Basic arithmetic with whole numbers, fractions and decimals, Using a basic calculator | Successive percentage changes simply add; A 50% drop is undone by a 50% rise | - |
| `ch00.it03` | Reading curves without calculus | `procedural` | Axes and trend, Slope as change per step, Logarithmic axis | ch00.it01, ch00.it02 | A straight line on a log axis means growth by equal amounts; A curve changes fastest where it is highest | - |
| `ch00.it04` | Chances that multiply, averages that steady | `mixed` | Chance as a count out of many, Independent chances multiply, Average and spread | ch00.it02 | A chain of 99%-reliable steps is about 99% reliable; After several failures, a success is due | - |
| `ch00.it05` | Charge, voltage, current and resistance | `conceptual` | Current as charge per second, Voltage as push per unit of charge, Resistance (V = I × R) | ch00.it02, Rearranging a single equation for one unknown | Current is used up as it passes through a component; Voltage is something that flows along a wire | - |
| `ch00.it06` | Charge buckets, energy, power and heat | `mixed` | Capacitance, Energy versus power, Resistive heating | ch00.it05 | Energy and power are the same thing; Charging a capacitor costs only the energy that ends up stored | - |
| `ch00.it07` | Waves that add and cancel | `conceptual` | Sine of an angle as a triangle ratio, Wavelength and phase, Constructive and destructive interference | ch00.it01, ch00.it03 | Light casts a perfectly sharp shadow through a gap of any size; Adding two waves always makes a bigger wave | - |
| `ch00.it08` | One-time costs, per-unit costs and break-even | `procedural` | One-time (fixed) cost, Per-unit (variable) cost, Break-even volume | ch00.it03, Rearranging a single equation for one unknown | Total cost per unit stays the same at any volume; The option with the lowest per-unit cost is always cheapest | - |

## Chapter 1: The Yield Wall: What a Working Chip Really Costs

Starting from a wafer dotted with dead chips, die size, defect density and time determine what each sellable chip costs.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | A wafer full of dead chips | `conceptual` | Wafer and die, Killer defect, Larger dies are bigger targets | ch00.it01, ch00.it04 | A given defect level kills the same share of chips whatever their size; A chip with a damaged spot can usually be repaired afterwards | `comparison`: Two wafers with an identical defect scatter, one cut into small dies and one into large dies, with dead dies shaded so the difference in survivors is obvious |
| `ch01.it02` | Square chips on a round wafer | `procedural` | Gross dies per wafer, Edge loss | ch00.it01, ch01.it01 | Dies per wafer is exactly wafer area divided by die area | - |
| `ch01.it03` | Building the yield curve from tiny squares | `mixed` | Defect density (D), Die yield, Exponential yield curve and the number e | ch00.it02, ch00.it03, ch00.it04, ch01.it01 | Yield falls in a straight line as die area grows; A factory's yield is the same for every chip it makes | - |
| `ch01.it04` | What a sellable chip costs | `procedural` | Cost per good die, Redundancy (spare circuits), Binning (selling partly working dies) | ch00.it08, ch01.it02, ch01.it03 | Chip cost is wafer price divided by all dies printed; Any die with a defect is scrap | - |
| `ch01.it05` | The yield ramp, and where the simple curve breaks | `conceptual` | Yield learning curve, Time to volume production, Clustered and design-related defects | ch00.it03, ch01.it03, ch01.it04 | A new process's launch yield is its permanent yield; The yield formula is an exact law of nature | - |
| `ch01.it06` | Unaided: stress-test a yield claim | `mixed` | Claim anatomy (metric, baseline, conditions), Missing-assumption audit | ch01.it04, ch01.it05 | A single yield percentage is meaningful on its own | - |

## Chapter 2: What Shrinking Buys: Switches, Power, Wires and Node Names

Shrinking once delivered speed, power and cost gains together, but that bargain broke, so a nanometer label no longer says which gains you get.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | A switch with no moving parts | `conceptual` | Semiconductor and doping, Transistor (gate, source, drain), Logic built from switches | ch00.it05, ch01.it01 | A semiconductor is just a poor conductor; Current from the gate flows into the channel to turn it on | `annotated_object`: Cross-section of one transistor off and on: source, drain, gate, thin insulator, and the channel appearing beneath the gate |
| `ch02.it02` | What one flip costs in time and energy | `mixed` | Switching delay (≈ C × V ÷ I), Switching power, Leakage power | ch00.it06, ch02.it01 | A switched-off transistor draws no power; Lowering voltage saves power with no effect on speed | - |
| `ch02.it03` | The free lunch and why it ended | `conceptual` | Dennard scaling, Voltage floor set by leakage, Power density (the power wall) | ch00.it01, ch00.it02, ch02.it02 | Every shrink still keeps power density in check; Clock speeds leveled off because designers stopped trying | - |
| `ch02.it04` | Wires and memory don't keep up | `conceptual` | Wire resistance from length and cross-section, Wire (RC) delay, Uneven scaling of logic, on-chip memory and analog circuits | ch00.it05, ch00.it06, ch02.it02 | Everything on a chip shrinks by the same factor; A faster transistor means a proportionally faster chip | - |
| `ch02.it05` | What '3 nm' actually names | `factual` | Node name as a product label, Gate pitch and metal pitch, Transistor density by circuit type | ch02.it03, ch02.it04 | A '3 nm' chip has 3 nm transistors; Smaller nanometer labels linearly mean faster and cheaper chips | `metaphor_illustration`: A lumber '2×4' beside a tape measure showing it is not 2 by 4 inches, paired with a chip labeled '3 nm' whose real repeating features are many times wider |
| `ch02.it06` | Unaided: audit a next-node claim | `mixed` | Same-power versus same-speed comparison, Cost per transistor, One-time design and mask cost | ch00.it08, ch01.it04, ch02.it05 | Quoted speed and power gains can both be had in full at once; A newer node is cheaper per chip at any sales volume | - |

## Chapter 3: Printing with Light: Where Lithography Binds

Following one exposure from mask to wafer shows why fine patterns blur and what each escape route costs in tools, steps, defects and output.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Printing a chip layer by layer | `conceptual` | Mask, optics and light-sensitive resist, Pattern, etch and deposit cycle, Overlay (layer-to-layer alignment) | ch01.it01, ch02.it01 | A machine draws transistors one at a time; A whole chip is printed in a single exposure | `annotated_object`: The exposure path: light source, patterned mask, image-shrinking optics and coated wafer, with one field printed before stepping to the next |
| `ch03.it02` | Why fine lines blur | `mixed` | Diffraction from a repeating pattern, Numerical aperture (NA), Resolution limit (k1 × wavelength ÷ NA) | ch00.it07, ch03.it01 | A good enough lens can print any size; Nothing smaller than the light's wavelength can be printed | `concept_diagram`: Coarse and fine repeating masks side by side: diffracted beams fan wider for the fine pattern until they miss the lens opening and the image washes out |
| `ch03.it03` | Three ways to print smaller | `factual` | Water-immersion deep ultraviolet (193 nm), Extreme ultraviolet (13.5 nm, mirrors in vacuum), Multiple patterning | ch03.it02 | Extreme ultraviolet removed the need for process tricks; Printing a layer in two passes costs about the same as one | - |
| `ch03.it04` | Sharper has a price: focus and randomness | `conceptual` | Depth of focus, Photon-count randomness (stochastic defects), Exposure dose versus speed | ch00.it04, ch00.it07, ch01.it03, ch03.it03 | Better resolution comes with no downside; Every exposure of the same mask prints identically | - |
| `ch03.it05` | The scanner as a factory bottleneck | `procedural` | Wafer passes per hour, Uptime, Bottleneck step | ch00.it02, ch03.it03, ch03.it04 | A tool's brochure speed is its real output; Adding any machine to a fab raises its output | - |
| `ch03.it06` | Unaided: judge a lithography roadmap | `mixed` | Binding constraint (which limit bites first), Evidence ladder: lab demo, trial production, volume production | ch02.it06, ch03.it04, ch03.it05 | A small feature shown in a lab means mass production is near; Buying the newest scanner guarantees the node | - |

## Chapter 4: Splitting the Chip: Chiplets and Advanced Packaging

Swapping one huge die for several small ones buys yield and size at the price of wiring, energy, heat, assembly risk and scarce capacity.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | One big die or four small ones? | `mixed` | Single-die versus chiplet design, Testing dies before assembly (known good die), Maximum printable die size (reticle limit) | ch01.it04, ch03.it01 | Four untested 80%-good chiplets make an 80%-good product; Splitting a chip always lowers its cost | - |
| `ch04.it02` | Side by side or stacked | `factual` | Package substrate, Silicon interposer (2.5D), 3D stacking with vertical connections | ch04.it01 | Packaging is only a protective case; 3D stacking always beats side-by-side placement | `comparison`: Matched cross-sections of dies on an ordinary substrate, on a silicon interposer beside stacked memory, and stacked vertically, showing connection density and the heat path |
| `ch04.it03` | The toll on every bit | `mixed` | Bandwidth versus latency, Energy per bit moved, Memory wall | ch00.it06, ch02.it04, ch04.it02 | Once chips are connected, distance between them no longer matters; A faster processor speeds up any task | - |
| `ch04.it04` | Heat and assembly losses | `mixed` | Thermal resistance (temperature rise = power × resistance), Heat path through a stack, Assembly yield compounding | ch00.it04, ch00.it05, ch00.it06, ch04.it02 | Stacking dies adds performance with no thermal penalty; Adding more chiplets can only improve yield | - |
| `ch04.it05` | When packaging sets supply and cost | `conceptual` | Total cost of a packaged part, Chiplet reuse across products, Supply capped by the scarcest input | ch01.it04, ch03.it05, ch04.it03, ch04.it04 | Chip supply is limited only by leading-edge wafer fabs; Chiplets are cheaper by definition | - |
| `ch04.it06` | Unaided: choose a package for a product brief | `procedural` | Design brief as a set of constraints, Flip point (the input value that reverses a choice) | ch04.it05 | One packaging technology is best for every product | - |

## Chapter 5: What a Factory Can Know: Sensing Limits

A controller fooled by jittery readings raises the question of what a machine can actually know, how late, and how often wrongly.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | The heater that chased static | `conceptual` | Noise (random scatter), Bias (constant offset), Drift (slow wandering) | ch00.it03, ch00.it04, Everyday familiarity with phones, ovens, showers and thermostats | More decimal places mean a more accurate sensor; Averaging enough readings removes every error | `metaphor_illustration`: Dartboards with tight but off-center, scattered but centered, and slowly migrating clusters, each paired with the matching thermometer behavior |
| `ch05.it02` | Smoothing costs time | `mixed` | Moving-average filter, Square-root rule for averaging noise, Filter lag | ch05.it01 | More filtering is always better; Four times as many samples cuts noise to a quarter | - |
| `ch05.it03` | Blind spots between samples | `mixed` | Sampling rate, Aliasing (false slow patterns), Sensor response time | ch00.it07, ch05.it01 | One sample per cycle is enough to see an oscillation; A sensor reports what is happening right now | - |
| `ch05.it04` | Measuring what you cannot watch: fab metrology | `factual` | Measurement between process steps, Sampled inspection, Inferred (virtual) measurement | ch03.it01, ch05.it03 | Fabs measure every feature on every chip as it is made; A value inferred from machine signals is as good as a direct measurement | - |
| `ch05.it05` | When a sensor lies | `conceptual` | Redundancy and voting, Trust-weighted combining of sensors, Common-cause failure | ch05.it01, ch05.it02 | Two identical sensors protect against every failure; Combining sensors always recovers the truth | - |
| `ch05.it06` | Unaided: audit a '99% accurate' inspector | `procedural` | False alarm versus missed defect, Base rate, Alarm threshold trade-off | ch00.it04, ch05.it01, ch05.it04 | 99% accurate means a flagged part is 99% likely to be bad; Moving the alarm threshold can cut both error types for free | - |

## Chapter 6: Closing the Loop: Control Failures and Digital Twins

Delay, noise and over-correction make automatic loops misbehave, and no model or digital twin can be trusted beyond the physics it captures and has been tested on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Measure, compare, act | `conceptual` | Target value and error, Open loop versus closed (feedback) loop, Proportional action (gain) | ch00.it03, ch05.it01 | A controller knows the right setting in advance; Turning up the gain always improves control | - |
| `ch06.it02` | The scalding shower: delay breeds oscillation | `mixed` | Dead time (loop delay), Overshoot and oscillation, Instability | ch05.it02, ch05.it03, ch06.it01 | Reacting harder makes up for a slow response; Oscillation always means a faulty sensor | `metaphor_illustration`: A bather turning a tap further while cooler water is still in a long pipe, with the overheated water visibly on its way |
| `ch06.it03` | Noise, memory and hard limits | `conceptual` | Integral action (accumulated error), Derivative action amplifies noise, Actuator saturation and windup | ch05.it02, ch06.it02 | Adding more control terms always improves performance; Equipment can deliver whatever correction is calculated | - |
| `ch06.it04` | When correcting makes things worse | `mixed` | Tampering (chasing random noise), Feedforward, Batch-to-batch recipe adjustment | ch05.it04, ch06.it02 | Correcting every deviation always reduces variation; The newest measurement should drive action however old or noisy it is | - |
| `ch06.it05` | A model is a simplified stand-in | `conceptual` | Physical model and its assumptions, Calibration (tuning to data), Validation on unseen conditions | ch01.it05, ch06.it01 | A model that fits past data has been proven correct; Calibrating and validating a model are the same step | - |
| `ch06.it06` | A digital twin cannot invent missing physics | `conceptual` | Digital twin (model updated by live data), Extrapolation beyond the tested range, Missing-mechanism error | ch05.it05, ch06.it05 | Digital twins fix bad underlying physical models if fed enough live data; A lifelike 3D rendering means accurate predictions | `comparison`: A machine arm and its on-screen twin matching at the tuning temperature, then visibly apart when the real arm warms and lengthens but the twin does not |
| `ch06.it07` | Unaided: cross-examine a smart-control pitch | `procedural` | Loop delay budget, Validated operating range, Safe fallback behavior | ch06.it03, ch06.it04, ch06.it06 | A successful demo proves the system will stay stable in production | - |

## Chapter 7: Automation on the Floor: Bottlenecks, Flexibility and People

Factories that pulled robots back out reveal where automation raises output, where it adds fragility, and what people still absorb better.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | The factory that took robots out | `conceptual` | Task variability, Exception handling, Automation reversal | ch00.it08, ch05.it01, ch06.it01 | Full automation always beats human-in-the-loop flexibility; Automation fails only because robots are not yet advanced enough | `scene`: A stalled robot station fumbling a floppy insulation mat that has slumped out of place, while a worker nearby smooths and places one easily |
| `ch07.it02` | Bottlenecks, queues and waiting | `mixed` | Line throughput, Work in progress, Little's law (inventory = rate × time) | ch00.it02, ch03.it05, ch07.it01 | Speeding up any station speeds up the line; Keeping every machine busy maximizes output | - |
| `ch07.it03` | Chains that break: uptime and effectiveness | `procedural` | Uptime of stations in series, Buffers between stations, Overall equipment effectiveness (uptime × speed × quality) | ch00.it04, ch07.it02 | Ten stations that are each up 99% of the time make a line that is up 99%; High effectiveness at one machine means high line output | - |
| `ch07.it04` | Volume, variety and changeovers | `mixed` | Changeover time, Product mix, Manual, flexible and dedicated automation fit | ch00.it08, ch07.it02 | Automation pays off equally at any volume and variety; A worker is just a slow robot | - |
| `ch07.it05` | People in the loop | `conceptual` | Human-in-the-loop roles, Attention and skill decay when out of the loop, Graceful fallback to manual work | ch07.it01, ch07.it03 | Adding a human supervisor guarantees errors are caught; Automating a task removes the need for skilled people | - |
| `ch07.it06` | Unaided: audit a lights-out factory pitch | `procedural` | Task-by-task automation fit, Hybrid work cell design, Failure-cost inventory | ch07.it04, ch07.it05 | The goal is the highest possible percentage of automation | - |

## Chapter 8: Capital Bets: ROI, Fab Theses and Unaided Verdicts

Technical limits become numbers in a bet over time, whose weakest assumption the learner must find and judge unaided.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Payback and what it hides | `procedural` | Up-front versus running cost, Yearly net cash flow, Payback period | ch00.it08, ch07.it03, ch07.it04 | Labor saved is the whole return on automation; The shortest payback is always the best investment | - |
| `ch08.it02` | A dollar later is worth less | `procedural` | Discounting, Net present value, Discount rate | ch00.it02, ch08.it01 | Total future savings minus the price shows whether a project pays | - |
| `ch08.it03` | Idle capital: the economics of a fab | `mixed` | Depreciation (spreading capital over years), Capacity utilization, Cost per wafer | ch01.it05, ch03.it05, ch08.it01 | A fab's cost per wafer is fixed by its technology; Announced capacity equals wafers that will be sold | `metaphor_illustration`: A hired coach with one fixed fee, full and then nearly empty, beside a fab with busy and then idle tools, showing the share each rider or wafer carries |
| `ch08.it04` | Find the assumption that flips the answer | `procedural` | One-input-at-a-time sensitivity, Linked-input scenarios, Thesis-killing assumption | ch06.it05, ch08.it02, ch08.it03 | A detailed spreadsheet is an accurate forecast; Uncertain inputs go wrong one at a time and independently | - |
| `ch08.it05` | Unaided capstone: a fab investment thesis | `mixed` | Thesis dependency chain, Evidence request list, Invest, stage or decline verdict | ch02.it06, ch03.it06, ch04.it05, ch08.it04 | A leading-edge label makes a fab a safe bet | - |
| `ch08.it06` | Final transfer: unlabeled pitches, your method | `mixed` | Claim triage (which limits apply), Verdict with stated confidence | ch05.it06, ch06.it07, ch07.it06, ch08.it05 | One fixed checklist, applied in the same order, can judge every pitch | - |
