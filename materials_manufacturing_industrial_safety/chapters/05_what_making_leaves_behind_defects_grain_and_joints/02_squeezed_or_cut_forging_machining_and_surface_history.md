## Squeezed or Cut: Forging, Machining and Surface History

### Advance Organizer

You already know two things. Alloying, cold working and quench and temper **tune a metal**, usually trading some ductility or toughness for strength. And as with the Comet, **repeated loads** well below yield can start a crack that grows step by step until the part suddenly breaks.

This unit adds a third idea: **the part remembers how it was made.** Two parts can match in shape and alloy, yet one lasts far longer under repeated load. You will judge which one, using three clues:

1. **Grain flow:** which way the metal's internal streaks run.
2. **Surface finish:** what marks the tools left.
3. **Locked-in stress:** whether the surface is already being pulled or squeezed before any load arrives.

The next unit asks a similar "what did making leave behind?" question about printed parts.

> [!question] Entry Prediction  
> Two L-shaped brackets have the same shape, the same steel and the same hardness.
>
> - **A** is cut from a thick rolled plate. Coarse tool marks run across its inside corner.
> - **B** is hammered to shape while hot. Its inside corner is then finished and pressed smooth with a hard roller.
>
> Each is pulled open and released, again and again. Do they last about equally long, does A win, or does B win? Name your reason before opening the answer.

> [!check]- Answer & Why  
> **B is very likely to last much longer.** Its internal streaks bend around the corner, it has no sharp grooves for a crack to start in, and rolling leaves the corner surface squeezed. Shape and alloy set the *starting point*. The making history decides how easily a crack can begin at that corner.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two ways to make a corner

Steel usually arrives as **bar stock** or **plate**: long, simple shapes already squeezed between heavy rollers. Metal also contains **inclusions**, tiny non-metallic specks trapped during metal making. Rolling stretches these specks, and the metal around them, into long streaks.

Those streaks are the **grain flow**. You can see them by slicing a part, polishing the slice and attacking it lightly with acid. They behave a little like the grain in wood.

**Forging** means shaping solid metal by squeezing or hammering it, usually hot, often between shaped steel blocks called **dies**. The metal flows, and its streaks flow with it. In hot forging, fresh crystal grains may form, but the strung-out specks stay stretched along the flow.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" width="100%" role="img">  
<title>(svg_diagram) Grain flow at an inside corner: cut from bar versus forged</title>  
<text x="155" y="22" text-anchor="middle" font-size="15" fill="currentColor">A: cut from rolled stock</text>  
<text x="485" y="22" text-anchor="middle" font-size="15" fill="currentColor">B: forged</text>  
<path d="M30,40 L100,40 L100,170 Q100,190 120,190 L280,190 L280,260 L30,260 Z" fill="none" stroke="currentColor" stroke-width="2.5" />  
<g stroke="currentColor" stroke-width="1" opacity="0.6" fill="none">  
<path d="M30,60 H100 M30,85 H100 M30,110 H100 M30,135 H100 M30,160 H100 M30,183 H103 M30,207 H280 M30,228 H280 M30,247 H280" />  
</g>  
<path d="M360,40 L430,40 L430,170 Q430,190 450,190 L610,190 L610,260 L360,260 Z" fill="none" stroke="currentColor" stroke-width="2.5" />  
<g stroke="currentColor" stroke-width="1" opacity="0.6" fill="none">  
<path d="M375,40 L375,232 Q375,245 388,245 L610,245" />  
<path d="M390,40 L390,215 Q390,230 405,230 L610,230" />  
<path d="M405,40 L405,195 Q405,215 425,215 L610,215" />  
<path d="M418,40 L418,180 Q418,202 445,202 L610,202" />  
</g>  
<circle cx="105" cy="185" r="22" fill="none" stroke="`#d9480f`" stroke-width="2" stroke-dasharray="4 3" />  
<circle cx="435" cy="185" r="22" fill="none" stroke="`#d9480f`" stroke-width="2" stroke-dasharray="4 3" />  
<text x="155" y="285" text-anchor="middle" font-size="13" fill="currentColor">streaks are cut and exit at the surface</text>  
<text x="485" y="285" text-anchor="middle" font-size="13" fill="currentColor">streaks turn with the corner</text>  
<text x="320" y="310" text-anchor="middle" font-size="12" fill="currentColor">(svg_diagram) Circled: the inside corner, where force flow crowds</text>  
</svg>

