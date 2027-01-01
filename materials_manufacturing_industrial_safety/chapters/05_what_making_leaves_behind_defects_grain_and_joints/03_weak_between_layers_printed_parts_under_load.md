## Weak Between Layers: Printed Parts Under Load

### Advance Organizer

This chapter asks what each manufacturing process **leaves behind** inside a part. Casting can leave hidden voids, because metal shrinks as it freezes. **Additive manufacturing** (3D printing) builds a part one thin layer at a time, so what it can leave behind is **boundaries between layers**, and sometimes gaps along them.

The problem this solves: two printed parts with the same shape and material can carry very different loads, depending on which way each was standing in the printer.

**Refreshers**

- **Polymers and composites:** a layered or fibrous material can be strong along its fibers and weak between its layers.
- **Fatigue:** repeated loading can grow a crack from a small flaw, step by step, until the part suddenly breaks.
- **Printing economics:** printing needs little or no tooling, but its machine time per part does not fall much as quantity rises.
- **Castings:** a part can look sound outside and still hide voids inside.

**Three words for this unit**

- **Build direction:** the direction in which layers stack up, usually vertical (called **Z**).
- **Interface:** the boundary where one layer meets the next.
- **As-built:** the part as it comes out of the printer, before any further treatment.

> [!question] Entry Prediction  
> Two flat plastic strips have identical dimensions. A filament printer (it lays down thin lines of melted plastic) makes strip P **lying flat** and strip Q **standing on end**. You pull each one along its length until it breaks.
>
> Which breaks at the lower force, and where does the crack run? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Q, the upright strip, usually breaks first**, with the crack running along a layer interface. In Q, your pull tries to separate one layer from the next. In P, the pull runs along continuous lines of plastic, so breaking it means tearing many of those lines. The material is the same. The direction of the load relative to the layers is what differs.

---

### Intuition to Formalism

#### Concrete: the same bar, printed two ways

A bar with a cross-section of 10 mm × 4 mm must hold a pull of 1,200 N. The strengths below are **illustrative**; real values depend on the material, machine and settings.

| Pull direction | Illustrative tensile strength |
| --- | --- |
| Along the layers | 45 MPa |
| Across the layers | 25 MPa |

**Worked example**

1. **Find the area carrying the load:** $10 \times 4 = 40 \text{ mm}^2$.
2. **Find the stress:** $1200 \div 40 = 30 \text{ MPa}$. Orientation does not change this, because force and area are the same.
3. **Compare with the strength in the loaded direction.**
   - Printed flat, the pull runs along layers: $30 < 45$, so it holds.
   - Printed upright, the pull runs across layers: $30 > 25$, so it breaks.
4. **Find each breaking force:** flat is $45 \times 40 = 1800 \text{ N}$, and upright is $25 \times 40 = 1000 \text{ N}$.

The step that matters is step 3. A single "strength of the material" would have hidden the failure.

#### Representational: why a flat gap cares about direction

