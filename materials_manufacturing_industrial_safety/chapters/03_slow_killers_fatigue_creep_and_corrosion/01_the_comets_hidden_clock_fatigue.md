## The Comet's Hidden Clock: Fatigue

### Advance Organizer

So far you have met failures that happen **during one loading**: a part bends for good (passes yield), tears apart (passes tensile strength), or a crack of critical size runs through it.

This unit adds **time**. A part can pass every one-time strength check, work normally for weeks or years, and then break during an ordinary day. The missing ingredient is **repetition**.

| Question | Tool |
| --- | --- |
| Will one push bend it for good? | Yield strength |
| Where is the stress highest? | Stress concentration |
| How long a crack can it survive? | Fracture toughness, critical crack size |
| **How does a harmless-looking part acquire a crack that long?** | **Fatigue (this unit)** |

> [!question] Entry Prediction  
> An aircraft cabin is pumped up with air on every flight and let down on every landing. The stress in its metal skin, as calculated for ordinary areas, stays well below yield. After 1,000 flights the cabin has not changed shape at all.
>
> Is flight 1,001 just as safe as flight 1?  
> **A.** Yes. No permanent bending means no damage.  
> **B.** No, but the cabin will visibly sag before anything breaks.  
> **C.** No. Damage can build up with little outward sign and end abruptly.

> [!check]- Answer & Why  
> **C.** "No change of shape" tells you the bulk of the metal has not yielded. It says nothing about a tiny region at a sharp corner or hole, where a crack can start and lengthen a little on each flight. The part keeps its shape until the crack is long enough to run.

### Intuition to Formalism

#### Concrete: two ways of counting to failure

Bend a paperclip once and it stays bent. Bend it back and forth and it snaps, although no single bend broke it. Here each bend goes far past yield, so failure takes only a few repeats.

The de Havilland Comet, the first jet airliner in commercial service, showed the quiet version. Two Comets broke apart in flight in 1954. To fly high, the cabin was **pressurised** (pumped to a higher pressure than the thin air outside), so each flight stretched the skin once and relaxed it once.

Investigators then put a whole Comet cabin in a water tank and pumped it up and down, over and over. Water was used because it stores far less energy than compressed air if the shell bursts. The cabin cracked open after roughly 3,000 pressurisations, counting the flights it had already made. Cracking was traced to corners of openings cut in the skin, where stress was much higher than in the surrounding metal.

The hidden clock does not count years. It counts **cycles**. One **cycle** is one full rise and fall of load. A load that keeps rising and falling is **cyclic loading**, and the damage it causes is called **fatigue**.

#### Representational: a worked example

*The numbers below are invented for teaching and do not describe any real part.*

A flat aluminium-alloy arm on a packing machine is pulled and released 10 times a minute, 16 hours a day. It is 50 mm wide and 10 mm thick, with a 10 mm hole. Its yield strength is 340 MPa. The pull goes from 0 to 48 kN (1 kN = 1,000 N) and back.

**Step 1. Find the area that carries the load at the hole.** The hole removes material, so use what is left.

$$
(50-10)\times 10 = 400\ \text{mm}^2
$$

**Step 2. Find the average stress there.** Load per area gives the typical stress.

$$
48{,}000 / 400 = 120\ \text{MPa}
$$

**Step 3. Find the peak at the hole edge.** Force flow crowds around the hole. Take a stress concentration factor of 2.5.

$$
2.5 \times 120 = 300\ \text{MPa}
$$

**Step 4. Compare with yield.** 300 is below 340. A one-time strength check passes, even at the worst spot in this calculation.

**Step 5. Find the swing.** The **stress range** is the highest stress minus the lowest.

$$
\Delta\sigma = \sigma_{max}-\sigma_{min} = 300 - 0 = 300\ \text{MPa}
$$

