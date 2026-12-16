## Photosynthesis as Reversed Redox: Energy Overview and Light Capture

### Advance Organizer

In respiration you followed glucose **downhill**. Its electrons were stripped off, carried to O₂, and the energy released was used to make ATP. This unit asks the reverse question: **where did those high-energy electrons come from in the first place?**

The answer is **photosynthesis**, the process that uses light to build sugar from CO₂ and water.

|  | Respiration (you know this) | Photosynthesis (new) |
| --- | --- | --- |
| Electrons come from | Sugar | Water |
| Electrons end up in | Water (from O₂) | Sugar (from CO₂) |
| Energy | Released | Must be supplied, by light |

**Three refreshers**

- **Electron transport chain:** electrons move down a series of carriers toward O₂, and the energy released pumps protons (H⁺) across a membrane to help make ATP.
- **Reduction potential** $E^{\circ\prime}$**:** electrons flow on their own toward the more positive value, so pushing them toward a more negative value costs energy.
- **Compartments:** a membrane-sealed space can hold its own concentrations, pH and voltage.

You will build three ideas: the **redox reversal**, **light capture**, and the **two stages in two places**.

> [!question] Entry Prediction  
> Commit to an answer for both before reading on.
>
> 1. A leaf in the light releases O₂. Did those oxygen atoms come from CO₂ or from water?
> 2. While that leaf is making sugar, are any of its cells also *using* O₂?

> [!check]- Answer & Why
>
> 1. **From water.** Water is the electron donor, and removing its electrons leaves O₂ behind. The oxygen in CO₂ goes into sugar and newly formed water.
> 2. **Yes.** Plant cells have mitochondria and respire while they photosynthesize.
>
> If you chose CO₂ or "no", you chose a very common model. Both are tested against evidence below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete experiment

Put a sprig of pondweed in a glass of water with a pinch of baking soda (a source of dissolved CO₂). Place a lamp beside it and count the oxygen-rich bubbles.

| Lamp position | Bubbles per minute (illustrative numbers) |
| --- | --- |
| 10 cm | 30 |
| 20 cm | 14 |
| 40 cm | 4 |
| Lamp off, dark room | 0 |

More light gives faster O₂ release. So light is not just a switch or a source of warmth: it is being **spent**, like a reactant. (To rule out warming by the lamp, you would keep the water temperature constant.)

#### Step 2: Where it happens

A **chloroplast** is the plant organelle that does this. Inside its two outer membranes are flattened, sealed sacs called **thylakoids**. The space inside a sac is the **lumen**, and the fluid around the sacs is the **stroma**.

The work splits into two stages:

- The **light reactions** happen in the thylakoid membrane. They capture light, take electrons from water, release O₂, and produce ATP and NADPH.
- The **carbon reactions** happen in the stroma. They spend that ATP and NADPH to turn CO₂ into sugar.

**NADPH** is NADH with one extra phosphate group. It is also a reusable carrier of an electron pair. Enzymes can tell the two apart, so the cell can keep a separate electron supply for building things.

```mermaid
flowchart LR
    LIGHT["Light"] --> L
    H2O["H2O"] --> L
    CO2["CO2"] --> C
    subgraph CHL["Chloroplast"]
        subgraph THY["Thylakoid membrane"]
            L["Light reactions"]
        end
        subgraph STR["Stroma"]
            C["Carbon reactions"]
        end
        L -->|"ATP and NADPH"| C
        C -->|"ADP, Pi and NADP+"| L
    end
    L --> O2["O2 released"]
    C --> SUG["Sugar"]
```

Notice the **loop**. The carriers shuttle between the stages: the light reactions charge them, and the carbon reactions discharge them. If either stage stops, the other soon runs out of what it needs.

#### Step 3: Catching light

Light arrives in packets called **photons**. Each has a **wavelength** $\lambda$ (the distance between wave crests, in nanometres, nm) that sets its color and its energy. Per mole of photons:

