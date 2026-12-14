## Energy, Temperature, and Heat at the Particle Scale

### Advance Organizer

**Where this fits.** This course asks four kinds of questions about a chemical system. Will it happen on its own? How fast? Where does it stop? What does it do when you push on it? Every one of them is answered by tracking where energy sits and where it moves. This unit builds the three bookkeeping tools you need before any of that.

**Refresher (ch00.it01).** Matter is made of particles (atoms, molecules, ions). Bonds hold atoms together *inside* a particle, attractions act *between* particles, and a phase label (s, l, g, aq) tells you how the particles are arranged and how freely they move.

**The puzzle this unit solves.** Put a lump of ice at 0 °C on a hot plate and it absorbs energy steadily, yet a thermometer in it reads 0 °C the whole time it melts. Energy goes in and the temperature does not move. By the end you will be able to say where the energy went.

**Three tools you will build:**

1. Kinetic and potential energy of particles (two places energy can sit).
2. Conservation of energy (the rule for tracking it).
3. Kelvin temperature versus heat (a *level* versus a *transfer*).

> **Defaults used in this unit.** Everyday temperatures appear in °C, and the model uses Kelvin. Energy is counted in made-up **energy tokens** so every step of the bookkeeping is visible. The real unit comes later, and the token ratios below are chosen to be realistic for water.

---

> [!question] Entry Prediction  
> A beaker holds a mixture of ice and liquid water at 0 °C. You turn on a hot plate under it. For the next few minutes ice is visibly melting. (a) What does a thermometer in the mixture read? (b) Energy is clearly flowing in from the hot plate. Where do you think it is going? Commit to a guess before reading on.

> [!check]- Answer & Why  
> (a) The thermometer keeps reading 0 °C until the last ice is gone. (b) The energy goes into pulling the water molecules out of their fixed ice positions, which means into *potential* energy, not into faster motion. The thermometer responds only to how fast the particles move on average, and that has not changed. If you guessed that the temperature rises, you were treating "energy in" and "temperature up" as the same event. The rest of the unit separates them.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: two ions released

**Two terms, defined plainly.**

- **Kinetic energy (KE)** is the energy a particle has because it is moving. Faster means more KE.
- **Potential energy (PE)** is energy stored in an *arrangement*. A ball held at the top of a staircase is not moving, yet the arrangement (ball high above floor) stores energy that can turn into motion. For particles, the arrangement that matters is how far apart attracting particles are. Farther apart stores more PE. Closer together stores less.

**Scenario.** A Na⁺ ion and a Cl⁻ ion (opposite charges attract) start far apart and at rest. Release them and watch.

#### Stage 2 — Representational: the energy ledger

| Moment | Separation | KE (tokens) | PE (tokens) | KE + PE |
| --- | --- | --- | --- | --- |
| Released | far | 0 | 10 | 10 |
| Mid-flight | closer | 4 | 6 | 10 |
| Touching | close | 9 | 1 | 10 |

Two things to notice. As the ions approach, PE falls and KE rises by exactly the same amount. The total never changes.

> [!info] Worked Example 1 — Where does the energy go next?  
> **Step 1.** At "touching," the pair has 9 tokens of KE. They are moving fast, so left alone they would rebound apart like a ball on a spring.  
> **Step 2.** In a liquid or solid, neighbors are all around. The pair collides with them and hands over its KE.  
> **Step 3.** The pair is left slow and close, with PE 1. The 9 tokens now live as extra KE in the neighbors, so the neighborhood is slightly **warmer**.  
> **Step 4. Check conservation:** the pair's total fell from 10 to 1, the neighbors' total rose by 9, and the combined total is unchanged.  
> **Rationale:** attraction converts PE to KE as particles approach. Neighbors can carry the KE away, which is why the pair stays together and the surroundings warm.  
> **Reverse it:** pulling the ions from "touching" back to "far" must *add* 9 tokens of PE. Those tokens have to come from somewhere, either the KE of neighbors (they cool) or heat arriving from outside.

#### Stage 3 — Abstract: the invariants (first pass)

- **Total energy = KE + PE.** For any collection of particles, energy is never created or destroyed. It only converts between KE and PE or moves from one piece of matter to another.
- **Bringing attracting particles together lowers PE and raises KE.**
- **Pulling attracting particles apart raises PE and costs energy.**

---

#### Kelvin temperature and heat

