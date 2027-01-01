## How Long Does It Last? Turnover vs. the Lingering Excess

### Advance Organizer

In the last unit (ch03.it03, Closing the Budget) you traced a year's emissions into the air, ocean and land, with any leftover reported as an unexplained residual.

That budget tells you **where carbon went this year**. It does not tell you **how long the added amount will stay**. Climate claims often blur two different clocks:

| Clock | Question it answers |
| --- | --- |
| **Turnover clock** | How long does a typical CO2 molecule stay in the air before swapping out? |
| **Excess clock** | How long does the *extra amount* we added stay in the air? |

Two words for this unit:

- **Excess**: the amount in a stock above its earlier balanced level.
- **Pulse**: a batch added all at once.

As before, **GtC** means gigatonnes (billions of tonnes) of carbon. All numbers here are rounded.

> [!question] Entry Prediction  
> A pulse of CO2 is released today. A typical CO2 molecule stays in the air only about 4 years before moving into the ocean or a plant. After **100 years**, roughly how much of the *added amount* is still in the air?
>
> A. Essentially none  
> B. Less than 5%  
> C. About 40%  
> D. All of it
>
> Commit to a letter and a one-line reason.

> [!check]- Answer & Why  
> **C, about 40%** for a moderately large pulse in model studies. A and B treat "this molecule left" as if it meant "the extra amount left". A molecule that leaves can be replaced by another one coming back. The rest of the unit shows how.

### Intuition to Formalism

#### Concrete: two jars of beads

One jar is the **air** and one is the **water**. Each starts with 100 white beads. Every year, each jar sends **a quarter of its beads** to the other. With 25 going each way, both stay at 100.

**Experiment 1: paint, but add nothing.** Paint all 100 air beads red. The totals do not change, but red beads start leaving and white ones replace them.

| Year | Red beads in air | Total beads in air |
| --- | --- | --- |
| 0 | 100 | 100 |
| 1 | 75 | 100 |
| 2 | 62.5 | 100 |
| 3 | 56.25 | 100 |
| Much later | 50 | 100 |

(Fractions of a bead stand for averages.)

The *identity* of the beads changed a lot. The *stock* did not change at all.

**Experiment 2: pour in extra.** Start again with white beads, then pour 40 extra into the air jar. Each jar still sends a quarter of whatever it holds.

| Year | Air sends | Water sends | Air holds | Water holds | **Excess in air** |
| --- | --- | --- | --- | --- | --- |
| 0 |  |  | 140 | 100 | **40** |
| 1 | 35 | 25 | 130 | 110 | **30** |
| 2 | 32.5 | 27.5 | 125 | 115 | **25** |
| 3 | 31.25 | 28.75 | 122.5 | 117.5 | **22.5** |
| Much later | 30 | 30 | 120 | 120 | **20** |

The excess drops quickly at first, then **stops at 20**. Beads are still swapping every year, 30 each way, but the swapping can no longer lower the air's total. The extra beads are now *shared* between the jars. They have not left the system.

#### Representational: add slow exits

Now poke a tiny hole in the water jar that very slowly lets extra beads out for good. The water's excess leaks down, and the air's excess follows it. Half disappears fast through sharing. The rest has to wait for the hole.

Earth has several such exits, each slower than the one before:

```mermaid
flowchart LR
    H["Human pulse"] --> A["Air"]
    A <-->|"swapping: years"| S["Surface ocean and plants and soils"]
    S <-->|"mixing: decades to centuries"| D["Deep ocean"]
    D -->|"reaction with seafloor carbonate: thousands of years"| C["Seafloor sediments"]
    A -->|"rock weathering: hundreds of thousands of years"| R["Rock storage"]
```

- **Seafloor carbonate** is chalky material, like shell and limestone. Dissolving it helps seawater hold more carbon.
- **Rock weathering** is the slow chemical breakdown of rock by water containing CO2, which eventually locks carbon into new minerals.

