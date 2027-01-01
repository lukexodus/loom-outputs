## Snapping Clips and Layered Fibers: Polymers and Composites

### Advance Organizer

You already know two things this unit builds on:

- **Atoms on springs:** bonds act like springs, and temperature is how hard the atoms are jiggling.
- **Strong is not tough:** strength is the stress (force per area) a material can carry, while toughness is the energy it absorbs before breaking.

Metals get much of their behavior from crystals and slipping dislocations. Plastics, rubbers and fiber-reinforced parts need two new questions:

1. **How warm is it** compared with the temperature at which this plastic loosens up?
2. **Which way is the load pulling** compared with the fibers inside?

> [!question] Entry Prediction  
> A clip made of polypropylene (a common plastic) flexes fine at 25 °C. You take an identical clip out of a freezer at −18 °C and bend it the same amount. What happens, and why?
>
> - **A.** It behaves the same, because it is the same material.
> - **B.** It survives more easily, because cold makes it stronger.
> - **C.** It can carry more stress than before, yet it snaps.
>
> Commit to one answer and a one-sentence reason.

> [!check]- Answer & Why  
> **C.** Cooling typically makes this plastic stiffer and *stronger*, but it can stretch far less before breaking. A clip has to bend a set distance, so its outer face *must* stretch a set amount. If the cold plastic cannot stretch that far, extra strength does not save it.
>
> **A** assumes properties are fixed labels. **B** confuses strong with tough.

---

### Concrete-to-Abstract Model

#### What is inside a plastic

A **polymer** is a material made of **polymer chains**: very long molecules in which a small unit repeats thousands of times. Plastics and rubbers are polymers.

Picture a bowl of long, tangled spaghetti. There are two kinds of "spring" in it:

- **Along each chain:** strong bonds, which are very stiff springs.
- **Between neighboring chains:** weak attractions, which are feeble springs.

Jiggling at ordinary temperatures rarely breaks the strong bonds, but it can overcome the weak attractions enough to let parts of chains move.

*Where the spaghetti picture breaks:* real chains are never still, and some polymers have permanent chemical links between chains, called **crosslinks**.

#### The loosening temperature

The **glass transition temperature**, $T_g$, is the temperature range around which short sections of chain gain or lose the freedom to move.

- **Below $T_g$:** sections are frozen in place. Pulling mostly stretches springs that cannot rearrange, so the material is stiff and "glassy".
- **Above $T_g$:** sections can rotate and shift, so chains can uncoil. The material gives much more.

