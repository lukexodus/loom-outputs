## Why Cracks Start at Corners and Holes

### Advance Organizer

You already know how a material behaves in a smooth bar pulled evenly. Real parts have bolt holes, grooves, steps and corners. This unit explains why those features are where cracks so often begin, and how a part can break while its calculated load per area still looks safe.

Three ideas you will reuse:

- **Scaling:** under a square root, you must multiply the input by 4 to double the result.
- **Stress:** force divided by cross-sectional area, in N/mm² (MPa).
- **Yield and ductility:** yield strength is where permanent stretching begins, and a ductile material can stretch a lot after that point before breaking.

> [!question] Entry Prediction  
> Two identical wide plates of a glass-like brittle material are pulled from top and bottom.
>
> - Plate A has a **round hole**, 8 mm wide and 8 mm tall.
> - Plate B has a **narrow oval slot**, 8 mm wide and only 2 mm tall.
>
> Both openings interrupt the same 8 mm of width, and the slot removes only a quarter as much material. Which plate breaks at the lower pull: A, B, or neither (a tie)? Write down your choice and your reason.

> [!check]- Answer & Why  
> **B breaks first.** In an idealized wide plate, the stress at the ends of the slot is about 9 times the average, compared with about 3 times at the sides of the round hole. The slot removes less material but forces a much tighter detour. The rest of this unit shows where those numbers come from.

### Intuition to Formalism

#### Concrete: the notch on a snack packet

A sealed snack packet can be hard to tear along a smooth edge. At the little V-shaped cut, it rips easily. The cut removes almost no material, so missing material cannot explain the difference. The **shape** of the edge does.

#### Representational: follow the force

Picture the pull as a set of evenly spaced lines running through the plate, each carrying an equal share of the force. A line cannot cross empty space, so it must go around any opening. The lines bunch together beside the opening. This bunching is **force-flow crowding**.

