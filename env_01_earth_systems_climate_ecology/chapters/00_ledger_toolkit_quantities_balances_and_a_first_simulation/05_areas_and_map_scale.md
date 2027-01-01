## Areas and Map Scale

### Advance Organizer

**Goal.** Read a map's scale bar, compute the area of a patch, and predict what happens to the area when its sides change.

**When you need this.** Land-use studies, restoration pledges and carbon-offset claims often say how much ground is involved. (A **carbon offset** is a purchased claim that climate-warming emissions were cut or removed somewhere else.) If the area is wrong, every total built on it is wrong too.

**Refreshers.**

- *Rates and Units That Cancel:* a rate says how much of one thing goes with one unit of another, and matching units on top and bottom cancel.
- *Gigatonnes Without Fear:* ratios and percent change let you compare big numbers without being dazzled by their size.

**Three words to know first.**

| Term | Plain meaning |
| --- | --- |
| **Footprint** | The patch of ground that a project covers or changes |
| **Area** | How much flat surface a patch has, counted in equal squares |
| **Scale bar** | A short line on a map, labelled with the real distance it stands for |

> [!question] Entry Prediction  
> An impact study shows a square clearing **200 m on each side**. A revised plan makes it **400 m on each side**. The study says: "The footprint doubles."
>
> Is the study right? If not, how many times as much land is cleared? Commit to a number before opening the answer.

> [!check]- Answer & Why  
> **The study is wrong. The revised plan clears 4 times as much land.**
>
> - Original: 200 m × 200 m = 40,000 m²
> - Revised: 400 m × 400 m = 160,000 m²
>
> The symbol m² means "square metres": the number of 1 m by 1 m tiles needed to cover the patch.
>
> Why "doubles" feels right: the side doubled, and so did the distance around the edge (800 m to 1,600 m). A fence would cost twice as much material. The **land inside** grew in two directions at once, so it was doubled twice.

---

### Conceptual Why + Worked Example

#### Why doubling the side gives four times the area

Area is built from **two lengths**, width and height. Double both and you can fit four copies of the old square inside the new one.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 240" width="100%" role="img" aria-label="Doubling the side of a square gives four copies of the original (svg_diagram)">  
 <title>Doubling the side of a square (svg_diagram)</title>  
 <g fill="currentColor" font-family="sans-serif" font-size="14">  
 <text x="10" y="22" font-weight="bold">Side × 2 (svg_diagram)</text>  
 <rect x="50" y="110" width="80" height="80" fill="`#3f9b6a`" fill-opacity="0.45" stroke="currentColor" stroke-width="2" />  
 <text x="90" y="155" text-anchor="middle">4 ha</text>  
 <text x="90" y="212" text-anchor="middle">side 200 m</text>  
 <line x1="155" y1="150" x2="230" y2="150" stroke="currentColor" stroke-width="2" />  
 <polygon points="240,150 229,144 229,156" />  
 <text x="197" y="138" text-anchor="middle">side × 2</text>  
 <text x="197" y="172" text-anchor="middle">area × 4</text>  
 <rect x="260" y="30" width="160" height="160" fill="`#3f9b6a`" fill-opacity="0.45" stroke="currentColor" stroke-width="2" />  
 <line x1="340" y1="30" x2="340" y2="190" stroke="currentColor" stroke-dasharray="6 4" />  
 <line x1="260" y1="110" x2="420" y2="110" stroke="currentColor" stroke-dasharray="6 4" />  
 <text x="300" y="75" text-anchor="middle">4 ha</text>  
 <text x="380" y="75" text-anchor="middle">4 ha</text>  
 <text x="300" y="155" text-anchor="middle">4 ha</text>  
 <text x="380" y="155" text-anchor="middle">4 ha</text>  
 <text x="340" y="212" text-anchor="middle">side 400 m, total 16 ha</text>  
 </g>  
</svg>

The pattern holds for any stretch factor, as long as **every length is stretched by the same amount**:

$$
\text{area factor} = (\text{length factor})^2
$$

| Each length is multiplied by | Area is multiplied by | Percent change in area |
| --- | --- | --- |
| 0.5 | 0.25 | −75% |
| 1.1 | 1.21 | +21% |
| 2 | 4 | +300% |
| 3 | 9 | +800% |
| 10 | 100 | +9,900% |

This works for squares, rectangles, circles and ragged outlines alike.