Here $\sigma$ means stress and $\Delta$ means "change in". The yield check looks at the top of the wave. Fatigue depends heavily on the **size of the swing**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 230" role="img" style="width:100%;max-width:540px" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Stress swinging below yield (svg_diagram)</title>  
<text x="50" y="16">Stress vs. time (svg_diagram)</text>  
<line x1="50" y1="25" x2="50" y2="190" stroke="currentColor" />  
<line x1="50" y1="190" x2="520" y2="190" stroke="currentColor" />  
<line x1="50" y1="50" x2="450" y2="50" stroke="`#d9534f`" stroke-width="2" stroke-dasharray="8 4" />  
<text x="455" y="54">yield 340</text>  
<path d="M50,190 C75,190 75,66 100,66 C125,66 125,190 150,190 C175,190 175,66 200,66 C225,66 225,190 250,190 C275,190 275,66 300,66 C325,66 325,190 350,190 C375,190 375,66 400,66 C425,66 425,190 450,190" fill="none" stroke="`#3b82f6`" stroke-width="2.5" />  
<path d="M50,190 C75,190 75,140 100,140 C125,140 125,190 150,190 C175,190 175,140 200,140 C225,140 225,190 250,190 C275,190 275,140 300,140 C325,140 325,190 350,190 C375,190 375,140 400,140 C425,140 425,190 450,190" fill="none" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="465" y1="66" x2="465" y2="190" stroke="`#3b82f6`" />  
<line x1="459" y1="66" x2="471" y2="66" stroke="`#3b82f6`" />  
<line x1="459" y1="190" x2="471" y2="190" stroke="`#3b82f6`" />  
<text x="475" y="125">range</text>  
<text x="475" y="141">300</text>  
<text x="42" y="194" text-anchor="end">0</text>  
<text x="250" y="209" text-anchor="middle">time (each hump is one cycle)</text>  
<text x="250" y="226" text-anchor="middle">solid: hole edge (MPa) · dotted: average (MPa)</text>  
</svg>

#### Representational: the clock running

Suppose a test on identical arms recorded this crack at the hole edge. Suppose also that, at this load, the critical crack size is 12 mm.

| Cycles so far | Crack length | Growth per cycle since previous row |
| --- | --- | --- |
| 0 | none | none |
| 40,000 | 0.5 mm (just found) | (starting stage) |
| 80,000 | 1.5 mm | 0.000025 mm |
| 100,000 | 3 mm | 0.000075 mm |
| 110,000 | 6 mm | 0.0003 mm |
| 115,000 | 12 mm, then **snap** | 0.0012 mm |

**Step 6. Read the slope.** Growth per cycle is rise over run. For example, $(12-6)/5{,}000 = 0.0012$ mm. The steps get bigger because a longer crack is more severe at its tip.

**Step 7. Convert cycles to calendar time.** The arm sees $10 \times 60 \times 16 = 9{,}600$ cycles a day, so $115{,}000 / 9{,}600 \approx 12$ days.

**Step 8. See why this is dangerous.** At 100,000 cycles, about 87% of the life is gone, yet the crack is only 3 mm, a quarter of its final length.

#### The three stages

| Stage | What happens | What you might notice |
| --- | --- | --- |
| **1. Crack initiation** (birth) | A tiny crack forms at a stress raiser: a hole, corner, deep scratch or internal flaw | Almost nothing |
| **2. Stepwise growth** | The crack advances a minute amount per cycle | A fine line, if someone looks in the right place |
| **3. Sudden final fracture** | The crack reaches critical size and the rest breaks within one cycle | The part is in two pieces |

#### Reading the broken face

A fatigue failure often records its own history. Picture a shaft with a **keyway**: a slot cut along it to hold a small bar (the key) that locks a gear or pulley in place. The slot's inner corner is a stress raiser.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![Broken end of a round shaft. Curved rings spread from a small origin at a corner of the keyway across a smooth area, ending at a rough patch on the opposite side.](Attachments/ch03_it01_v1.jpg)
*The rings point back to where the crack was born. The rough patch is what was still holding until the last cycle.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

Read it in this order:

1. **Beach marks** are curved bands, like lines left on sand. Follow them inward to their centre, the **origin**.
2. The bands mark where the crack front sat when loading changed, such as at a stop, restart or heavier spell. **One band is not one cycle.** A single band can span thousands.
3. The **rough final zone** broke all at once. A large one suggests the crack became critical while much of the shaft was still intact, pointing to a high load or a low-toughness material.

