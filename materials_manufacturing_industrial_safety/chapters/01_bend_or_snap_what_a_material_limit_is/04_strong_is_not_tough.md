## Strong Is Not Tough

### Advance Organizer

You can now read a stress–strain curve for stiffness (the initial slope), yield strength (where permanent change starts), tensile strength (the highest stress) and ductility (how far it stretches before breaking). This unit answers the next question: **which of these decides whether a part survives its job?**

The answer depends on how the job delivers its demand. A hanging load asks a part to resist a **force**. A falling weight asks it to soak up **energy**.

Two refreshers:

- **Work and stored energy:** work is force × distance, and the work used to stretch a spring elastically is stored and can be released.
- **Yield and after:** below yield a part springs back, and beyond yield it keeps a permanent change until it eventually breaks.

> [!question] Entry Prediction  
> Two steel bars are the same size. In a slow pull test:
>
> - **Bar H** reaches 1800 MPa but breaks after stretching only 2%.
> - **Bar S** reaches only 450 MPa but stretches 30% before breaking.
>
> (1) Which can carry the larger steady pull? (2) Which is more likely to stay in one piece when a heavy falling weight suddenly yanks it? Commit to both answers and one reason for each.

> [!check]- Answer & Why  
> (1) **Bar H**, because a steady pull is a force demand, and H can resist four times the peak stress.
>
> (2) **Bar S**, because a falling weight brings a fixed amount of energy. S keeps resisting over a distance 15 times longer, so it does much more work before breaking. The rest of the unit puts numbers on this.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one blow, two bars

Picture two same-size steel bars, each clamped at one end. One has been **hardened** (heat-treated to make it very strong), and the other is a softer steel. Each takes the same heavy hammer blow.

The hardened bar **snaps with no visible bend**. The softer bar **bends deeply but stays in one piece**. (This is a thought picture, not something to try: struck hardened steel can throw sharp fragments.)

<!-- tapestry-visual:start id=ch01.it04.v1 -->
![Two equal steel bars in vises. The hardened Bar H is broken into two straight pieces. The softer Bar S is sharply bent but unbroken.](Attachments/ch01_it04_v1.jpg)
*Same blow, different outcomes: the stronger bar snaps, while the weaker bar bends and holds together.*
<!-- tapestry-visual:end id=ch01.it04.v1 -->

A blow in bending is messier to calculate than a straight pull, so from here the bars are **pulled lengthwise**: once slowly by a load, and once suddenly by a falling weight. The curves below are rounded, simplified values chosen for easy counting.

#### Representational: height versus area

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" role="img" aria-label="(svg_diagram) Stress-strain curves of Bar H and Bar S" style="max-width:100%;font-family:sans-serif">  
<title>(svg_diagram) Strength is height, toughness is area</title>  
<rect x="0" y="0" width="640" height="400" fill="`#ffffff`" />  
<path d="M70 310H610 M70 280H610 M70 250H610 M70 220H610 M70 190H610 M70 160H610 M70 130H610 M70 100H610 M70 70H610 M70 40H610 M106 40V340 M142 40V340 M178 40V340 M214 40V340 M250 40V340 M286 40V340 M322 40V340 M358 40V340 M394 40V340 M430 40V340 M466 40V340 M502 40V340 M538 40V340 M574 40V340 M610 40V340" stroke="`#dddddd`" stroke-width="1" fill="none" />  
<polygon points="70,340 72.7,295 430,272.5 610,272.5 610,340" fill="`#1f77b4`" fill-opacity="0.25" />  
<polygon points="70,340 84.4,100 106,70 106,340" fill="`#d95f02`" fill-opacity="0.45" />  
<polyline points="70,340 72.7,295 430,272.5 610,272.5" fill="none" stroke="`#1f77b4`" stroke-width="3" />  
<polyline points="70,340 84.4,100 106,70" fill="none" stroke="`#d95f02`" stroke-width="3" />  
<path d="M70 40V340H610" stroke="`#222222`" stroke-width="2" fill="none" />  
<g font-size="13" fill="`#222222`">  
<text x="320" y="24" text-anchor="middle" font-weight="bold">(svg_diagram) Strength = height, toughness = area</text>  
<text x="62" y="344" text-anchor="end">0</text>  
<text x="62" y="284" text-anchor="end">400</text>  
<text x="62" y="224" text-anchor="end">800</text>  
<text x="62" y="164" text-anchor="end">1200</text>  
<text x="62" y="104" text-anchor="end">1600</text>  
<text x="62" y="44" text-anchor="end">2000</text>  
<text x="70" y="358" text-anchor="middle">0</text>  
<text x="250" y="358" text-anchor="middle">0.10</text>  
<text x="430" y="358" text-anchor="middle">0.20</text>  
<text x="610" y="358" text-anchor="middle">0.30</text>  
<text x="340" y="385" text-anchor="middle">Strain (stretch ÷ original length)</text>  
<text x="18" y="190" text-anchor="middle" transform="rotate(-90 18 190)">Stress (MPa)</text>  
<text x="118" y="66" fill="`#a84a00`">✕ Bar H breaks (0.02, 1800)</text>  
<text x="606" y="256" text-anchor="end" fill="`#155a8a`">Bar S breaks (0.30, 450) ✕</text>  
<text x="360" y="150">1 grid square = 4 MJ/m³</text>  
</g>  
</svg>