#### Area units

The diagram used **ha**, short for hectare. Each area unit is simply a square of a particular size.

| Unit | Picture it as a square with side | Size in m² | Rough feel |
| --- | --- | --- | --- |
| Square metre (m²) | 1 m | 1 | A small shower floor |
| Hectare (ha) | 100 m | 10,000 $= 10^4$ | A bit more than one football pitch |
| Square kilometre (km²) | 1,000 m | 1,000,000 $= 10^6$ | 100 hectares |

Notice the trap inside the units. A kilometre is $10^3$ metres, but a square kilometre is $10^6$ square metres, because the factor of 1,000 applies to **both** sides.

#### Map scale

**Map scale** is the link between a length on the map and the matching length on the ground. It works like a rate, with "per map centimetre" in place of "per second". If a 2 cm scale bar is labelled 500 m:

$$
\frac{500\ \text{m}}{2\ \text{map cm}} = 250\ \text{m per map cm}
$$

Some maps print a ratio such as **1:25,000**. This means 1 cm on the map stands for 25,000 cm, or 250 m, on the ground.

#### The procedure

```mermaid
flowchart TD
    A["Measure the scale bar on the page"] --> B["Find real metres per map cm"]
    C["Measure the patch sides on the page"] --> D["Convert each side to real metres"]
    B --> D
    D --> E["Multiply the two real sides to get m²"]
    E --> F["Convert to ha or km²"]
    F --> G["Compare with the claim"]
```

#### Worked example: a mangrove clearing

An impact study says a fish-pond project clears **"under 15 hectares"** of mangrove (coastal trees that grow in salty water). On its map:

- the scale bar is **2 cm long**, labelled **500 m**
- the cleared rectangle measures **2.4 cm by 1.6 cm**

Use these stated measurements, since your screen or printer may resize drawings.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Find the scale | 500 m ÷ 2 cm = 250 m per cm | Turns page lengths into ground lengths |
| 2. Convert the length | 2.4 cm × 250 m/cm = 600 m | cm cancels, leaving m |
| 3. Convert the width | 1.6 cm × 250 m/cm = 400 m | **Each** side needs the scale |
| 4. Find the area | 600 m × 400 m = 240,000 m² | m × m gives m² |
| 5. Change units | 240,000 ÷ 10,000 = 24 ha | 1 ha is 10,000 m² |
| 6. Test the claim | (24 − 15) ÷ 15 = +60% | The clearing is 60% above the stated ceiling |

**Verdict:** the map contradicts the text. The study needs to explain the gap before its area-based totals can be trusted.

**Second route, as a check.** The patch covers 2.4 × 1.6 = 3.84 cm² of paper. Each square centimetre of paper stands for a 250 m × 250 m square, which is 62,500 m². So 3.84 × 62,500 = 240,000 m². ✓

The common slip is 3.84 × 250 = 960, which applies the scale only once. The answer is then 250 times too small.

---

### Faded Example

A company says it is **replanting 150 hectares** of forest as a carbon offset. Its map shows:

- a scale bar **2.5 cm long**, labelled **1 km**
- a planting rectangle **3 cm by 2 cm**

> [!question] Fill in the blanks
>
| Step | Work |
| --- | --- |
| 1. Scale | 1,000 m ÷ 2.5 cm = **___** m per cm |
| 2. Real length | 3 cm × ___ = **___** m |
| 3. Real width | 2 cm × ___ = **___** m |
| 4. Area | ___ × ___ = **___** m² |
| 5. Hectares | ___ ÷ ___ = **___** ha |
| 6. Compare | Percent change from the claimed 150 ha = **___** |