Lines close together mean more force through each square millimetre, which means higher stress.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" role="img" aria-label="Force flow around a round hole and a narrow slot (svg_diagram)" style="width:100%;max-width:640px">  
<title>Force flow around a round hole and a narrow slot (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5" opacity="0.7">  
<path d="M40 50V310M280 50V310" />  
<path d="M75 50C75 120 85 140 85 180C85 220 75 240 75 310" />  
<path d="M105 50C105 120 101 135 101 180C101 225 105 240 105 310" />  
<path d="M135 50C135 110 111 135 111 180C111 225 135 250 135 310" />  
<path d="M150 50C150 120 117 130 117 180C117 230 150 240 150 310" />  
<path d="M170 50C170 120 203 130 203 180C203 230 170 240 170 310" />  
<path d="M185 50C185 110 209 135 209 180C209 225 185 250 185 310" />  
<path d="M215 50C215 120 219 135 219 180C219 225 215 240 215 310" />  
<path d="M245 50C245 120 235 140 235 180C235 220 245 240 245 310" />  
<path d="M360 50V310M600 50V310" />  
<path d="M395 50C395 130 405 150 405 180C405 210 395 230 395 310" />  
<path d="M425 50C425 135 424 150 424 180C424 210 425 225 425 310" />  
<path d="M455 50C455 140 434 155 434 180C434 205 455 220 455 310" />  
<path d="M470 50C470 150 437 150 437 180C437 210 470 210 470 310" />  
<path d="M490 50C490 150 523 150 523 180C523 210 490 210 490 310" />  
<path d="M505 50C505 140 526 155 526 180C526 205 505 220 505 310" />  
<path d="M535 50C535 135 536 150 536 180C536 210 535 225 535 310" />  
<path d="M565 50C565 130 555 150 555 180C555 210 565 230 565 310" />  
</g>  
<g fill="none" stroke="currentColor" stroke-width="2.5">  
<circle cx="160" cy="180" r="40" />  
<ellipse cx="480" cy="180" rx="40" ry="10" />  
<path d="M160 45V15M152 25L160 15L168 25M160 315V345M152 335L160 345L168 335" />  
<path d="M480 45V15M472 25L480 15L488 25M480 315V345M472 335L480 345L488 335" />  
</g>  
<g fill="`#d9372b`">  
<circle cx="120" cy="180" r="5" /><circle cx="200" cy="180" r="5" />  
<circle cx="440" cy="180" r="6" /><circle cx="520" cy="180" r="6" />  
</g>  
<g fill="currentColor" font-size="14" text-anchor="middle" font-family="sans-serif">  
<text x="160" y="364">Round hole: peak about 3×</text>  
<text x="480" y="364">Narrow slot: peak about 9×</text>  
</g>  
</svg>

*Red dots mark the peak stress. The lines are a sketch of the pattern, not an exact calculation, and the quoted peaks assume a very wide plate.*

A useful comparison is water flowing around a bridge pier, squeezing past its sides. The match is this: flow lines stand for force paths, and crowded lines stand for high stress. The comparison breaks in that **nothing actually travels** through a loaded plate, and water flow will not give you the correct stress numbers.

#### Abstract: peak divided by average

The **average stress** is the force divided by the area left across the opening. The **peak stress** is the highest local value, found at the edge of the opening. Their ratio is the **stress concentration factor**, $K_t$:

$$
K_t=\frac{\sigma_{peak}}{\sigma_{avg}} \qquad\text{so}\qquad \sigma_{peak}=K_t\times\sigma_{avg}
$$

Here $\sigma$ (sigma) is the symbol for stress. A smooth, uniform bar has $K_t = 1$.

The peak is very local. For a round hole in a very wide plate:

| Distance out from the hole's side edge | Local stress ÷ average |
| --- | --- |
| At the edge | 3.00 |
| Half a hole radius out | 1.52 |
| One radius out | 1.22 |
| Two radii out | 1.07 |

A crack therefore has a very specific address: the small region where the peak sits.

#### Notch sharpness

A **notch** is any groove, slot or cut that interrupts the force paths. Its **tip radius** $\rho$ (rho) is the radius of the circle that fits snugly into its sharpest end. A small radius means a sharp tip.

For an oval opening in a very wide plate, pulled across its long direction:

$$
K_t = 1 + 2\sqrt{\frac{a}{\rho}}
$$

Here $a$ is **half** the opening's length measured across the pull. The ratio $a/\rho$ describes **notch sharpness**: a deeper notch with a tighter tip is more severe.

Keep $a = 4$ mm and change only the tip radius:

| Tip radius $\rho$ | Shape (width × height) | $\sqrt{a/\rho}$ | $K_t$ |
| --- | --- | --- | --- |
| 0.25 mm | 8 × 2 mm slot | 4 | **9** |
| 1 mm | 8 × 4 mm oval | 2 | **5** |
| 4 mm | 8 × 8 mm circle | 1 | **3** |
| 16 mm | 8 × 16 mm tall oval | 0.5 | **2** |

**The rule to keep:** the more abruptly the force must turn, the higher the peak. A larger radius spreads the turn over a longer distance, so the lines crowd less.

For a notch cut into the edge of a part, use its depth as $a$. The formula then gives only a rough estimate.

### First-Principles Mechanism & Misconceptions

#### Why the edge takes the extra load

Think of the atomic bonds as a mesh of tiny springs.

1. In a solid plate, each column of springs carries its own share of the pull.
2. An opening cuts some columns, so their share must pass sideways into neighboring columns.
3. The springs can hand load sideways only by distorting, and the nearest neighbors are distorted most.
4. Those neighbors therefore stretch more than springs far away.
5. More stretch in an elastic (spring-back) material means more stress.

With a gentle, rounded boundary, the handover happens gradually over many springs. With a sharp tip, a few springs at the tip take much of it.

#### Worked Example: a holed plate

A brittle plate is 100 mm wide and 10 mm thick, with a central 20 mm round hole. It breaks locally at 200 MPa and is pulled with 80 kN (80,000 N). Does a crack start?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Remaining area | $(100-20)\times10=800$ mm² | Force can only pass through material. |
| 2. Average stress | $80{,}000/800=100$ MPa | This is the baseline before crowding. |
| 3. Concentration factor | $K_t\approx2.5$ | Design-chart value for a hole one fifth of the width. It is below 3 because the plate is not very wide. |
| 4. Peak stress | $2.5\times100=250$ MPa | Crowding raises the stress at the hole's side edges. |
| 5. Compare | $250>200$ MPa | **A crack starts at the side of the hole.** |

With the pull running top to bottom, the crack starts at the 3 o'clock or 9 o'clock position and heads across the pull. The average of 100 MPa alone would have suggested a comfortable margin.

> [!question] Faded Example: same plate, ductile steel  
> The same holed plate is now made of steel with yield strength 250 MPa and tensile strength 400 MPa. The pull is 120 kN.
>
> 1. Find the average stress.
> 2. Find the calculated peak, using $K_t = 2.5$.
> 3. Does the plate break? Explain what happens at the hole edge.

> [!check]- Answer & Why
>
> 1. $120{,}000/800=150$ MPa.
> 2. $2.5\times150=375$ MPa.
> 3. **It should not break under this single slow pull.** The calculated peak exceeds yield, so the edge yields. Crystal planes slip, the edge stretches permanently, and neighboring material takes more of the load. The real stress there never climbs to the calculated 375 MPa, because that figure assumes purely spring-like behavior. It stays much nearer the yield level. The rest of the section, averaging 150 MPa, can carry the load.

#### Misconception: "A hole only weakens a part by the material it removes"

**Predict.** The brittle plate above has lost 20% of its cross-section to the hole. A solid plate would break at $200 \times 1000 = 200$ kN. By this idea, the holed plate should break at 80% of that, which is 160 kN.

**Refute.** A crack starts when the *peak* reaches 200 MPa. The average is then only $200/2.5 = 80$ MPa, so the force is $80 \times 800 = 64$ kN. In this idealized model the plate loses **68%** of its capacity from removing **20%** of its cross-section.

**Repair.** A hole does two things: it removes area, which raises the average, and it redirects force, which raises the peak above that average.

**Why the wrong idea survives:** in a ductile metal under one slow pull, local yielding spreads the load, so the breaking force can be close to what the remaining area predicts. Do not assume this forgiveness applies to brittle materials or to every kind of loading.

#### Misconception: "Use a stronger steel and the notch problem goes away"

A notch with $K_t = 9$ carries an average stress of 200 MPa, giving a calculated peak of 1800 MPa. Compare two illustrative steels:

| Steel | Strength figure | Behavior at the notch tip |
| --- | --- | --- |
| Ductile | yields at 350 MPa | Tip yields and becomes blunter, so load spreads. It can hold. |
| Very hard, barely yields | breaks at 1500 MPa | No meaningful relief. A crack starts. |

The steel with the much higher number fails first here. Higher strength often comes with less ductility and toughness. A stronger steel can still help if its limit stays safely above the peak and it keeps enough toughness, but strength alone does not tell you that.

#### Where this model stops

- It describes **pulling**. Squeezing and bending need their own analysis.
- $K_t$ assumes spring-like behavior, so after yielding it overstates the real peak.
- $K_t$ depends on **proportions**. Doubling both $a$ and $\rho$ leaves it unchanged.
- For an extremely sharp crack, the formula gives enormous values, yet some cracked parts still hold. Peak stress is not the whole story, and the next unit takes up that puzzle.

### Contrasting Cases

| Case | Average stress | Crowding | What to conclude |
| --- | --- | --- | --- |
| Slot lying **across** the pull | Raised slightly or more, depending on plate width | Severe | Likely starting point |
| Same slot lying **along** the pull | Barely changed | Mild | Force paths hardly need to turn |
| **Sharp** inside corner at a step | Set by the smaller section | Severe | Crack starts in the corner |
| Same step with a **fillet** (rounded inside corner) | Same | Much lower | Same section, lower peak |
| **Non-example:** a bar thinned evenly, with long gentle transitions | Raised | Almost none, $K_t \approx 1$ | Removing material is not the same as concentrating stress |

**A real case.** Some American-built Liberty cargo ships of the Second World War suffered severe hull cracking. Many cracks started at the square corners of the large deck openings. Other factors also mattered, but the corners help explain *where* cracks began. Rounding and reinforcing those corners was one of the fixes.

**Reading a broken part.** When you trace the markings on a fracture surface back to the origin, check what shape was there. A hole edge, tool groove or sharp corner at the origin is strong evidence, though a hidden flaw in the material can also be responsible.

```mermaid
flowchart TD
    A["Part is pulled"] --> B["Find holes, notches, steps and inside corners"]
    B --> C["Judge which forces the tightest turn across the pull"]
    C --> D["Estimate peak = Kt × average"]
    D --> E{"Does peak exceed yield or breaking limit?"}
    E -->|"No"| F["No crack expected there from this pull"]
    E -->|"Yes, material can yield"| G["Local yielding spreads load; check the remaining section"]
    E -->|"Yes, material cannot yield"| H["Crack starts at the peak"]
```

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism  
> In your own words, why is the stress at the side of a hole higher than the average? Why does rounding a corner help?

> [!check]- Answer & Why  
> The force cannot cross the empty space, so it passes into the neighboring material. The handover is concentrated close to the edge, which stretches and is stressed the most. A larger radius lets the force change direction over a longer distance, sharing the turn among more material. Note that "less area" explains only the higher average, not the local peak.

> [!question] 2. Discrimination  
> Rank these from lowest to highest $K_t$, all in very wide plates:
>
> - **P:** a round hole
> - **Q:** a smooth, uniform bar with no features
> - **R:** an 8 × 2 mm oval slot with its long side across the pull
> - **S:** the same slot turned so its long side runs along the pull

> [!check]- Answer & Why  
> **Q (1) < S (1.5) < P (3) < R (9).**  
> For S, the half-width across the pull is now $a = 1$ mm, and the tip radius is that of the flatter side, $\rho = 16$ mm. So $K_t = 1 + 2\sqrt{1/16} = 1.5$. R and S remove identical material, yet their peaks differ sixfold because orientation decides how far the force must detour.

> [!question] 3. Novel transfer: an incident report  
> A steel lifting bracket cracked from a sharp inside corner. The workshop remade it from a harder, higher-strength steel with the same drawing. It cracked again. The inspection record shows every listed dimension passed. The drawing gives no corner radius.
>
> What was misjudged, and what two changes would you make?

> [!check]- Answer & Why  
> **The shape was the unaddressed problem.** The corner still crowded the force, and the harder steel may have lost the ability to yield and relieve the peak.
>
> Two changes:
>
> 1. Specify a **minimum corner radius** (a generous fillet) on the drawing and have inspection measure it.
> 2. Select the steel for adequate strength **and** ductility and toughness, not the highest strength figure.
>
> The completed checklist did not protect anyone, because it never asked about the feature that controlled the failure. Also confirm the actual loads and examine the fracture surface, since a sharp corner is a strong suspect but the report alone does not prove it was the only cause.

> [!question] 4. Spiral link: square roots and stress  
> A slot has $a = 9$ mm and $\rho = 1$ mm, and the average stress is 40 MPa.
>
> 1. Find $K_t$ and the peak stress.
> 2. What tip radius would bring $K_t$ down to 4?

> [!check]- Answer & Why
>
> 1. $K_t = 1 + 2\sqrt{9} = 7$, so the peak is $7 \times 40 = 280$ MPa.
> 2. $4 = 1 + 2\sqrt{9/\rho}$ gives $\sqrt{9/\rho} = 1.5$. Squaring, $9/\rho = 2.25$, so $\rho = 4$ mm.
>
> The radius had to be multiplied by 4 to halve the root term from 3 to 1.5. $K_t$ itself does not halve, because of the "1 +" in front. These are elastic estimates for an oval-like slot in a very wide plate.

### Retention Anchors

**Primitives**

- **Force-flow crowding:** force detours around openings and bunches beside them.
- **Stress concentration factor:** $K_t$ = peak stress ÷ average stress.
- **Notch sharpness:** depth compared with tip radius, $a/\rho$.

**Causal links**

- Abrupt turn in the force path → crowding → high local stress.
- Larger tip radius → gentler turn → lower peak.
- Peak above yield in a ductile material → local yielding → load spreads.
- Peak above the limit with no yielding → a crack starts there.

**Refuted**

- ✗ "A hole costs only the material it removes." It also raises the local peak.
- ✗ "A stronger material is automatically safer at a notch." Losing ductility and toughness can outweigh the extra strength.
- ✗ "All dimensions passed, so the part was safe." A check cannot catch a requirement that was never written.