**Temperature.** Particles in a sample do not all move at the same speed. Temperature reports their **average kinetic energy**. We use the **Kelvin** scale because its zero is meaningful: 0 K is the floor of motion energy for ordinary matter. The conversion is

$$
T_K = T_C + 273.15
$$

Celsius zero is just where water freezes, so Celsius numbers cannot be compared as ratios. Compare 20 °C and 40 °C:

$$
\frac{313.15\ \text{K}}{293.15\ \text{K}} \approx 1.068
$$

Raising a gas from 20 °C to 40 °C ("doubling" the Celsius number) raises its average KE by only about 7%. Going from 300 K to 600 K doubles it.

**Heat.** Heat is **energy in transit**: energy moving from one piece of matter to another *because they are at different temperatures*. Heat is not a substance stored in an object. Stored energy is KE and PE, and heat is what you call it while it is on the move.

```mermaid
flowchart TD
  H["Heat arrives: energy moves in from a hotter neighbor"] --> Q{"What does the energy become?"}
  Q -->|"particles speed up"| KE["Average KE rises, so temperature rises"]
  Q -->|"attractions are pulled apart"| PE["PE rises, so phase changes and temperature holds"]
```

---

> [!info] Worked Example 2 — The melting plateau, with numbers  
> **Setup.** 50 ice particles at 0 °C (273.15 K) on a hot plate delivering 60 tokens per minute. Freeing one particle from the ice arrangement costs 6 tokens of PE.  
> **Step 1. Total energy needed to melt:** $50 \times 6 = 300$ tokens.  
> **Step 2. Time:** $300 \div 60 = 5$ minutes.  
> **Step 3. What happens to KE and temperature during those 5 minutes?** Every token delivered becomes PE (particles being pulled out of their fixed positions). Average KE is unchanged, so the temperature stays at 273.15 K.  
> **Step 4. After minute 5,** no ice remains to loosen. All 60 tokens per minute now go into KE, and the temperature starts to rise.  
> **Check by conservation:** 300 tokens in, 300 tokens of PE gained, 0 tokens of KE gained.

The heating curve below shows the whole journey:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 270" role="img" aria-labelledby="hc-title" style="max-width:100%;height:auto">  
<title id="hc-title">Heating curve of water: temperature versus energy added (svg_diagram)</title>  
<line x1="50" y1="220" x2="425" y2="220" stroke="currentColor" stroke-width="1.5" />  
<line x1="50" y1="15" x2="50" y2="220" stroke="currentColor" stroke-width="1.5" />  
<line x1="50" y1="150" x2="200" y2="150" stroke="currentColor" stroke-width="0.5" stroke-dasharray="3 3" />  
<line x1="50" y1="80" x2="270" y2="80" stroke="currentColor" stroke-width="0.5" stroke-dasharray="3 3" />  
<polyline points="60,200 120,150 200,150 270,80 370,80 405,45" fill="none" stroke="currentColor" stroke-width="2.5" />  
<text x="46" y="154" font-size="10" text-anchor="end" fill="currentColor">273.15 K</text>  
<text x="46" y="84" font-size="10" text-anchor="end" fill="currentColor">373.15 K</text>  
<text x="237" y="250" font-size="11" text-anchor="middle" fill="currentColor">Energy added by heat →</text>  
<text x="14" y="120" font-size="11" fill="currentColor" transform="rotate(-90 14 120)">Temperature (K)</text>  
<text x="58" y="128" font-size="10" fill="currentColor">ice warms: KE up</text>  
<text x="160" y="170" font-size="10" text-anchor="middle" fill="currentColor">melting: PE up</text>  
<text x="250" y="145" font-size="10" fill="currentColor">liquid warms: KE up</text>  
<text x="320" y="100" font-size="10" text-anchor="middle" fill="currentColor">boiling: PE up</text>  
<text x="245" y="45" font-size="10" fill="currentColor">steam warms: KE up</text>  
</svg>

Reading the graph: the flat stretches are where energy goes into PE. The rising stretches are where energy goes into KE. The boiling plateau is longer than the melting plateau because pulling particles *completely* apart costs far more than loosening them.

---

> [!info] Faded Example 1 — Boiling (you complete the last steps)  
> **Setup.** 20 liquid-water particles at 373.15 K (100 °C) on a hot plate delivering 100 tokens per minute. Pulling one particle out of the liquid into the gas costs 40 tokens. This 40 : 6 ratio against melting roughly matches real water.  
> **Step 1 (given).** Total tokens needed: $20 \times 40 = 800$.  
> **Step 2.** How many minutes until all the liquid is steam?  
> **Step 3.** What is the temperature during that time, and which kind of energy took the tokens?