Here is what published model comparisons give for a 100 GtC pulse added to today's conditions. These are averages, and models differ considerably.

| Time after pulse | Share of the added amount still in air | GtC | Extra ppm (÷ 2.12) |
| --- | --- | --- | --- |
| Start | 100% | 100 | about 47 |
| 20 years | about 60% | 60 | about 28 |
| 100 years | about 40% | 40 | about 19 |
| 1,000 years | about 25% | 25 | about 12 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 260" role="img" style="max-width:100%;height:auto">  
<title>(svg_diagram) Share of a CO2 pulse remaining in air: 100% at start, about 60% at 20 years, 40% at 100 years, 25% at 1,000 years</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle">  
<text x="260" y="18">(svg_diagram) Added CO2 still in the air</text>  
<line x1="40" y1="210" x2="480" y2="210" stroke="currentColor" stroke-width="1" />  
<rect x="65" y="50" width="60" height="160" fill="`#c8643c`" />  
<rect x="175" y="114" width="60" height="96" fill="`#c8643c`" />  
<rect x="285" y="146" width="60" height="64" fill="`#c8643c`" />  
<rect x="395" y="170" width="60" height="40" fill="`#c8643c`" />  
<text x="95" y="43">100%</text>  
<text x="205" y="107">~60%</text>  
<text x="315" y="139">~40%</text>  
<text x="425" y="163">~25%</text>  
<text x="95" y="230">start</text>  
<text x="205" y="230">20 yr</text>  
<text x="315" y="230">100 yr</text>  
<text x="425" y="230">1,000 yr</text>  
<text x="260" y="252">Bars are equally spaced; the time gaps are not equal</text>  
</g>  
</svg>

The **long tail of a CO2 pulse** is this slowly shrinking remainder, which lasts for millennia (thousands of years). The decline is not a straight line: it is fast at first and then much slower.

#### Abstract: the invariant rules

**Residence time** is the average time something stays in a stock. When the stock is roughly steady:

$$
\text{residence time} = \frac{\text{stock}}{\text{outflow}}
$$

**Adjustment time of an excess** is how long the *excess* takes to shrink by a stated amount. It depends on **net** movement (out minus back), and on how fast each exit works.

> **Rule:** Fast gross swapping sets how quickly molecules are replaced. It does not, by itself, set how quickly an excess disappears.

For CO2, no single adjustment time describes the whole decline. Always ask: **what fraction remains, after how long?**

### First-Principles Mechanism & Misconceptions

#### Why stock ÷ outflow gives a time

Picture a queue holding 880 people, with 210 leaving each year and 210 joining. It takes about $880 / 210$ years for a queue's worth of people to pass through. The units confirm it:

$$
\frac{\text{GtC}}{\text{GtC/year}} = \text{years}
$$

#### Worked Example 1: residence time of air carbon

**Given:** air holds 880 GtC. Each year about 80 GtC moves into the ocean and 130 GtC into plants through photosynthesis.

1. **Choose the stock:** the air, 880 GtC. We are asking how long carbon stays *there*.
2. **Add all gross outflows:** $80 + 130 = 210$ GtC per year. We use gross flows because every departing molecule counts, even if another arrives to replace it.
3. **Divide:** $880 / 210 \approx 4.2$ years.
4. **Interpret:** a typical carbon atom stays in the air about 4 years per visit. This says nothing yet about the excess.

#### Worked Example 2: what remains of a pulse

**Given:** a 100 GtC pulse, with about 40% of it still in the air after 100 years.

1. **Apply the share to the pulse, not to the whole air stock:** $0.40 \times 100 = 40$ GtC. The question is about what was added.
2. **Convert to concentration:** $40 / 2.12 \approx 19$ ppm.
3. **Compare the clocks:** 100 years is about 25 residence times, yet 40% of the added amount remains.

#### Faded Examples

