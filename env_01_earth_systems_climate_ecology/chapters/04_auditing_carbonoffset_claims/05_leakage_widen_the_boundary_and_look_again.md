## Leakage: Widen the Boundary and Look Again

### Advance Organizer

In *Two Worlds, One Forest*, you tested **additionality**: a project counts only what differs from the **counterfactual** world, meaning the world without the project. This unit adds two questions that a forest can pass that test and still fail.

| Audit question | What can go wrong | Where you learn it |
| --- | --- | --- |
| Would this have happened anyway? | Not additional | Previous unit |
| Did the damage just move? | Leakage | **This unit** |
| Who else is counting these tonnes? | Double counting | **This unit** |

**Map refresher:** a map scale converts lengths, and areas grow with the square of length. Also, 1 km² = 100 hectares (ha).

A **carbon credit** is a certificate standing for 1 tonne of CO₂ (t CO₂) avoided or removed. A buyer may use it to **offset**, or cancel out on paper, 1 tonne of their own emissions. All places and figures below are invented for teaching.

> [!question] Entry Prediction  
> A project protects a forest where farmers would otherwise have cleared 100 ha this year. Satellite images confirm that every tree inside is still standing. Each cleared hectare would have released 550 t CO₂.
>
> By how much did total emissions fall?  
> **A.** 55,000 t CO₂ **B.** More than 55,000 t CO₂ **C.** These facts are not enough to tell
>
> Choose one and write down your reason.

> [!check]- Answer & Why  
> **C.** The images show what happened *inside* the project. "Total emissions" also includes what happened outside it. If the farmers simply cleared somewhere else because of the project, part or all of the 55,000 t was still released.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

Kestrel Forest is now protected. The **project boundary** runs around the block, and the **protected forest** inside is intact. Just past the line, **new clearings outside** have appeared along an **access road**. Some of the farmers who used to clear inside now work there.

<!-- tapestry-visual:start id=ch04.it05.v1 -->
![Aerial view of an intact forest block inside a dashed boundary, with fresh clearings just outside the line along a dirt road.](Attachments/ch04_it05_v1.webp)
*Intact inside the line, newly cleared outside it: judge the project only after looking at both.*
<!-- tapestry-visual:end id=ch04.it05.v1 -->

**One caution about the picture:** it shows *where* clearing is, not *why* it is there. To blame the project, you still need to compare with the world without it.

#### Step 2: Draw two boundaries

The **project accounting boundary** is the stated limit of what gets counted for a project: which land, which emission sources, and which years. People choose it. Carbon dioxide mixes into the same atmosphere from either side of the line.

On a 1:50,000 map, 1 cm stands for 500 m. The protected block is an 8 cm square, so it is 4 km × 4 km = 1,600 ha. Now add a belt 2 cm (1 km) wide all around. The outer square is 6 km × 6 km = 3,600 ha, so the belt alone covers 3,600 − 1,600 = **2,000 ha**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 420" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Project boundary and wider boundary (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="420" fill="`#ffffff`" />  
<text x="30" y="24" font-size="15" font-weight="bold" fill="`#111111`">Two boundaries, one atmosphere (svg_diagram)</text>  
<rect x="30" y="40" width="360" height="360" fill="`#f6ecd4`" stroke="`#6d4c00`" stroke-width="2" stroke-dasharray="9 6" />  
<rect x="90" y="100" width="240" height="240" fill="`#d5ecd5`" stroke="`#1b5e20`" stroke-width="3" />  
<g font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="210" y="65">Belt (2,000 ha), cleared per year:</text>  
<text x="210" y="86" font-weight="bold">20 ha → 80 ha</text>  
<text x="210" y="180" font-weight="bold">Project block</text>  
<text x="210" y="202">1,600 ha</text>  
<text x="210" y="236">Cleared per year:</text>  
<text x="210" y="258" font-weight="bold">100 ha → 0 ha</text>  
</g>  
<line x1="285" y1="295" x2="358" y2="368" stroke="`#b3261e`" stroke-width="4" marker-end="url(#moved)" />  
<g font-size="13" fill="`#111111`">  
<text x="410" y="90">Numbers read:</text>  
<text x="410" y="110">without project → with project</text>  
<text x="410" y="160">Solid line: project boundary</text>  
<text x="410" y="190">Dashed line: wider boundary</text>  
<text x="410" y="240" fill="`#b3261e`">Red arrow: some clearing</text>  
<text x="410" y="260" fill="`#b3261e`">moves out of the block</text>  
</g>  
</svg>

#### Step 3: Worked example

Assume each cleared hectare loses 150 t of carbon, all of it to the air as CO₂ that year. (This is a simplification: real releases can be spread over many years.)

**1. Convert carbon to CO₂**, because credits are counted in CO₂.

$$
150 \times \tfrac{44}{12} = 550 \text{ t CO}_2 \text{ per ha}
$$

**2. Lay out both worlds**, because an effect is a difference between them.