> [!question] Faded Example 1 — Finish Steps 2 and 3  
> Write both answers, with a one-line reason for the temperature.

> [!check]- Answer & Why  
> **Step 2:** $800 \div 100 = 8$ minutes. **Step 3:** the temperature stays at 373.15 K. All 800 tokens became PE, because the particles were pulled apart against their mutual attraction, so average KE did not change. This is the same structure as the melting plateau, with a bigger cost per particle.

> [!info] Faded Example 2 — Condensation (you do most of it)  
> **Setup.** The 20 steam particles from above hit a cold mirror and condense back to liquid at 373.15 K. Only the first step is given: attractions re-form, so PE *falls* by $20 \times 40 = 800$ tokens.

> [!question] Faded Example 2 — Trace the rest  
> (a) Where do the 800 tokens go? (b) What happens to the mirror's temperature? (c) What does conservation of energy say about the total across steam, liquid, and mirror?

> [!check]- Answer & Why  
> (a) They become KE of the mirror's particles and of the surrounding liquid, passed on through collisions. This is the same transfer as Worked Example 1, only larger. (b) The mirror warms, because it received 800 tokens as heat from the condensing steam. (c) The total is unchanged. The steam lost 800 tokens of PE and the mirror gained 800 tokens of KE. This is why a steam burn is worse than a hot-water burn at the same temperature. Condensing on your skin dumps the PE released by re-forming attractions *on top of* the cooling energy.

---

### First-Principles Mechanism & Misconceptions

#### Why heat flows from hot to cold

Put a fast-particle region next to a slow-particle region. When a fast particle collides with a slow one, on average the slow one speeds up and the fast one slows down. Many collisions later, the average KEs match, and by definition the temperatures match. Heat is the *net* energy handed across in those collisions.

When the temperatures are equal, collisions still happen, but energy given and energy received balance on average. "No net heat" does not mean "nothing happening."

#### Why the thermometer holds still while ice melts

A thermometer's reading is set by the average KE of the particles touching it. During melting, incoming energy is spent entirely on pulling particles out of fixed positions, which is PE. The KE average has no reason to change, so the reading holds.

#### Misconception 1: "Heat and temperature are the same thing"

> [!question] Predict  
> A tiny spark flying off a sparkler is hundreds of degrees hotter than boiling water. A pot holds 10 mol of boiling water, a cup holds 1 mol, and the spark has a few billion particles at most. If each lands on your hand, which can deliver more energy?

> [!check]- Answer & Why  
> The pot, then the cup, and the spark delivers the least. Temperature is an *average per particle* and does not count how many particles there are. The pot has ten times as many particles as the cup, each with the same average KE, so it holds ten times the total KE and can transfer more.

**Refute.** If heat and temperature were the same quantity, the hottest object would always deliver the most energy. It does not. The spark's particles are individually energetic, but there are so few that the total handed to your skin is tiny.

**Repair.** Temperature is a *level* (average KE per particle). Heat is a *transfer* that happens when a temperature difference exists, and the amount depends on the temperature difference *and* on how many particles carry the energy.

#### Misconception 2: "Pulling attracting particles apart releases energy"

> [!question] Predict  
> When liquid water becomes steam, the attractions between water molecules are overcome. Does overcoming those attractions release energy or absorb it? Think about wet skin in a breeze.

> [!check]- Answer & Why  
> It absorbs energy. Wet skin in a breeze feels cold because evaporating water molecules take energy from their neighbors' KE (and from the skin), so the neighbors cool. Separation raises PE, and the energy has to come from somewhere.

**Refute.** The intuition behind this misconception is that "breaking things apart" feels like an explosion. The mistake is attending to the *aftermath* (flying fragments) and ignoring the *cost*. Pulling apart two attracting objects is like prying a magnet off a fridge: you supply the energy, and it is stored as PE in the new arrangement. The reverse, letting the magnet snap back, is what releases it.

**Repair.** *Forming* attractions releases energy (PE becomes KE, the surroundings warm). *Pulling apart* attractions absorbs energy (KE or incoming heat becomes PE). The direction never flips.

#### Boundary conditions of the model