$$
E = \frac{N_A hc}{\lambda} \approx \frac{119{,}600}{\lambda \text{ (nm)}} \ \text{kJ/mol}
$$

Here $h$ is Planck's constant, $c$ is the speed of light and $N_A$ is Avogadro's number. The key relationship is **shorter wavelength, more energy per photon**.

**Worked example: red light, 680 nm**

1. Substitute: $119{,}600 / 680 \approx 176$ kJ/mol.
2. Compare: making ATP in a cell costs about 50–60 kJ/mol.
3. Meaning: one red photon carries a large packet, about three ATP's worth of energy. This compares sizes only and does not mean one photon makes three ATP.

> [!question] Faded Example: blue light  
> For 450 nm light: (a) substitute into the formula, (b) find the energy per mole of photons, (c) find how much more that is than at 680 nm.

> [!check]- Answer & Why  
> (a) $119{,}600/450$. (b) About **266 kJ/mol**. (c) About **90 kJ/mol more**. The wavelength is shorter, so each photon carries more energy. Keep that extra 90 in mind: you will see what happens to it next.

A **pigment** is a molecule that absorbs some colors of visible light. **Chlorophyll** is the main green pigment in chloroplasts. Absorbing a photon lifts one of its electrons to a higher energy level. The molecule is then **excited**, written Chl*.

Think of one special chlorophyll as a **state machine**:

```mermaid
stateDiagram-v2
    Ground --> Excited: gains light energy
    Excited --> Oxidized: electron leaves to an acceptor
    Excited --> Ground: energy lost as heat or glow
    Oxidized --> Ground: replacement electron arrives
```

- **Ground → Excited:** the electron is now held much more loosely. In redox terms, Chl* has a far more negative reduction potential than Chl, so it is a strong electron donor.
- **Excited → Oxidized:** the electron jumps to a neighboring **acceptor** molecule. Light energy has now become redox energy.
- **Oxidized → Ground:** Chl⁺ takes a replacement electron, ultimately from **water**.
- **Excited → Ground:** if no transfer happens, the energy is wasted within billionths of a second, as heat or as emitted light (**fluorescence**).

#### Antennas feed the reaction center

The special chlorophyll sits in a protein complex called a **reaction center**. Around it are a few hundred **antenna pigments**. They pass the *excitation energy* from neighbor to neighbor until it reaches the center:

**photon → antenna → antenna → antenna → reaction center → electron leaves**

In the antenna, **energy hops but electrons stay home**. Only at the reaction center does an electron actually move away.

Why bother? One chlorophyll catches only a few photons per second, even in bright light. The reaction center can work much faster than that, so many collectors keep it supplied.

The extra 90 kJ/mol of a blue photon is lost as heat almost at once. The excited pigment drops to its lowest excited level before the energy is used. **A blue photon and a red photon each move at most one electron.**

#### Step 4: The redox ladder

Electrons fall on their own from the top of this table toward the bottom.

| Redox couple (oxidized / reduced) | $E^{\circ\prime}$ (V) |
| --- | --- |
| CO₂ / glucose (average per electron) | about −0.42 |
| NADP⁺ / NADPH | −0.32 |
| O₂ / H₂O | +0.82 |

The light reactions move electrons **up**, from water to NADP⁺.

**Worked example: the price of the climb**

1. Identify donor and acceptor: water donates (+0.82 V), NADP⁺ accepts (−0.32 V).
2. Subtract donor from acceptor: $\Delta E^{\circ\prime} = -0.32 - 0.82 = -1.14$ V. The negative sign means uphill.
3. Convert for $n = 2$ electrons:

$$
\Delta G^{\circ\prime} = -nF\Delta E^{\circ\prime} = -(2)(96.5)(-1.14) \approx +220 \text{ kJ/mol}
$$

4. Meaning: each mole of NADPH made this way needs **at least 220 kJ** under standard conditions. Light pays.

