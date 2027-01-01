## Printing a chip layer by layer

### Advance Organizer

Two ideas carry over. From *A wafer full of dead chips*: a wafer is a round silicon slice holding many chips (dies), and a killer defect makes a die fail. From *A switch with no moving parts*: a transistor is a switch with a gate, a source and a drain, and wiring many of them together gives logic.

This unit answers the manufacturing question: **how do billions of those switches and their wires get onto silicon?** The answer is **lithography**, which means printing patterns with light. It is repeated once per layer, and the layers must land on top of each other accurately.

| Already known | This unit | Next |
| --- | --- | --- |
| What a die and a transistor are | How patterns get onto a wafer, and how layers miss each other | Why very fine lines blur |

> [!question] Entry Prediction  
> A wafer holds about 600 dies of 1 cm² each. Random-defect math predicts about 90% of them should work. Testing finds only **55%**. The dead dies bunch toward one side of the wafer. Inspection finds no unusual dust, and every printed shape has the correct size and form. (Numbers are illustrative.)
>
> Commit to one cause before reading on:  
> **A.** The dust count was higher than measured.  
> **B.** Correctly shaped patterns landed in the wrong place.  
> **C.** The dies were too large.

> [!check]- Answer & Why  
> **B** is the best explanation. The model $e^{-AD}$, with area $A = 1$ cm² and defect density $D = 0.1$ per cm², gives $e^{-0.1} \approx 0.90$, or about 543 good dies. You got about 330.
>
> That model assumes defects strike **at random**. A one-sided cluster with clean inspection points to something systematic. A perfect shape in the wrong place connects to the wrong thing. Die size (C) is already included in the 90% prediction.

### Intuition to Formalism

#### Concrete: stencil, light, and a coating that remembers

Picture spray-painting a sign through a stencil. You do not trace each letter: the whole shape transfers at once. Chip printing uses the same idea with three parts:

- **Mask:** a plate carrying the pattern for **one layer**, with clear and blocking areas.
- **Optics:** lenses that project the mask's image onto the wafer, **shrunk**, commonly to one quarter of its width.
- **Resist:** a light-sensitive coating on the wafer. In the common type used here, the lit parts become washable.

The analogy breaks in two places. Paint *adds* material where the stencil is open, but light adds nothing: it only changes the resist. A stencil is also the same size as the sign, while a mask pattern is larger than its printed image.

The patch printed in one go is called a **field**, and it may hold several dies. The wafer then moves over and the next field is printed. (Modern machines sweep a narrow band of light across each field. You can treat that as one exposure per field.)

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![Light passes from a source through a patterned mask and a lens onto one rectangular field of a coated wafer, producing a smaller copy of the pattern, with an arrow showing the step to the neighbouring field.](Attachments/ch03_it01_v1.webp)
*One exposure prints one layer's pattern onto one field; the wafer then steps to the next field.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

In the picture, follow the path from **Light source** through **Patterned mask** and **Shrinking optics** to **One printed field**.

**Shrink arithmetic.** Take an illustrative field of 20 mm × 30 mm with 4× reduction. The mask pattern is then 80 mm × 120 mm. Each side is 4 times longer, so the area is $4^2 = 16$ times larger. A 40 nm shape on the wafer is 160 nm on the mask, which makes the mask easier to make accurately.

#### Representational: one full cycle

Light only marks the resist. Other steps must turn that mark into real material.

```mermaid
flowchart TD
  A["1. Deposit: add a thin film"] --> B["2. Coat with resist"]
  B --> C["3. Align to marks from an earlier layer"]
  C --> D["4. Expose through the mask, field by field"]
  D --> E["5. Develop: wash away the lit resist"]
  E --> F["6. Etch or dope only the uncovered spots"]
  F --> G["7. Strip the remaining resist"]
  G -->|"next layer, next mask"| A
```

Three terms in the diagram:

- **Deposit** means adding a thin film of material, such as an insulator or a metal.
- **Etch** means removing material, here only where resist no longer protects it.
- **Alignment marks** are small reference shapes that the machine's sensors read to find where earlier layers are.

**Worked example: making one vertical connection.** A **contact** is a small metal plug joining a shape below to a wire above.

| Step | What you do | Why it is needed |
| --- | --- | --- |
| 1 | Deposit insulator over the lower metal pad | Keeps upper and lower levels apart |
| 2 | Coat with resist | The insulator itself does not respond to light |
| 3 | Align to the lower layer | The hole must sit over the pad |
| 4 | Expose using the "holes" mask | Marks every hole in the field together |
| 5 | Develop | Opens windows in the resist |
| 6 | Etch through the windows | Cuts holes down to the pads |
| 7 | Strip resist | It was only a temporary guard |
| 8 | Deposit metal, then polish flat | Fills the holes and leaves a level surface for the next cycle |

#### Abstract: the invariant rule