#### Representational: the three clues side by side

| Clue | Friendly to long life | Hostile to long life |
| --- | --- | --- |
| Grain flow | Runs along the pull, follows the surface | Runs across the pull, or is cut at a stressed corner |
| Surface finish | Smooth, or marks running along the pull | Deep grooves across the pull, rough crust |
| Locked-in surface stress | Squeeze (compression) | Pull (tension) |

**Surface finish** is the small-scale roughness and marking of the skin. Each groove is a tiny notch, so it crowds force at its bottom. A drawing may state roughness as **Ra**: the average height of the bumps and dips from their mid-line, in micrometres (thousandths of a millimetre). Smaller means smoother.

#### Abstract: the invariant rule

> **A fatigue crack starts most readily where the surface is pulled hard, has a notch to start in, and has weak paths lined up across the pull. Making history controls all three.**

```mermaid
flowchart TD
    P["Making process"] --> F["Grain flow direction"]
    P --> S["Surface finish"]
    P --> R["Locked-in stress"]
    F -->|"cut or across the pull"| E["Easier crack start and growth"]
    F -->|"follows the surface"| D["Harder crack start and growth"]
    S -->|"deep grooves across pull"| E
    S -->|"smooth"| D
    R -->|"tension adds to the pull"| E
    R -->|"compression offsets the pull"| D
    E --> L1["Shorter fatigue life"]
    D --> L2["Longer fatigue life"]
```

### First-Principles Mechanism & Misconceptions

#### Why grain direction matters

A stretched inclusion is bonded weakly to the metal around it. Pull **along** its length and the load sees only its small end. Pull **across** it and the load sees its long side, which acts more like a ready-made flat flaw.

So forging helps by putting streaks where they cross the likely crack path instead of lining it. This is the direction-dependent strength (anisotropy) you already know, now placed on purpose. The benefit shrinks in very clean steel, which has fewer specks.

#### Why finish matters, and more so for strong steel

The **endurance limit** of a polished steel test bar is the stress swing it survives practically indefinitely. A real surface keeps only a fraction of it. These rounded design multipliers follow standard machine-design handbook data for steel:

| Surface | Strength 400 MPa | Strength 1400 MPa | Typical condition |
| --- | --- | --- | --- |
| Ground | ≈ 0.90 | ≈ 0.85 | Fine, shallow scratches |
| Machined | ≈ 0.85 | ≈ 0.65 | Visible tool grooves |
| As-forged | ≈ 0.65 | ≈ 0.20 | Rough, scaly crust |

"As-forged" means left exactly as it came from the die. It carries **scale** (a flaky oxide crust), and the furnace may have robbed carbon from the outer skin, leaving it softer.

Stronger steel loses a bigger share because it has less ability to yield and blunt a sharp groove.

#### Worked Example 1: does stronger steel rescue a rough surface?

A part must be left as-forged. Compare 400 MPa and 1400 MPa steel.

**Step 1: estimate the polished endurance limit.** For steels up to about 1400 MPa, a common rule is half the tensile strength.  
*Why:* it gives each steel its best-case starting point.

$$
400 \times 0.5 = 200 \text{ MPa} \qquad 1400 \times 0.5 = 700 \text{ MPa}
$$

**Step 2: apply the surface multiplier.**  
*Why:* cracks start at the real skin, not at a laboratory polish.

$$
200 \times 0.65 = 130 \text{ MPa} \qquad 700 \times 0.20 = 140 \text{ MPa}
$$

**Step 3: compare.** The steel is 3.5 times stronger in a single pull, but only about 8% better in this estimate of fatigue. Had the strong steel been machined, it would reach $700 \times 0.65 = 455$ MPa.  
*Lesson:* here the surface matters far more than the upgrade alone. The stronger steel is also likely to be less tough, so it may tolerate a smaller crack before snapping.

#### Why locked-in stress exists

**Residual stress** is stress that stays inside a part with no outside load on it. It appears when one region is permanently stretched more than its neighbour. The two no longer fit each other naturally, but they are still joined, so they push and pull on each other.

