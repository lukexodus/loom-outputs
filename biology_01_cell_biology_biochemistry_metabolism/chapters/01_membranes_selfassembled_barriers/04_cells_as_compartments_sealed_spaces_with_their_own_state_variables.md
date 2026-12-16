## Cells as Compartments: Sealed Spaces With Their Own State Variables

### Advance Organizer

**Where you are.** You know that a lipid bilayer closes on itself and that it lets some things cross far more easily than others. This unit asks what a cell gains from that.

**The problem it solves.** Later units explain how cells capture and spend energy. Each of those processes has an *address*, and many depend on two neighboring addresses being different. You need the map first.

**We need these three ideas first**, because every step below uses them:

| Prerequisite | One-line refresher | Quick example |
| --- | --- | --- |
| Selective permeability | A bilayer passes nonpolar gases readily, small uncharged polar molecules less readily, large polar molecules poorly, and ions very poorly. | O₂ crosses easily; H⁺ does not. |
| pH | Each pH unit is a tenfold change in H⁺ concentration, and lower pH means more H⁺. | pH 6 has 100 times the H⁺ concentration of pH 8. |
| Voltage | Voltage is energy per unit charge between two places. | A positive ion releases energy moving toward the more negative side. |

**Your learning arc:** one sealed bag → a whole cell → two bags nested inside each other → a map you can reason with.

> [!question] Entry Prediction  
> Picture a small closed bag inside a larger closed bag. The inner bag holds water at pH 8. The space between the bags is at pH 7, and so is the water outside.
>
> You punch many large, permanent holes in **only the outer bag**. Then, in a fresh copy, you punch holes in **only the inner bag**. In which case does the pH 8 region survive? Commit to an answer and a reason.

> [!check]- Answer & Why  
> It survives when only the **outer** bag is holed. The inner bag still separates pH 8 from everything else. The space between the bags and the outside were both pH 7, so joining them changes nothing you can measure.
>
> Holing the inner bag connects pH 8 water directly to pH 7 water, so they mix. An intact outer bag does not help, because it does not lie *between* the two regions that differ.

### Concrete-to-Abstract Model

#### Step 1: One sealed bag

A **vesicle** is a hollow sphere made of one bilayer. Put water at pH 6 inside it and place it in a beaker at pH 8.

- Inside, the H⁺ concentration is $10^{-6}$ M.
- Outside, it is $10^{-8}$ M.
- The ratio is $10^{-6}/10^{-8} = 100$.

Because H⁺ is charged, it crosses the bilayer slowly, so the difference lasts for a while. An O₂ concentration difference across the same bilayer would disappear quickly. Tear the vesicle open into a flat scrap and there is no "inside" left to be different.

A **compartment** is a volume enclosed by a closed boundary, here a membrane. A **state variable** is a measurable quantity that describes the current condition of one place. The three that matter here are:

- **concentration** of a particular substance,
- **pH** (which is H⁺ concentration on a log scale),
- **voltage** relative to the neighboring space.

A compartment can hold values that differ from its neighbor's. The word "can" matters: the seal permits a difference but does not create one.

#### Step 2: Keeping the difference

Ions barely cross, but *barely* is not *never*. Left alone, the vesicle's difference fades.

A living cell replaces what leaks using **transport machinery** in the membrane, which moves substances across and can spend energy to push them "uphill." (How it works comes later.) This is your leaky bucket from steady state:

```mermaid
flowchart LR
    E["Energy source"] -->|powers| P["Transport machinery"]
    OUT["Space A: low H+"] -->|H+ moved uphill| P
    P --> IN["Space B: high H+"]
    IN -->|H+ leaks back downhill| OUT
```

When the inward flux equals the leak flux, the concentration in Space B stays constant. That is a **steady state**, not equilibrium: the level is constant while energy is continually being spent. Stop the energy supply and the difference runs down.

> [!question] Checkpoint 1  
> A vesicle's inside stays at pH 6 for an hour while the outside stays at pH 8. Does that alone tell you the system is at equilibrium?

> [!check]- Answer & Why  
> No. A constant value can be a steady state, where H⁺ is moved in as fast as it leaks out. It could also be a very slow leak that you have not watched for long enough. To tell these apart, cut off the energy supply and follow the pH over time.