> **A chip is a stack of patterns. Each pattern is printed over a whole field at once, then transferred into real material. The stack works only if each pattern lands close enough to the ones it must connect with.**

The position error between a new layer and the layer below is called **overlay** error. Smaller error is better.

### First-Principles Mechanism & Misconceptions

#### Why a shift kills a chip

A contact of width $C$ should sit in the middle of a pad of width $W$. The next pad is a gap $G$ away. Shift the contact sideways by $s$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 270" role="img" aria-label="Aligned versus shifted contact (svg_diagram)" fill="currentColor" font-size="13">  
<title>Aligned versus shifted contact (svg_diagram)</title>  
<text x="20" y="18">Aligned: contact touches pad A only (svg_diagram)</text>  
<rect x="60" y="30" width="80" height="50" fill-opacity="0.6" />  
<rect x="20" y="80" width="160" height="30" fill-opacity="0.2" stroke="currentColor" />  
<rect x="244" y="80" width="160" height="30" fill-opacity="0.2" stroke="currentColor" />  
<text x="75" y="100">Pad A</text>  
<text x="300" y="100">Pad B</text>  
<text x="20" y="148">Shifted 28 nm: contact bridges A and B</text>  
<rect x="172" y="160" width="80" height="50" fill-opacity="0.6" />  
<rect x="20" y="210" width="160" height="30" fill-opacity="0.2" stroke="currentColor" />  
<rect x="244" y="210" width="160" height="30" fill-opacity="0.2" stroke="currentColor" />  
<text x="75" y="230">Pad A</text>  
<text x="300" y="230">Pad B</text>  
<text x="20" y="262">W = 40 nm, C = 20 nm, G = 16 nm (side view)</text>  
</svg>

The **margin** is how far the contact can move and still sit fully on its pad:

$$
m = \frac{W - C}{2}
$$

With $W = 40$, $C = 20$ and $G = 16$ nm, the margin is $m = 10$ nm.

| Shift $s$ | What happens | Electrical result |
| --- | --- | --- |
| 0 to 10 nm | Fully on pad A | Works as designed |
| Over 10, under 26 nm | Partly on pad A | Smaller touching area, more resistance, slower signal |
| 26 to under 30 nm | Touches A **and** B | **Short**: two separate signals are joined |
| 30 nm or more | Misses A entirely, lands on B | **Open** to A (no connection) and wired to the wrong place |

The short begins at $s = m + G$. Pad A is lost completely at $s = (W + C)/2$.

This is an idealized picture with sharp edges and exact widths. Real shapes vary in size, and a very thin leftover gap can leak or break down, so real limits are tighter.

A partial contact matters even when the die still works. More resistance means more wire (RC) delay, so that die might be sold in a slower bin.

> [!question] Faded Example: finish the analysis  
> $W = 50$ nm, $C = 30$ nm, $G = 20$ nm, and the shift is $s = 24$ nm.
>
> 1. Margin: $m = $ ?
> 2. Shift at which a short begins: ?
> 3. Width still overlapping the intended pad: ?
> 4. Verdict on the die?

> [!check]- Answer & Why
>
> 1. $m = (50 - 30)/2 = 10$ nm. The shift of 24 nm exceeds it, so contact is only partial.
> 2. $m + G = 30$ nm. At 24 nm there is no touch, but only 6 nm of gap remains.
> 3. $(50 + 30)/2 - 24 = 16$ nm, out of the contact's 30 nm.
> 4. Connected but degraded: about 53% of the intended touching width, so higher resistance. The thin 6 nm gap is also a reliability risk. "It conducts" is not the same as "it meets spec".

#### Shared error versus scatter

The machine measures alignment marks and then corrects the position. Suppose the margin is 10 nm and five marks read these offsets:

|  | Readings (nm) | Average | Left after removing the average |
| --- | --- | --- | --- |
| Wafer P | 14, 12, 15, 13, 11 | 13 | 1, −1, 2, 0, −2 |
| Wafer Q | 18, −4, 12, −10, 9 | 5 | 13, −9, 7, −15, 4 |

One sideways move fixes wafer P completely. On wafer Q, two spots still exceed the margin, because one move cannot remove scatter. More elaborate corrections can handle regular patterns such as rotation or stretch, but not random differences or sensor noise. A correction is only as good as the measurement behind it.

#### Misconception 1

> [!question] Predict  
> "A machine draws the transistors one at a time." A die has 10 billion transistors. Suppose a tool could draw 1 million per second. How long would **one layer** of a 600-die wafer take?

> [!check]- Answer & Why  
> **Refute:** $10^{10} / 10^6 = 10^4$ seconds per die. For 600 dies that is $6 \times 10^6$ seconds, about **69 days** for one layer. Chips need dozens of layers.
>
> **Repair:** projection through a mask forms all the shapes in a field **together**. Tools that draw shapes one by one with a fine beam do exist, and they are used to make masks and for research. They are not how volume chips are normally printed.