**Shot peening** is the classic example. Small hard balls are blasted at the surface. Each dent tries to spread the skin sideways. The thick metal underneath did not stretch and holds the skin back, so the skin ends up **squeezed**.

<!-- tapestry-visual:start id=ch05.it02.v1 -->
![Cross-section of a plate struck by steel balls, with dimples on top, a thin squeezed surface layer and unchanged metal underneath.](Attachments/ch05_it02_v1.jpg)
*The skin wants to be longer than the core allows, so it stays squeezed.*
<!-- tapestry-visual:end id=ch05.it02.v1 -->

The forces must balance inside the part. A squeezed skin therefore means a mild pull somewhere deeper.

| Depth in a peened part | Locked-in stress |
| --- | --- |
| Skin, typically a few tenths of a millimetre | Strong squeeze |
| Deeper metal | Mild pull that balances it |

Rolling a fillet (a rounded inside corner) with a hard roller does a similar job. Harsh machining or overheated grinding can do the **opposite** and leave the skin in tension.

#### Worked Example 2: adding locked-in stress to load stress

Count pull as positive and squeeze as negative. At the surface:

$$
\sigma_{\text{surface}} = \sigma_{\text{load}} + \sigma_{\text{residual}}
$$

A fillet sees a load stress that cycles from 0 to +400 MPa.

| Part | Residual | Surface at no load | Surface at full load | Swing size |
| --- | --- | --- | --- | --- |
| Harsh ground | +200 | +200 | +600 | 400 |
| Peened | −500 | −500 | −100 | 400 |

**Why it matters:** the size of the swing is identical. Residual stress shifts the whole swing up or down. A crack needs pulling to open. The peened surface is never pulled, while the ground surface is pulled all the time and much harder.

#### Boundary conditions

- Residual squeeze can **fade** if a big overload yields the surface, or if high temperature lets the metal creep.
- It is **skin-deep**. Cutting the skin away, or a flaw or corrosion pit reaching below it, removes the protection.
- Forging is not automatically good. A poorly designed forging can fold its own skin inward, leaving a crack-like seam.

#### Misconception: "Same shape and alloy means same fatigue life"

> [!question] Predict  
> Two springs share shape, alloy and hardness. Both pass the same single-pull strength test. A buyer says they are interchangeable. What could still differ?

> [!check]- Answer & Why  
> **Refute:** a single pull in a ductile metal ends with widespread yielding, which largely evens out small grooves and locked-in stress. Fatigue happens at low stress, where those local features are *not* smoothed away and decide where and when a crack starts.
>
> **Repair:** "Same shape and alloy" fixes the design load path. Fatigue life also needs grain direction, surface finish and residual stress. Ask for the process history, or for fatigue test data on parts made that way.

#### Faded Example

Two identical axles bend once in each direction every turn, so the surface pull runs **along** the axle. The fillet load stress swings from −300 to +300 MPa.

| Clue | Axle M | Axle N |
| --- | --- | --- |
| Grain flow | Cut from bar, streaks exit at the fillet | Forged, streaks follow the fillet |
| Finish | Grooves around the axle | Smooth |
| Residual stress | +100 MPa | −350 MPa |

Step 1 (grain) is done for you: N is favoured. Its streaks are not cut at the stressed corner.

> [!question] Complete steps 2 and 3, then give a verdict  
> Which finish is favoured, and why? What is the highest surface stress in each axle?

> [!check]- Answer & Why  
> **Step 2:** N is favoured. M's grooves run around the axle, which is **across** the lengthwise pull, so each groove crowds force at its bottom.
>
> **Step 3:** M peaks at $300 + 100 = +400$ MPa. N peaks at $300 - 350 = -50$ MPa, so its surface is never pulled.
>
> **Verdict:** N lasts longer, with high confidence, because all three clues agree. If the clues disagreed, you should not invent a ranking. Ask for fatigue test results.

### Contrasting Cases