> [!question] Faded A: bigger jars  
> Both jars start with 200 beads and swap a quarter each year. You pour 80 extra into the air.
>
> 1. After year 1, the air sends ___ and the water sends ___, so the air holds ___.
> 2. Much later, the excess in air is ___.
> 3. The residence time at that final state is ___ years.

> [!check]- Answer & Why
>
> 1. Air sends $280/4 = 70$, water sends $200/4 = 50$, so the air holds $280 - 70 + 50 = 260$.
> 2. The system holds 480 beads, split 240 and 240, so the excess is **40**. Equal jars share the extra equally.
> 3. $240 / 60 = 4$ years. Turnover stays brisk even though the excess has stopped falling.

> [!question] Faded B: before industry  
> Air held about 590 GtC, with about 60 GtC per year going to the ocean and 110 to photosynthesis. Find the residence time. What was the excess?

> [!check]- Answer & Why  
> $590 / (60 + 110) \approx 3.5$ years. Taking this as the balanced baseline, the excess was about **zero**. Molecules were swapping constantly with no build-up, just like the painted beads.

> [!question] Faded C: a larger pulse  
> A model says 45% of a 200 GtC pulse is still in the air after 100 years. How many GtC and ppm is that?

> [!check]- Answer & Why  
> $0.45 \times 200 = 90$ GtC, and $90 / 2.12 \approx 42$ ppm. The share is higher than for the 100 GtC pulse because larger pulses strain the ocean's chemistry more, so a bigger fraction stays behind.

#### Misconception: "CO2 only lasts a few years"

**Predict.**

> [!question]  
> Someone says: "Each CO2 molecule is gone in about 4 years. So if we add a pulse today, it will be cleared within a decade or so." Which step fails?

> [!check]- Answer & Why  
> The word "So". The first sentence is about **which molecules** are in the air. The second is about **how many**.

**Refute.** The beads show it. The original red beads were leaving constantly, and in Experiment 2 swapping continued at 30 per year while the excess sat at 20. In the model results, about 40% of a pulse remains after 100 years.

**Repair.** A departure lowers the air's total only if it is not matched by a return. The ocean and land send huge amounts of carbon *back* every year. An excess shrinks only by the **net** difference, and that difference gets smaller as the air and the other stores share the extra.

#### Boundary conditions

- **The jars are a simplification.** The real ocean holds far more carbon than the air, but its room for *extra* CO2 is much more limited than its size suggests. Incoming CO2 reacts with dissolved carbonate in seawater, and that supply gets used up.
- **Painted molecules thin out further than the excess does.** They mix into very large carbon stores. So most tagged molecules can be gone while much of the *added amount* remains.
- **Stock ÷ outflow is cleanest for a steady, well-mixed stock.** Today's air is slowly rising, so "about 4 years" is an approximation.
- **The long-tail numbers come from models**, checked against what we know of ocean chemistry and Earth's past. Nobody has watched a pulse for 1,000 years. The broad result is well established; the exact percentages are uncertain.

### Contrasting Cases

Consider a **leaky tub** as a non-example. It holds 100 L, with 25 L per minute flowing in. Each minute a quarter of its contents drains away **for good**. Add 40 extra litres.

|  | Leaky tub (non-example) | Two bead jars | Air CO2 |
| --- | --- | --- | --- |
| Does what leaves come back? | No | Yes | Mostly, yes |
| Residence time at the balanced level | $100 / 25 = 4$ min | 4 years | About 4 years |
| Excess over time | 40 → 30 → 22.5 → toward 0 | 40 → 30 → 25 → stays at 20 | Fast drop, then long tail |
| Does residence time predict how the excess fades? | **Yes** | **No** | **No** |

The misconception comes from treating air like the leaky tub. For the tub, that reasoning works. For carbon, the "drain" leads to stores that send carbon back.

> [!question] Contrast check  
> Case 1: the air's stock is unchanged, but most of its molecules are different from a decade ago. Case 2: the air's stock is 100 GtC higher, and ten years later many of the pulse's original molecules have left. In which case is there an excess?