#### Misconception 2

> [!question] Predict  
> "A whole chip is printed in a single exposure." If so, how many masks would a chip need? What would that imply about stacking a gate, contacts and several levels of wiring?

> [!check]- Answer & Why  
> **Refute:** one exposure marks one layer of resist with one flat pattern. It cannot create a gate, then insulator, then contacts, then wires at different heights. Each needs material added or removed in between.
>
> **Repair:** **one exposure = one field, one pattern**. An advanced chip uses several dozen masks and repeats the cycle many times. Several dies may share one exposure, but they receive only one layer from it.

This also affects roadmap claims. Each mask adds one-time cost, and each cycle adds cost and another chance of failure. So a smaller node name alone does not show that a chip is cheaper per transistor or faster.

### Contrasting Cases

| Case | Shapes correct? | Position correct? | Typical pattern of damage | Verdict |
| --- | --- | --- | --- | --- |
| **A.** Whole layer shifted 28 nm (pad geometry above) | Yes | No | Many dies, same kind of short | Overlay failure |
| **B.** Layer slightly stretched, error growing from wafer centre to edge | Yes | Only near centre | Dead or slow dies toward the edge | Overlay failure |
| **C.** Layer shifted 6 nm, margin 10 nm | Yes | Close enough | None from this cause | Acceptable overlay error |
| **Non-example:** dust particle bridges two wires | No | Yes | Scattered individual dies | Killer defect, not overlay |

The diagnostic question is: **is something the wrong shape, or a right shape in the wrong place?** A spatial pattern is a clue, not proof, because defects can also cluster. Measuring the offsets settles it.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, list the steps of one patterning cycle. What job does the resist do, and why is it removed?

> [!check]- Answer & Why  
> Deposit, coat, align, expose, develop, etch or dope, strip.
>
> The resist turns a pattern of light into a physical guard: it uncovers some spots and protects the rest. It is removed because it is a temporary tool, not part of the circuit.

> [!question] 2. Discrimination  
> Classify each report: (i) Dead dies are scattered, and images show particles across wires. (ii) Contacts across one side of the wafer sit off-centre by similar amounts. (iii) Every contact is 4 nm off, margin is 10 nm, and dies fail anyway.

> [!check]- Answer & Why  
> (i) Killer defects: something extra is present.  
> (ii) Overlay error: right shapes, wrong place, with a systematic pattern.  
> (iii) Under the stated margin, this shift does not explain the failures. Look for another cause, such as wrong shape sizes or defects. Seeing *some* offset does not prove it is the culprit.

> [!question] 3. Novel transfer  
> Silicon expands by about 2.6 parts per million for each 1 °C of warming. A wafer warms by 0.1 °C between printing two layers. How far does a point 150 mm from the centre move? Is this a problem with a 10 nm margin?

> [!check]- Answer & Why
>
> $$
> 150 \text{ mm} = 1.5 \times 10^8 \text{ nm}
> $$
>
>
>
> $$
> 1.5 \times 10^8 \times 2.6 \times 10^{-6} \times 0.1 = 39 \text{ nm}
> $$
>
> Uncorrected, yes: 39 nm is nearly four times the margin. The error is zero at the centre and grows toward the edge. A machine can measure marks and correct for uniform stretch, so what matters is the error **left over**. Uneven heating is harder to remove. This is why fabs control temperature tightly.

> [!question] 4. Spiral link: back to the wafer of dead chips  
> A pitch says: "Our defect density is very low, so our yield will be high." What assumption is missing?

> [!check]- Answer & Why  
> It assumes random defects are the main thing killing dies. Low $D$ says nothing about layers lining up. A systematic overlay error can kill or slow many dies together, so $e^{-AD}$ would overpredict good dies. Ask for measured overlay error against the allowed margin, across the **whole wafer**, and for actual tested yield with its conditions.

### Retention Anchors

**Primitives**

- **Mask:** one layer's pattern.
- **Optics:** project a shrunken image onto one field.
- **Resist:** records light and then guards the material beneath.
- **Cycle:** deposit → coat → align → expose → develop → etch or dope → strip.
- **Overlay error:** how far a layer lands from where it belongs relative to another.

**Causal edges**

- Shift beyond margin → smaller contact → more resistance → slower die.
- Larger shift → short, open or wrong connection → dead die.
- Temperature change → wafer changes size → position error grows with distance from centre.
- Shared offset → can be corrected. Scatter and sensor noise → remain.

**Refuted**

- ✗ Transistors are drawn one by one. ✓ A field's shapes are projected together.
- ✗ A chip is printed in one flash. ✓ It is built from dozens of patterned layers.
- ✗ Good shapes guarantee good chips. ✓ They must also be in the right place.

Next comes the other limit on printing: why very fine lines blur.