| Case | What you see | Judgment | What it teaches |
| --- | --- | --- | --- |
| **1.** Crankshaft forged with rolled fillets, versus one cut from bar with turned fillets | Flow follows the bends and the fillet is squeezed, versus flow cut and grooves present | Forged and rolled is favoured | The clues can stack up |
| **2.** High-strength bracket left as-forged, versus the same shape machined all over | Good flow but scaly skin, versus cut flow but cleaner skin | Forged is **not** automatically better. The crust may dominate | Judge the actual surface, not the process name |
| **3.** Peened spring, versus smooth but harshly ground spring | Dimpled and squeezed, versus smooth and pulled | Peened is favoured in typical practice | Smoothest does not always win |
| **Non-example:** a ductile tie bar loaded once, steadily | No repeated load | Check load per area against yield | These fatigue clues are usually minor here |

The non-example has limits. A brittle material, a very cold part or a corrosive setting can make surface notches and locked-in tension dangerous even without cycling.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in your own words why peening leaves the skin squeezed, and why that delays a fatigue crack.

> [!check]- Answer & Why  
> Dents try to stretch the skin sideways. The unstretched metal below holds it back, so the skin is left in compression. An applied pull must first cancel that squeeze before the surface is pulled at all, so cracks start and grow less readily.

> [!question] 2. Discrimination  
> Two axles under repeated bending have the same Ra. One has fine grooves running **around** it. The other has fine scratches running **along** it. Which do you favour, and why does Ra not settle it?

> [!check]- Answer & Why  
> Favour the lengthwise scratches. Bending pulls along the axle, so circular grooves lie across the pull and act as notches. Lengthwise scratches lie along it and crowd force much less. Ra records average height, not direction. If the axle were mainly **twisted**, the pull would run at an angle and this ranking would need to be rethought.

> [!question] 3. Novel transfer: the bent strip  
> A steel strip is bent until its top face is stretched past yield, then released. In service it will be bent repeatedly. Should the service load bend it the same way or the opposite way?

> [!check]- Answer & Why  
> **The same way.** The top was permanently stretched, so it is now "too long" for its neighbours and is left squeezed after release. The bottom is left in tension. Bending the same way in service puts the pull on the squeezed top. Bending the opposite way puts the pull on the bottom, where locked-in tension adds to it.

> [!question] 4. Spiral link: strength and crack stages  
> An as-forged arm breaks in fatigue. The fracture origin is at a scaly patch. A supplier proposes a harder, stronger steel with no other change. Judge the proposal.

> [!check]- Answer & Why  
> It is weak. The origin points to the surface as the place the crack began. Stronger steel is more notch-sensitive, so much of the gain can vanish under the same crust, and toughness will likely fall. A smaller critical crack then means an earlier sudden fracture. Better: remove the scale, smooth that area and put it in compression, for example by peening. Then confirm with fatigue tests.

> [!question] 5. Spiral link: process economics  
> A run needs 400 arms. Machining costs $2,000 setup plus $30 each. Forging costs $20,000 for dies and setup plus $12 each, including finishing. Which is cheaper, and what must you check before choosing it?

> [!check]- Answer & Why  
> Machined: $2000/400 + 30 = \$35$ per part. Forged: $20000/400 + 12 = \$62$ per part. The crossover is $(20000-2000)/(30-12) = 1000$ parts, so machining is cheaper at 400. But cheaper is acceptable only if it meets the required fatigue life. Check the cut grain at stressed corners, the finish and the residual stress. A smoothed, roller-pressed fillet on the machined arm may be enough, after adding its cost and testing it.

### Retention Anchors

**Primitives**

- **Forging:** shaping solid metal by squeezing, so grain flow bends with the shape.
- **Grain flow:** stretched streaks. A pull across them is usually worse than a pull along them.
- **Surface finish:** depth *and direction* of marks.
- **Residual stress:** locked-in pull or squeeze that adds to load stress.

**Causal edges**

- Machining through flow → streak ends exposed → easier crack start where stressed.
- Grooves across the pull → force crowding → shorter life, especially in strong steel.
- Surface stretched by peening or rolling → held back by the core → compression → longer life.
- Surface left in tension → higher peak pull → shorter life.

**Refuted**

- ~~Same shape and alloy means same fatigue life.~~
- ~~Stronger steel fixes a rough surface.~~
- ~~Forged always beats machined.~~
- ~~Smoothest always wins.~~
