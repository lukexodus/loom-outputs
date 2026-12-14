## The Collision Model

### Advance Organizer

Chapters 1-3 answered two questions about a reaction: *how much heat moves* (ΔH) and *whether it is favored* (ΔG < 0). Neither says anything about **time**. A reaction with a very negative ΔG can take seconds or longer than the age of the universe.

Chapter 4 asks how fast. Unit ch04.it01 gave the measuring tool: rate is the change in concentration per unit time, and you can read it as an average, instantaneous, or initial rate. This unit supplies the particle-level picture of why a rate has the value it does.

The picture is the **collision model**. A reaction happens when particles meet, so the rate depends on how often they meet and on what fraction of meetings succeed.

Two terms to pre-train:

- **Collision:** two particles come close enough to interact and exchange energy.
- **Orientation:** which way each particle is facing, and which of its atoms or sides lead, at the moment of the collision.

> [!question] Entry Prediction  
> In room-temperature air, each nitrogen molecule collides with other molecules roughly $10^{10}$ times per second (order of magnitude). Nitrogen and oxygen forming nitrogen monoxide ($\text{N}_2 + \text{O}_2 \to 2\,\text{NO}$) is a possible reaction, yet the air in your room is not turning into NO. Commit to a one-sentence explanation of why, using only particles, collisions, and energy.
>
> > [!check]- Answer & Why  
> > Most collisions do not produce a reaction. Making NO requires breaking the strong N≡N and O=O bonds, and bond breaking absorbs energy (established in the enthalpy chapter). A typical room-temperature collision does not carry enough energy to do that. Even an energetic collision fails if the molecules face each other badly. So collisions are necessary but far from sufficient.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: three everyday observations

1. A steel nail sits in air for months and rusts slowly. The same iron as fine steel wool, heated, burns brightly in seconds.
2. A sugar cube dissolves slowly in tea. The same mass of powdered sugar dissolves much faster.
3. Milk spoils in a few days in a warm kitchen and in a few weeks in a refrigerator.

Each is the same chemistry at a different speed. Something about *meetings between particles* must change in each case.

#### Representational: counting meetings

**Worked Example 1: concentration**

A box holds 3 particles of A and 4 particles of B. A reaction needs one A to meet one B.

- **Step 1: Count the possible A–B pairs.** Each of the 3 A's can pair with each of the 4 B's. By the multiplication rule for independent choices, that is $3 \times 4 = 12$ pairs. *Why:* the pair count is a stand-in for how many distinct A–B encounters are possible at once.
- **Step 2: Double B only (4 → 8).** $3 \times 8 = 24$ pairs, which is twice as many. *Why:* each A now has twice as many partners.
- **Step 3: Double both (A = 6, B = 8).** $6 \times 8 = 48$ pairs, which is four times the original. *Why:* both counts grew, and the factors multiply.

Packing more particles into the same volume means higher concentration, so encounters per second go up. Counting pairs gives the *collision* dependence on concentration. It does not give the *reaction* dependence yet, because collisions are not all successful (see below).

**Worked Example 2: surface area**

In a solid reacting with a gas or a dissolved substance, only particles at the surface can meet the other reactant. Interior particles are shielded.

- **Step 1: One cube, side 2 cm.** It has 6 faces of $2 \times 2 = 4\ \text{cm}^2$, so surface area is $6 \times 4 = 24\ \text{cm}^2$. Volume is $2^3 = 8\ \text{cm}^3$.
- **Step 2: Cut it into 8 cubes of side 1 cm.** Total volume is still $8 \times 1 = 8\ \text{cm}^3$, so the same amount of solid.
- **Step 3: Add up the new surface.** Each small cube has $6 \times 1 = 6\ \text{cm}^2$, so the total is $8 \times 6 = 48\ \text{cm}^2$. Surface area doubled with no extra material, because each cut exposes new faces.

> [!question] Faded Example 1: finish the trace  
> Cut each of the 8 cubes (side 1 cm) into 8 cubes of side 0.5 cm. (a) How many cubes are there? (b) What is the total surface area? (c) By what factor has the surface area grown compared with the single 2 cm cube?
>
> > [!check]- Answer & Why  
> > (a) $8 \times 8 = 64$ cubes. (b) Each tiny cube has $6 \times (0.5 \times 0.5) = 1.5\ \text{cm}^2$, so the total is $64 \times 1.5 = 96\ \text{cm}^2$. (c) $96 / 24 = 4$ times larger. Halving the side length doubles the total surface each time, because the cube count grows 8-fold while each cube's surface shrinks 4-fold. Finer powder means far more exposed particles available to collide.

#### Abstract: the invariant rule

Not every encounter reacts. A collision succeeds only if **both** of these hold:

1. **Enough energy:** the collision delivers enough kinetic energy to break the bonds that must break. Bond breaking absorbs energy, and the particles' own motion is the only source at that instant.
2. **Suitable orientation:** the particles are facing each other in a way that lets the right atoms meet.