| Read from the curve | Bar H | Bar S |
| --- | --- | --- |
| Stiffness (initial slope) | 200,000 MPa | 200,000 MPa |
| Yield strength | 1600 MPa | 300 MPa |
| Tensile strength (**peak height**) | 1800 MPa | 450 MPa |
| Strain at breaking | 0.02 | 0.30 |
| Grid squares under the curve (**area**) | about 6.7 | about 30 |
| Area in energy units | about 27 MJ/m³ | about 120 MJ/m³ |

H is **4 times as strong**. S has about **4.5 times the area**.

#### Abstract: toughness

**Toughness** is the energy a material absorbs, per unit of its volume, before it breaks:

$$
\text{toughness} = \text{area under the stress–strain curve, up to breaking}
$$

Why is an area an energy? Work is force × distance. Divide that work by the bar's volume (cross-sectional area × length):

$$
\frac{\text{force} \times \text{stretch}}{\text{area} \times \text{length}} = \frac{\text{force}}{\text{area}} \times \frac{\text{stretch}}{\text{length}} = \text{stress} \times \text{strain}
$$

Stress changes as the bar stretches, so you add up thin slices of stress × strain, which gives the area.

On units, $1\ \text{MJ/m}^3$ (a million joules per cubic metre) equals $1\ \text{mJ/mm}^3$ (a thousandth of a joule per cubic millimetre). So for a bar that stretches evenly:

$$
\text{energy it can absorb} = \text{toughness} \times \text{volume}
$$

#### Worked example

Bars H and S each have a cross-section of 100 mm² and a length of 200 mm. Judge (a) a steady pull of 100 kN (1 kN = 1000 N), and (b) a 1000 N weight falling 1 m before it yanks the bar.

**(a) Steady pull: compare stress with height.**

1. Stress $= 100{,}000 / 100 = 1000$ MPa. *Why:* strength is a stress, so convert the force first.
2. H yields at 1600 MPa, so it **holds and will spring back**. S peaks at 450 MPa, so it **breaks**.

**(b) Sudden blow: compare energy with area.**

1. Energy delivered $= 1000 \text{ N} \times 1 \text{ m} = 1000$ J. *Why:* the weight's fall does work that the bar must now absorb.
2. Volume $= 100 \times 200 = 20{,}000$ mm³. *Why:* every bit of stretched material takes a share.
3. H can absorb $26.8 \times 20{,}000$ mJ $\approx 540$ J. This is less than 1000 J, so it **breaks**.
4. S can absorb $120 \times 20{,}000$ mJ $= 2400$ J. This is more than 1000 J, so it **stays in one piece**.

"In one piece" does not mean unharmed: S ends up permanently stretched by roughly 14% (about 28 mm).

*Simplifications:* all the energy goes into stretching the bar evenly, and the slow-test curve still applies. In reality, supports take some energy and loading speed can change the curve, so engineers also measure energy to break directly with swinging-hammer tests.

#### Faded example: your turn

> [!question] Fill in the steps  
> Bar T has a cross-section of 50 mm² and a length of 400 mm. Treat its curve as rising steeply to 700 MPa (yield), then flat until it breaks at strain 0.12. It must carry a steady 30 kN, and separately survive an 800 N weight falling 1.5 m.
>
> 1. Steady stress = ____, so it ____.
> 2. Blow energy = ____. Bar volume = ____.
> 3. Toughness ≈ height × width = ____, so capacity = ____.
> 4. After the blow, is it unchanged?