$T_g$ is **not melting**. A plastic just above $T_g$ has not turned into a free-flowing liquid.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 320" width="100%" role="img" aria-label="Stiffness versus temperature and stress versus strain for polymers (svg_diagram)">  
<title>Polymer behavior around the glass transition (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="12">  
<text x="50" y="22" font-size="13" font-weight="bold">Stiffness vs. temperature</text>  
<text x="380" y="22" font-size="13" font-weight="bold">Same plastic, two temperatures</text>  
<text x="12" y="73">1000</text>  
<text x="18" y="123">100</text>  
<text x="24" y="173">10</text>  
<text x="30" y="223">1</text>  
<text x="12" y="46">MPa</text>  
<text x="128" y="262">Tg</text>  
<text x="200" y="262">temperature →</text>  
<text x="362" y="46">stress</text>  
<text x="550" y="262">strain →</text>  
<text x="405" y="70">cold (below Tg): snaps early</text>  
<text x="455" y="120">warm (above Tg): stretches far</text>  
<text x="450" y="200">bigger area = tougher</text>  
</g>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M50 40 V240 H300" />  
<path d="M370 40 V240 H630" />  
<path d="M135 50 V240" stroke-dasharray="3 4" opacity="0.6" />  
</g>  
<g fill="none" stroke-width="3">  
<path d="M55 68 L115 72 C140 76 135 205 165 215 C195 220 210 222 235 238" stroke="`#2f80ed`" />  
<path d="M55 68 L115 72 C140 76 135 205 175 210 L290 210" stroke="`#e07a1f`" stroke-dasharray="8 4" />  
<path d="M55 68 L115 72 C135 76 140 108 175 112 L245 124 C265 130 268 190 272 238" stroke="`#27a060`" stroke-dasharray="2 4" />  
<path d="M370 240 L398 72" stroke="`#2f80ed`" />  
<path d="M370 240 C385 150 400 135 430 135 L610 145" stroke="`#e07a1f`" />  
</g>  
<path d="M370 240 C385 150 400 135 430 135 L610 145 L610 240 Z" fill="`#e07a1f`" opacity="0.15" />  
<g fill="currentColor" font-family="sans-serif" font-size="14" font-weight="bold">  
<text x="393" y="76">✕</text>  
<text x="605" y="150">✕</text>  
</g>  
<g stroke-width="3" fill="none">  
<path d="M50 292 H80" stroke="`#2f80ed`" />  
<path d="M230 292 H260" stroke="`#e07a1f`" stroke-dasharray="8 4" />  
<path d="M420 292 H450" stroke="`#27a060`" stroke-dasharray="2 4" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="12">  
<text x="86" y="296">tangles only</text>  
<text x="266" y="296">lightly crosslinked</text>  
<text x="456" y="296">partly crystalline</text>  
</g>  
</svg>

*Schematic shapes, not data.* The left graph uses a powers-of-ten axis, so the drop at $T_g$ for a tangled or lightly crosslinked polymer can be about a thousandfold.

#### What holds the shape above $T_g$?

```mermaid
flowchart TD
    A["Plastic or rubber at use temperature T"] --> B{"Is T below Tg?"}
    B -->|"Yes"| C["Glassy: stiff, usually little stretch, tends to snap"]
    B -->|"No"| D{"What holds the chains together?"}
    D -->|"Tangles only"| E["Softens a lot, flows when hotter"]
    D -->|"A few crosslinks"| F["Rubbery: stretches and springs back"]
    D -->|"Many crosslinks"| G["Softens somewhat, does not flow"]
    D -->|"Packed crystal regions"| H["Firm but bendy until crystals melt"]
```

"Packed crystal regions" are patches where chains line up neatly. Those patches hold firm above $T_g$, until they melt.

| Polymer | Approximate $T_g$ (varies by grade) | At 25 °C |
| --- | --- | --- |
| Natural rubber (lightly crosslinked) | −70 °C | Rubbery |
| Polyethylene, dense grade (partly crystalline) | −120 °C | Firm, bendy |
| Polypropylene, basic grade (partly crystalline) | −10 °C | Firm, bendy |
| PVC, rigid | 80 °C | Glassy, stiff |
| Polystyrene | 100 °C | Glassy, snaps easily |

**Invariant:** compare the use temperature with $T_g$ *first*, then ask what holds the chains together.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: the freezer clip

The clip's outer face must stretch by a strain of 0.05 (5%) each time it is opened. The values below are **illustrative**, not data for a specific product.

| Temperature | Strength | Strain at break |
| --- | --- | --- |
| 25 °C | 30 MPa | 1.00 |
| −18 °C | 45 MPa | 0.04 |

**Step 1: Compare with $T_g$.** At 25 °C the clip is above −10 °C. At −18 °C it is below. *Why:* this tells you whether chain sections can move.

**Step 2: Check what the part demands.** It needs a strain of 0.05. *Why:* a clip is forced into a shape, so stretch is the thing to check.

**Step 3: Compare demand with limit.** Warm: $0.05 < 1.00$, so it survives. Cold: $0.05 > 0.04$, so it **snaps**.

**Step 4: Cross-check toughness** by estimating the area under each curve (a rectangle for warm, a triangle for cold):

$$
\text{warm} \approx 30 \times 1.00 = 30 \text{ N·mm per mm}^3
$$

$$
\text{cold} \approx \tfrac{1}{2} \times 45 \times 0.04 = 0.9 \text{ N·mm per mm}^3
$$

The cold clip is **1.5 times as strong** but has only about **1/33 of the toughness**.

**Step 5: Fix it.** Choose a material that can still stretch at −18 °C, such as a polyethylene or a cold-rated polypropylene grade, then test the actual clip cold.

> [!question] Faded Step  
> A natural rubber seal ($T_g \approx -70$ °C) is used on a lab freezer at −80 °C. Predict its behavior and say what a seal loses as a result.

> [!check]- Answer & Why  
> −80 °C is **below** $T_g$, so the rubber is **glassy**: stiff and prone to snap. A seal works by pressing back against its mating surface. Frozen chain sections cannot recover their shape quickly, so gaps can open and the seal can leak. Crosslinks do not help, because they matter for springing back only when the chain sections between them can move.

**A warning from 1986:** the space shuttle *Challenger* launched at about 2 °C, and a rubber O-ring seal in a rocket booster joint failed. That rubber was still above its $T_g$, but cold had made it slow to spring back. The joint design was also faulty. Rubber can lose performance *before* it turns glassy, so $T_g$ is not a safe operating limit.

#### Fibers: strength with a direction

A **fiber composite** is thin, strong fibers held in a polymer "glue" (called the **matrix**). The glue keeps the fibers in place and passes load between them.

Its strength depends on the direction of the pull. This is **anisotropy**, or direction-dependent strength. Wood behaves similarly: it splits much more easily along the grain than it breaks across it.

<!-- tapestry-visual:start id=ch01.it07.v1 -->
![Two fiber composite strips with horizontal fibers. The one pulled horizontally holds; the one pulled vertically splits parallel to the fibers without breaking them.](Attachments/ch01_it07_v1.webp)
*Same strip, two load directions: only one puts the fibers to work.*
<!-- tapestry-visual:end id=ch01.it07.v1 -->

**The rule:** ask whether the material must **break fibers** to come apart. If it can separate by breaking only glue, or the grip between glue and fiber, that is the weak direction.

#### Worked Example 2: a glass-fiber strip

All fibers run lengthwise. Cross-section: $10 \times 2 = 20$ mm². Fibers fill 50% of it. Assume fiber strength 2000 MPa and a measured across-fiber strength of 40 MPa. The design load is 5000 N.

**Along the fibers.** Count only the fibers, since they carry nearly all the load:

$$
0.50 \times 2000 = 1000 \text{ MPa}, \qquad 1000 \times 20 = 20{,}000 \text{ N}
$$

It holds, because 20,000 N exceeds 5000 N.

**Across the fibers.** No continuous fiber spans the pull, so use 40 MPa:

$$
40 \times 20 = 800 \text{ N}
$$

It **fails**, far below the design load. It is the same strip with **1/25 of the capacity**.

> [!question] Faded Step  
> A second strip has a 30 mm² cross-section with 60% fibers, using the same fiber and across-fiber strengths. Find both breaking forces. A 5000 N load acts at 90° to the fibers. What happens, and which way does the split run?

> [!check]- Answer & Why  
> **Along:** $0.60 \times 2000 = 1200$ MPa, and $1200 \times 30 = 36{,}000$ N.
>
> **Across:** $40 \times 30 = 1200$ N.
>
> The 5000 N load is across the fibers, so the strip **fails**. The split runs **parallel to the fibers**, perpendicular to the pull. Adding fibers raised the along-fiber capacity but did nothing to line any fibers up with this load.

#### Layering fibers

Real panels often stack thin layers with fibers at different angles.

| Layup | What it covers | What it costs or misses |
| --- | --- | --- |
| All layers at 0° | Very strong one way | Splits easily across |
| Half 0°, half 90° | Strong two ways | Roughly half the fibers serve each direction; weaker diagonally |
| 0°, 90° and ±45° | More even within the flat sheet | Less strength in any single direction |
| Any flat stack | In-plane loads | Layers can still peel apart through the thickness |

The glue is itself a polymer, so **both ideas combine**: heat a composite toward or past its glue's $T_g$ and the glue softens, weakening its grip on the fibers.

#### Misconception Repair

| Tempting belief | Why it fails | Replace it with |
| --- | --- | --- |
| "A plastic behaves the same at every temperature." | Chain sections move or freeze depending on temperature. | Compare use temperature with $T_g$. |
| "A fiber composite is equally strong in all directions." | Fibers help mainly along their own length. | Trace each load and ask whether fibers span it. |
| "Stronger means tougher." | The cold clip was stronger and far less tough. | Check stretch and energy, not strength alone. |

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain why a plastic can get *stronger* when cooled and still be *easier* to snap by bending. Use the words *chain*, $T_g$ and *strain*.

> [!check]- Answer & Why  
> A strong answer: "Below $T_g$, sections of each polymer chain can no longer shift and uncoil. The plastic resists more stress but reaches its breaking point at a much smaller strain. Bending forces a certain strain, so the part snaps if that strain exceeds the cold limit."
>
> The key link is **frozen motion → less stretch**. Saying only "cold makes it brittle" names the result without the cause.

> [!question] 2. Transfer to a new part  
> A 3D-printed hook is built by stacking melted plastic lines, layer on layer. The plastic is PLA with $T_g \approx 60$ °C, mostly without crystal regions. Assume:
>
> - Strength along the printed lines is 50 MPa, and between layers 25 MPa.
> - The hook's cross-section is 40 mm², and it must hold 1200 N.
> - As printed, the load pulls the layers apart.
>
> (a) Does it hold at 25 °C? (b) What change would help? (c) Does that change make it safe on a car dashboard at 70 °C?

> [!check]- Answer & Why  
> **(a) No.** The stress is $1200 \div 40 = 30$ MPa, which exceeds the 25 MPa between layers. The bond between layers is the weak direction, much like the glue between fibers.
>
> **(b)** Print the hook in a different orientation so the pull runs **along the lines**: $30 < 50$ MPa. A curved hook pulls in more than one direction, so check every section.
>
> **(c) No.** 70 °C is above $T_g$, and with few crystal regions and no crosslinks, the plastic softens greatly. Orientation fixes the *direction* problem but not the *temperature* problem. Choose a material that stays firm well above 70 °C, and test it.

---

### Retention Anchors

**Core primitives**

- **Polymer chains:** very long repeating molecules, strong along the chain and weakly attracted to neighbors.
- **$T_g$:** the range where chain sections freeze or move.
- **Anisotropy:** strength depends on load direction.

**Causal edges**

- Cooling below $T_g$ → frozen chain sections → stiffer, less stretch, tends to snap.
- Warming above $T_g$ → chains can uncoil → behavior set by tangles, crosslinks or crystals.
- Load along fibers → fibers must break → high strength.
- Load across fibers → only glue or its grip must break → split along the fibers.

**Boundary conditions**

- "Below $T_g$ means brittle" is a tendency, not a law. Polycarbonate, used in safety glasses, stays tough far below its $T_g$ of about 150 °C.
- $T_g$ is a range. Fast hits can make a polymer act as if it were colder.
- Additives and absorbed water can shift $T_g$. Softening additives are why flexible PVC differs from rigid PVC.
- The fiber-only estimate applies to long, straight, well-bonded fibers pulled along their length. It does not cover short random fibers, angled loads or squashing loads.
- Real designs need supplier data and testing at the actual temperature and load direction.
