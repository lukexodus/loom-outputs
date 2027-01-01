## The Point of No Return: Yield, Strength and Ductility

### Advance Organizer

A steel tie rod (a bar that holds things together by being pulled) is overloaded once. Nothing snaps. The load comes off, and the rod is now 24 mm longer than the drawing says. Is it fine, damaged, or about to break?

**Refresher from "Pulling a Bar":** stress $\sigma$ is force ÷ cross-sectional area, strain $\varepsilon$ is stretch ÷ original length, and on the first straight part of the pull curve $\sigma = E\varepsilon$, where $E$ is the stiffness (elastic modulus).

That unit covered how much a bar gives. This one covers what happens when you keep pulling.

| Question about a part | Property | Status |
| --- | --- | --- |
| How much does it give under load? | Stiffness | Known |
| When does it stop returning fully? | **Yield strength** | New |
| What is the most it can carry in a pull? | **Tensile strength** | New |
| How much permanent stretch can it take before breaking? | **Ductility** | New |

### Entry Prediction

> [!question] Commit before reading on  
> A steel bar starts at 500 mm. It begins to stay stretched above 250 MPa, and the most it can take is 400 MPa. You pull it to 330 MPa, where it measures 525 mm, then release it. What is its length?
>
> - A. Exactly 500 mm
> - B. Exactly 525 mm
> - C. Between 500 mm and 525 mm
> - D. There is nothing to release, because it has broken

> [!check]- Answer & Why  
> **C.** It springs back a little (to about 524.2 mm) but keeps most of the stretch.
>
> - **A** assumes every stretch is reversible. That holds only below the yield point.
> - **B** forgets that the bar is still partly acting like a spring while loaded.
> - **D** confuses "started to deform permanently" with "broke". The bar is below its 400 MPa maximum.

### Intuition to Formalism (Concreteness Fading)

#### Start with a paperclip

Flex one arm of a paperclip slightly and let go: it returns. Bend it far and let go: it eases back a little but stays bent. It has not broken. So there are at least two different events, **staying deformed** and **coming apart**.

A pull-test machine measures this properly. It grips a bar, stretches it slowly, and records force and stretch. Dividing by the original area and original length gives the stress–strain curve.

#### The picture

The curve below is for **Steel S**, an illustrative structural steel with a simplified shape. The strain axis is deliberately not to scale, so the tiny first region is visible.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 420" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Pull-test curve with yield, tensile strength, break and an unloading path (svg_diagram)</title>  
<text x="320" y="20" text-anchor="middle" font-size="14" fill="currentColor">Pull-test curve, Steel S (svg_diagram)</text>  
<line x1="70" y1="340" x2="610" y2="340" stroke="currentColor" />  
<line x1="70" y1="340" x2="70" y2="40" stroke="currentColor" />  
<text x="62" y="74" text-anchor="end" fill="currentColor">400</text>  
<text x="62" y="175" text-anchor="end" fill="currentColor">250</text>  
<text x="62" y="344" text-anchor="end" fill="currentColor">0</text>  
<line x1="70" y1="70" x2="440" y2="70" stroke="currentColor" stroke-opacity="0.25" stroke-dasharray="3 4" />  
<line x1="70" y1="171" x2="130" y2="171" stroke="currentColor" stroke-opacity="0.25" stroke-dasharray="3 4" />  
<line x1="130" y1="171" x2="130" y2="392" stroke="currentColor" stroke-opacity="0.35" stroke-dasharray="4 4" />  
<line x1="440" y1="70" x2="440" y2="392" stroke="currentColor" stroke-opacity="0.35" stroke-dasharray="4 4" />  
<line x1="570" y1="137" x2="570" y2="392" stroke="currentColor" stroke-opacity="0.35" stroke-dasharray="4 4" />  
<path d="M70,340 L130,171 L190,171 C250,105 340,70 440,70 C495,70 540,100 570,137" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<line x1="252" y1="120" x2="174" y2="340" stroke="`#f59e0b`" stroke-width="2.5" stroke-dasharray="7 5" />  
<circle cx="130" cy="171" r="5" fill="`#3b82f6`" />  
<circle cx="252" cy="120" r="5" fill="`#f59e0b`" />  
<circle cx="440" cy="70" r="5" fill="`#3b82f6`" />  
<path d="M563,130 L577,144 M577,130 L563,144" stroke="`#ef4444`" stroke-width="3" />  
<text x="137" y="191" fill="currentColor">Y: yield 250</text>  
<text x="263" y="137" fill="currentColor">P: release here</text>  
<text x="440" y="56" text-anchor="middle" fill="currentColor">U: tensile strength 400</text>  
<text x="578" y="122" text-anchor="middle" fill="currentColor">F: breaks</text>  
<text x="212" y="270" fill="currentColor">release path, parallel</text>  
<text x="212" y="285" fill="currentColor">to the first straight line</text>  
<text x="180" y="332" fill="currentColor">bar ends here</text>  
<text x="100" y="368" text-anchor="middle" fill="currentColor">springs</text>  
<text x="100" y="384" text-anchor="middle" fill="currentColor">back</text>  
<text x="285" y="376" text-anchor="middle" fill="currentColor">stays longer, thins evenly</text>  
<text x="505" y="376" text-anchor="middle" fill="currentColor">neck grows</text>  
<text x="340" y="412" text-anchor="middle" fill="currentColor">strain (not to scale)</text>  
<text transform="translate(20,235) rotate(-90)" text-anchor="middle" fill="currentColor">stress (MPa)</text>  
</svg>