#### Step 3: The whole cell

Every cell is enclosed by a **plasma membrane**. The watery solution inside it, surrounding any internal structures, is the **cytosol**.

Cells come in two basic layouts:

| Layout | Meaning | Internal membranes |
| --- | --- | --- |
| **Prokaryote** (bacteria and archaea) | No **nucleus**, the membrane-enclosed container for DNA in other cells | Usually few, though some bacteria have extensive ones |
| **Eukaryote** (animals, plants, fungi, and others) | Has a nucleus | Many **membrane-bound organelles**, which are compartments inside the cell |

Some bacteria, including *E. coli*, have **two** membranes: the plasma (inner) membrane and an outer membrane. The space between them is the **periplasm**. Keep this picture in mind, because you are about to see it again.

This unit maps only two organelles, the ones used for energy conversion.

#### Step 4: The mitochondrion

A **mitochondrion** is found in most eukaryotic cells, including plant cells. Each box border below is one membrane.

```mermaid
flowchart TB
    subgraph CY["CYTOSOL"]
        subgraph OM["OUTER MEMBRANE: leaky to ions and small molecules"]
            IMS["Intermembrane space"]
            subgraph IM["INNER MEMBRANE: tight barrier"]
                MX["Matrix"]
            end
        end
    end
```

- The **matrix** is the innermost solution.
- The **intermembrane space** lies between the two membranes.
- The **inner membrane** is folded into **cristae**, which give it much more area for energy-converting machinery.
- The **outer membrane** contains many wide openings. Small molecules and ions pass through, while large molecules are held back.

So for H⁺ and other small ions, the intermembrane space closely matches the cytosol. The inner membrane is the seal that counts.

#### Step 5: The chloroplast

A **chloroplast** is the organelle of photosynthesis in plants and algae. It has one more sealed layer.

```mermaid
flowchart TB
    subgraph CY["CYTOSOL"]
        subgraph OE["OUTER MEMBRANE: leaky to ions and small molecules"]
            IS["Intermembrane space"]
            subgraph IE["INNER MEMBRANE: selective barrier"]
                ST["Stroma"]
                subgraph TM["THYLAKOID MEMBRANE: separate closed sacs"]
                    LU["Thylakoid lumen"]
                end
            end
        end
    end
```

The **stroma** is the solution inside the inner membrane. **Thylakoids** are flattened membrane sacs within the stroma, and the solution inside them is the **thylakoid lumen**. In a mature plant chloroplast, the thylakoid membrane is not part of the inner membrane.

#### Step 6: The invariant

> **Two spaces can hold different values of X only if the route between them crosses at least one closed membrane that resists X.** Keeping that difference over time also requires replacing what leaks.

As a short piece of pseudocode, for nested compartments:

```
can_differ(X, A, B):
    for each membrane between A and B:
        if membrane resists X: return True
    return False
```

| State variable | Can a tight bilayer hold a difference? |
| --- | --- |
| H⁺ concentration (pH) | Yes |
| Other ion concentrations | Yes |
| Voltage | Yes, because charges can be kept unbalanced across it |
| Large polar molecules | Yes |
| Small uncharged polar molecules | Partly; they leak faster, so upkeep is harder |
| O₂, CO₂ | Poorly; they cross readily |

#### Step 7: Why two membranes?

The **endosymbiotic theory** says that mitochondria and chloroplasts descend from free-living bacteria that came to live inside another cell. *Endo* means within, and *symbiosis* means living together. It is a reconstruction from evidence, since nobody watched it happen, and it is very strongly supported:

- Both organelles have their own DNA, and its sequences group them with bacteria.
- Both have bacteria-like **ribosomes** (the machines that build proteins).
- Both arise by division of existing organelles.

Mitochondria trace to a group called alphaproteobacteria, and chloroplasts to cyanobacteria (photosynthetic bacteria). Both groups have two membranes.

The evidence favors the organelle's two membranes descending from the **bacterium's own two**. In particular, the outer membranes share a distinctive kind of built-in machinery. You may see older accounts saying the outer membrane is left over from the host wrapping around the bacterium. How the uptake happened is still debated.