> [!check]- Answer & Why
>
> 1. $30{,}000/50 = 600$ MPa, below 700, so it **holds** elastically. A force demand is judged by height.
> 2. $800 \times 1.5 = 1200$ J. Volume $= 50 \times 400 = 20{,}000$ mm³.
> 3. $700 \times 0.12 = 84$ MJ/m³, so capacity is about $84 \times 20{,}000$ mJ $= 1680$ J. This exceeds 1200 J, so it **stays in one piece**.
> 4. **No.** Its elastic part is only the small starting triangle. The elastic strain is $700/200{,}000 = 0.0035$ (using steel's stiffness), and $\tfrac12 \times 700 \times 0.0035 \approx 1.2$ MJ/m³, about 25 J. The rest of the 1200 J goes into permanent stretch.

### First-Principles Mechanism & Misconceptions

#### Where the energy goes

- **Elastic part:** atomic bonds stretch like tiny springs. This energy is stored and given back on unloading.
- **Permanent part:** atoms shift to new neighbors and stay there. The work spent doing this mostly becomes heat, which is why a sharply bent paperclip feels warm.

In Bar S, almost all of the 120 MJ/m³ is the permanent part. Its large toughness comes from being able to keep deforming while still resisting.

#### The strength–toughness trade-off

Within one family of metal, treatments that raise strength **usually** reduce ductility. They make it harder for atoms to start shifting, which raises the yield point. That same shifting is what lets a bar stretch and soak up energy, so limiting it tends to bring breaking sooner.

Think of area as roughly height × width. Going from S to H multiplies height by 4 but divides width by 15, so area falls.

This is the **strength–toughness trade-off**. It is a strong tendency, not a law of nature: some treatments manage to improve both.

This also connects to warning. A bar that stretches a lot before breaking changes shape visibly, while one that snaps gives little notice. That is one reason lifting-chain standards commonly require a minimum stretch at break as well as a minimum breaking load.

#### Boundary condition: what does "survive" mean?

Hit each 20,000 mm³ bar with only **100 J**. H can store about 128 J elastically ($6.4 \times 20{,}000$ mJ), so it springs back unchanged. S can store only about 4.5 J elastically, so it stays permanently stretched.

If the part must **return to shape**, the strong bar wins this blow. If it must merely **not separate** under a large blow, the tough bar wins. State which failure you mean before choosing.

#### Misconception 1: "Stronger materials are always tougher"

> [!question] Predict  
> A supplier says: "Our new rod has twice the tensile strength, so it takes twice the impact." What one extra fact could overturn this?

> [!check]- Answer & Why  
> **Refute:** its strain at breaking. If strength doubles but the stretch falls to one tenth, the area is roughly $2 \times 0.1 = 0.2$ of the original.
>
> **Repair:** strength is the curve's height, and toughness is its area. A stronger material *can* also be tougher (structural steel beats window glass on both in a pull), but strength alone cannot tell you.

#### Hardness: a third property

**Hardness** is how strongly a surface resists being dented or scratched. A common test presses a hard tip into the surface with a set force and measures the mark: a smaller dent means a harder surface.

In many steels, hardness rises roughly in step with strength, so a quick dent test can estimate strength. But the test makes only a tiny dent and breaks nothing, so it does not measure the area under the curve.

#### Misconception 2: "A harder part is harder to break"

> [!question] Predict  
> A steel file is much harder than a mild-steel flat bar of similar size. Which would you trust as a pry bar?

> [!check]- Answer & Why  
> **Refute:** trust the mild-steel bar. A file is made hard so that its teeth cut other metal, but it stretches very little before breaking and can snap suddenly, throwing pieces. Likewise, window glass can scratch mild steel, yet it shatters under blows that only dent the steel.
>
> **Repair:** hard means "resists surface damage". Resisting breakage under a blow is a question about toughness. The mild bar may bend, which is a failure too, but one you can see happening.

### Contrasting Cases

Choose the property from the demand:

```mermaid
flowchart TD
    A["What does the job do to the part?"]
    A -->|"Steady force"| B["Stress = force ÷ area"]
    B --> C["Compare with curve HEIGHT"]
    A -->|"Sudden blow"| D["Energy delivered to the part"]
    D --> E{"Must it return to shape?"}
    E -->|"Yes"| F["Compare with ELASTIC area × volume"]
    E -->|"No, just stay whole"| G["Compare with TOTAL area × volume"]
    A -->|"Rubbing or scratching"| K["Compare surface HARDNESS"]
```

| Case | Main demand | What to check first | Why |
| --- | --- | --- | --- |
| Lifting sling fitting that may be jerked | Sudden energy, plus a steady load | Toughness **and** strength | It must hold the load and absorb a jolt, ideally stretching visibly if overloaded |
| Blade scraping gritty material | Surface wear | Hardness | The surface must resist being scratched away, though knocks still call for some toughness |
| Spring clip that gets knocked | Energy, must return to shape | Yield strength (elastic area) | Any permanent bend ruins it |
| **Non-example:** "Both steels are equally stiff, so equally tough" | None of these is decided by slope | The whole area | H and S share a slope, yet their areas differ about 4.5 times |

A real part often faces more than one demand, so passing one check does not pass the others.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Why can a weaker material absorb more energy than a stronger one?

> [!check]- Answer & Why  
> Absorbed energy per volume is the area under the curve, built from both stress (resistance) and strain (distance stretched). A material with lower stress that keeps resisting over a much larger strain can do more total work before breaking.

> [!question] 2. Discrimination  
> Treat each curve as rising almost at once to a flat level. P: 900 MPa, breaks at strain 0.04. Q: 500 MPa, breaks at 0.25. Bars are 60 mm² by 300 mm. Which carries a steady 40 kN? Which survives a 1500 J blow?

> [!check]- Answer & Why  
> **Steady:** $40{,}000/60 \approx 667$ MPa. P (900) holds, and Q (500) breaks.
>
> **Blow:** volume is 18,000 mm³. P: $900 \times 0.04 = 36$ MJ/m³, about 650 J, so it breaks. Q: $500 \times 0.25 = 125$ MJ/m³, about 2250 J, so it stays in one piece.
>
> The winner changes because one demand is judged by height and the other by area.

> [!question] 3. Novel transfer  
> A trailer's soft-steel locking pin keeps bending from road jolts. A worker replaces it with the shank of a hardened drill bit of the same diameter, saying, "Much harder, so it will never fail." Judge the change.

> [!check]- Answer & Why  
> Unsafe. The hardened pin will probably resist bending under smaller jolts, but hardness says nothing directly about energy absorbed before breaking. It likely stretches and bends far less before breaking, so a big jolt could snap it **with no warning** and release the trailer.
>
> The bending shows that the demand exceeds the old pin's elastic limit. The fix is a properly rated pin with enough yield strength **and** toughness for the load, not an improvised hard one.

> [!question] 4. Scaling  
> You double the length of Bar S, keeping its cross-section. What happens to (a) the steady load it can carry and (b) the blow energy it can absorb?

> [!check]- Answer & Why  
> (a) Unchanged, because stress = force ÷ cross-section, and length does not appear (ignoring the bar's own weight).
>
> (b) About doubled, because there is twice the volume to soak up energy. This assumes the whole length stretches evenly.

> [!question] 5. Spiral link  
> A paperclip survives one bend but breaks after many. Does a large area under its pull-test curve guarantee that a part will never break below the load you expect it to hold? Also, which part of that area behaves like the stretched spring from the work-and-energy unit?

> [!check]- Answer & Why  
> **No.** The curve records one steady pull, to breaking, on a fresh sound sample. It does not show what repeated loading does: each back-and-forth bend can add damage until a modest force finishes the job. The split tanker and the jetliner are further warnings that a material's test values alone do not settle how a finished structure behaves.
>
> The **elastic part** acts like the spring: its energy is stored and returned. The permanent part is spent, largely as heat.

### Retention Anchors

**Primitives**

- **Strength:** the height of the curve (a stress). Yield marks permanent change, and tensile strength marks the peak.
- **Toughness:** the area under the curve up to breaking (energy per volume).
- **Hardness:** resistance of a surface to denting or scratching.
- **Trade-off:** raising strength usually, but not always, costs ductility and often toughness.

**Causal edges**

- Steady force → stress → compare with height.
- Sudden blow → energy → compare with area × volume.
- Must spring back → only the elastic area counts.
- More stretch before breaking → usually more energy absorbed and more visible warning.

**Refuted**

- ~~Stronger is always tougher.~~ Height alone does not give area.
- ~~Harder is harder to break.~~ A dent test is not a breaking test.
- ~~Equally stiff means equally tough.~~ Slope is not area.