> [!question] Faded Example: a cheaper donor  
> Some bacteria take electrons from hydrogen sulfide (H₂S) in place of water. For S / H₂S, $E^{\circ\prime} \approx -0.23$ V. Find $\Delta E^{\circ\prime}$ and $\Delta G^{\circ\prime}$ for moving 2 electrons to NADP⁺. What appears in place of O₂?

> [!check]- Answer & Why  
> $\Delta E^{\circ\prime} = -0.32 - (-0.23) = -0.09$ V, so $\Delta G^{\circ\prime} = -(2)(96.5)(-0.09) \approx +17$ kJ/mol.
>
> The product is **sulfur**, not O₂, because what is left after removing electrons depends on the donor. The climb is far smaller because H₂S holds its electrons much less tightly than water does. Water is abundant, but it is an expensive donor.

#### Step 5: The invariant rule

> **Photosynthesis takes electrons from a low-energy donor (water), uses light to raise their energy, and stores them in carbon (sugar).**

The overall equation is respiration written backwards:

$$
6\,CO_2 + 6\,H_2O \rightarrow C_6H_{12}O_6 + 6\,O_2 \qquad \Delta G^{\circ\prime} \approx +2870 \text{ kJ/mol}
$$

---

### First-Principles Mechanism & Misconceptions

#### Why light, and why not just warmth?

At room temperature, the typical scale of thermal energy is only about 2.5 kJ/mol. A red photon delivers about 176 kJ/mol **in one packet, to one electron**. Warming a leaf does not concentrate energy that way.

#### Why both NADPH *and* ATP?

Respiration removed 24 electrons from each glucose (10 NADH + 2 FADH₂, two electrons each). Building glucose puts 24 back, which takes 12 NADPH.

But electrons in sugar (about −0.42 V) sit **higher** on the ladder than electrons in NADPH (−0.32 V):

- Raising water's electrons to NADPH stores $12 \times 220 = 2640$ kJ.
- Glucose holds about 2870 kJ.
- The gap of about 230 kJ must be paid by something else: **ATP**.

This is only the minimum. Real chloroplasts spend more ATP than that, which helps keep the carbon reactions running forward. The light reactions make ATP with the same gradient-plus-ATP-synthase principle you met in mitochondria, using the thylakoid membrane.

#### Misconception 1: "The released O₂ comes from CO₂"

**Predict.** This model says light splits CO₂, releases the O₂, and joins the leftover carbon to water.

**Refute.** Three lines of evidence say otherwise:

- **Isotope labels.** ¹⁸O is a heavier oxygen atom that can be tracked. When water carries the label, the released O₂ carries it too (first shown by Ruben, Kamen and colleagues in 1941).
- **Another donor.** Bacteria using H₂S fix CO₂ but release sulfur and no O₂. The by-product follows the donor.
- **Atom count.** Releasing 6 O₂ needs 12 oxygen atoms from water, so 12 water molecules must be consumed.

**Repair.** The fuller equation shows that water is used *and* newly made:

$$
6\,CO_2 + 12\,H_2O \rightarrow C_6H_{12}O_6 + 6\,O_2 + 6\,H_2O
$$

| Oxygen atoms starting in | End up in |
| --- | --- |
| 12 H₂O (12 O atoms) | 6 O₂ |
| 6 CO₂ (12 O atoms) | Sugar (6) and new water (6) |

The half-reaction for the source is $2H_2O \rightarrow O_2 + 4H^+ + 4e^-$.

#### Misconception 2: "Plants photosynthesize; only animals respire"

**Predict.** This model says a green leaf should never take up O₂.

**Refute.** In the dark, a leaf takes up O₂ and releases CO₂. Roots usually have no working chloroplasts and depend on respiration day and night.

**Repair.** Mitochondria and chloroplasts run side by side. A gas meter outside the leaf sees only the **difference**.

**Worked example.** A leaf releases 10 units of O₂ per hour in light and takes up 2 units per hour in the dark.

1. The dark value measures respiration alone: 2.
2. The light value is net: photosynthesis minus respiration.
3. Assume respiration stays the same in light (an approximation; its rate can change).
4. Total (gross) O₂ made by photosynthesis is $10 + 2 = 12$.