| Point on Steel S | Strain while loaded | Stress (MPa) |
| --- | --- | --- |
| Y | 0.125% | 250 |
| End of the flat step | about 1.5% | 250 |
| P | 5% | 330 |
| Further along | 10% | 370 |
| U | 20% | 400 |
| F | 30% | 300 |

Use $E = 200{,}000$ MPa for Steel S.

#### Name the three ideas

- **Yield strength** ($\sigma_y$): the stress at which the material starts to keep some of its stretch. Below it, behavior is **elastic** (it springs back). Above it, some stretch is **permanent**.
- **Tensile strength:** the highest stress on the curve, calculated with the *original* area. Here the bar starts to **neck**: one short section thins much faster than the rest.
- **Ductility:** how much permanent stretch the material takes before it breaks. It is usually given as percent elongation:

$$
\text{elongation} = \frac{L_{\text{after break}} - L_0}{L_0}\times 100\%
$$

$L_0$ is the original length of the marked section being measured. The broken pieces are fitted back together to measure the final length.

Yield and tensile strength are **stresses**. Ductility is a **stretch**.

#### Worked example: one bar, four moments

A Steel S bar has $L_0 = 500$ mm and cross-sectional area $100\ \text{mm}^2$.

**1. Pull to 0.1% strain, then release.**

- 0.1% is below the yield strain of 0.125%, so we are on the straight line.
- $\sigma = 200{,}000 \times 0.001 = 200$ MPa. The force is $200 \times 100 = 20{,}000$ N.
- It stretched 0.5 mm and returns to **500 mm**, because it never passed yield.

**2. Pull to 5% strain (point P), then release.**

- Under load it is $500 \times 1.05 = 525$ mm, at 330 MPa (force 33 kN).
- On release it gives back only the spring part, $\sigma/E = 330/200{,}000 = 0.00165$.
- We subtract that from the total: $0.05 - 0.00165 = 0.04835$ is permanent.
- Permanent stretch is $0.04835 \times 500 \approx 24.2$ mm, so the length is **524.2 mm**.

**3. Find the largest force the bar can take.**

- We use the peak stress, not the yield stress: $400 \times 100 = 40{,}000$ N $= 40$ kN.
- Yielding began much earlier, at $250 \times 100 = 25$ kN.

**4. Pull until it breaks.**

- The fitted pieces measure 649 mm.
- Elongation is $(649 - 500)/500 = 29.8\%$. This is the ductility figure, about 30%.

#### Your turn (faded example)

> [!question] Fill in the steps  
> A second Steel S bar has $L_0 = 300$ mm and area $80\ \text{mm}^2$. It is pulled to 10% strain and released. Write down:
>
> 1. Which region of the curve it reached.
> 2. The force at that moment.
> 3. Its length under load.
> 4. Its length after release.

> [!check]- Answer & Why
>
> 1. **Past yield, before the peak.** 10% is above 0.125% and below 20%, so it stays longer and has not necked.
> 2. $370 \times 80 = 29{,}600$ N $= 29.6$ kN, because force = stress × area.
> 3. $300 \times 1.10 = 330$ mm.
> 4. Spring part: $370/200{,}000 = 0.00185$. Permanent strain: $0.10 - 0.00185 = 0.09815$. Length: $300 \times 1.09815 \approx$ **329.4 mm**.
>
> If you got exactly 330 mm, you skipped the spring-back. If you got 300 mm, you treated a yielded bar as elastic.

#### The general rule