Not every fatigue face shows clear beach marks, so their absence does not rule fatigue out.

#### Abstract: the invariant rule

> **A swinging stress + a place that concentrates it + enough swings** can produce a crack. It lengthens cycle by cycle until its length $a$ reaches the critical size $a_c$:
>
> $$
> a \ge a_c \Rightarrow \text{sudden fracture}
> $$

### First-Principles Mechanism & Misconceptions

#### Why can damage occur below yield?

Yield strength is measured on a whole test piece. It tells you when **large numbers** of grains slip enough to leave a visible permanent stretch.

Locally, things are less even. A few unluckily tilted grains next to a scratch or hole can slip slightly while everything around them springs back. Slip in one direction is not perfectly undone on the return. Over many cycles, tiny steps and grooves build up at the surface, and one deepens into a crack.

Once the crack exists, its tip is an extremely sharp notch. The stress right at the tip exceeds yield in a very small zone, even while the rest of the part is elastic. In a typical metal, each cycle then goes like this:

- **Load rises:** the crack opens and slip stretches and blunts the tip.
- **Load falls:** the crack closes and the tip is squeezed sharp again, now slightly further in.

```mermaid
flowchart TD
    A["Load rises and falls"] --> B["Stress concentrates at a raiser"]
    B --> C["Small uneven slip in a few grains"]
    C --> D["Crack is born"]
    D --> E["One cycle: tip opens, advances, closes"]
    E --> F{"Critical size reached?"}
    F -- "No: longer crack, usually bigger step" --> E
    F -- "Yes" --> G["Sudden final fracture"]
```

The last step is the energy bookkeeping you already know: once growing the crack releases at least as much energy as it costs, no further repetition is needed.

#### Boundary conditions

- **Very small swings** may never start or grow a crack. How small depends on material, shape and surface.
- **An existing flaw** can shortcut most of the birth stage.
- **Pulling** is what mainly opens cracks. A swing that stays entirely in squeezing is usually far less harmful.
- **A perfectly steady load** is not fatigue. Other slow killers come later.
- **Cycles need not be obvious.** Vibration, rotation, pressure changes and repeated heating and cooling can all swing the stress.

#### Misconception: "Below yield, it can be repeated forever"

> [!question] Predict  
> A designer says: "The peak is 300 MPa and yield is 340 MPa. One cycle does no harm, so a million cycles do a million times nothing." What is wrong?

> [!check]- Answer & Why  
> **Refute:** "One cycle does no *visible* harm" is not the same as "no harm." The packing arm passed the yield check and still broke at 115,000 cycles. The Comet cabin test showed the same kind of failure in real structure.
>
> **Repair:** A yield check answers "will it bend for good now?" For fatigue, ask three other questions: **Does the stress swing? Where does it concentrate? How many swings will it see?**

### Faded Example

A shaft turns at 1,500 revolutions per minute while a belt pulls it steadily sideways. The pull is constant, but each point on the surface moves from the stretched side to the squeezed side once per turn. Ignoring the keyway, the surface stress swings from +90 MPa (pull) to −90 MPa (squeeze). The keyway factor is 2.0, yield is 300 MPa, and a shift lasts 8 hours.

> [!question] Fill the gaps
>
> 1. Stress range away from the keyway = ____ MPa
> 2. Peak pulling stress at the keyway = ____ MPa
> 3. Cycles in one shift = ____
> 4. Does the yield check settle whether the shaft is safe?

> [!check]- Answer & Why
>
> 1. $90-(-90)=180$ MPa. Subtracting a negative adds it, because the swing crosses zero.
> 2. $2.0 \times 90 = 180$ MPa. The raiser multiplies the local stress.
> 3. $1{,}500 \times 60 \times 8 = 720{,}000$. A "steady" belt pull produces a huge cycle count through rotation.
> 4. **No.** 180 MPa is below 300 MPa, so no general yielding is expected. Whether a crack starts is a separate question that depends on the swing, the raiser, the material, the surface and the cycle count.

