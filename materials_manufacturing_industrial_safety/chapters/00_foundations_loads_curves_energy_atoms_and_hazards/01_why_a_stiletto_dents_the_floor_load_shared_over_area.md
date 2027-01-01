## Why a Stiletto Dents the Floor: Load Shared over Area

### Advance Organizer

**Where you are:** this is the first foundation for judging why parts, floors and structures get damaged.

**What you need:** basic arithmetic and the ability to rearrange an equation such as $p = F/A$ to find $A$.

**Problem solved:** a small person in thin heels can leave dents that a much heavier person in flat shoes does not. By the end, you can put a number on that difference and use the same number for a machine foot, a post or a crane.

> [!question] Entry Prediction  
> A 60 kg person has all their weight on one narrow heel. An elephant of 4,000 kg stands evenly on four broad feet.
>
> Which pushes harder on each small patch of floor underneath: the heel or one elephant foot? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **The heel, by a wide margin.** Using round numbers, each square millimetre under the heel receives about 60 times the push that one under the elephant's foot does.
>
> The elephant pushes much harder *in total*, but its push is shared among far more square millimetres. The calculation is below.

### Concrete-to-Abstract Model

#### Step 1: The push (force)

A **force** is a push or a pull. It is measured in **newtons (N)**. One newton is roughly the push of a 100 g apple resting in your hand.

A **load** is a force that something has to carry. A **support** is whatever carries it: a heel, a floor, a table leg.

Bathroom scales read **mass** (the amount of stuff) in kilograms. On Earth, each kilogram presses down with about 9.81 N, which we round to 10 N. So a 60 kg person presses down with about 600 N.

#### Step 2: The patch that carries it (area)

Imagine slicing a post straight across, at right angles to the push, like cutting a slice of bread. The size of that cut face is the **cross-sectional area**. We measure it in square millimetres (mm²).

For a rectangle, area = width × depth. A heel tip 10 mm wide and 10 mm deep has an area of 100 mm².

Where a heel meets the floor, the face that matters to the floor is the **touching face**. For a straight heel with a flat tip, it is the same size as a slice through the tip.

#### Step 3: Share the push over the patch

**Load per area** is the number of newtons carried by each square millimetre:

$$
\text{load per area} = \frac{\text{force (N)}}{\text{area (mm}^2)}
$$

One N/mm² is called one **megapascal (MPa)**. They are two names for the same amount.