| Double-membraned bacterium | Mitochondrion | Chloroplast |
| --- | --- | --- |
| Outer membrane | Outer membrane | Outer membrane |
| Periplasm | Intermembrane space | Intermembrane space |
| Plasma membrane | Inner membrane | Inner membrane |
| Cytosol | Matrix | Stroma |
| Thylakoids (in most cyanobacteria) | None | Thylakoids |

> [!question] Checkpoint 2  
> How many membranes lie between the cytosol of a plant cell and (a) the matrix, and (b) the thylakoid lumen?

> [!check]- Answer & Why  
> (a) Two: the mitochondrion's outer and inner membranes.
>
> (b) Three: the chloroplast's outer membrane, its inner membrane, and the thylakoid membrane. The lumen is a sac inside the stroma, so you must enter the stroma first.

### Worked → Faded Practice + Misconception Repair

#### Worked Example: reading the mitochondrion's state map

The numbers below are **model values chosen for this exercise**. Real values vary with cell type and conditions.

| Space | pH | Voltage |
| --- | --- | --- |
| Intermembrane space | 7.2 | reference, 0 V |
| Matrix | 7.8 | −0.16 V |

**1. Find the seal.** The spaces are separated by the inner membrane, which resists H⁺. *Why start here:* without a resisting barrier, the difference could not be held.

**2. Compare concentrations.**

$$
\frac{[H^+]_{IMS}}{[H^+]_{matrix}} = 10^{7.8-7.2} = 10^{0.6} \approx 4
$$

The intermembrane space has about 4 times more H⁺. *Why:* lower pH means more H⁺.

**3. Energy from concentration,** for 1 mole of H⁺ entering the matrix at 37 °C. The same substance is on both sides, so $\Delta G°' = 0$ and $Q = 1/4$:

$$
\Delta G = RT\ln Q = 2.58 \times \ln(0.25) \approx -3.6\ \text{kJ/mol}
$$

**4. Energy from voltage,** for the same move. Here $z = +1$ and $\Delta\psi$ (final minus initial) is $-0.16$ V:

$$
\Delta G = zF\Delta\psi = (+1)(96.5)(-0.16) \approx -15.4\ \text{kJ/mol}
$$

**5. Interpret.** Both values are negative, so both favor H⁺ entering the matrix. *Why this matters:* the sealed difference is stored energy. The sign gives the direction, not the speed.

**6. Ask what maintains it.** Machinery in the inner membrane moves H⁺ *out* of the matrix. For a made-up steady state: 1000 H⁺ per second are moved out, 200 leak back, and 800 return through machinery that does useful work. Since $1000 = 200 + 800$, the levels stay constant.

#### Faded Example: the chloroplast in light

> [!question] Complete the trace  
> Model values in the light: stroma pH 8.0, thylakoid lumen pH 6.0. Consider only the pH difference.
>
> 1. Which membrane holds this difference?
> 2. Which space has more H⁺, and by what factor?
> 3. Which way would H⁺ tend to move because of concentration?
> 4. Which way must the machinery move H⁺ to maintain the difference?
> 5. The light goes off and this machinery stops. What happens?

> [!check]- Answer & Why
>
> 1. **The thylakoid membrane.** It is the only barrier between stroma and lumen.
> 2. **The lumen, by $10^{8.0-6.0} = 100$ times.** Two pH units are two factors of ten.
> 3. **Lumen → stroma,** from higher to lower concentration.
> 4. **Stroma → lumen,** opposite to the leak.
> 5. **The difference shrinks.** The inward flux has stopped while H⁺ can still leave the lumen, so this is no longer a steady state.

**Pattern to notice:** mitochondria move H⁺ from the matrix to the intermembrane space. Chloroplasts move it from the stroma to the lumen. In both, H⁺ is pushed **away from the space that corresponds to bacterial cytosol**.

#### Misconception Repair

**Misconception 1: "Organelles are labeled parts to memorize."**

Test it. Punch holes in the inner mitochondrial membrane so that H⁺ passes freely. You could still point to a matrix region, an outer membrane, and cristae. Yet the pH difference and voltage would collapse, and the stored energy with them.

**Repair:** an organelle is a set of membrane-bounded chemical environments. Its usefulness depends on differences that the seal permits and transport maintains.

