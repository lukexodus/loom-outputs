## Reading the Break: Ductile Tear or Brittle Snap?

### Advance Organizer

**Where you are.** Chapter 2 is about parts that fail without warning. In Chapter 1 you met a split tanker, a jetliner and a paperclip that all broke below the limit. This unit gives you the first investigating tool: **reading the broken surface**.

**What you bring:**

- **Yield and ductility:** past its yield strength a metal stays deformed, and ductility is how far it can stretch before breaking.
- **Strong is not tough:** toughness is the energy absorbed before breaking, and a very strong material can absorb little.
- **Spoon and mug:** a spoon bends because its atoms can slip past each other a few at a time, while a mug snaps because they essentially cannot.

**The problem you will solve.** You are handed two pieces of a failed part. Did it stretch and tear, or snap? Where did the break begin?

> [!question] Entry Prediction  
> Two round rods of the same size are each pulled until they break. One is soft, low-strength steel. The other is grey cast iron, which stretches very little. Once both are in two pieces, what visible differences do you expect, if any? Write down one difference in **shape** and one in **surface**, with a reason.

> [!check]- Answer & Why  
> **Shape:** the soft steel thins into a waist before separating. The cast iron keeps almost its original diameter.
>
> **Surface:** the steel face is dull and torn-looking, often with a raised rim. The cast iron face is fairly flat and grainy.
>
> **Why:** the steel's atoms slip, so the metal flows before it parts, and that flow stays recorded in the pieces. The cast iron separates with very little flow, so there is little deformation to record. If you predicted "both are just broken", keep that guess in mind, because this unit tests it.

### Concrete-to-Abstract Model

#### Two breaks on the bench

A **signature** is the set of visible marks that identifies how something broke. Compare the two below. The shapes differ (round bar on the left, flat bar on the right) because each pattern shows most clearly on that shape.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![Side-by-side close-ups. A necked round bar with a cup-and-cone break, dull fibrous center and slanted rim, next to a flat bar with a flat glinting break and V-shaped ridges pointing to a starting spot on its left edge.](Attachments/ch02_it01_v1.jpg)
*Left: ductile cup-and-cone break. Right: brittle break with chevrons leading back to the origin.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

**Ductile fracture signature** (left):

- A **necked waist**: the part thinned locally before separating.
- A **dull fibrous center**: a rough, torn-looking middle.
- A **slanted rim**, also called a *shear lip*: an angled edge where the last ring of metal slid apart.
- On a round bar these often form a **cup-and-cone**: one half is hollowed, and the other has the matching raised shape.

**Brittle fracture signature** (right):

- Little or no thinning or bending.
- A **flat face**, roughly square to the direction of pull.
- A grainy texture, often with **glints** from tiny flat patches (*facets*).
- Often **ridges** that fan out from one spot, or stack up as V shapes called **chevrons**.

#### Why the two look different

```mermaid
flowchart TD
    L["Load pulls on the part"] --> Q{"Can atoms slip much<br/>before separating?"}
    Q -->|"Yes"| D1["Metal flows: stretches and necks"]
    D1 --> D2["Tiny holes open inside,<br/>grow and join up"]
    D2 --> D3["Ductile signature:<br/>shape change, dull fibrous face,<br/>slanted rim"]
    Q -->|"Little or none"| B1["Bonds snap with little flow"]
    B1 --> B2["Crack runs quickly<br/>through or between grains"]
    B2 --> B3["Brittle signature:<br/>no neck, flat grainy face,<br/>often ridges or chevrons"]
```

The dull look comes from all those torn hole walls, which scatter light in every direction. The glints come from flat facets, each acting like a tiny mirror.

The energy differs too. Stretching and tearing metal takes a lot of work, so a ductile break absorbs much energy and usually shows visible deformation first. A brittle break absorbs little and can arrive **without warning**.

#### Finding where it started