The picture shows the same 40 N push on two touching faces. Each small box is 1 mm².

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 260" width="100%" role="img" aria-label="Same 40 newton push shared over 4 and over 16 square millimetres (svg_diagram)">  
<title>Same push, different areas (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle">  
<text x="120" y="20">Narrow face: 4 mm²</text>  
<text x="390" y="20">Broad face: 16 mm²</text>  
<text x="156" y="62">40 N</text>  
<text x="426" y="62">40 N</text>  
<text x="120" y="248">10 N per box = 10 MPa</text>  
<text x="390" y="248">2.5 N per box = 2.5 MPa</text>  
</g>  
<g stroke="currentColor" stroke-width="3" fill="currentColor">  
<line x1="120" y1="35" x2="120" y2="80" /><polygon points="112,78 128,78 120,93" />  
<line x1="390" y1="35" x2="390" y2="80" /><polygon points="382,78 398,78 390,93" />  
</g>  
<g stroke="currentColor" stroke-width="1" fill="`#e8833a`" fill-opacity="0.65">  
<rect x="90" y="100" width="30" height="30" /><rect x="120" y="100" width="30" height="30" />  
<rect x="90" y="130" width="30" height="30" /><rect x="120" y="130" width="30" height="30" />  
</g>  
<g stroke="currentColor" stroke-width="1" fill="`#3a8fe8`" fill-opacity="0.35">  
<rect x="330" y="100" width="30" height="30" /><rect x="360" y="100" width="30" height="30" /><rect x="390" y="100" width="30" height="30" /><rect x="420" y="100" width="30" height="30" />  
<rect x="330" y="130" width="30" height="30" /><rect x="360" y="130" width="30" height="30" /><rect x="390" y="130" width="30" height="30" /><rect x="420" y="130" width="30" height="30" />  
<rect x="330" y="160" width="30" height="30" /><rect x="360" y="160" width="30" height="30" /><rect x="390" y="160" width="30" height="30" /><rect x="420" y="160" width="30" height="30" />  
<rect x="330" y="190" width="30" height="30" /><rect x="360" y="190" width="30" height="30" /><rect x="390" y="190" width="30" height="30" /><rect x="420" y="190" width="30" height="30" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="11" text-anchor="middle">  
<text x="105" y="119">10 N</text><text x="135" y="119">10 N</text><text x="105" y="149">10 N</text><text x="135" y="149">10 N</text>  
<text x="345" y="119">2.5 N</text><text x="375" y="119">2.5 N</text><text x="405" y="119">2.5 N</text><text x="435" y="119">2.5 N</text>  
<text x="345" y="149">2.5 N</text><text x="375" y="149">2.5 N</text><text x="405" y="149">2.5 N</text><text x="435" y="149">2.5 N</text>  
<text x="345" y="179">2.5 N</text><text x="375" y="179">2.5 N</text><text x="405" y="179">2.5 N</text><text x="435" y="179">2.5 N</text>  
<text x="345" y="209">2.5 N</text><text x="375" y="209">2.5 N</text><text x="405" y="209">2.5 N</text><text x="435" y="209">2.5 N</text>  
</g>  
</svg>

#### Back to the floor

These are round, illustrative sizes.

| Support | Force it carries | Touching area | Load per area |
| --- | --- | --- | --- |
| Narrow heel, 60 kg person | 600 N | 100 mm² | **6 MPa** |
| Flat shoe heel, same person | 600 N | 3,000 mm² | **0.2 MPa** |
| One elephant foot (a quarter of 4,000 kg) | 10,000 N | 100,000 mm² | **0.1 MPa** |

A **dent** is a hollow that stays after the load is removed. It forms when the load per area is more than the floor material can take. For example, a floor that could take 4 MPa (a made-up value) would dent under the narrow heel and not under the other two.

#### The pattern to keep

```mermaid
flowchart TD
    M["Mass resting on the support (kg)"] -->|"times about 10 N per kg"| F["Force (N)"]
    D["Width and depth of the loaded face (mm)"] -->|"multiply"| A["Area (mm²)"]
    F --> S["Force ÷ area = load per area (MPa)"]
    A --> S
    S --> C["Compare the two supports"]
    C --> W["Higher MPa means worked harder"]
```

**Worked harder** means that each square millimetre is carrying more newtons.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: which post is worked harder?

Post A is a square 20 mm × 20 mm and carries 2,000 N. Post B is a rectangle 50 mm × 40 mm and carries 6,000 N. Each load presses straight down and is spread evenly.

| Step | Post A | Post B | Why this step |
| --- | --- | --- | --- |
| 1. Force | 2,000 N | 6,000 N | This is the total push each post must carry. |
| 2. Area | 20 × 20 = 400 mm² | 50 × 40 = 2,000 mm² | The push is shared across the whole cut face, so we need its full size. |
| 3. Divide | 2,000 ÷ 400 = **5 MPa** | 6,000 ÷ 2,000 = **3 MPa** | This gives the share carried by each 1 mm². |
| 4. Compare | **Worked harder** | Worked less hard | Both are now measured on the same basis: one square millimetre. |

Post B carries three times the force, yet Post A is worked harder.

#### Faded practice

> [!question] Complete the missing steps  
> Post C is 30 mm × 30 mm and carries 4,500 N. Post D is 2.5 cm × 1.2 cm and carries 1,500 N.
>
> - Area of C = 30 × 30 = 900 mm²
> - Load per area of C = ______ MPa
> - Area of D in mm² = ______ (1 cm = 10 mm, so convert each side first)
> - Load per area of D = ______ MPa
> - Worked harder: ______

> [!check]- Answer & Why
>
> - **C:** 4,500 ÷ 900 = **5 MPa**.
> - **D's area:** 25 mm × 12 mm = **300 mm²**. Converting first matters because MPa means newtons per square *millimetre*.
> - **D:** 1,500 ÷ 300 = **5 MPa**.
> - **Neither is worked harder.** C carries a much bigger force, but it also has enough extra area that each square millimetre receives the same 5 N.

#### Misconception repair: "A bigger force always means harsher loading"

This is **false**, because force tells you the total push and leaves out how widely it is shared. The elephant foot carries 10,000 N at 0.1 MPa, while the narrow heel carries only 600 N at 6 MPa.

The idea does hold in one case: **if two supports have the same area**, the one with the bigger force has the higher load per area. When areas differ, calculate both.

A smaller area does not settle the question by itself either. A very small support carrying a tiny force can have a low MPa. You need both numbers.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A coworker says: "Storage rack X is heavier than rack Y, so X's feet are harder on the floor."
>
> Explain in two or three sentences why this does not follow, and name what you would measure.

> [!check]- Answer & Why  
> The floor under each foot responds to the newtons on each square millimetre, so total weight is only half of the information. Heavier rack X could have feet broad enough to give a lower MPa than rack Y.
>
> Find the **force on each foot** and the **touching area of each foot**, then divide. Do not assume the feet share the rack's weight equally if it is loaded more on one side.

> [!question] 2. Apply it to a crane  
> A mobile crane steadies itself on extending legs, each ending in a metal foot. One foot pushes down with 90,000 N. The foot is 300 mm × 200 mm. A rigid mat (a "pad") measuring 600 mm × 500 mm can be placed under it.
>
> For this exercise only, the ground can take 0.5 MPa. Assume the force spreads evenly over whichever face touches the ground.
>
> a) Find the MPa on the ground without the pad and with it.  
> b) What is the smallest touching area that stays within 0.5 MPa?  
> c) Which is worked harder: the ground under the pad, or a floor under the 600 N narrow heel?