Take the **largest** strain the bar has ever had in this pull.

```mermaid
flowchart TD
    A["Largest stretch the bar has had"] --> B{"Reached the break point F?"}
    B -->|Yes| C["Broken"]
    B -->|No| D{"Past the tensile peak U?"}
    D -->|Yes| E["Necked: longer, mostly at one spot"]
    D -->|No| G{"Past the yield point Y?"}
    G -->|Yes| H["Stays longer, thinner all along"]
    G -->|No| I["Springs back"]
```

For any unbroken bar released from stress $\sigma$ at strain $\varepsilon$:

$$
\varepsilon_{\text{permanent}} = \varepsilon - \frac{\sigma}{E}
$$

### First-Principles Mechanism & Misconceptions

#### Why it springs back, and why it stops doing so

Picture atomic bonds as tiny springs. With a small stretch, every bond lengthens slightly and every atom keeps the same neighbors. Release the load and the springs pull everything home.

Past yield, some atoms move far enough to **take up new neighbors**. Old bonds let go and new ones form. The new arrangement is just as settled as the old one, so nothing pulls the atoms back.

Meanwhile, the bonds are still stretched by the load you are applying. Releasing it lets those relax. That is why the release path has the same slope $E$ as the first line: **you recover the spring stretch and keep the rearrangement.**

#### Why a neck appears

A metal bar keeps almost the same volume as it stretches permanently, so longer means thinner. Two effects then compete:

- The metal needs **more stress** to keep stretching (the curve climbs; why it climbs comes later in the course).
- The bar has **less area** to carry the force.

Before the peak, the first effect wins. A spot that gets slightly thin holds out while the rest catches up, so thinning stays even. After the peak it loses, and further stretch piles into the thinnest spot.

The curve falls after U because we divide by the **original** area. The force is dropping, but the stress on the shrunken area inside the neck is still rising.

#### Misconception 1: "It yields when it breaks"

> [!question] Predict  
> A Steel S bar is loaded to 260 MPa, just over its yield strength. Does it snap?

> [!check]- Answer & Why  
> **No.** Yield (250 MPa) and tensile strength (400 MPa) are different stresses. At 260 MPa the bar has begun to keep some stretch, but it can still carry more.
>
> **Repair:** yield answers "will it keep its shape?" Tensile strength answers "will it survive the pull?" Designs that must keep their shape are limited by yield, with a margin below it.

#### Misconception 2: "Take the load off and it's as good as before"

> [!question] Predict  
> A bolt clamping a lid was pulled past yield. You loosen it. Is it the same bolt you installed?

> [!check]- Answer & Why  
> **No.** It is permanently longer and slightly thinner. The paperclip that stays bent shows the same thing.
>
> **Repair:** releasing a load removes only the spring stretch, $\sigma/E$. The rest stays. A part that was meant to stay elastic and did not should be taken out of service and the overload reported.

#### Where the rule has limits

- **No clear yield corner.** Many metals, including aluminum, bend gradually away from the straight line. Engineers draw a line parallel to the first one, starting at 0.2% strain. Where it crosses the curve is the **0.2% offset yield strength**, the stress that leaves 0.2% permanent stretch.
- **Hanging weights.** The testing machine controls stretch, so it can follow the curve down after U. A hanging weight keeps the same force. Once it reaches tensile strength, the neck cannot hold it and the bar runs on to break.
- **Test conditions.** These numbers come from one slow pull on a smooth bar at room temperature. Repeated loading, cold, or a cut in the part can change the outcome.
- **Elongation depends on measured length.** Stretch concentrates in the neck, so compare elongation values only when they use the same kind of test length.

### Contrasting Cases

All values are illustrative. Real values depend on the exact material, and glass varies especially widely.

| Item | $E$ (MPa) | Yield (MPa) | Tensile (MPa) | Elongation | What you see |
| --- | --- | --- | --- | --- | --- |
| Steel S | 200,000 | 250 | 400 | 30% | Long permanent stretch, then neck |
| Aluminum bar | 70,000 | 275 | 310 | 12% | Some permanent stretch, then break |
| Glass rod | 70,000 | none | 50 | about 0% | Straight line, then snap |

A material with very low ductility, like glass, is often called **brittle**.

> [!question] Which is "strongest"?  
> Hang a load that produces 260 MPa on each. Then, on fresh samples, try 350 MPa. What happens?

