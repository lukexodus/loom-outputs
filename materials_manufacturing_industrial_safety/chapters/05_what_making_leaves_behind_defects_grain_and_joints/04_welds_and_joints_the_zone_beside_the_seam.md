## Welds and Joints: The Zone Beside the Seam

### Advance Organizer

This chapter asks what each making process leaves inside a part. Casting can leave pores, forging leaves grain flow, and machining leaves a surface history. This unit covers what **joining** leaves behind, and answers one practical question: *in a joined structure, where should you look for trouble first?*

Four ideas you already have will do most of the work:

- **Tuning a metal:** alloying, working and heat treatment set a metal's strength and toughness, so reheating can change them again.
- **Cold steel and welded hulls:** a crack in a welded ship could run from plate to plate without meeting a break.
- **Stress plus environment:** tension combined with a corrosive liquid or with hydrogen can crack a susceptible metal.
- **Squeezed or cut:** a part's surface condition and history affect where cracks begin.

> [!question] Entry Prediction  
> Take two identical bars of high-strength, heat-treated aluminium. Cut one in half and weld it back together **with no flaws at all**. Now pull both bars. Where does the welded bar first stretch permanently?
>
> (a) In the weld itself (b) In the plate just beside the weld (c) Far from the weld, at the same load as the uncut bar
>
> Commit to an answer and a reason.

> [!check]- Answer & Why  
> Usually **(b)**, and at a much lower load than the uncut bar. The metal beside the weld never melted, but it got hot enough to undo part of the strengthening heat treatment. A flawless weld still changes its neighbourhood.

### Intuition to Formalism

#### A small weld on a large platform

In March 1980 the *Alexander L. Kielland*, a floating accommodation platform in the North Sea, capsized. Of the 212 people aboard, 123 died.

The investigation traced the start to a small weld holding a fitting for an underwater listening device onto one of the steel braces. The fitting was minor, but the brace it sat on was vital. Cracks were already present around that weld when the platform was built. Waves loaded the brace again and again, a crack grew by fatigue, and the brace broke. The neighbouring braces were then overloaded, a supporting column tore away, and the platform overturned.

The lesson: **a weld changes the member it is attached to, even when the attached item carries almost no load.**

#### What a fusion weld is

A **fusion weld** joins two pieces by melting their edges, usually with added **filler** metal, and letting the shared pool freeze into one solid. The original metal is called the **parent metal**.

The band of parent metal that did **not** melt, but got hot enough for its internal structure to change, is the **heat-affected zone (HAZ)**.

<!-- tapestry-visual:start id=ch05.it04.v1 -->
![Cross-section of two plates joined by a V-shaped weld. A heat-affected band lies on both sides of the weld metal, unchanged parent plate lies beyond, and a small crack starts at the weld toe.](Attachments/ch05_it04_v1.webp)
*One joint, three zones: melted, heated but not melted, and unchanged. The crack starts at the toe.*
<!-- tapestry-visual:end id=ch05.it04.v1 -->

In the picture, the **weld toe** is the line where the weld's surface meets the plate surface. Read the joint from the middle outward:

| Zone | What happened to it | What it can leave behind |
| --- | --- | --- |
| Weld metal | Melted and refroze, like a tiny casting | Pores, shrinkage flaws, unfused gaps |
| Heat-affected zone | Heated strongly, not melted | Softening, hardening or coarse grains |
| Parent plate | Too cool to change structure | Original properties |

**The invariant rule:** judge a welded joint zone by zone and property by property. One strength number for the plate does not describe the joint.

### First-Principles Mechanism & Misconceptions

#### What the heat did depends on the metal

| Parent metal | Change beside the weld | Why | Likely trouble |
| --- | --- | --- | --- |
| Work-hardened or heat-treated aluminium | Softer and weaker | Heat undoes the earlier strengthening | Yields beside the seam |
| Steel with more carbon or alloying | Hard and brittle | The cold plate drains heat fast, so the hot band is quenched and not tempered | Cracking, especially with hydrogen |
| Low-carbon (mild) steel | Coarser grains near the weld, often a modest change | Grains grow while very hot | Some loss of toughness, worse in the cold |

