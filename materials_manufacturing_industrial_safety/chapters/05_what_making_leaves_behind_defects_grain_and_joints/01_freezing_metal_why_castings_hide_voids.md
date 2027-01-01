## Freezing Metal: Why Castings Hide Voids

### Advance Organizer

In *One Bracket, Three Routes* you chose how to make a part by comparing cost. This chapter asks what each route **leaves behind inside** the part, starting with casting: pouring liquid metal into a shaped cavity (the **mold**) and letting it freeze.

Consider this invented but realistic failure. A cast aluminum lever arm on a pump looks smooth and measures correctly. In service it carries a repeated load well below its design load. Months later it breaks through a thick block at one end.

On the broken face you find:

- a ragged, spongy-looking cavity buried in the thick block,
- stepwise crack-growth marks spreading outward from that cavity,
- a final region that snapped all at once.

You already know the last two signs: fatigue growth, then sudden fracture. This unit explains the first one.

**Words for this unit**

| Term | Plain meaning |
| --- | --- |
| **Section** | The local thickness of a part |
| **Boss** or **pad** | A locally thick block of metal, often there to hold a pin or shaft |
| **Void** | An empty space where metal should be |
| **Porosity** | Voids inside metal, often a cluster of small ones |
| **To feed** | To supply more liquid metal to a region while it freezes |

> [!question] Entry Prediction  
> A flat arm 10 mm thick ends in a pad 30 mm thick. Molten aluminum enters at the thin end and fills the mold completely. If a void forms, where is it most likely?  
> (a) In the thin arm (b) On the pad's outer skin (c) Deep in the pad (d) Nowhere, because the mold was full
>
> Commit to one answer and one reason.

> [!check]- Answer & Why  
> **(c), deep in the pad.** A full mold is full of *liquid*, and the metal needs less room once it is solid. The pad freezes last, after the thin arm has frozen and blocked the supply of extra liquid. Option (d) is the tempting one: "full when poured" is not the same as "full when frozen."

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Freezing metal takes up less room

In a liquid, atoms jostle in a loose arrangement. On freezing, most metals lock into crystals that pack the same atoms more closely. Same mass, smaller volume. This loss is **solidification shrinkage**. Water is the familiar opposite: it expands when it freezes.

| Metal | Approximate volume change on freezing |
| --- | --- |
| Aluminum | 6.6% shrinkage |
| Carbon steel | 2.5 to 3% shrinkage |
| Gray cast iron | From slight expansion to about 2.5% shrinkage |