> [!check]- Answer & Why
>
| Item | 260 MPa | 350 MPa |
| --- | --- | --- |
| Steel S | Stays slightly longer | Stays much longer |
| Aluminum | Springs back | Breaks |
| Glass | Breaks | Breaks |
>
> Aluminum has the higher **yield** strength, so it keeps its shape at 260 MPa. Steel S has the higher **tensile** strength, so it survives 350 MPa. "Stronger" is incomplete until you say which strength. Steel is also far stiffer, which is a third, separate property.

**Non-example: a rubber band.** It stretches to several times its length and then returns. A large stretch is not the same as ductility, which here means stretch that **stays**.

**Fabrication case: pressing a metal sheet into shape.** The press must exceed yield, or the sheet returns flat. It must stay within what the material can stretch, or the sheet tears. The part also springs back by about $\sigma/E$. At the same stress, aluminum springs back nearly three times as much as steel, so the tooling has to bend it further past the target.

**Safety case.** A ductile part often gives warning: it sags, stops fitting, or looks necked before it separates. A low-ductility part gives little or none. The warning helps only if someone notices it and removes the load, and ductile metals can still fail suddenly under other conditions.

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> From memory, sketch a pull curve and mark yield strength, tensile strength and break. Then explain why a yielded bar springs back only partly.

> [!check]- Answer & Why  
> Your sketch should show a straight rise, a yield point, a climb to a highest point, a fall, and an end. Tensile strength is the **highest** point, not the end.
>
> Under load there are two kinds of stretch: bonds that are lengthened, and atoms that have moved to new neighbors. Releasing the load relaxes the first. Nothing pulls the second back.

> [!question] 2. Discrimination
>
| Material | Yield (MPa) | Tensile (MPa) | Elongation |
| --- | --- | --- | --- |
| M | 500 | 550 | 8% |
| N | 250 | 600 | 40% |
>
> (a) Which keeps its shape at 400 MPa? (b) Which can take the higher pull before breaking? (c) Which allows more permanent stretch before breaking?

> [!check]- Answer & Why
>
> - **(a) M.** 400 is below its yield of 500, but above N's 250.
> - **(b) N.** Its tensile strength is 600.
> - **(c) N.** Its elongation is 40%.
>
> Neither is "better". A spring or precision part needs M's high yield. A part that must be formed deeply, or visibly deform before separating, favors N's ductility.

> [!question] 3. Novel transfer  
> A rod is 1,500 mm long with area $200\ \text{mm}^2$, $E = 200{,}000$ MPa, yield strength 350 MPa and tensile strength 500 MPa. An 80 kN load is hung on it once, stretching it to 3% strain, then removed. A colleague says, "It held, so put it back." Calculate the final length and give your judgment.

> [!check]- Answer & Why
>
> - Stress: $80{,}000 / 200 = 400$ MPa. This is above yield and below tensile strength.
> - Permanent strain: $0.03 - 400/200{,}000 = 0.028$.
> - Permanent stretch: $0.028 \times 1{,}500 = 42$ mm, so the length is **1,542 mm**.
>
> **Judgment: do not put it back.** It did not break, but it is 42 mm longer and thinner than designed. Whatever it connects may now sit in the wrong place. Take it out of service and find out why an 80 kN load reached it. Its yield load was only $350 \times 200 = 70$ kN.

> [!question] 4. Spiral link  
> In "Broken Below the Limit" you met a split tanker, a jetliner and a paperclip. Why does knowing a material's yield and tensile strength not guarantee that such failures cannot happen? Use the paperclip to make your point.

> [!check]- Answer & Why  
> Both strengths come from **one slow pull on a smooth test bar** under set conditions. Real structures can differ.
>
> Bend a paperclip once past yield and it stays in one piece. Bend it back and forth and it breaks, even though no single bend broke it. A one-pull curve does not describe repeated loading.
>
> The tanker and jetliner are warnings of the same kind: a structure can break below its intended limit when its real situation is not the one the limit was measured or calculated for.

### Retention Anchors

**Primitives**

- Yield strength: the stress where permanent stretch begins.
- Tensile strength: the peak stress on the original area, where necking begins.
- Ductility: permanent stretch available before breaking.

**Causal edges**

- Below yield → same atomic neighbors → springs back.
- Past yield → new neighbors → stays longer.
- Release → recover $\sigma/E$ → keep the rest.
- Past the peak → thinning outruns the rising resistance → neck → break.

**Refuted**

- "Yielding is breaking": they happen at different points.
- "Unloading restores the shape": not after yield.
- "A big stretch means ductile": only stretch that stays counts.
- "Stronger is one property": say yield or tensile, and keep stiffness separate.