> [!check]- Answer & Why
>
| Step | Work |
| --- | --- |
| 1. Scale | 1,000 m ÷ 2.5 cm = **400** m per cm |
| 2. Real length | 3 cm × 400 = **1,200** m |
| 3. Real width | 2 cm × 400 = **800** m |
| 4. Area | 1,200 × 800 = **960,000** m² |
| 5. Hectares | 960,000 ÷ 10,000 = **96** ha |
| 6. Compare | (96 − 150) ÷ 150 = **−36%** |
>
> **Why it matters:** the mapped area is 54 ha short of the claim. Any removal total calculated from 150 ha is overstated, unless there is planting that this map does not show.
>
> **Why step 1 comes first:** converting to metres before multiplying means the scale is automatically applied to both sides.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Map was zoomed, photocopied or resized | A printed ratio like 1:25,000 is no longer true | Use the scale bar, which stretches with the map (if both were stretched equally) |
| Picture stretched more one way than the other | One scale no longer fits both directions | Find an undistorted original, or a known distance in each direction |
| Only one side of a patch changes | The squared rule does not apply | Doubling one side only doubles the area |
| Ragged outline | Width × height overstates the area | Lay a grid over it, count full squares, then estimate the partly filled ones |
| Very large regions or world maps | A flat map distorts the round Earth, so one scale does not hold everywhere | Use figures from an equal-area map (one designed to keep areas in proportion) |
| Steep hillsides | The map shows the flat, seen-from-above area | Say which area is meant; the actual ground surface is larger |
| Rough ruler readings | Length errors grow when multiplied | If both sides read 5% high, area is $1.05^2 \approx 1.10$, about 10% high |

A familiar example of world-map distortion: on the Mercator style used by many web maps, lengths near 60° north or south are drawn about twice as large as the same lengths at the equator. Areas there therefore look about **four** times as large.

**A correct area is only the first test.** Confirming 96 ha on a map does not show that trees were planted or survived. It does not show that the offset removes anything extra, since the forest might have regrown anyway or clearing might simply have moved next door. Replanting an equal area also does not guarantee that the original ecosystem comes back.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: unassisted  
> A map's scale bar is **2 cm long** and labelled **1 km**. A proposed quarry is a square **1.5 cm** on a side. A later revision draws it as a square **3 cm** on a side, and the study says the impact area "rose by 100%".
>
> Find both areas in hectares and the true percent change.

> [!check]- Answer & Why  
> **Scale:** 1,000 m ÷ 2 cm = 500 m per cm.
>
> **Original:** 1.5 × 500 = 750 m per side. 750 × 750 = 562,500 m² = **56.25 ha**.
>
> **Revised:** 3 × 500 = 1,500 m per side. 1,500 × 1,500 = 2,250,000 m² = **225 ha**.
>
> **Change:** (225 − 56.25) ÷ 56.25 = **+300%**, not +100%.
>
> **Why:** 100% is the change in **side length**. Both sides doubled, so the area was multiplied by $2^2 = 4$. Being multiplied by 4 means an increase of 300%, because you subtract the original 100%.

> [!question] Problem 2: transfer to an energy claim  
> A brochure describes a wind farm on a square **4 km per side**. Assume it delivers **2 W of electric power per m² of land** (an illustrative round number). A larger design is **8 km per side**, with the same power per area. The brochure says output will "double".
>
> Find the power of each design and judge the claim.

> [!check]- Answer & Why  
> **Small design:** 4,000 m × 4,000 m = $1.6 \times 10^7$ m². Then $2\ \text{W/m}^2 \times 1.6 \times 10^7\ \text{m}^2 = 3.2 \times 10^7$ W = **32 MW** (megawatts, or millions of watts).
>
> **Large design:** 8,000 m × 8,000 m = $6.4 \times 10^7$ m². Then $2 \times 6.4 \times 10^7 = 1.28 \times 10^8$ W = **128 MW**.
>
> **Verdict:** output is multiplied by **4**, so "double" understates it.
>
> **Why:** power here is proportional to area, and area follows the square of the side. The same mistake can make an impact look too small or a benefit look too small, so check the geometry whichever side of the argument it helps.

---

### Retention Anchors

**Decision triggers**

- You see a map with a claimed area: **find the scale bar and recompute.**
- You hear "twice as wide", "half the size" or "zoomed to 200%": **ask whether that means length or area.**
- You see a total "per hectare" or "per m²": **check the area before trusting the total.**

**Invariants**

- Convert each side to real length, **then** multiply.
- All lengths × $k$ means area × $k^2$.
- 1 ha = $10^4$ m². 1 km² = $10^6$ m² = 100 ha.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "Double the side, double the area" | Double **both** sides gives 4 times the area |
| "1 km² = 1,000 m²" | 1 km² = 1,000 m × 1,000 m = 1,000,000 m² |
| Multiplying map cm² by the length scale once | Apply the scale to both sides |
| Trusting a printed ratio on a resized map | Use the scale bar |
| "The area checks out, so the offset works" | Area is one check, not proof of removal |