| Cleared per year | Without project | With project | Change (with − without) |
| --- | --- | --- | --- |
| Inside block | 100 ha | 0 ha | −100 ha |
| Outside belt | 20 ha | 80 ha | +60 ha |
| **Wider boundary** | **120 ha** | **80 ha** | **−40 ha** |

**3. Compute the inside-only figure**, which is what the project advertises.

$$
100 \times 550 = 55{,}000 \text{ t CO}_2
$$

**4. Compute what moved.** Count only the *extra* 60 ha, because 20 ha would have been cleared outside anyway.

$$
60 \times 550 = 33{,}000 \text{ t CO}_2
$$

**5. Recompute the net effect.**

$$
55{,}000 - 33{,}000 = 22{,}000 \text{ t CO}_2
$$

**Check:** the wider-boundary row gives 40 × 550 = 22,000 t. The two routes agree.

#### Step 4: The abstract rule

**Activity-shifting leakage** is the rise in emissions outside the project boundary that happens because the project pushed an activity, here farm clearing, to move there.

$$
\text{Leakage} = E_{\text{outside, with}} - E_{\text{outside, without}}
$$

$$
\text{Net avoided} = (E_{\text{inside, without}} - E_{\text{inside, with}}) - \text{Leakage}
$$

Here $E$ means emissions. In words: **widen the boundary, compare both worlds again, and keep only the difference that remains.**

#### Step 5: Count the claimants

Suppose an airline buys 55,000 credits, one for every tonne in the inside-only figure. The national government also counts Kestrel's real 22,000 t drop toward its own emissions target.

| Claim | Tonnes claimed |
| --- | --- |
| Airline | 55,000 |
| Government | 22,000 |
| **All claims** | **77,000** |
| **Actual net avoided** | **22,000** |

**Double counting** means the same tonne is counted toward more than one claim. Claims here are 77,000 ÷ 22,000 = 3.5 times the real effect. Adding claimants adds no avoided CO₂.

Two separate errors are stacked here. The airline's figure ignores leakage, and the government counts tonnes that the airline is also claiming.

A country's emissions records simply describe what happened on its territory. The overlap arises when two parties each use the same reduction toward their own goals. Whether a company's voluntary claim alongside a national target should count as double counting is debated.

### First-Principles Mechanism & Misconceptions

#### Why clearing moves

Protection closes off a **place**. It does not necessarily remove the **reason** for clearing. If families still need the crops and other land is within reach, some of the clearing can follow them.

```mermaid
flowchart LR
    P["Block is protected"] --> S["Clearing stops inside"]
    R["Need for farmland remains"] --> M["Farmers clear outside"]
    P --> M
    S --> N["Net effect: inside reduction minus extra outside"]
    M --> N
```

| Leakage tends to be larger when | Leakage tends to be smaller when |
| --- | --- |
| The need for the crop or timber remains | The project meets that need another way |
| People and equipment can move easily | Moving is difficult |
| Unprotected land is accessible | Little other land is usable |

#### Where the simple rule needs care

- **A belt is still a choice.** Farmers may move far beyond 1 km. Finding no leakage in the belt does not show there is none anywhere.
- **Nobody has to move.** If less timber leaves this forest, buyers may get it from loggers elsewhere.
- **The without-project world is never observed.** It must be estimated, often from similar areas with no project. Blaming all 60 extra hectares on Kestrel is an assumption of this example.
- **The outside change can have either sign.** If the project also reduces clearing nearby, that adds to the net effect.

#### Misconception: "The forest survived, so emissions fell by that amount"

> [!question] Predict  
> The inside forest survives completely. Is it possible for the project to have avoided **zero** emissions overall, even though it was additional inside the block?

> [!check]- Answer & Why  
> **Yes.** If all 100 ha of clearing moved to forest with the same carbon per hectare, extra outside emissions would equal the inside reduction: 55,000 − 55,000 = 0.

**Refute:** a surviving forest shows that carbon stayed *in that place*. The atmosphere responds to total emissions from all places.

**Repair:** "The forest survived, so emissions fell by the inside reduction **minus the extra emissions the project caused elsewhere**."

**Also refute "an offset means CO₂ was removed."** Protecting Kestrel is emission **avoidance**, not **carbon removal**. Even the correct 22,000 t pulls no CO₂ out of the air. With the project, the remaining 80 ha of clearing still released 80 × 550 = 44,000 t.

#### Your turn: faded example

A project protects a second forest. Each cleared hectare releases 440 t CO₂.

| Cleared per year | Without project | With project |
| --- | --- | --- |
| Inside | 50 ha | 5 ha |
| Outside | 30 ha | 48 ha |

> [!question] Step 1  
> What is the inside-only reduction in t CO₂?

> [!check]- Answer & Why  
> (50 − 5) × 440 = **19,800 t CO₂**. Use the difference, because 5 ha are still cleared inside.