The **fracture origin** is the spot where the crack first formed. The crack spreads outward from there, so the marks it leaves work like arrows you read backwards.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" width="100%" role="img" aria-label="Chevron marks pointing back to the fracture origin (svg_diagram)">  
<title>Chevron marks pointing back to the fracture origin (svg_diagram)</title>  
<rect x="40" y="60" width="560" height="120" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="47" cy="120" r="7" fill="currentColor" />  
<g fill="none" stroke="currentColor" stroke-width="3">  
<polyline points="170,70 110,120 170,170" />  
<polyline points="270,70 210,120 270,170" />  
<polyline points="370,70 310,120 370,170" />  
<polyline points="470,70 410,120 470,170" />  
<polyline points="560,70 500,120 560,170" />  
</g>  
<line x1="47" y1="112" x2="47" y2="38" stroke="currentColor" stroke-width="1" />  
<text x="56" y="38" font-size="16" fill="currentColor">Origin</text>  
<text x="240" y="38" font-size="16" fill="currentColor">V tips point back toward the origin</text>  
<line x1="180" y1="210" x2="440" y2="210" stroke="currentColor" stroke-width="2" />  
<polygon points="440,203 456,210 440,217" fill="currentColor" />  
<text x="250" y="238" font-size="16" fill="currentColor">Crack travelled this way</text>  
</svg>

*Flat bar's broken face, viewed head-on (svg_diagram). The crack ran left to right, and each V points left, back to where it began.*

**The invariant:** flow leaves a record in the **shape**, and the travelling crack leaves a record on the **face**. Read them in this order:

| Step | Ask | Ductile answer | Brittle answer |
| --- | --- | --- | --- |
| 1. Shape | Did it thin, stretch or bend near the break? | Clearly yes | Barely or not at all |
| 2. Face | What are the texture and angle? | Dull, fibrous, slanted rim | Flat, grainy, often glinting |
| 3. Trace | Where do ridges or V tips lead? | Often the torn center of a pulled bar | Back along ridges or V tips to one spot |

### Worked → Faded Practice + Misconception Repair

The cases below are invented for practice.

#### Worked example: a snapped hanger strap

**Report:** A flat steel strap, 40 mm wide and 10 mm thick, is found in two pieces. At the break it measures 39.8 mm by 9.95 mm. The face is flat and bright, with V-shaped ridges whose tips point toward the left edge.

**Step 1: check the shape.** Compare the cross-sectional areas.

$$
\text{before} = 40 \times 10 = 400 \text{ mm}^2,\qquad \text{after} = 39.8 \times 9.95 \approx 396 \text{ mm}^2
$$

$$
\text{shrinkage} = \frac{400-396}{400} = 1\%
$$

*Why first:* shape change is the most dependable clue, and you can measure it. A 1% change means almost no flow.

**Step 2: read the face.** It is flat and bright.  
*Why:* this agrees with step 1. Two independent clues are stronger than one.

**Step 3: trace the origin.** The V tips point left, so follow them to the left edge. The crack started there and ran rightward.  
*Why:* chevron tips point back against the direction of travel.

**Verdict:** brittle fracture, origin at the left edge. Examine that spot next for damage or a flaw.

**What you cannot yet say:** how large the load was, or why the crack formed. The face shows *how* the part broke, which is only part of the cause.

#### Faded step 1: a broken pin

> [!question] Your turn  
> A round pin was 20 mm in diameter. At the break it is 13 mm. One face is cup-shaped, with a dull fibrous middle and a slanted rim.
>
> Step 1 is set up for you: area depends on diameter squared, so the fraction of area remaining is $(13/20)^2$.
>
> Finish the shrinkage calculation, give the verdict, and say where the crack most likely began.

> [!check]- Answer & Why  
> $(13/20)^2 = 0.4225$, so the area shrank by about **58%**.
>
> **Verdict: ductile.** A large neck, a fibrous center and a slanted rim all agree.
>
> **Origin: most likely the center.** In a pulled round bar, the tiny holes usually join there first. The crack spreads outward, and the slanted rim breaks last. Notice that ductile breaks have origins too.

#### Faded step 2: a split plate

> [!question] Your turn  
> A plate's thickness is unchanged at the break, and the face is flat and grainy. On the **left** part of the face, the V tips point **right**. On the **right** part, they point **left**. Give the verdict, the origin and the crack's direction of travel.