### Contrasting Cases

| Case | Stress swings? | Slow crack growth? | Verdict |
| --- | --- | --- | --- |
| Comet cabin, pressurised each flight | Yes, once per flight | Yes | **Fatigue**, quiet and below general yield |
| Keyed shaft turning under side load | Yes, once per turn | Yes, if a crack starts | **Fatigue risk**, hidden in "steady" running |
| Paperclip bent back and forth | Yes, far past yield | Yes, very quickly | **Fatigue**, loud and short-lived |
| *Non-example:* tanker that split in cold water | Not needed for the final event | The split itself was not gradual | **Brittle fracture**: a fast crack in steel of low toughness |
| *Non-example:* sling overloaded once | No | No | **Single overload** |

The tanker and a fatigued part can both break "below the limit." The difference lies in **how the critical condition was reached**. Low toughness can make even a small flaw critical at once. Fatigue gradually makes a small crack into a long one. The two can also combine: a fatigue crack can grow until it triggers a brittle final break.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, name the three stages of fatigue failure and explain why passing a yield check does not stop them.

> [!check]- Answer & Why  
> **Initiation, stepwise growth, sudden final fracture.** Yield strength describes permanent deformation of the material as a whole. Fatigue works locally, through small uneven slip at a raiser and then through very high stress at the crack tip, while the rest of the part stays elastic.

> [!question] 2. Discrimination  
> Bolt P is stretched and thinned at the break, with a rough, dull, torn surface. Bolt Q has almost no stretching, curved bands spreading from the bottom of a thread, and a small rough patch. Which failed by fatigue? What happened to the other?

> [!check]- Answer & Why  
> **Q is fatigue:** the bands trace gradual growth from a raiser (the thread), and the rough patch is the final break. **P is a ductile overload:** stretching and thinning show it was pulled past yield and then tensile strength. Little stretching in Q does not mean the bolt material is brittle. Fatigue cracks can cross a ductile metal with very little visible deformation.

> [!question] 3. Novel transfer  
> A bracket on a vibrating pump cracks from a sharp inside corner after three months. One engineer proposes a much stronger steel with the same shape. Another proposes rounding the corner into a generous curve. Which change attacks the cause more directly, and what is the risk in the other?

> [!check]- Answer & Why  
> **Round the corner.** It lowers the stress concentration, so the local swing at the birthplace shrinks. Reducing the vibration would help too. **Stronger is not automatically tougher:** a stronger steel often has lower toughness, giving a smaller critical crack, and can be more sensitive to notches. It might delay initiation in some cases, but it leaves the sharp corner in place, so it needs test evidence before anyone relies on it.

> [!question] 4. Spiral link  
> Think back to the paperclip, the split tanker and the jetliner, and to the yield point. A report says: "Stress was below yield, so the part cannot have failed under normal service." Give two separate reasons this reasoning is unsound.

> [!check]- Answer & Why
>
> 1. **Fatigue** (the jetliner; the paperclip is its fast, past-yield form): repeated cycles can grow a crack even when general stress stays below yield.
> 2. **Brittle fracture** (the tanker): a crack or flaw in a low-toughness material, for example in the cold, can run at a stress below yield in a single loading.
>
> A yield check rules out general permanent deformation under that load. It does not rule out cracking.

### Retention Anchors

**Primitives**

- **Cycle:** one rise and fall of load.
- **Stress range:** highest stress minus lowest.
- **Fatigue:** crack birth and growth caused by cyclic loading.
- **Beach marks:** bands recording the crack front's history, not a count of cycles.

**Causal edges**

- Stress raiser → higher local swing → likelier and earlier crack birth
- Longer crack → more severe tip → usually faster growth
- Crack reaches critical size → sudden final fracture

**Refuted**

- ~~Below yield means repeatable forever.~~ Yield does not measure fatigue damage.
- ~~No bending means no damage.~~ A crack can grow while the part keeps its shape.
- ~~Stronger steel is the automatic fix.~~ Check the shape, the swing and the toughness.

**Next:** how many cycles does a part get, and how often should someone look for the crack?