Now add one flat, unbonded patch lying between two layers. Both pictures below show **the same part with the same flaw**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" width="100%" role="img" aria-label="The same flat flaw pulled across layers and along layers">  
<title>Flat flaw and load direction (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="330" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="160" y="24" font-weight="bold">A: pull across layers</text>  
<text x="480" y="24" font-weight="bold">B: pull along layers</text>  
<text x="160" y="308">Force paths crowd at flaw ends</text>  
<text x="480" y="308">Force paths pass the flaw edge-on</text>  
<text x="320" y="326" font-size="12">Grey lines: layer interfaces. Red: unbonded patch. Blue: force paths. (svg_diagram)</text>  
</g>  
<g fill="`#f2f2f2`" stroke="`#333333`" stroke-width="1.5">  
<rect x="70" y="70" width="180" height="180" />  
<rect x="390" y="70" width="180" height="180" />  
</g>  
<g stroke="`#aaaaaa`" stroke-width="1">  
<path d="M70,100H250 M70,130H250 M70,160H250 M70,190H250 M70,220H250" />  
<path d="M390,100H570 M390,130H570 M390,160H570 M390,190H570 M390,220H570" />  
</g>  
<g fill="none" stroke="`#1f5fbf`" stroke-width="2">  
<path d="M125,70 C125,120 107,135 107,160 C107,185 125,200 125,250" />  
<path d="M145,70 C145,125 111,130 111,160 C111,190 145,195 145,250" />  
<path d="M175,70 C175,125 209,130 209,160 C209,190 175,195 175,250" />  
<path d="M195,70 C195,120 213,135 213,160 C213,185 195,200 195,250" />  
<path d="M390,115H570 M390,145H570 M390,175H570 M390,205H570" />  
</g>  
<g fill="`#b3261e`">  
<ellipse cx="160" cy="160" rx="45" ry="4" />  
<ellipse cx="480" cy="160" rx="45" ry="4" />  
</g>  
<g stroke="`#111111`" stroke-width="3" marker-end="url(#ah)">  
<line x1="160" y1="68" x2="160" y2="40" />  
<line x1="160" y1="252" x2="160" y2="282" />  
<line x1="388" y1="160" x2="358" y2="160" />  
<line x1="572" y1="160" x2="602" y2="160" />  
</g>  
</svg>

In A, the force has to detour around the whole width of the patch, so stress piles up at its ends, much as it does at a sharp notch. In B, the patch is edge-on and barely gets in the way.

#### Abstract: the invariant rule

> **Find the most stretched spot. Ask which way it is being stretched. If that stretch pulls layers apart, orientation is working against you.**

- **Build-direction anisotropy** means that properties such as strength, ductility and fatigue life differ between the build direction and the in-layer directions.
- The usual weak case is **tension across the layers**.
- Squeezing straight across the layers pushes interfaces together, so it is usually much less of a problem.

> [!question] Faded Example  
> A printed peg sticks out horizontally from a wall, with a weight hung at its tip. Its root meets the wall plate at a sharp corner.
>
> 1. When the tip sags, the **top** face near the root is stretched. (Given.)
> 2. That stretch points along the ______ of the peg.
> 3. To keep the stretch from pulling layers apart, the peg should be printed ______.
> 4. One change to the root that would also help is ______.

> [!check]- Answer & Why  
> 2. **Length** of the peg.  
> 3. **Lying down**, so the layers run along its length. If it were printed standing on its end, the stretch at the root would cross the interfaces.  
> 4. **Rounding the corner**, which reduces force-flow crowding. The small grooves between layers can also act as notches when they run across the direction of stretch.

---

### First-Principles Mechanism & Misconceptions

#### Why the interface is different

Each new layer lands on material that has **already cooled** to some degree.

- **Plastic:** long polymer chains must move across the boundary and tangle with chains on the other side. They can move freely only while hot enough, roughly above the glass transition for many printing plastics. If the interface cools quickly, few chains cross.
- **Metal:** in **powder bed printing**, a laser melts a thin spread of metal powder, one layer at a time. The small molten spot must reach down far enough to remelt the top of the layer below, and overlap the line beside it.

#### Lack-of-fusion flaws

When that remelting falls short, it leaves **lack-of-fusion flaws**: flat, irregular gaps between layers or neighboring lines, often holding unmelted powder.

Typical causes are too little laser power, moving the laser too fast, layers that are too thick, and lines spaced too far apart. All of these leave some material unmelted. Too *much* energy is not safe either, since it can trap round pores.

| Feature | Lack-of-fusion flaw | Round gas pore |
| --- | --- | --- |
| Shape | Flat, with sharp edges | Roughly spherical |
| Stress concentration | Often severe | Usually milder for the same width |
| Direction matters? | Strongly | Much less |

Metals have a second source of direction dependence. Crystal grains often grow as **long columns** along the build direction, as each layer continues the crystals beneath it. So even a part with no gaps may behave differently in different directions.

Under **repeated loading**, a sharp flaw acts as a ready-made crack. Much of the time normally spent starting a crack is skipped, especially for flaws at or near the surface.

#### Misconception 1: "A printed metal part matches a machined one in every direction"

> [!question] Predict  
> A supplier shows that a test **coupon** (a small sample made just for testing), printed lying flat, matched the pull strength of bar stock. Your printed bracket will be loaded thousands of times along its build direction. Is the coupon enough evidence?

> [!check]- Answer & Why  
> **No.** It tested the wrong direction (along layers) and the wrong kind of loading (one steady pull, not many cycles). A certificate can be truthful and complete for the test performed while saying little about how your bracket will fail.

**Refute:** flat flaws and column-shaped grains give a printed part a "preferred direction". Fatigue life and ductility can differ markedly even when one-pull strength looks similar.

**Repair:** ask for evidence in the **direction, loading type and surface condition** that the real part will see. A well-printed and properly post-processed part *can* approach or match conventional material, but that has to be shown. Machined parts can have some direction dependence too, inherited from the grain flow of the starting bar or forging.

#### Misconception 2: "The strongest condition is the toughest"

Some as-built titanium alloy parts are very strong but **less ductile** than the same parts after high-temperature treatment. Treatment may give up some yield strength and gain ductility and fatigue life. A higher strength number alone does not tell you the part is safer.

---

### What Post-processing Can and Cannot Fix

**Post-processing** means treatments applied after printing.

- **Stress-relief heating:** moderate heat that lets most locked-in stress relax.
- **Heat treatment:** heating and cooling on a chosen schedule to change the grain structure and properties.
- **Hot isostatic pressing (HIP):** heating the part inside a vessel filled with high-pressure gas. For a common titanium alloy, this is roughly 900–950 °C and 100 MPa (about 1,000 times everyday air pressure), for a few hours. The metal stays solid.

**Why HIP works, and where it stops**

- **Sealed void:** gas presses on the outside of the part, with little or nothing pushing back from inside the void. The hot, softened metal gives way, the void collapses, and its faces can bond.
- **Flaw open to the surface:** the gas gets **inside** it. Pressure on both sides balances, so nothing pushes it shut.

There are two cautions. A flaw coated in oxide (a skin formed by reaction with oxygen) may close without bonding fully. A pore with trapped gas may shrink without disappearing.

```mermaid
flowchart TD
    A[Weakness in a printed metal part] --> B{What is it?}
    B -->|Locked-in stress| C[Stress-relief heating]
    B -->|Void sealed inside| D[HIP can close it]
    B -->|Column-shaped grains| E[Heat treatment or HIP can reduce the effect]
    B -->|Rough skin or surface-open flaw| F{Can a tool reach and cut deep enough?}
    F -->|Yes| G[Machine it away]
    F -->|No| H[It remains: change design, orientation or print settings]
```

**Order matters.** Machining *before* HIP can cut into a buried void and open it to the gas, so HIP can no longer close it. A common sequence is therefore stress relief, then HIP, then final machining.

Plastic filament parts are not usually HIPed. Gentle reheating can improve some of them, but it risks warping. Reorienting the part is often the more dependable fix.

---

### Contrasting Cases

|  | Case 1: plastic snap clip | Case 2: metal engine bracket | Non-example: printed spacer |
| --- | --- | --- | --- |
| Loading | Bent repeatedly | Cycled in tension | Squeezed straight across layers |
| Orientation risk | Standing print puts stretch across layers | Flat flaws face the pull if it runs along Z | Interfaces are pressed together |
| Main response | Print so layers run along the bending arm | Orient, control settings, HIP, machine surfaces | Orientation is less critical |
| Lesson | Geometry and orientation can matter more than material choice | Post-processing helps but has limits | Anisotropy exists but may not govern failure |

The spacer is not isotropic (the same in every direction). Its weak direction is simply not being pulled apart. If the load changed to tension or sideways sliding between layers, you would need to judge it again.

**Spiral link to layered composites:** both can be weak between layers. In a fiber composite, the stiff fibers usually do not cross from one layer to the next. In a print, the problem is how completely one deposit joined the next.

---

### Exit Check

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why can HIP close a void buried inside a part, but not a crack-like gap that opens onto the surface?

> [!check]- Answer & Why  
> Closing needs a **pressure difference**. Around a sealed void, high-pressure gas acts from outside with little pushing back inside, so the hot metal collapses inward. An open gap fills with the same gas, so the pressures balance.

> [!question] 2. Discrimination  
> Flaw X is a small round pore. Flaw Y is a wider, flat gap containing loose powder, lying between layers. Name the likely type of Y. For which load direction is Y most dangerous?

> [!check]- Answer & Why  
> Y is a **lack-of-fusion flaw**, indicated by its flat shape, position and unmelted powder. It is most dangerous under **tension along the build direction**, perpendicular to the flat gap, because force must detour around its full width. Repeated loading makes it worse.

> [!question] 3. Novel transfer  
> A shop printed a metal lifting hook standing upright. Its checklist reads: "material certified; flat-printed coupon passed one-pull test; stress relieved." The hook will be loaded many times a day. Identify at least three gaps.

> [!check]- Answer & Why
>
> - **Direction:** the coupon was flat, while the hook was upright, and parts of its curve will be stretched across layers.
> - **Loading:** one pull does not show fatigue life.
> - **Internal flaws:** stress relief does not close lack-of-fusion gaps.
> - **Surface:** the as-built roughness remains and can start cracks.
>
> Every box may be ticked honestly while the barrier that matters, evidence about *this* part under *this* loading, is missing. Do not put it into lifting service on this evidence.

> [!question] 4. Spiral link: cost  
> Printing a part costs $40 each with no tooling. The HIP and machining it needs add $25 each. Another process costs $3,000 in tooling plus $20 per part, all finishing included. At what quantity does the other process become cheaper? What would you have concluded if you had ignored post-processing?

> [!check]- Answer & Why  
> With post-processing: $65q = 3000 + 20q$, so $q = 3000 \div 45 \approx 66.7$. The other process is cheaper from **67 parts**.
>
> Ignoring post-processing: $q = 3000 \div (40 - 20) = 150$. You would have overstated printing's economic range by more than double. These per-part steps do not spread out the way a one-time tooling cost does. The strongest print orientation may also need more machine time, which would raise printing's cost further.

---

### Retention Anchors

**Primitives**

- **Build-direction anisotropy:** properties depend on direction relative to the layers.
- **Lack-of-fusion flaw:** a flat unbonded gap left by incomplete melting.
- **Post-processing:** each treatment removes only certain weaknesses.

**Causal edges**

- Incomplete joining → flat flaws → severe stress concentration when pulled across them.
- Flat flaw + repeated loading → early crack growth → sudden fracture.
- Sealed void + heat + outside gas pressure → void closes.
- Surface-open flaw → gas enters → HIP cannot close it.
- Added per-part finishing → lower crossover quantity.

**Refuted**

- ~~A printed metal part matches a machined one in every direction.~~ Show it for the relevant direction and loading.
- ~~HIP fixes every printing defect.~~ It does not close surface-open flaws or smooth a rough skin.
- ~~Stronger means tougher.~~ Check ductility and energy absorbed too.
- ~~A passed checklist means a safe part.~~ Ask what the test actually represented.