These are handbook-style values reproduced from R. A. Flinn. Gray iron is unusual because carbon separates out as graphite, which takes up extra room. [scribd](https://www.scribd.com/doc/35730735/Cast-Defect)

#### Step 2: The outside freezes first

The mold pulls heat out through the surface, so a solid skin forms while the middle is still liquid. As the middle freezes, it needs more metal. If liquid can flow in from elsewhere, the shortfall is made up. If every route has frozen shut, a gap is left behind.

A region that stays liquid longer than its surroundings is a **hot spot**. Voids collect there: this is **porosity at hot spots**.

#### Step 3: Picture the two layouts

**Figure (svg_diagram): the same casting, without and with a riser** (schematic, not to scale)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 400" width="100%" role="img" aria-label="Without a riser the void forms in the thick pad. With a riser on the pad the void forms in the riser.">  
<title>Where the shrinkage void goes (svg_diagram)</title>  
<g font-family="sans-serif" font-size="14" fill="currentColor">  
<text x="20" y="22" font-weight="bold">A. Fed only from the thin end</text>  
<g fill="`#7f93a8`" fill-opacity="0.35" stroke="currentColor" stroke-width="1.5">  
<rect x="40" y="50" width="26" height="40" />  
<rect x="40" y="90" width="320" height="30" />  
<rect x="360" y="60" width="130" height="90" />  
</g>  
<path d="M405 100 L418 90 L428 98 L442 88 L449 103 L465 99 L452 112 L458 121 L437 115 L424 124 L421 110 Z" fill="`#d9534f`" stroke="currentColor" />  
<text x="80" y="142">thin arm freezes first, path closes</text>  
<text x="505" y="90">thick pad freezes last</text>  
<line x1="465" y1="108" x2="502" y2="118" stroke="currentColor" />  
<text x="505" y="123">void stays in part</text>  
<text x="20" y="190" font-weight="bold">B. Riser added on the pad</text>  
<g fill="`#7f93a8`" fill-opacity="0.35" stroke="currentColor" stroke-width="1.5">  
<rect x="368" y="200" width="114" height="80" />  
<rect x="392" y="280" width="66" height="12" />  
<rect x="360" y="292" width="130" height="90" />  
<rect x="40" y="322" width="320" height="30" />  
</g>  
<path d="M395 201 L455 201 L433 222 L425 245 L417 222 Z" fill="`#d9534f`" stroke="currentColor" />  
<line x1="425" y1="252" x2="425" y2="325" stroke="currentColor" stroke-width="2" />  
<path d="M418 318 L425 332 L432 318 Z" fill="currentColor" />  
<text x="505" y="222">void forms in riser</text>  
<text x="505" y="250">riser freezes last</text>  
<text x="505" y="342">pad stays fed</text>  
<text x="80" y="376">riser is cut off afterwards</text>  
</g>  
</svg>

A **riser** is an extra reservoir of liquid metal attached to the casting. It does not stop shrinkage. It moves the void into metal you will cut off and throw back into the melting pot.

#### Step 4: Put a number on "freezes last"

A lump stays molten longer when it holds a lot of heat (volume, $V$) and has little surface to lose it through (cooling area, $A$). The standard rule of thumb, **Chvorinov's rule**, is:

$$
t = B\left(\frac{V}{A}\right)^2
$$

Here $t$ is freezing time and $B$ is a constant set by the metal and mold. The ratio of volume to surface area is called the modulus. The exponent is usually taken as 2, though values from 1.5 to 2.0 are quoted. [journals.pan.pl](https://journals.pan.pl//Content/102021/PDF/afe-2017-0064.pdf)[scribd](https://www.scribd.com/doc/238775320/Prediction-of-Solidifiction)

For a wide plate of thickness $T$ cooled from both faces, $V/A \approx T/2$. This is square-law scaling: **double the thickness and freezing takes about four times as long**.

> **The invariant rule:** A shrinkage void forms where liquid remains after its supply path has frozen. For a sound part, freezing must advance **toward the feed**, and the feed must freeze last.

#### Worked example: sizing the problem and the fix

The arm is 10 mm thick. The pad is a 60 × 60 × 30 mm aluminum block.

**1. Find each modulus**, because this ranks the freezing order.

- Arm, treated as a wide plate: $10/2 = 5$ mm.
- Pad volume: $60 \times 60 \times 30 = 108{,}000$ mm³.
- Pad surface: $2(60 \times 60) + 4(60 \times 30) = 14{,}400$ mm².
- Pad modulus: $108{,}000 / 14{,}400 = 7.5$ mm.

**2. Compare times**, because the gap is what strands the pad. $(7.5/5)^2 = 2.25$. The pad needs more than twice as long as the arm.

**3. Estimate the shortfall**, because it shows whether this matters. $6.6\% \times 108 \text{ cm}^3 \approx 7.1$ cm³. That equals a cube about 1.9 cm on a side. Treat it as a rough upper figure for an unfed pad: some may appear as a surface dent, and the rest may spread as many small pores.

**4. Size a riser**, because it must freeze *after* the pad. For a cylinder with height equal to diameter $D$, $V/A = D/6$. So $D/6 > 7.5$ gives $D > 45$ mm. Choose $D = 60$ mm for margin: its modulus is 10 mm.

**5. Count the price.** This riser holds about 170 cm³, more than the 108 cm³ pad it protects. It lowers material utilization and adds a cutting operation.

This estimate is simplified. It counts every face as cooling, even where pieces join. The neck between riser and pad must also stay open long enough to pass liquid.

#### Faded example: your turn

> [!question] A bigger pad  
> The pad is now 80 × 80 × 40 mm on the same 10 mm arm.
>
> 1. What is its modulus?
> 2. How many times longer than the arm does it take to freeze?
> 3. What is the estimated shortfall?
> 4. Can you reuse the 60 mm riser?

> [!check]- Answer & Why
>
> 1. $V = 256{,}000$ mm³ and $A = 25{,}600$ mm², so $V/A = 10$ mm.
> 2. $(10/5)^2 = 4$ times.
> 3. $6.6\% \times 256 \approx 16.9$ cm³.
> 4. **No.** The 60 mm riser also has a modulus of 10 mm, so it freezes at about the same time as the pad, with no margin. It could stop feeding while the pad is still liquid. A 75 mm riser (modulus 12.5 mm) restores the order.
>
> The key idea: a riser is judged **relative to what it feeds**, not by looking big.

### First-Principles Mechanism & Misconceptions

#### Why a hidden void can start a fatigue crack

A pore does harm in three ways:

1. **Less metal carries the load.** Smaller cross-sectional area means higher average stress.
2. **Force crowds around it.** Even a smooth spherical cavity deep in a large body raises peak stress to about twice the average. Shrinkage cavities are usually ragged, because liquid runs out between tree-like crystals as they grow. Their sharp corners act as notches.
3. **Cyclic loading exploits that peak.** A crack starts early at the pore, then grows step by step. The part's S–N curve (stress level versus cycles survived) sits lower.

A study of one cast aluminum alloy found that large pores at or near the surface started the cracks in all its fatigue specimens, with life related to the size of the starting pore. [link.springer.com](https://link.springer.com/article/10.1007/s11661-003-0153-6)

Position matters too. In tests on a similar alloy, a surface shrinkage pore was more harmful than an earlier buried pore of the same size. That comparison rests on very few specimens, so take the direction, not an exact factor. This creates a trap: **machining can cut into a buried pore and bring it to the surface.** [arxiv](https://arxiv.org/pdf/1406.1204)

A stronger alloy is not automatically a cure. If its higher strength comes with lower fracture toughness, its critical crack size is smaller, so a crack from the same pore reaches sudden failure sooner.

#### The whole causal chain

```mermaid
flowchart TD
    A["Thick region: high volume per cooling area"] --> B["It freezes last"]
    C["Thinner metal on the supply path"] --> D["Path freezes shut first"]
    B --> E["Trapped liquid shrinks with no resupply"]
    D --> E
    E --> F["Void under a sound skin"]
    F --> G["Stress concentration"]
    G --> H["Cyclic load starts a crack"]
    H --> I["Stepwise growth, then sudden fracture"]
    J["Riser or thinner pad"] -. breaks the chain .-> E
```

#### Two ways to move the void

- **Change the feed.** Put a riser on the hot spot, or feed the metal in at the thick end.
- **Change the geometry.** Make sections more even, for example by hollowing the pad with a **core** (an insert in the mold that leaves a cavity). Or taper the part so thickness grows steadily toward the riser.

Watch the junctions. Where walls or stiffening ribs meet, they make a locally fat lump, even if every wall is thin.

#### Where the simple rule stops

- A long, even plate can still get porosity along its middle if the far end is too distant from the riser for liquid to get through.
- Some alloys freeze over a wide temperature range and turn mushy throughout. Risers work poorly for them because freezing cannot be steered in one direction, and fine scattered pores result. [wikipedia](https://www.wikipedia.com/wiki/Hot_top)
- Trapped gas also makes pores. A riser is a cure for shortage of metal, not for gas.

#### Misconception: "It looks sound outside, so it is sound inside"

> [!question] Predict, then test the claim  
> An inspector reports: smooth skin, no visible holes, correct dimensions. What has this established about the center of the thick pad?

> [!check]- Answer & Why  
> **Refute:** Almost nothing. The skin freezes first, while there is still plenty of liquid around, so it can look perfect on a part whose center is later starved. The visual check examines the region *least* likely to hold the buried void.
>
> **Repair:** Argue soundness from the inside. Find the hot spots, check that each has an open path to a feed that freezes later, and confirm by cutting open sample castings. A cut sample is evidence about the process, not proof that every later part is identical.

### Contrasting Cases

| Case | What freezes last? | Expected result | Why |
| --- | --- | --- | --- |
| Short, even 10 mm wall, fed at one end | The end near the feed | Low risk of a large void | No isolated thick lump |
| Thin arm with end pad, fed at thin end | The pad | Void in the pad | Supply path closes first |
| Same part, adequate riser on pad | The riser | Void in the riser | Feed outlasts the pad |
| Same part, pad hollowed to about 10 mm walls | No strong hot spot | Much lower risk, no large pad riser needed | Sections are evened out |
| **Non-example:** round, smooth bubbles in thin and thick areas alike | Not the controlling factor | Suggests trapped gas | Pattern does not follow freezing order |
| **Non-example:** gray iron with enough graphite expansion | The thick region | May need little or no feed | Expansion can offset shrinkage |

The last row is conditional. Shape and composition still matter, and some iron plate shapes cast without risers still develop shrinkage cavities. [jstage.jst.go.jp](https://www.jstage.jst.go.jp/article/matertrans/59/10/59_F-M2018833/_html/-char/en)

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a mold that was completely filled can produce a casting with an internal void. Use three linked steps.

> [!check]- Answer & Why  
> (1) The metal needs less volume as a solid than as a liquid. (2) The surface and thin regions freeze first, cutting off the route for extra liquid. (3) The trapped liquid then freezes with too little metal to fill its space, leaving a void. If your answer lacked the **blocked supply path**, it is incomplete: shrinkage that is fed leaves no hole inside the part.

> [!question] 2. Discrimination  
> Casting P has a ragged cluster of cavities where three walls meet. Casting Q has round, smooth bubbles scattered through thin and thick regions. Which would you try to fix with a riser?

> [!check]- Answer & Why  
> **P.** Its location (a fat junction) and ragged shape point to shrinkage that was not fed. Q's shape and spread point to gas, so look at how gas enters or gets trapped. These signs are strong clues, not proof, and one casting can have both.

> [!question] 3. Novel transfer  
> A cast steel valve body has a thick rim, joined to a heavy central hub by a thin wall. There is a large riser on the hub, but voids appear in the rim. A colleague proposes doubling the riser's volume. Will it work?

> [!check]- Answer & Why  
> **Very unlikely.** The thin wall freezes before the rim does, so a larger reservoir on the hub still cannot reach it. A bigger riser adds supply, not a path. Put a separate riser on the rim, or reshape so that thickness increases steadily from rim to riser. Steel shrinks less than aluminum, but less is not zero.

> [!question] 4. Spiral link: notches and fatigue  
> A hole is machined through a cast boss to hold a pin. The part passes a single static proof load (one steady test load), then cracks from inside the hole after months of repeated loading. Give a plausible chain of causes and one piece of evidence that would test it.

> [!check]- Answer & Why  
> **Chain:** The boss was a hot spot and held porosity. Drilling exposed a ragged pore on the hole surface. The hole already crowds force, and the pore adds a sharper notch inside that crowded region. Each load cycle grew a crack until the remaining area failed suddenly.
>
> **Test:** Examine the fracture origin. Crack-growth marks that converge on a cavity with a rough, tree-like inner surface support this. Marks that start at a sharp machined edge, with no cavity, would point elsewhere.
>
> **Why the proof load missed it:** One load below the breaking point does not reproduce crack growth over many cycles. The *Comet* lesson applies: passing a strength test says little about fatigue life.

### Retention Anchors

**Primitives**

- **Solidification shrinkage:** most metals need less room as solids.
- **Hot spot porosity:** the last liquid, cut off from supply, leaves voids.
- **Riser:** a sacrificial reservoir that freezes after what it feeds.
- **Modulus:** $V/A$; a higher value means later freezing.

**Causal edges**

- Thicker section → later freezing (roughly with thickness squared for wide plates).
- Frozen supply path → unfed hot spot → porosity.
- Porosity → stress concentration → earlier fatigue crack.
- Better feed or evener geometry → void moves out or shrinks.

**Refuted**

- "A full mold gives a full casting."
- "A good-looking surface means a sound interior."
- "A bigger riser always fixes it."

**Sources** (web excerpts and abstracts, not full papers)

- [Volume-change table after Flinn](https://www.scribd.com/doc/35730735/Cast-Defect), a secondary reproduction
- [Yi et al., porosity and fatigue scatter in A356 aluminum](https://link.springer.com/article/10.1007/s11661-003-0153-6)
- [Fatigue behavior of A356-T6 aluminum](https://arxiv.org/pdf/1406.1204)
- [Modulus method for riser design](https://journals.pan.pl//Content/102021/PDF/afe-2017-0064.pdf)
- [Shrinkage cavities in heavy-section cast iron](https://www.jstage.jst.go.jp/article/matertrans/59/10/59_F-M2018833/_html/-char/en)