Notice the steel case. The hardened band can be **stronger** than the parent plate and yet much **less tough**. Strength and toughness are different properties.

Hydrogen makes it worse. Moisture or grease can break down in the welding heat and put hydrogen into the metal. Combined with a hard zone and tension, it can cause cracks that appear hours or days **after** the weld looked finished. Warming the plate beforehand (**preheat**) slows cooling and gives hydrogen time to escape. Keeping consumables dry limits how much gets in.

#### Why the toe is the usual starting point

Three things meet at the weld toe.

1. **Shape.** The surface turns sharply, so force flow crowds there.
2. **Small flaws.** The toe can hold tiny cracks, trapped residue or **undercut**, a narrow groove melted into the plate.
3. **Residual tension.** The weld metal shrinks as it freezes and cools, but the cold plate around it holds it back. The joint is left stretched, with locked-in tension that can approach the yield strength.

```mermaid
flowchart LR
    H[Welding heat] --> Z[Changed structure in HAZ]
    H --> S[Shrinkage held back by cold plate]
    S --> R[Locked-in tension]
    G[Toe shape and tiny flaws] --> P[High local stress]
    R --> P
    C[Repeated service load] --> K[Crack grows]
    P --> K
    Z --> K
```

**Illustrative numbers.** A drawing shows 80 MPa of repeated load in a steel plate. Suppose the toe's stress concentration factor is 2 and the locked-in tension there is 150 MPa. The load alone peaks at $2 \times 80 = 160$ MPa at the toe, so the spot swings between

$$
150 \text{ MPa and } 150 + 160 = 310 \text{ MPa}
$$

The simple "80 MPa" calculation badly understates what that spot experiences.

#### Refuting the tempting idea

> [!question] Predict  
> A supplier says: "Our filler metal is stronger than your plate, so the welded joint is as tough as the plate everywhere." What is wrong with this?

> [!check]- Answer & Why  
> **Refute:** filler strength describes only the weld metal. It says nothing about the HAZ, the toe shape, hidden flaws or locked-in tension. It also offers strength as if it were toughness.
>
> **Repair:** ask what each zone can do for yielding, sudden fracture and fatigue. For welded details, fatigue life is governed mainly by joint shape and flaws. Buying a stronger steel often adds little to it.

**Boundary conditions.** A weld is not always the weak link. A sound weld in mild steel under a steady load can match the plate, so a pull test may break away from the joint. Heat treatment after welding can relieve locked-in tension and, in some alloys, recover much of the lost properties. Smoothing the toe reduces crowding. Each of these has to be chosen and carried out for the particular joint.

#### The mechanical alternative: bolts and rivets

A **bolt** clamps parts with a threaded fastener. A **rivet** is a pin passed through both parts, with its tail then formed into a second head. Neither melts the parent metal, so there is no HAZ and no welding tension. A crack reaching the edge of one plate has to start afresh in the next.

The price is holes. They remove area and crowd the force flow. Overlapping parts add weight and can trap water, which invites corrosion. Unlike metals can form a galvanic couple. Bolts can loosen if their tightening force (**preload**) is lost, and very strong bolts can suffer hydrogen embrittlement.

#### Worked example: three ways to carry a pull

A flat aluminium bar is 50 mm wide and 10 mm thick. Representative design yield values are 250 MPa for the parent metal and 125 MPa for its HAZ. Compare the load at which each option starts to yield.

**Step 1. Uncut bar.** Find the area, because load is stress times area: $50 \times 10 = 500$ mm².

$$
500 \times 250 = 125{,}000 \text{ N} = 125 \text{ kN}
$$

**Step 2. Welded bar.** The weakest zone across the full width limits the joint, so use the HAZ value:

$$
500 \times 125 = 62.5 \text{ kN}
$$

**Step 3. Bolted splice with one 12 mm hole across the width.** The material is unchanged, but the hole removes $12 \times 10 = 120$ mm²:

$$
(500 - 120) \times 250 = 95 \text{ kN}
$$