> [!check]- Answer & Why  
> **Brittle.** The origin lies **between the two sets of chevrons**, where their tips aim. The crack ran **both ways outward** from there.
>
> **Why:** every V points back to the start. An origin does not have to be at an edge, so follow the marks instead of assuming.

#### Misconception repair: "Once it's in two pieces, all breaks look alike"

Separation is only the final event. The route there differs, and the pieces keep the evidence. A soft steel rod that necked will not regain its original outline when the halves are lined up. A broken mug's pieces match so closely that you can glue it back into shape.

In a real investigation, compare outlines by eye or in photographs. **Do not press or rub the faces together**, because that destroys the fine marks you need.

A related trap is **"a stronger part must have torn, not snapped."** A hardened steel file is very strong, yet it can snap with a flat bright face. A softer, weaker steel rod may stretch a great deal first. Strength tells you the stress a material can reach, while the signature reflects how much it deformed on the way to breaking.

#### Where the rules bend

- **Shine is the weakest clue.** Grey cast iron breaks brittly but looks fairly dull grey. Rust or rubbing after the break can also hide glints.
- **Breaks can be mixed.** A mostly flat face with thin slanted rims is mainly brittle with a little ductile tearing. Report both.
- **Twisting is different.** A ductile part broken by twisting can have a flat, swirled face, while a brittle one tends to break along a spiral. The rules above are for pulling and bending.
- **"Neither" is allowed.** Some faces carry patterns not covered here, and a paperclip worked back and forth is one to be cautious about. Do not force a verdict.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In two or three sentences, explain why a ductile break usually gives visible warning and a brittle break may not. Link atomic slip, shape change and energy.

> [!check]- Answer & Why  
> In a ductile material, atoms can slip, so the part stretches or bends noticeably before it separates. That flow absorbs a lot of energy and is visible to anyone watching. In a brittle break there is little slip, so little deformation or energy absorption comes before the crack runs.
>
> A strong answer connects all three links: **slip → shape change → energy absorbed**. Saying only "brittle materials are weak" misses the point, since they can be very strong.

> [!question] Judge a new report  
> A compressed-air tank bursts. The wall was 8 mm thick and measures 7.9 mm at the broken edges. The edges are flat and grainy, with very thin slanted rims. Chevrons on two separate fragments point toward the same drain fitting. A manager writes: "It is in pieces, so it was obviously over-pressurised. The steel was high-strength, so it cannot have been brittle."
>
> Give your verdict and the origin, then correct the manager.

> [!check]- Answer & Why  
> **Verdict:** mainly **brittle**. The wall thinned by only $0.1/8 = 1.25\%$, and the face is flat. The thin rims show a small amount of ductile tearing.
>
> **Origin:** at or near the **drain fitting**, where the marks from both fragments lead. That is the first place to examine.
>
> **Correction 1:** separation alone does not show over-pressure. A brittle crack can occur below the design load, so pressure records and an examination of the origin are needed. Over-pressure is still possible, but it is not yet established.
>
> **Correction 2:** high strength does not rule out brittleness. Strength and toughness are different properties, and the fracture evidence outweighs the assumption.
>
> **Why it matters:** if the team blames pressure and stops there, a flaw at the fitting could be missed in other tanks.

### Retention Anchors

**Core primitives**

- **Ductile signature:** deformation or neck, dull fibrous face, slanted rim (cup-and-cone on a pulled round bar).
- **Brittle signature:** little deformation, flat grainy face, often glints, ridges or chevrons.
- **Fracture origin:** the starting spot, found by following ridges and V tips backwards.

**Causal edges**

- Atoms slip → metal flows → shape changes and much energy is absorbed → ductile signature.
- Little slip → bonds separate with little flow → little energy is absorbed → brittle signature.
- Crack spreads from one place → marks on the face point back to it.

**Boundary conditions**

- Read **shape first, face second, marks third**.
- The face shows *how* it broke, not by itself the load or root cause.
- Shine can mislead, breaks can be mixed, and twisting follows different patterns.

**Next:** you can now find where a crack began. The next unit asks why that spot is so often a corner or a hole.