> [!question] Faded Example: dim light  
> At one dim light level, the same leaf shows **zero** net O₂ exchange. Under the same assumption, what is its gross O₂ production? Has photosynthesis stopped?

> [!check]- Answer & Why  
> Gross production is **2 units per hour**. Photosynthesis has not stopped: it is making O₂ exactly as fast as respiration uses it. Zero *net* flux is not zero activity.

#### Boundary conditions: where this overview stops

- **Regulation and pigment details are left out.** For example, other pigments widen the range of colors captured.
- **Green is not useless.** Chlorophyll absorbs it weakly, but whole leaves still absorb a large share of it.
- **220 kJ is a standard-state value.** The actual cost depends on concentrations, through $\Delta G = \Delta G^{\circ\prime} + RT\ln Q$.
- **Enough energy does not mean enough photons.** By energy alone, 17 red photons could cover one glucose. By electron count, you need at least 24. Measured values are higher still, roughly 48 or more, and the next unit explains why.
- **"Glucose" is bookkeeping.** The chloroplast first makes smaller sugar units.
- **Not all photosynthesis releases O₂.** The H₂S users are the counterexample.

---

### Contrasting Cases

| Case | Light absorbed? | Electron transferred? | Outcome | Lesson |
| --- | --- | --- | --- | --- |
| Intact chloroplast, red light, CO₂ present | Yes | Yes | O₂ and sugar | Full system works |
| Same, blue light | Yes | Yes | O₂ and sugar, more heat per photon | Extra photon energy is not extra electrons |
| Chlorophyll extracted into alcohol | Yes | Essentially no useful transfer | Glows red | Absorbing light is not the same as capturing it chemically |
| **Non-example:** chlorophyll under 1000 nm infrared | Essentially no | No | No excitation | A photon must fit an energy step in the pigment |

The third row is the sharpest contrast. The pigment is the same, but the organized protein and nearby acceptor are gone. The excited state has nowhere to send its electron, so the energy leaves as heat and light.

| Feature | Light reactions | Carbon reactions |
| --- | --- | --- |
| Place | Thylakoid membrane | Stroma |
| Takes in | Light, H₂O, NADP⁺, ADP, Pᵢ | CO₂, NADPH, ATP |
| Gives out | O₂, NADPH, ATP | Sugar, NADP⁺, ADP, Pᵢ |
| Needs light directly? | Yes | No, but needs the light reactions' products |

"No direct need for light" does **not** mean "runs in the dark indefinitely". In this model, the carbon reactions stall soon after the ATP and NADPH are used up.

---

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening any key.

> [!question] 1. Mechanism recall  
> Trace the causal chain from a photon hitting an antenna pigment to carbon stored in sugar. Include what moves at each step, where each stage happens, and where the O₂ comes from.

> [!check]- Answer & Why
>
> 1. An antenna pigment in the thylakoid membrane absorbs a photon and becomes excited.
> 2. **Energy** hops between pigments to the reaction center.
> 3. The excited reaction-center chlorophyll gives an **electron** to an acceptor.
> 4. It replaces that electron, ultimately from water, and O₂ is formed from water's oxygen.
> 5. The light reactions produce NADPH and ATP.
> 6. In the stroma, the carbon reactions spend both to turn CO₂ into sugar, returning NADP⁺, ADP and Pᵢ.
>
> The essential distinction is between steps 2 and 3: energy transfer moves no electron away, while the reaction center does.

> [!question] 2. Discrimination  
> Two lamps deliver the **same total energy** per second, one at 450 nm and one at 680 nm. Assume all of it is absorbed and every photon reaching a reaction center is used. A classmate says, "Blue drives more electrons because its photons are stronger." Evaluate this.

> [!check]- Answer & Why  
> **Wrong. Red drives more.** The same total energy split into smaller packets gives more photons: $266/176 \approx 1.5$ times as many at 680 nm. Each photon moves at most one electron, and the extra energy of a blue photon becomes heat.
>
> "More energy per photon" and "more photons" are different quantities.