> [!check]- Answer & Why  
> **a)** Without the pad: area = 300 × 200 = 60,000 mm², so 90,000 ÷ 60,000 = **1.5 MPa**, which is over the limit. With the pad: area = 600 × 500 = 300,000 mm², so 90,000 ÷ 300,000 = **0.3 MPa**, which is within it. The pad leaves the force unchanged and shares it over more ground.
>
> **b)** Start with $\text{limit} = \text{force} / \text{area}$ and rearrange: $\text{area} = 90{,}000 / 0.5 = 180{,}000 \text{ mm}^2$.
>
> **c)** The floor under the **heel**, at 6 MPa against 0.3 MPa. The crane foot's force is 150 times larger, but its pad area is 3,000 times larger.
>
> **Limit of this answer:** a pad that bends would push mostly near its middle, so its full area could not be counted. Real ground limits have to come from an assessment of the site.

### Retention Anchors

**Core primitives**

- **Force (N):** a push or a pull. A mass of 1 kg weighs about 10 N on Earth.
- **Cross-sectional area (mm²):** the size of the face cut across the direction of the push.
- **Load per area (MPa):** force ÷ area, where 1 MPa = 1 N/mm². Engineers often call this **stress**.

**Causal links**

- The same force on a smaller area puts more newtons on each square millimetre.
- A higher MPa means the support, or the surface under it, is worked harder.
- Damage depends on that MPa **and** on what the material can take.

**Boundary conditions**

- Force ÷ area gives an **average**. Tilted, bent or uneven contact can make some spots carry much more.
- Use the area that actually touches or carries the load, which can be smaller than the object's outline.
- The same MPa can be harmless to one material and damaging to another.