$$
\text{successful collisions per second} = (\text{collisions per second}) \times (\text{share with enough energy}) \times (\text{share with suitable orientation})
$$

The two shares are treated as independent, so they multiply, as in the multiplication rule you already know.

**Worked Example 3: putting numbers on the three factors** (illustrative toy numbers, not real data)

- **Step 1: Baseline.** Suppose 2000 A–B collisions per second, with 1 in 10 energetic enough (share 0.10) and half the approaches properly oriented (share 0.5). Successful collisions per second: $2000 \times 0.10 \times 0.5 = 100$.
- **Step 2: Heat the mixture.** Particles move faster, so collisions per second rise slightly, to 2040. The energetic share rises much more, to 0.20, because the average kinetic energy is higher (temperature as particle kinetic energy, from ch00.it04).
- **Step 3: Recompute.** $2040 \times 0.20 \times 0.5 = 204$. The rate roughly doubled.
- **Step 4: Attribute the change.** Collision count grew by 2%, while the energy share grew by 100%. Faster particles meet a bit more often, but the large effect is that each meeting hits harder.

Spiral link to ch00.it04: temperature measures average kinetic energy per particle, while heat is energy in transit. Raising temperature gives every collision more kinetic energy to spend on breaking bonds.

### First-Principles Mechanism & Misconceptions

```mermaid
flowchart TD
    A["Two reactant particles approach"] --> B{"Collision energy enough to break the needed bonds?"}
    B -- "No" --> X["Particles bounce apart, unchanged"]
    B -- "Yes" --> C{"Facing the right way for the right atoms to meet?"}
    C -- "No" --> X
    C -- "Yes" --> D["Bonds rearrange: product particles form"]
```

The diagram encodes the causal structure: **both** gates must be passed in sequence, and failing either one ends in a bounce.

**Why each lever works:**

| Change | What it alters | Effect on successful collisions per second |
| --- | --- | --- |
| Higher concentration | More particles per volume, so more encounters per second | Increases |
| Greater surface area (solid) | More exposed particles available to meet | Increases |
| Higher temperature | Higher average kinetic energy, so more collisions clear the energy gate | Increases a lot |

**Boundary conditions:**

- Surface area matters only when one reactant is a separate solid. In a well-mixed gas or solution every particle is already exposed, so it is irrelevant.
- The model describes *single molecular encounters*. It cannot read the concentration dependence of the rate from an overall balanced equation. Coefficients are mole ratios (established), not a count of how many particles must collide. How rate truly depends on concentration must be measured, and the next unit shows how.

#### Misconception 1: "Every collision produces a reaction"

**Predict.** If every collision reacted, how fast would $\text{N}_2 + \text{O}_2 \to 2\,\text{NO}$ go in air, given about $10^{10}$ collisions per molecule per second?

**Refute.** It would finish in a tiny fraction of a second, and air would not exist as a stable mixture. It does not, so most collisions must fail. In Worked Example 3, only 100 of 2000 collisions succeeded, which is 1 in 20. In real systems the success share can be far smaller.

**Repair.** Collisions are the *opportunities*, and the energy gate and orientation gate decide which opportunities succeed. The rate is bounded above by the collision frequency and is usually far below it.

#### Misconception 2: "Molecules react because they want lower energy"

**Predict.** Methane burning in oxygen has a hugely negative ΔG. A methane–oxygen mixture sits at room temperature. Does the negative ΔG make it ignite?

**Refute.** No. The mixture sits unchanged until a spark or flame supplies energetic collisions. Particles have no goals and no knowledge of products. A collision is a mechanical event: energy transfers, bonds stretch or break, or the particles bounce apart. ΔG < 0 is a verdict about the *final outcome*, namely that total entropy of system plus surroundings increases. It says nothing about the *route*. Every route starts by *absorbing* energy to break bonds, even if the reaction is exothermic overall. An exothermic reaction can still have an energy cost at the start.

**Repair.** Two separate questions apply:

- **Thermodynamic question:** which end state has lower G? ΔG answers it.
- **Kinetic question:** how fast does a path get traveled? Collision gates answer it.

#### Kinetic control vs thermodynamic control (first contrast)