> [!question] 3. Novel transfer  
> You isolate thylakoids, so there is no stroma and no carbon reactions. You add water, no CO₂, and a blue dye that turns colorless when it accepts 2 electrons ($E^{\circ\prime} \approx +0.22$ V).  
> Predict: (a) what happens in the light to the dye, O₂ and sugar; (b) whether it happens in the dark, supported by a $\Delta G^{\circ\prime}$ calculation.

> [!check]- Answer & Why  
> (a) The dye **loses its color**, **O₂ is released**, and **no sugar** forms. The dye stands in for NADP⁺ as an electron acceptor. Making sugar needs the carbon reactions and CO₂.
>
> (b) **Not in the dark.** $\Delta E^{\circ\prime} = 0.22 - 0.82 = -0.60$ V, so $\Delta G^{\circ\prime} = -(2)(96.5)(-0.60) \approx +116$ kJ/mol. This is cheaper than making NADPH but still uphill.
>
> O₂ release without any CO₂ is strong evidence that the O₂ comes from water. This is known as the **Hill reaction**.

> [!question] 4. Perturbation  
> A leaf is brightly lit and photosynthesizing steadily. CO₂ is suddenly removed from its surroundings (ignore CO₂ supplied by the leaf's own respiration). Predict the changes in NADPH, NADP⁺, O₂ release and chlorophyll fluorescence, in causal order.

> [!check]- Answer & Why
>
> 1. The carbon reactions stall for lack of CO₂.
> 2. NADPH is no longer consumed, so **NADPH rises and NADP⁺ falls**. ATP also tends to rise.
> 3. With few acceptors available, electrons back up.
> 4. Fewer electrons are drawn from water, so **O₂ release falls**.
> 5. More excited chlorophylls cannot pass on their energy, so **heat loss and fluorescence rise**.
>
> This is your bottleneck and carrier-limitation logic, like glycolysis running out of NAD⁺. Real chloroplasts have some alternative outlets and protective responses, so the changes are less absolute than in this simple model.

> [!question] 5. Spiral link: energy accounting  
> In respiration, ATP yield per glucose was an estimate that depended on stated assumptions. Now assume photosynthesis uses 48 photons of 680 nm per glucose. (a) What fraction of the absorbed light energy is stored in glucose? (b) What happens to that fraction if all 48 photons are 450 nm? (c) Why is this an estimate?

> [!check]- Answer & Why  
> (a) Input is $48 \times 176 \approx 8450$ kJ. The fraction is $2870/8450 \approx$ **34%**.
>
> (b) Input is $48 \times 266 \approx 12{,}770$ kJ, giving about **22%**. The same electrons are moved, and more energy is lost as heat.
>
> (c) It depends on the assumed photon number, the wavelength, and standard-state free energy. It also counts only **absorbed** light and ignores sugar later respired. A whole plant in sunlight stores a much smaller fraction.

---

### Retention Anchors

**Primitives**

- Photon energy (kJ/mol) ≈ 119,600 / wavelength in nm.
- Antenna: moves **energy**. Reaction center: moves an **electron**.
- Water → NADP⁺: from +0.82 V to −0.32 V, about +220 kJ per 2 electrons.
- Thylakoid membrane: light reactions. Stroma: carbon reactions.

**Causal edges**

- Photon absorbed → chlorophyll excited → electron given away → electron replaced from water → O₂ released.
- Light reactions → ATP + NADPH → carbon reactions → sugar.
- Carbon reactions stall → NADP⁺ runs short → electron flow and O₂ release slow.

**Refuted misconceptions**

- ~~O₂ comes from CO₂.~~ It comes from **water**.
- ~~Plants do not respire.~~ They respire **while** photosynthesizing.
- ~~Bluer photons move more electrons.~~ At most **one electron per photon**.

**Carry forward:** You now know the price of the climb from water to NADPH. Next, you will see the machinery that pays it.