> [!check]- Answer & Why  
> Only **Case 2**, provided the total is still above baseline. Excess is defined by the *amount* above the balanced level, not by which molecules make it up. Case 1 is pure turnover.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain in two or three sentences how molecules can be exchanged within years while part of an added excess lasts for millennia.

> [!check]- Answer & Why  
> Large two-way flows swap molecules quickly between air, ocean and land. The excess falls only through net transfer, which slows once the extra is shared among these stores. Removing the rest depends on much slower processes: deep mixing, reaction with seafloor carbonate and rock weathering. A complete answer separates **gross swapping** from **net decline**.

> [!question] 2. Discrimination  
> Air holds 880 GtC, about 290 above its pre-industrial level. Gross outflow is 210 GtC per year, and ocean and land take up a net 6 GtC per year. A student computes $880/210 \approx 4$ and $290/6 \approx 48$. What does each number mean? Is 48 years the time until the excess is gone?

> [!check]- Answer & Why
>
> - **4 years** is the residence time: average stay of carbon in the air.
> - **48 years** only says how long removing 290 GtC would take *if* net uptake stayed at 6 GtC per year. It will not stay fixed, because uptake depends on the imbalance between the air and the other stores, which changes as they share the extra.
>
> So 48 years is **not** the adjustment time. A valid unit (years) does not make a calculation a valid forecast.

> [!question] 3. Novel transfer: a flawed impact assessment  
> A report states: "The project releases 10 million tonnes of carbon. Since atmospheric CO2 has a lifetime of about 4 years, its effect on the air will be negligible within 20 years." Treat the release as one pulse and use the model shares above as a rough guide. Write your critique and give a better estimate.

> [!check]- Answer & Why  
> **Flaw:** it uses residence time (turnover) to answer an adjustment-time question (excess).
>
> **Better estimate:** about 60% (6 million tonnes of carbon) remains in the air after 20 years, about 4 million after 100 years and about 2.5 million after 1,000 years. After 100 years that is $4 \times 44/12 \approx 15$ million tonnes of CO2.
>
> **Caveat:** these shares come from a much larger pulse and depend on background conditions, so treat them as approximate. The conclusion that the effect is far from gone in 20 years still holds. While the excess remains, it keeps adding radiative forcing.

> [!question] 4. Spiral link: ledger and carbon statement  
> In one year: human emissions 11 GtC, natural inflows to air 204 GtC, outflows from air 210 GtC.  
> (a) By how much does the air stock change?  
> (b) What is the airborne fraction?  
> (c) Does that fraction mean this share of the *emitted molecules* is still in the air?

> [!check]- Answer & Why  
> (a) Change = inflows − outflows = $(11 + 204) - 210 = +5$ GtC.  
> (b) $5 / 11 \approx 45\%$.  
> (c) **No.** The airborne fraction compares the *net rise* with that year's emissions. It does not track molecules. Many emitted molecules swap out, while others that were never emitted by humans take their place. It also covers one year's budget, so it is not the share of one pulse left after a century.

### Retention Anchors

**Primitives**

- Residence time = stock ÷ gross outflow: how long a molecule typically stays.
- Excess: the amount above the balanced level.
- Adjustment time: how fast the excess shrinks. For CO2, state the fraction and the time.
- Long tail: the part of a pulse that persists for thousands of years.

**Causal edges**

- Large two-way flows → fast molecule swapping.
- Extra carbon shared among air, ocean and land → fast early drop, then slowing.
- Limited ocean chemistry → part of the excess stays in the air.
- Seafloor carbonate, then rock weathering → very slow removal of the remainder.

**Refuted misconception**

- ~~"Molecules leave in a few years, so the added CO2 does too."~~ Molecules can be replaced while the extra *amount* remains.

**One-line image:** the beads keep swapping, but the pile stays taller.