**Judgment.** For first yield of the bar, the bolted splice does better here. This calculation does not check the bolts or cover plates, and it says nothing about fatigue, where the hole also matters.

> [!question] Faded example  
> Using 8 mm plate of the same alloy, you must carry 90 kN without yielding. What width is needed (1) for the welded joint and (2) for the bolted splice with one 12 mm hole? Ignore any safety margin.

> [!check]- Answer & Why  
> (1) Area $= 90{,}000 / 125 = 720$ mm², so width $= 720/8 = 90$ mm. The HAZ sets the allowable stress.
>
> (2) Net area $= 90{,}000 / 250 = 360$ mm², so net width is 45 mm. Add the hole back: $45 + 12 = 57$ mm. The hole costs area, but the metal keeps its parent strength.

### Contrasting Cases

| Case | What changed | Weak spot | Sensible response |
| --- | --- | --- | --- |
| Welded heat-treated aluminium frame | HAZ softened | Beside the seam | Thicker section there, move the joint to a low-stress place, or heat-treat again |
| Repair weld on a higher-carbon steel shaft, no preheat | HAZ hardened | Cracks beside or under the weld, possibly delayed | Preheat, control hydrogen, temper afterwards |
| Welded steel hull in cold water | Continuous metal path, toughness falls with cold | A flaw at a joint or corner | Tough steel and weld, smooth details, crack-stopping features |
| **Non-example:** bolted splice | No melting, so no HAZ | Bolt holes, bolts, contact surfaces | Check net area, preload and corrosion |

The non-example is not automatically safer. It has a **different** list of weak spots.

### Exit Check

Answer without looking back.

> [!question] 1. Mechanism recall  
> Name three reasons a fatigue crack often starts at a weld toe.

> [!check]- Answer & Why  
> The shape change crowds the force flow, small flaws such as undercut give a crack a head start, and locked-in tension keeps the spot highly stressed. Repeated loading then grows the crack from there.

> [!question] 2. Discrimination  
> Joint A fails by yielding in a soft band beside an aluminium weld. Joint B cracks two days after welding, in a hard band beside a steel weld, with no service load. What differs?

> [!check]- Answer & Why  
> Both are HAZ problems, but in opposite directions. A lost strength because heat undid its strengthening. B became hard and brittle through fast cooling, and the delay points to hydrogen acting with locked-in tension. Confirming B would need examination of the fracture surface and the welding records.

> [!question] 3. Novel transfer  
> A team plans to weld a small cable clip onto the tension side of a crane girder, reasoning that "the clip carries nothing." The crane lifts many times a day. Judge the plan and propose an alternative.

> [!check]- Answer & Why  
> Reject it as proposed. The risk comes from what welding does to the **girder**: a HAZ, a new toe and locked-in tension on a repeatedly loaded tension surface, as on the *Kielland*. Prefer a clamp-on clip that needs no weld or hole, or move the attachment to a low-stress location approved by the responsible engineer. A drilled hole would also crowd stress.

> [!question] 4. Spiral link: stress plus environment  
> A welded carbon-steel tank holding hot caustic solution cracks beside its seams, although the stress from filling it is modest. Why there, and what might help?

> [!check]- Answer & Why  
> Stress corrosion cracking needs a susceptible metal, a specific environment and tension. Welding leaves locked-in tension beside the seams, so the total tension can be high even when the filling stress is low. Stress-relieving heat treatment after welding reduces it. Lower temperature or a more resistant material are other options.

### Retention Anchors

**Primitives**

- Fusion weld: parts joined by melting and refreezing.
- HAZ: unmelted parent metal whose structure changed.
- Toe: where the weld surface meets the plate.

**Causal edges**

- Heat → softening, hardening or grain growth, depending on the metal.
- Held-back shrinkage → locked-in tension.
- Toe shape + flaws + tension + repeated load → fatigue crack.
- No melting → no HAZ, but holes and contact surfaces bring their own risks.

**Refuted**

- "A weld is as tough as the parent metal everywhere." Check each zone.
- "Stronger means tougher." A hardened HAZ can be both strong and brittle.

**Next:** how to find these flaws before they find you.