Diamond turning into graphite has $\Delta G^\circ \approx -2.9\ \text{kJ/mol}$ (diamond's $\Delta G_f^\circ$ is about +2.9 kJ/mol), so it is favored. Diamonds persist for geological time because nearly no collisions clear the energy gate for rearranging that rigid lattice at room temperature. The reaction is thermodynamically favored and kinetically frozen.

**Preview:** when two different products can both form from the same reactants, the faster-forming product can dominate when the reaction is stopped early (*kinetic control*), while the lowest-G product can dominate when the system is given enough time and energy to settle (*thermodynamic control*). Later units develop this contrast with full tools.

Seed for the equilibrium chapter: "no visible change" never means "no collisions." Collisions never stop. Only the net outcome of them can stop changing.

### Contrasting Cases

| Case | Collision frequency | Energy gate | Orientation gate | Outcome |
| --- | --- | --- | --- | --- |
| **A.** Steel wool (hot) in oxygen | High (huge surface) | Passed (heat supplied) | Easy for O₂ meeting Fe surface | Fast burn |
| **B.** Iron nail in air at room temp | Low (small surface) | Rarely passed | Fine | Slow rusting |
| **C.** Methane + O₂ at room temp, no spark | High (gases mix well) | Almost never passed | Fine | No visible reaction despite ΔG ≪ 0 |
| **D.** Diamond → graphite | Not limited by meetings | Almost never passed (rigid lattice) | Not the problem | Favored but frozen |
| **Non-example:** Doubling a reactant's *coefficient* in the balanced equation | Unchanged | Unchanged | Unchanged | Coefficients tell mole ratios only and do not change the collision statistics |

Takeaway: A and B differ in surface and energy. C and D share ΔG < 0 but fail the same gate. The non-example reminds you that a balanced equation encodes stoichiometry, not collision counts.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> List the two requirements for a collision to produce a reaction, and explain in one sentence why the energy requirement exists, using the idea of bond breaking.
>
> > [!check]- Answer & Why  
> > (1) The collision must carry enough kinetic energy, and (2) the particles must have a suitable orientation. The energy requirement exists because bond breaking absorbs energy and the only source in a single collision is the particles' own kinetic energy. If it is not enough, the bonds do not break and the particles bounce apart.

> [!question] 2. Discrimination  
> Classify each change as mainly raising *collision frequency*, mainly raising the *energy share*, or neither: (a) crushing a lump of calcium carbonate to powder before adding acid, (b) heating a solution by 10 °C, (c) dissolving twice as much reactant in the same volume, (d) writing the same equation with all coefficients doubled.
>
> > [!check]- Answer & Why  
> > (a) Collision frequency, because more surface is exposed. (b) Mainly the energy share, because average kinetic energy rises and more collisions clear the energy gate, with only a small boost to collision count. (c) Collision frequency, because concentration doubled. (d) Neither, because coefficients only restate mole ratios and the particles do not behave differently.

> [!question] 3. Novel transfer  
> A toy system has 3000 A–B collisions per second. One in 6 carries enough energy, and 1 in 5 approaches has a suitable orientation. (a) Find the successful collisions per second. (b) A catalyst-free change doubles the energetic share only (everything else unchanged). What is the new count? (c) If instead the concentration of B is doubled, with the shares unchanged, and collisions per second scale with it, what is the count?
>
> > [!check]- Answer & Why  
> > (a) $3000 \times \tfrac{1}{6} \times \tfrac{1}{5} = 100$. (b) Doubling the energy share gives $3000 \times \tfrac{2}{6} \times \tfrac{1}{5} = 200$. (c) Doubling B doubles collisions to 6000, so $6000 \times \tfrac{1}{6} \times \tfrac{1}{5} = 200$. Each lever multiplies the same product. Different levers can give the same result, but they act through different factors.

> [!question] 4. Spiral link (ch00.it04) and boundary  
> A student says: "Raising the temperature makes particles hotter, so they just collide more, and that is why reactions speed up." Use the idea of temperature as average kinetic energy to correct them, then state one thing this model cannot predict.
>
> > [!check]- Answer & Why  
> > Higher temperature does raise collision frequency slightly, but the dominant effect is that each collision carries more kinetic energy, so many more collisions clear the energy gate. The model also cannot predict how a rate depends on concentration for a given overall equation, because it describes single encounters and the coefficients are not particle-meeting counts. That must be measured, which is the subject of the next unit.

> [!question] 5. Control contrast  
> Methane and oxygen mixed at room temperature show no change for days, but ΔG for burning is hugely negative. Which question does ΔG answer, which question does the collision model answer, and what does a spark change?
>
> > [!check]- Answer & Why  
> > ΔG answers *whether the final outcome is favored* (the thermodynamic question). The collision model answers *how fast it gets there* (the kinetic question). A spark supplies a few very energetic collisions that break bonds. Their products release energy that makes neighboring collisions energetic too, so the reaction sustains itself. Favored does not mean fast.

### Retention Anchors

- **Primitives:** collision (particle meeting), energy gate (enough kinetic energy to break the needed bonds), orientation gate (suitable facing).
- **Rule:** successful collisions per second = collisions per second × energy share × orientation share.
- **Causal edges:** higher concentration → more encounters; more surface (solid) → more exposed particles; higher temperature → higher average kinetic energy → more collisions clear the energy gate.
- **Refuted:** "every collision reacts" (most fail one gate), and "molecules react because they want lower energy" (particles have no goals, and ΔG < 0 judges the outcome, not the path).
- **Boundary:** single encounters only. Coefficients do not give how rate depends on concentration. Surface area matters only for separate solids.
- **Control contrast seed:** thermodynamics asks which end state has lower G, and kinetics asks which path is traveled faster. Favored does not mean fast.