- **Temperature is an average over many particles.** It has no meaning for a single particle.
- **"Double the Kelvin number, double the average KE"** holds cleanly for the straight-line (translational) motion of particles. Treat it as a good model, not an exact law, for every kind of motion in every material.
- **The clean split** (plateaus are pure PE, slopes are pure KE) is a simplification. Real materials also shift their particle spacing a little as they warm, so some PE changes during heating. [Inference] The plateaus are still exact in the sense that temperature is constant there.
- **Inside-particle bonds** follow the same direction rule (breaking absorbs, forming releases). Net energy accounting for whole reactions needs both together and comes in later chapters.

---

#### Seeds for later chapters (preview only)

Misconception 2 has a consequence you will use constantly. Reactions usually have to *partly* pull existing attractions or bonds apart before new ones can form. That costs PE up front, a hump, and only colliding particles with enough KE can climb it. This splits one question into two:

| Question | Set by | Chemists later call it |
| --- | --- | --- |
| Which outcome ends **lowest in stored energy** (most stable)? | Final PE arrangement | **Thermodynamic control** |
| Which outcome is **reached fastest**? | Height of the hump on the way | **Kinetic control** |

Both questions have separate answers. A diamond is a good example: graphite is the more stable arrangement of carbon at ordinary conditions, but diamond has a huge hump in front of it, so it persists. Stability and speed are different properties.

> [!question] Equilibrium seed  
> A sealed, insulated bottle of ice and water sits at 273.15 K for an hour. The amount of ice never changes. Is anything happening to individual molecules?

> [!check]- Answer & Why  
> Yes. Molecules keep leaving the ice and joining it, and the two exchanges happen at the same pace. The **totals** stop changing because the two opposite processes balance. This is **equilibrium**: a balance of opposing processes, not a stop. It also does not require equal amounts. The ice might be 90% or 10% of the mixture and still be balanced. Full treatment comes in later chapters.

---

### Contrasting Cases

#### Energy and temperature across three events and one non-example

| Case | Heat flows? | Temperature changes? | Average KE | Particle PE | Why |
| --- | --- | --- | --- | --- | --- |
| **A.** Liquid water warms from 300 K to 350 K | Yes, in | Yes, up | Rises | About the same | Energy goes into motion |
| **B.** Ice melts at 273.15 K | Yes, in | No | Unchanged | Rises | Energy goes into loosening attractions |
| **C.** Steam condenses at 373.15 K | Yes, out | No | Unchanged | Falls | Attractions re-form and PE becomes KE of neighbors |
| **Non-example.** A 330 K cup of tea in a 330 K room | **No** net heat | No | Constant | Constant | Lots of energy is *stored*, but no temperature difference means no transfer |

**What differs:** whether the energy is added to motion or to arrangement. **What stays the same:** conservation in every case.

The non-example keeps you from saying "if it has lots of energy it must be giving off heat."

#### Kinetic versus thermodynamic control (preview cases)

| Case | Ends in a more stable arrangement? | Gets there quickly? | Reading |
| --- | --- | --- | --- |
| Diamond → graphite at room conditions | Yes (graphite is more stable) | No (huge hump) | Thermodynamically favored, kinetically blocked |
| A match in air | Yes (burnt products are lower in stored energy) | No, until a spark supplies KE to climb the hump | Same pattern |
| A dropped ball hitting the floor | Yes | Yes (no hump) | **Non-example.** Both questions agree |

Notice the pattern: *what lasts* tells you only about speed, not stability. A substance can sit unchanged for ages without being the most stable arrangement.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Using KE, PE, and conservation of energy, explain why the temperature of a melting ice-water mixture stays at 0 °C while a hot plate keeps delivering energy.

> [!check]- Answer & Why  
> Heat from the hot plate enters, but it is spent pulling particles out of fixed ice positions against their attractions, which raises PE. Average KE stays the same, and temperature measures average KE, so the reading holds. Conservation holds: energy in equals PE gained. Once the ice is gone there is no more PE to gain this way, so the energy goes into KE and the temperature climbs.

> [!question] 2. Discrimination  
> Mark each statement true or false and fix any false one in a sentence.  
> (i) A pot of boiling water (10 mol) is hotter than a cup of boiling water (1 mol) because it holds more energy.  
> (ii) A 330 K cup of tea in a 330 K room is transferring a lot of heat because it stores a lot of energy.  
> (iii) While ice melts, it is absorbing heat, so its temperature must be rising.  
> (iv) Pulling the molecules of a liquid apart releases energy.