**Misconception 2: "Only eukaryotes use membranes for energy conversion."**

*E. coli* has no mitochondria. In its plasma membrane, electrons pass along a series of molecules toward more positive $E°'$. The energy released is used to move H⁺ from the cytosol to the periplasm. This is the same kind of electron-transport chemistry that the inner mitochondrial membrane runs.

**Repair:** what is needed is a suitable sealed membrane with the right machinery. It does not have to belong to an organelle.

### Exit Check (Production & Transfer)

Answer on paper before opening any key.

> [!question] 1. Produce the map  
> From memory, draw a plant cell containing one mitochondrion and one chloroplast. Show every membrane and aqueous space relevant to them. Mark which membranes can hold an H⁺ difference, and name the state variables those seals allow to differ.

> [!check]- Answer & Why
>
> - **Cell:** a plasma membrane around the cytosol.
> - **Mitochondrion:** cytosol | outer membrane | intermembrane space | **inner membrane** | matrix.
> - **Chloroplast:** cytosol | outer membrane | intermembrane space | **inner membrane** | stroma | **thylakoid membrane** | lumen.
>
> The bold membranes, and the plasma membrane, can resist H⁺. The outer organelle membranes cannot hold an H⁺ difference because ions pass through their openings.
>
> The seals allow differences in ion concentrations, pH, voltage, and concentrations of many polar molecules. Whether a difference actually exists depends on transport and chemical reactions.

> [!question] 2. Explain the cause  
> Mitochondrial inner membranes are torn into flat fragments that stay open. All the original molecules are still present. Why can no pH difference be maintained, even if the machinery keeps moving H⁺ from one face to the other?

> [!check]- Answer & Why  
> The two faces now touch the same continuous solution. H⁺ moved from one face can travel around the edge of the fragment without crossing any membrane. No route is forced through a barrier, so the two sides do not count as separate compartments.
>
> If a fragment curves closed into a vesicle, there is an inside and an outside again, and a difference becomes possible.

> [!question] 3. Transfer to a new perturbation  
> A drug is a weak acid. Both its uncharged form (HA) and its charged form (A⁻) can dissolve in and cross bilayers. It is added to a cell with active mitochondria. Predict what happens to the pH difference and voltage across the inner membrane. Trace one full cycle.

> [!check]- Answer & Why  
> Both differences **shrink**.
>
> 1. In the intermembrane space, where H⁺ is more plentiful, some A⁻ picks up H⁺ and becomes HA.
> 2. HA crosses the inner membrane into the matrix.
> 3. In the higher-pH matrix, HA tends to release its H⁺.
> 4. A⁻ crosses back out, helped by the negative voltage of the matrix.
>
> Each cycle delivers one H⁺, and one positive charge, into the matrix. The drug can be used again and again, so it creates a new leak route. The machinery may keep working, but more of what it builds drains away, leaving less for useful work. Every compartment is still physically present, which shows why a parts list cannot predict this effect.

### Retention Anchors

**Core primitives**

- **Compartment:** a volume with a closed boundary.
- **State variables:** concentration, pH, voltage.
- **Mitochondrion:** two membranes, with two aqueous spaces (intermembrane space, matrix).
- **Chloroplast:** three membrane systems, with three aqueous spaces (intermembrane space, stroma, thylakoid lumen).

**Causal edges**

- Closed seal → a difference is possible.
- Energy-driven transport → a difference is built.
- Transport in = leak plus use → steady state.
- New leak route → smaller difference → less stored energy.

**Boundary conditions**

- Barely permeable is not impermeable, so differences need upkeep.
- "Leaky outer membrane" applies to ions and small molecules, not to large ones.
- This map treats the space inside cristae as part of the intermembrane space. That is a simplification, because the two connect only through narrow necks.
- "Prokaryotes have no internal compartments" is too broad: many cyanobacteria have thylakoids, and double-membraned bacteria have a periplasm.
- Not every eukaryotic cell has both organelles. Animal cells lack chloroplasts, and mature human red blood cells lack mitochondria.

**One sentence to keep:** to predict what a membrane disruption does, ask *which two spaces it connects, and which difference between them was doing work*.