> [!question] Step 2  
> What is the leakage?

> [!check]- Answer & Why  
> (48 − 30) × 440 = **7,920 t CO₂**. Only the extra 18 ha count. The other 30 ha happen in both worlds.

> [!question] Step 3  
> What is the net effect? One buyer claims all of it, and a second party claims 4,000 t from the same project and year. What is wrong?

> [!check]- Answer & Why  
> Net = 19,800 − 7,920 = **11,880 t CO₂**. Claims total 15,880 t, which is 4,000 t more than exists. Those 4,000 t are double counted.

### Contrasting Cases

In all four cases, each hectare releases 550 t CO₂, and the inside block goes from 100 ha cleared (without) to 0 ha (with).

| Case | Outside: without → with | Claims made | Net avoided | Diagnosis |
| --- | --- | --- | --- | --- |
| **A.** Farmers relocate | 20 → 80 ha | One of 55,000 t | 22,000 t | Leakage |
| **B.** Better yields on existing fields; outside unchanged | 20 → 20 ha | One of 55,000 t | 55,000 t | Neither problem found |
| **C.** Same as B, with two buyers | 20 → 20 ha | Two of 55,000 t | 55,000 t | Double counting |
| **Non-example:** a road that was coming anyway opens the area | 80 → 80 ha | One of 55,000 t | 55,000 t | **Not leakage** |

- **A versus non-example:** both show 80 ha cleared outside, and could look alike from the air. Only A has a *change caused by the project*.
- **A versus C:** leakage shrinks the real effect. Double counting leaves the effect unchanged and inflates the total claimed.
- **B:** the project design may help explain the result, but the outside data are what support it.

### Exit Check (Unassisted Production)

Answer each one in writing before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain how a fully protected forest can coexist with little or no fall in total emissions. Then state how to recompute the net effect.

> [!check]- Answer & Why  
> Protection stops clearing in one place, but the need driving it can remain, so the activity moves outside the project boundary. Redraw the boundary to include where it went, compare with and without the project, and subtract the *extra* outside emissions from the inside reduction. Then check that all claims together do not exceed that net figure.

> [!question] 2. Discrimination  
> Name the problem in each case.  
> **(i)** A fire later burns protected forest.  
> **(ii)** The protected land was too steep for anyone to farm or log.  
> **(iii)** Loggers shift their crews to a neighbouring valley because of the project.  
> **(iv)** Two companies report the same credit.

> [!check]- Answer & Why  
> **(i) Reversal:** stored carbon is later released.  
> **(ii) Not additional:** the forest would have survived anyway.  
> **(iii) Activity-shifting leakage:** the project moved the emitting activity.  
> **(iv) Double counting:** one tonne supports two claims.

> [!question] 3. Novel transfer  
> A project stops 40 ha of mangrove (coastal forest) being turned into fish ponds. Because of this, ponds are instead dug in 30 ha of a neighbouring swamp. The mangrove would lose 300 t of carbon per hectare, and the swamp loses 450 t. Assume it is all released as CO₂. Fewer hectares are converted overall, so did emissions fall?

> [!check]- Answer & Why  
> **No, they rose.**
>
> - Inside reduction: 40 × 300 × 44/12 = 44,000 t CO₂.
> - Leakage: 30 × 450 × 44/12 = 49,500 t CO₂.
> - Net avoided: 44,000 − 49,500 = **−5,500 t CO₂**.
>
> The negative sign means the project added emissions. Hectares alone mislead when carbon per hectare differs.

> [!question] 4. Spiral link  
> In *Audit a Broken Energy Budget*, you chose a boundary and used a closure check to catch a flux counted twice. What is the matching check for carbon claims, and where does the match break down?

> [!check]- Answer & Why  
> Add up all claims on the same tonnes and compare them with the net difference between the two worlds inside a boundary wide enough to catch displaced activity. **Claims must not exceed that difference.**
>
> The match is partial. An energy budget must balance, including any change in storage. Claims may add to *less* than the net effect, since some avoided tonnes can go unclaimed. Claims that stay under the limit could also still overlap, so check which tonnes each party is counting.

### Retention Anchors

**Primitives**

- **Project accounting boundary:** the chosen limit on which land, sources, and years are counted.
- **Activity-shifting leakage:** extra outside emissions caused by activity the project displaced.
- **Double counting:** the same tonne used in more than one claim.

**Causal edges**

- Place protected + need remains + land available → clearing can move.
- Clearing moves → outside emissions rise → net effect shrinks, and can turn negative.
- More claims on the same tonnes → more claimed, with no more CO₂ avoided.

**Refuted**

- ✗ "The forest survived, so emissions fell by that amount." → Subtract leakage.
- ✗ "All clearing outside is leakage." → Only the change caused by the project counts.
- ✗ "An offset means CO₂ was removed." → Avoided emissions remove nothing.

**One line to keep:** redraw the line, rerun both worlds, then count each tonne once.