> [!check]- Answer & Why  
> (i) **False.** They are at the same temperature. The pot holds more *total* energy, but temperature is average KE per particle. (ii) **False.** Heat needs a temperature difference. Equal temperatures mean no net transfer. (iii) **False.** Melting absorbs heat but holds temperature constant because the energy becomes PE. (iv) **False.** Pulling attracting particles apart *absorbs* energy and raises PE. Forming attractions releases it.

> [!question] 3. Novel transfer  
> A small spill of liquid ethanol on your hand evaporates and your hand feels cold. No hot plate is involved. Trace which energy form changes, where the energy comes from, and why your skin cools.

> [!check]- Answer & Why  
> Ethanol molecules leaving the liquid are pulled out of its attractions, so their PE rises. That energy must come from somewhere. It comes from the KE of neighboring molecules and from your skin by collisions, which is heat flowing from the skin to the ethanol. Skin particles lose KE on average, so your skin's temperature drops. Total energy is conserved: the skin's loss equals the ethanol's PE gain.

> [!question] 4. Numeric transfer  
> (a) Convert 25 °C and 50 °C to Kelvin. Does the gas at 50 °C have *twice* the average KE of the gas at 25 °C? Give the ratio. (b) 30 ice particles at 273.15 K sit on a hot plate delivering 45 tokens per minute. Melting one particle costs 6 tokens. How long does the temperature stay at 273.15 K? What happens after that?

> [!check]- Answer & Why  
> (a) 25 °C = 298.15 K and 50 °C = 323.15 K. Ratio: $323.15 \div 298.15 \approx 1.084$, so about 8% more, not double. Celsius numbers are not ratios of energy. (b) Tokens needed: $30 \times 6 = 180$. Time: $180 \div 45 = 4$ minutes at 273.15 K. After that, all 45 tokens per minute go into KE and the temperature rises.

> [!question] 5. Spiral link (ch00.it01)  
> When liquid water boils, someone says "the bonds break." Using the distinction between bonds inside particles and attractions between particles, say what is actually being overcome, what the phase labels do, and what happens to energy.

> [!check]- Answer & Why  
> What is overcome are the **attractions between** water molecules, not the bonds inside them. The O–H bonds stay intact, and the formula H₂O does not change. Only the phase label changes, (l) → (g). Pulling the molecules apart raises PE, so the process absorbs energy. This is why the temperature holds at 373.15 K while the liquid boils.

> [!question] 6. Control and equilibrium  
> (a) A diamond has sat unchanged for millions of years. Someone concludes it must be the most stable form of carbon. Evaluate that reasoning. (b) A sealed bottle of ice and water stays at the same ice amount for an hour. Someone says nothing is happening. Evaluate.

> [!check]- Answer & Why  
> (a) The reasoning confuses *speed* with *stability*. Lasting unchanged only shows the hump in front of the change is too high for collisions at room conditions, which is kinetic control. Graphite is the more stable arrangement. (b) Wrong. Molecules still move between ice and liquid at balanced paces. Amounts are constant because opposite processes balance, which is a dynamic equilibrium, not a stop.

---

### Retention Anchors

**Primitives**

- KE = energy of motion. PE = energy stored in arrangement (for attracting particles: farther apart means more PE).
- Total energy = KE + PE, and it is conserved across all the matter involved.
- Temperature (Kelvin) = average KE per particle. $T_K = T_C + 273.15$.
- Heat = energy in transit between pieces of matter at different temperatures.

**Causal edges**

- Particles approach under attraction → PE falls → KE rises → neighbors warm.
- Particles pulled apart → PE rises → energy must be supplied (heat in or neighbors cool).
- Phase change in progress → energy changes PE, not average KE → temperature holds.
- Collisions between hot and cold regions → net energy moves from hot to cold → heat flow stops when average KEs match.
- Hump height sets *speed* (kinetic control). Final PE arrangement sets *stability* (thermodynamic control).

**Refuted misconceptions**

- ~~Heat and temperature are the same.~~ Temperature is average KE per particle, and heat is a transfer that also depends on how many particles carry the energy.
- ~~Pulling attracting particles apart releases energy.~~ It absorbs energy, and forming attractions releases it.
- ~~Unchanged means stable, or no change means nothing is happening.~~ Lasting measures speed, not stability, and constant totals can hide balanced opposite processes.
