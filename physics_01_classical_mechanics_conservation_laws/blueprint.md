# Course Blueprint: Physics 01 — Classical Mechanics & Conservation Laws

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen mechanics scenario (kinematics, forces, work-energy, momentum, rotational motion, or oscillations), construct the free-body or conservation model from first principles and solve for unknown quantities unaided, without formula-sheet memorisation.
- **Assumed Prerequisites:** Arithmetic with signed numbers, fractions and decimals, Rearranging a single linear equation for one unknown, Reading and plotting points on x–y axes
- **Detected Pre-Training Gaps:** SI units, unit conversion and dimensional checking, Squares, square roots, scaling laws and substitution across two equations, Rate of change as graph slope (no formal derivatives), Accumulated change as signed area (no formal integrals), Similar triangles, Pythagoras and right-triangle trigonometry, Vector components, addition and subtraction, Time-step update loops, hand-traced and then written unaided

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Physics | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Quantities, Units, and the Dimension Check"]
    ch00_it02["ch00.it02: Algebra Moves: Squares, Scaling, and Two Linked Equations"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Rate of Change as Slope"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Accumulation as Signed Area"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Triangles: Similarity, Pythagoras, Sine and Cosine"]
    ch00_it02 --> ch00_it05
    ch00_it06["ch00.it06: Vectors as Arrows: Components, Sums, and Changes"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Time-Stepping: Trace It, Then Write It"]
    ch00_it03 --> ch00_it07
    ch00_it04 --> ch00_it07
    ch01_it01["ch01.it01: Frames, Position, and Displacement"]
    ch00_it06 --> ch01_it01
    ch01_it02["ch01.it02: Velocity and Acceleration as Rates of Change"]
    ch00_it04 --> ch01_it02
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Constant Acceleration, Rebuilt from One Graph"]
    ch00_it02 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Free Fall"]
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Projectiles: Two Motions, One Clock"]
    ch00_it06 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Circular Motion: Accelerating at Constant Speed"]
    ch00_it05 --> ch01_it06
    ch00_it06 --> ch01_it06
    ch01_it02 --> ch01_it06
    ch02_it01["ch02.it01: Force as Interaction and the Law of Inertia"]
    ch00_it06 --> ch02_it01
    ch01_it02 --> ch02_it01
    ch02_it02["ch02.it02: Second Law: Net Force Changes Velocity"]
    ch00_it07 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Third Law: Pairs Act on Different Bodies"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Free-Body Diagrams from First Principles"]
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Weight, Normal Force, and Scale Readings"]
    ch02_it04 --> ch02_it05
    ch03_it01["ch03.it01: Inclines and Tilted Axes"]
    ch00_it05 --> ch03_it01
    ch02_it05 --> ch03_it01
    ch03_it02["ch03.it02: Static and Kinetic Friction"]
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Tension and Connected Bodies"]
    ch00_it02 --> ch03_it03
    ch02_it05 --> ch03_it03
    ch03_it04["ch03.it04: Circular-Motion Dynamics"]
    ch01_it06 --> ch03_it04
    ch02_it05 --> ch03_it04
    ch03_it02 --> ch03_it04
    ch03_it05["ch03.it05: Ideal Springs and Hooke's Law"]
    ch00_it03 --> ch03_it05
    ch02_it05 --> ch03_it05
    ch03_it06["ch03.it06: Drag and Terminal Velocity"]
    ch00_it07 --> ch03_it06
    ch02_it02 --> ch03_it06
    ch02_it05 --> ch03_it06
    ch04_it01["ch04.it01: Work: Force Along a Displacement"]
    ch00_it04 --> ch04_it01
    ch00_it06 --> ch04_it01
    ch02_it04 --> ch04_it01
    ch04_it02["ch04.it02: Kinetic Energy and the Work-Energy Theorem"]
    ch01_it03 --> ch04_it02
    ch02_it02 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Potential Energy: Gravity and Springs"]
    ch03_it05 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Conserving Mechanical Energy with Bar Charts"]
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Friction and the Full Energy Ledger"]
    ch03_it02 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch04_it06["ch04.it06: Power and Efficiency"]
    ch00_it03 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch04_it07["ch04.it07: Which Tool: Forces or Energy?"]
    ch03_it04 --> ch04_it07
    ch04_it05 --> ch04_it07
    ch05_it01["ch05.it01: Momentum and Impulse"]
    ch00_it04 --> ch05_it01
    ch02_it02 --> ch05_it01
    ch05_it02["ch05.it02: Momentum Conservation from the Third Law"]
    ch02_it03 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Collisions and Explosions in One Dimension"]
    ch00_it02 --> ch05_it03
    ch04_it02 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Momentum in Two Dimensions"]
    ch00_it05 --> ch05_it04
    ch00_it06 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Centre of Mass"]
    ch01_it05 --> ch05_it05
    ch05_it02 --> ch05_it05
    ch05_it06["ch05.it06: Chaining Momentum and Energy"]
    ch04_it07 --> ch05_it06
    ch05_it03 --> ch05_it06
    ch06_it01["ch06.it01: Angular Kinematics and Radians"]
    ch01_it03 --> ch06_it01
    ch01_it06 --> ch06_it01
    ch06_it02["ch06.it02: Torque and the Lever Arm"]
    ch00_it05 --> ch06_it02
    ch00_it06 --> ch06_it02
    ch02_it04 --> ch06_it02
    ch06_it03["ch06.it03: Static Equilibrium"]
    ch00_it02 --> ch06_it03
    ch05_it05 --> ch06_it03
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Moment of Inertia: Where the Mass Sits"]
    ch02_it02 --> ch06_it04
    ch06_it01 --> ch06_it04
    ch06_it02 --> ch06_it04
    ch06_it05["ch06.it05: Rotational Dynamics and Massive Pulleys"]
    ch03_it03 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch07_it01["ch07.it01: Spin Energy and Rolling"]
    ch03_it02 --> ch07_it01
    ch04_it04 --> ch07_it01
    ch05_it05 --> ch07_it01
    ch06_it04 --> ch07_it01
    ch07_it02["ch07.it02: Angular Momentum"]
    ch05_it01 --> ch07_it02
    ch06_it02 --> ch07_it02
    ch06_it05 --> ch07_it02
    ch07_it03["ch07.it03: Conservation of Angular Momentum"]
    ch04_it05 --> ch07_it03
    ch07_it01 --> ch07_it03
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Three Ledgers: Energy, Momentum, Angular Momentum"]
    ch05_it06 --> ch07_it04
    ch07_it01 --> ch07_it04
    ch07_it03 --> ch07_it04
    ch08_it01["ch08.it01: Simple Harmonic Motion: The Restoring Pattern"]
    ch00_it07 --> ch08_it01
    ch03_it05 --> ch08_it01
    ch08_it02["ch08.it02: Oscillation as the Shadow of Circular Motion"]
    ch01_it06 --> ch08_it02
    ch06_it01 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Deriving the Oscillation Period"]
    ch02_it05 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Energy in Oscillation"]
    ch04_it04 --> ch08_it04
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Pendulums and the Small-Angle Boundary"]
    ch03_it04 --> ch08_it05
    ch06_it01 --> ch08_it05
    ch08_it03 --> ch08_it05
    ch08_it06["ch08.it06: Cold-Scenario Synthesis"]
    ch06_it03 --> ch08_it06
    ch06_it05 --> ch08_it06
    ch07_it04 --> ch08_it06
    ch08_it04 --> ch08_it06
    ch08_it05 --> ch08_it06
```

## Chapter 0: Pre-training: Units, Rates, Triangles, Arrows and Time Steps *(Pre-Training)*

Rebuild the few mathematical moves mechanics runs on, each anchored in a physical instance before any notation.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Quantities, Units, and the Dimension Check | `mixed` | Quantity as number × unit, SI base units (m, kg, s) and derived units, Dimensional consistency check | Arithmetic with signed numbers, fractions and decimals | Units are labels added at the end. Refute: carry them through v × t and v ÷ t; only one yields metres; Matching units prove an equation. Refute: d = vt and d = 2vt both pass |
| `ch00.it02` | Algebra Moves: Squares, Scaling, and Two Linked Equations | `procedural` | Undoing a square with a square root, Proportional and square-law scaling, Substitution to eliminate one of two unknowns | ch00.it01, Rearranging a single linear equation for one unknown | Doubling any input doubles the output. Refute: double a square's side and count the tiles; √(a² + b²) = a + b. Refute: a = 3 and b = 4 give 5, not 7 |
| `ch00.it03` | Rate of Change as Slope | `conceptual` | Average rate as Δquantity ÷ Δtime, Instantaneous rate as the slope of a zoomed-in curve, Signed slope | ch00.it01, Reading and plotting points on x–y axes | A large value means a large rate. Refute: a full, undisturbed tank has a high level and zero rate; The average rate holds at every instant. Refute: a journey that includes stops at red lights |
| `ch00.it04` | Accumulation as Signed Area | `conceptual` | Change as signed area under a rate graph, Summing thin strips, Slope and area as reverse operations | ch00.it03 | Area is always positive. Refute: draining is negative flow and the volume falls; The area is the final value. Refute: two tanks with identical flow graphs but different starting levels |
| `ch00.it05` | Triangles: Similarity, Pythagoras, Sine and Cosine | `mixed` | Similar triangles keep side ratios fixed, Pythagorean theorem, Sine, cosine, tangent and their inverses | ch00.it02 | Cosine always gives x and sine always gives y. Refute: measure the angle from the vertical and they swap; Sine grows in proportion to the angle. Refute: sin 60° is not twice sin 30° |
| `ch00.it06` | Vectors as Arrows: Components, Sums, and Changes | `mixed` | Magnitude-direction and signed components, Tip-to-tail addition, Subtraction as the change arrow Δ | ch00.it05 | Magnitudes add like ordinary numbers. Refute: 3 m east then 4 m north ends 5 m from the start; Equal lengths mean equal vectors. Refute: 5 m/s east versus 5 m/s west |
| `ch00.it07` | Time-Stepping: Trace It, Then Write It | `procedural` | State variables, Update rule: new = old + rate × Δt, Loop over small time steps | ch00.it03, ch00.it04 | A step already uses the end-of-step rate. Refute: trace one coarse step and mark which value was read; Computer output is exact. Refute: halve Δt and watch the answer move |

## Chapter 1: Kinematics: Describing Motion

Motion is position, its rate, and that rate's rate, expressed as arrows in a chosen frame, before asking why it changes.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Frames, Position, and Displacement | `conceptual` | Reference frame: origin, axes, positive direction, clock, Displacement versus distance travelled, Point-particle model | ch00.it06 | Displacement equals distance travelled. Refute: one full lap of a track; Negative position means moving backwards. Refute: walk in the +x direction starting from x = −5 m |
| `ch01.it02` | Velocity and Acceleration as Rates of Change | `conceptual` | Velocity as rate of change of position, Acceleration as rate of change of velocity, Linked x–t, v–t and a–t graphs | ch00.it04, ch01.it01 | Negative acceleration always means slowing down. Refute: v < 0 with a < 0 is speeding up; Faster means larger acceleration. Refute: a jet cruising at constant velocity |
| `ch01.it03` | Constant Acceleration, Rebuilt from One Graph | `procedural` | v = v₀ + at from slope, Δx from trapezium area, Eliminating t to link v² and Δx | ch00.it02, ch01.it02 | These equations fit any motion. Refute: apply them to a stop-and-go trip and compare with the graph area; Average velocity is always (v₀ + v) ÷ 2. Refute: a curved v–t graph |
| `ch01.it04` | Free Fall | `mixed` | Uniform downward acceleration g ≈ 9.8 m/s², One sign convention through rise, apex and fall, Idealisation: negligible air resistance | ch01.it03 | Heavier objects fall faster. Refute: tie a light and a heavy stone together and ask how the pair must fall; Acceleration is zero at the top. Refute: velocity is still changing by 9.8 m/s each second as it passes through zero |
| `ch01.it05` | Projectiles: Two Motions, One Clock | `procedural` | Resolving launch velocity, Independent horizontal and vertical motion, Time as the link between axes | ch00.it06, ch01.it04 | A forward throwing force keeps the ball going and wears off (impetus). Refute: name what touches it after release; A horizontally launched ball lands later than a dropped one. Refute: their vertical tables are identical |
| `ch01.it06` | Circular Motion: Accelerating at Constant Speed | `conceptual` | Velocity tangent to the path, Inward acceleration from Δv, v²/r from similar triangles | ch00.it05, ch00.it06, ch01.it02 | Constant speed means zero acceleration. Refute: the velocity arrow turns, so Δv is not zero; A released object flies radially outward. Refute: it leaves along the tangent |

## Chapter 2: Newton's Laws and the Free-Body Diagram

Every force is an interaction with a nameable agent, the net force sets acceleration rather than velocity, and the free-body diagram is the model.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Force as Interaction and the Law of Inertia | `conceptual` | Force as a push or pull by a named agent, Net force as a vector sum, Newton's first law and inertial frames | ch00.it06, ch01.it02 | Motion needs a force stored in the object (impetus). Refute: a puck on ever-smoother ice slides ever farther; Constant velocity needs a net forward force. Refute: at steady cruise, drive and resistance sum to zero |
| `ch02.it02` | Second Law: Net Force Changes Velocity | `conceptual` | Mass as resistance to velocity change, ΣF = ma, component by component, The newton as kg·m/s² | ch00.it07, ch02.it01 | Force is proportional to velocity. Refute: a steady net force adds the same Δv each second at any speed; Objects always move in the direction of the net force. Refute: a ball still rising while gravity pulls down |
| `ch02.it03` | Third Law: Pairs Act on Different Bodies | `conceptual` | Interaction pair: equal, opposite, same type, Third-law pair versus balanced forces | ch02.it02 | The heavier or faster body exerts the larger force. Refute: two colliding force sensors read equal; Weight and normal force on a book are a third-law pair. Refute: both act on the book, and in an accelerating lift they differ |
| `ch02.it04` | Free-Body Diagrams from First Principles | `procedural` | Choosing the system, Inventory of contact and long-range forces, Diagram to component equations | ch02.it03 | ma, or a force of motion, is drawn as an extra arrow. Refute: no agent can be named for it; Forces the object exerts on others belong on its diagram. Refute: they change the others' motion, not its own |
| `ch02.it05` | Weight, Normal Force, and Scale Readings | `conceptual` | Weight as Earth's pull mg, Normal force solved from ΣF = ma, Scale reading and loss of contact | ch02.it04 | Normal force always equals mg. Refute: accelerate the lift or push down at an angle; Free fall or orbit means gravity is off. Refute: gravity causes that motion; only the contact force vanishes |

## Chapter 3: Force Models: Slopes, Friction, Ropes, Curves, Springs and Drag

Each new force law is just a rule for one more arrow on the same free-body diagram.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Inclines and Tilted Axes | `procedural` | Aligning axes with the surface (change of basis), Resolving weight along and into the slope, Limit checks at 0° and 90° | ch00.it05, ch02.it05 | N = mg on a slope. Refute: at 90° the surface is not pressed at all; A downhill force acts in addition to weight. Refute: it is a component of mg, so drawing both double-counts |
| `ch03.it02` | Static and Kinetic Friction | `mixed` | Static friction adjusts up to μ_s N, Kinetic friction μ_k N opposes relative sliding, Assume-stick-then-test procedure | ch03.it01 | Static friction always equals μ_s N. Refute: an unpushed box on a level floor feels none; Friction always opposes motion. Refute: static friction drives a walker forward |
| `ch03.it03` | Tension and Connected Bodies | `procedural` | Tension as a rope's pull along itself, Ideal rope and pulley assumptions, Shared acceleration linking two diagrams | ch00.it02, ch02.it05 | Tension always equals the hanging weight. Refute: the hanging mass could then never accelerate; A rope pulled with 100 N at each end carries 200 N. Refute: it is the same as tying one end to a wall, giving 100 N |
| `ch03.it04` | Circular-Motion Dynamics | `procedural` | Centripetal as a net inward sum, not a new force, Radial axis choice, Lose-contact condition | ch01.it06, ch02.it05, ch03.it02 | A centrifugal force pushes riders outward. Refute: from the ground no agent pushes out; inertia carries them straight on; Centripetal force is an extra arrow. Refute: name its agent and find tension, friction, gravity or N |
| `ch03.it05` | Ideal Springs and Hooke's Law | `mixed` | Displacement from natural length, Restoring force F = −kx, Stiffness k as a graph slope | ch00.it03, ch02.it05 | x is the spring's total length. Refute: at natural length the force is zero although the length is not; A spring pulls equally hard at any stretch. Refute: the sloped force-stretch data |
| `ch03.it06` | Drag and Terminal Velocity | `conceptual` | Speed-dependent drag, Terminal velocity as force balance, Stepping a changing acceleration | ch00.it07, ch02.it02, ch02.it05 | No forces act at terminal velocity. Refute: drag and weight are both present and cancel; Opening a parachute throws the skydiver upward. Refute: acceleration is upward while velocity stays downward |

## Chapter 4: Work and Energy Conservation

Energy is a ledger: choose a system and two snapshots, then account for every transfer.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Work: Force Along a Displacement | `conceptual` | Work as signed parallel force × displacement, Dot product as projection, Variable-force work as F–x area | ch00.it04, ch00.it06, ch02.it04 | Holding a heavy box still does work on it. Refute: a shelf does the same job with no energy supply; The normal force never does work. Refute: the floor of a rising lift |
| `ch04.it02` | Kinetic Energy and the Work-Energy Theorem | `mixed` | Deriving ½mv² from the second law, Net work equals ΔK, Kinetic energy as a non-negative scalar | ch01.it03, ch02.it02, ch04.it01 | Doubling speed doubles kinetic energy. Refute: compare the two stopping distances; Kinetic energy has a direction. Refute: equal speeds east and west give equal K |
| `ch04.it03` | Potential Energy: Gravity and Springs | `conceptual` | Path-independent (conservative) work, Gravitational mgh with a chosen zero, Spring ½kx² from triangle area | ch03.it05, ch04.it02 | Potential energy belongs to one object alone. Refute: with no Earth, lifting stores nothing; Potential energy cannot be negative. Refute: put the zero level above the object |
| `ch04.it04` | Conserving Mechanical Energy with Bar Charts | `procedural` | System and snapshot selection, Energy bar chart, K_i + U_i = K_f + U_f | ch04.it03 | A steeper track gives more speed for the same drop. Refute: only the height change enters the chart; Equal final speed means equal travel time. Refute: race two differently shaped frictionless tracks |
| `ch04.it05` | Friction and the Full Energy Ledger | `procedural` | Thermal energy f_k × sliding distance, External work across the system boundary, Total energy accounting | ch03.it02, ch04.it04 | Friction destroys energy. Refute: the missing mechanical energy reappears as warmed surfaces; Energy is conserved only without friction. Refute: the total still balances; only the mechanical share drops |
| `ch04.it06` | Power and Efficiency | `mixed` | Power as rate of energy transfer (watt), P = F·v, Efficiency as useful output over input | ch00.it03, ch04.it05 | Power and energy are the same thing. Refute: watts describe how fast joules move; A more powerful motor does more work on the same lift. Refute: same mgh, less time |
| `ch04.it07` | Which Tool: Forces or Energy? | `procedural` | Cue-based model selection, Chaining energy with a radial force equation | ch03.it04, ch04.it05 | Minimum speed at the top of a loop is zero. Refute: set N = 0 in the radial equation to get v² = gr; Any equation with the right letters applies. Refute: state each equation's conditions first |

## Chapter 5: Linear Momentum, Collisions and Centre of Mass

Internal forces cancel in pairs, so a system's total momentum changes only through external impulse.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Momentum and Impulse | `conceptual` | Momentum mv as a vector, Impulse as F–t area, Impulse equals Δp | ch00.it04, ch02.it02 | Sticking and bouncing balls receive equal impulse. Refute: compute the signed Δp for each; Momentum is kinetic energy by another name. Refute: equal p with unequal masses gives unequal K |
| `ch05.it02` | Momentum Conservation from the Third Law | `conceptual` | Internal versus external forces, Cancellation of internal impulses, Axis-by-axis conservation condition | ch02.it03, ch05.it01 | Each body's momentum is conserved separately. Refute: both skaters start at rest and end up moving; Momentum is conserved for any chosen system. Refute: a falling ball's momentum grows unless Earth is included |
| `ch05.it03` | Collisions and Explosions in One Dimension | `procedural` | Perfectly inelastic and explosive events, Elastic collisions also conserve K, Relative-velocity reversal | ch00.it02, ch04.it02, ch05.it02 | Momentum is lost in inelastic collisions. Refute: total p balances while K drops; Every collision conserves kinetic energy. Refute: two clay lumps that stick |
| `ch05.it04` | Momentum in Two Dimensions | `procedural` | Component-wise conservation, Momentum arrow diagram, Speed and direction from components | ch00.it05, ch00.it06, ch05.it03 | Momentum magnitudes add regardless of direction. Refute: identical cars meeting head-on at equal speed total zero |
| `ch05.it05` | Centre of Mass | `conceptual` | Mass-weighted average position, Total momentum = M v_cm, Only external force accelerates the centre | ch01.it05, ch05.it02 | The centre of mass must lie within the material. Refute: a ring or a boomerang; Internal forces can shift an isolated system's centre. Refute: walking along a raft sends the raft backwards |
| `ch05.it06` | Chaining Momentum and Energy | `procedural` | Splitting a process into stages, One justified conservation law per stage | ch04.it07, ch05.it03 | The bullet's initial kinetic energy becomes the swing's final potential energy. Refute: compute the K lost in the embedding collision |

## Chapter 6: Rotation: Torque and Moment of Inertia

Rotation mirrors translation once position becomes angle, force becomes torque, and mass becomes moment of inertia.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Angular Kinematics and Radians | `mixed` | Radian as arc ÷ radius, Angular velocity and acceleration, Rim relations v = rω and a_t = rα | ch01.it03, ch01.it06 | All points on a disc share one linear speed. Refute: compare the arc lengths at two radii in one turn; Degrees work in s = rθ. Refute: a full turn would give 360r instead of 2πr |
| `ch06.it02` | Torque and the Lever Arm | `conceptual` | Torque = force × perpendicular lever arm, Sign by rotation sense, 2D cross product as signed area (determinant) | ch00.it05, ch00.it06, ch02.it04 | A bigger force always gives a bigger torque. Refute: push hard at a door's hinge; Torque is work because both are N·m. Refute: work uses the parallel part of the force, torque the perpendicular part |
| `ch06.it03` | Static Equilibrium | `procedural` | ΣF = 0 together with Στ = 0, Pivot choice to eliminate unknowns, Weight acting at the centre of mass | ch00.it02, ch05.it05, ch06.it02 | The pivot must be a physical hinge. Refute: solve one beam about two points and get the same forces; Zero net force guarantees no rotation. Refute: equal and opposite pushes on a steering wheel |
| `ch06.it04` | Moment of Inertia: Where the Mass Sits | `conceptual` | τ = mr²α for one point mass, I = Σmr² about a stated axis, Ranking shapes by mass distribution | ch02.it02, ch06.it01, ch06.it02 | Moment of inertia depends only on mass. Refute: twirl a rod with weights near the middle, then at the ends; A body has a single moment of inertia. Refute: the same rod about its centre and about its end |
| `ch06.it05` | Rotational Dynamics and Massive Pulleys | `procedural` | Στ = Iα on a fixed axis, Unequal tensions across a massive pulley, Linking equations by a = Rα | ch03.it03, ch06.it04 | Tension is equal on both sides of any pulley. Refute: net torque would be zero and a massive pulley could not speed up |

## Chapter 7: Rolling and Angular Momentum

Add spin to the energy ledger and gain a third conserved quantity, governed by external torque.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Spin Energy and Rolling | `mixed` | Rotational kinetic energy ½Iω², No-slip constraint v = Rω, K split into translation plus spin | ch03.it02, ch04.it04, ch05.it05, ch06.it04 | All shapes rolling down the same height arrive equally fast. Refute: race a hoop against a disc; Friction in pure rolling drains energy. Refute: the contact point is momentarily at rest |
| `ch07.it02` | Angular Momentum | `conceptual` | Particle L = momentum × perpendicular distance, Rigid-body L = Iω, External torque = ΔL ÷ Δt | ch05.it01, ch06.it02, ch06.it05 | Only rotating objects have angular momentum. Refute: a ball thrown at a door's edge sets it swinging; L needs no reference point. Refute: compute one particle's L about two origins |
| `ch07.it03` | Conservation of Angular Momentum | `procedural` | Zero external torque about a chosen axis, Changing I changes ω, Rotational collisions about a pivot | ch04.it05, ch07.it01, ch07.it02 | K is unchanged when a skater pulls their arms in. Refute: L²/2I rises by the work the arms do; If L is conserved, p must be too. Refute: the hinge pushes on a struck rod |
| `ch07.it04` | Three Ledgers: Energy, Momentum, Angular Momentum | `procedural` | Admissibility test: work, external force, external torque, Stage-by-stage law selection with rotation | ch05.it06, ch07.it01, ch07.it03 | E, p and L are conserved together in any self-contained-looking event. Refute: clay hitting a pivoted rod generally keeps only L about the hinge |

## Chapter 8: Oscillations and Cold-Scenario Synthesis

A restoring force proportional to displacement produces motion like the shadow of a rotating arrow, and the course closes with unaided model selection.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Simple Harmonic Motion: The Restoring Pattern | `conceptual` | Equilibrium and restoring force, Amplitude, period and frequency, Amplitude-independent period | ch00.it07, ch03.it05 | A larger amplitude means a proportionally longer period. Refute: time two amplitudes in the loop; Speed is greatest at the extremes. Refute: the mass must stop there to turn round |
| `ch08.it02` | Oscillation as the Shadow of Circular Motion | `conceptual` | Cosine and sine of any angle as a rotating arrow's shadows, x = A cos(ωt + φ), Phase relations of x, v and a | ch01.it06, ch06.it01, ch08.it01 | Zero velocity means zero force. Refute: the spring force is largest at the turning point; The mass is really moving in a circle. Refute: it moves on a line; only the reference arrow turns |
| `ch08.it03` | Deriving the Oscillation Period | `procedural` | Matching a = −(k/m)x with a = −ω²x, ω = √(k/m) and T = 2π/ω, Effective stiffness about equilibrium | ch02.it05, ch08.it02 | A heavier mass oscillates faster. Refute: same spring force, more inertia; Hanging a spring vertically changes its period. Refute: gravity only shifts the equilibrium |
| `ch08.it04` | Energy in Oscillation | `mixed` | Exchange between K and spring U, Total energy ½kA², Speed at any position | ch04.it04, ch08.it03 | Doubling amplitude doubles the stored energy. Refute: the triangle under the force-stretch line quadruples |
| `ch08.it05` | Pendulums and the Small-Angle Boundary | `conceptual` | Tangential restoring force mg sin θ, sin θ ≈ θ for small angles in radians, T ≈ 2π√(L/g) | ch03.it04, ch06.it01, ch08.it03 | A heavier bob swings faster. Refute: mass cancels from the tangential equation; The period formula holds at any amplitude. Refute: a swing released at 90° takes about 18% longer |
| `ch08.it06` | Cold-Scenario Synthesis | `mixed` | Model-selection decision procedure, Rebuilding relations from definitions and laws, Self-audit: units, limits, signs and size | ch06.it03, ch06.it05, ch07.it04, ch08.it04, ch08.it05 | Surface features identify the model. Refute: two look-alike ramp problems, one needing energy and one needing forces |
