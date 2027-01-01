## Work and Stored Energy: What a Stretched Spring Holds

### Advance Organizer

A tow strap between two vehicles is pulled tight, then snaps. The metal hook on its end flies back hard enough to smash a windscreen. A moment earlier nothing seemed to be happening, so what was driving the hook?

So far you can say **how big** a force is, **how concentrated** it is (load per area, in MPa), and how to read a graph (slope as rise over run, area by counting squares). This unit adds **how much a loaded part is holding that can be let loose**.

That matters when you judge an accident: two parts can carry the same force and be very different hazards.

> [!question] Entry Prediction  
> A spring is pulled 20 cm longer than its relaxed length. A second, identical spring is pulled 40 cm longer. Both would return to their original length if released.
>
> 1. Compared with the first, the second holds how much energy: the same, 2 times, 4 times or 8 times?
> 2. If the second spring snaps, where does that energy go?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why  
> **4 times.** Doubling the stretch doubles the distance you pull *and* doubles the force needed along the way.
>
> **It does not disappear.** It goes into moving the broken pieces, making noise, producing a little warmth and damaging whatever gets hit or bent.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

Hook a spring to a wall and pull. The first few centimetres are easy. The further you go, the more force you need just to hold it there.

Two words for what is happening:

- **Work** is what a force does when it moves something: force multiplied by the distance moved *in the direction of the force*. It is measured in **joules (J)**, where 1 J is 1 newton acting through 1 metre.
- **Energy** is the ability to do work, also measured in joules. The work you put into stretching a spring is held in it as **stored elastic energy**. "Elastic" means the part springs back when you let go.

For a steady force:

$$
W = F \times d
$$

A spring's force is *not* steady, so we cut the pull into small slices.

#### Step 2: The table and the graph

This spring needs an extra 200 N for every extra 0.1 m of stretch. Within each slice, use the average force, which is the halfway value because the force rises evenly.

| Slice of stretch (m) | Average force (N) | Work in this slice (J) | Total stored (J) |
| --- | --- | --- | --- |
| 0 to 0.1 | 100 | 10 | **10** |
| 0.1 to 0.2 | 300 | 30 | **40** |
| 0.2 to 0.3 | 500 | 50 | **90** |
| 0.3 to 0.4 | 700 | 70 | **160** |

Every slice is the same length, but each costs more than the one before.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 340" width="100%" style="max-width:520px" role="img" font-family="sans-serif" font-size="13">  
<title>Force–stretch line with stored-energy triangle (svg_diagram)</title>  
<rect x="0" y="0" width="480" height="340" fill="`#ffffff`" />  
<polygon points="70,280 250,280 250,160" fill="`#9ec5f8`" />  
<polygon points="250,280 430,280 430,40 250,160" fill="`#ffd59a`" />  
<g stroke="`#999999`" stroke-width="0.8" fill="none">  
<path d="M70 220H430 M70 160H430 M70 100H430 M70 40H430" />  
<path d="M160 40V280 M250 40V280 M340 40V280 M430 40V280" />  
</g>  
<path d="M70 40V280H430" stroke="`#222222`" stroke-width="2" fill="none" />  
<line x1="70" y1="280" x2="430" y2="40" stroke="`#1a4f9c`" stroke-width="3" />  
<g fill="`#222222`" text-anchor="middle">  
<text x="70" y="297">0</text>  
<text x="160" y="297">0.1</text>  
<text x="250" y="297">0.2</text>  
<text x="340" y="297">0.3</text>  
<text x="430" y="297">0.4</text>  
<text x="250" y="322">stretch (m)</text>  
<text x="205" y="250" font-weight="bold">40 J</text>  
<text x="205" y="268">first 0.2 m</text>  
<text x="385" y="220" font-weight="bold">+120 J</text>  
<text x="385" y="240">next 0.2 m</text>  
<text x="20" y="160" transform="rotate(-90 20 160)">force (N)</text>  
</g>  
<g fill="`#222222`" text-anchor="end">  
<text x="62" y="224">200</text>  
<text x="62" y="164">400</text>  
<text x="62" y="104">600</text>  
<text x="62" y="44">800</text>  
</g>  
<text x="70" y="24" fill="`#222222`">1 grid square = 200 N × 0.1 m = 20 J (svg_diagram)</text>  
</svg>

The **area under the force–stretch line is the work done**. Count squares: up to 0.2 m there are 2 squares (40 J), and up to 0.4 m there are 8 squares (160 J).

#### Step 3: The abstract rule

The shape under the line is a triangle, so its area is half of base times height. With stretch $x$ and final force $F$:

$$
E = \tfrac{1}{2} F x
$$

The line's slope is the number of newtons needed per metre of stretch. Call it $k$. Here $k = 200 / 0.1 = 2000$ N/m. Since $F = kx$:

$$
E = \tfrac{1}{2} k x^2
$$

The stretch is **squared**. Double $x$ and you get 4 times the energy. Triple it and you get 9 times.

#### Worked example

A gate-closing spring has $k = 500$ N/m. It is stretched 0.3 m with the gate shut and 0.6 m with the gate open. How much energy does it hold in each position?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Check the model | Straight line, springs back | The triangle rule needs both |
| 2. Force at 0.3 m | $500 \times 0.3 = 150$ N | Gives the triangle's height |
| 3. Energy at 0.3 m | $\frac12 \times 150 \times 0.3 = 22.5$ J | Area of the triangle |
| 4. Force at 0.6 m | $500 \times 0.6 = 300$ N | Height has doubled |
| 5. Energy at 0.6 m | $\frac12 \times 300 \times 0.6 = 90$ J | Base and height both doubled |
| 6. Sense check | $90 / 22.5 = 4$ | Matches the square law |

Opening the gate adds $90 - 22.5 = 67.5$ J.

#### Faded example: your turn

> [!question] Fill the gaps  
> A spring has $k = 4000$ N/m and is stretched 0.05 m.
>
> 1. Force: $4000 \times 0.05 =$ ____ N
> 2. Energy: $\frac12 \times$ ____ $\times$ ____ $=$ ____ J
> 3. At three times the stretch, the energy is ____ times as large, so ____ J.
> 4. To hold *double* the step 2 energy, the stretch must be about ____ m.

> [!check]- Answer & Why
>
> 1. **200 N**.
> 2. $\frac12 \times 200 \times 0.05 =$ **5 J**. The half is there because the force started at zero and only reached 200 N at the end.
> 3. **9 times, 45 J**, because $3^2 = 9$.
> 4. $0.05 \times \sqrt{2} \approx$ **0.071 m**. Energy follows stretch squared, so stretch follows the square root of energy.

### First-Principles Mechanism & Misconceptions

#### Why energy is stored, and how it gets out

While you stretch the spring, your hand moves in the direction it pulls, so it does work. The spring is pulling back the whole time, ready to reverse that movement. Let it back slowly and it does work on your hand. Let it go all at once, or let it break, and you get a sudden **energy release**: stored energy leaving the part and turning into other things.

```mermaid
flowchart LR
    A["Pull does work<br/>force × distance"] --> B["Stored elastic energy<br/>in the stretched part"]
    B -->|"eased back slowly"| C["Work done on the hand,<br/>a little at a time"]
    B -->|"part snaps"| D["Sudden energy release"]
    D --> E["Moving pieces"]
    D --> F["Noise"]
    D --> G["Warmth"]
    D --> H["Bending and tearing damage"]
```

#### Misconception: "When it breaks, the stored energy is gone"

> [!question] Predict  
> A stretched spring holding 160 J snaps. An accident report says: "Once the spring failed, the load was lost and no energy remained to cause harm." Do you accept this?

> [!check]- Answer & Why  
> **No.** The report mixes up *force* and *energy*.

**Refute.** Think of a rubber band that breaks while stretched: it stings your fingers. A guitar string that snaps whips sideways. The pull through the part does drop away when it breaks, but the energy has to go somewhere.

**Repair.** Keep an account:

$$
\text{stored energy} = \text{motion} + \text{noise} + \text{warmth} + \text{damage}
$$

The split between these depends on the break, and you usually cannot know it in advance. For safety, ask what happens if **most of it goes into one flying piece**.

For scale, 160 J is the work needed to lift a 10 kg bag (weight about 100 N) by 1.6 m. If all of it went into a 1 kg piece (about 10 N) aimed straight up, and air resistance were ignored, the piece could rise about 16 m, since $10 \times 16 = 160$. That is an upper limit, not a forecast.

#### Where the rule stops working

| Situation | What changes | What to do |
| --- | --- | --- |
| Force–stretch line is curved (many rubber parts and straps) | The shape is not a triangle | Count squares under the curve |
| Part stays longer after release | Not all the work was stored; some went into permanently changing the part | Do not assume it all comes back |
| Spring is already stretched before you start | The shape added is not a triangle from zero | Subtract: final energy minus starting energy |
| Large force but no movement | No distance, so no work | Do not count force alone as energy |

### Contrasting Cases

Three springs or parts, each with a final force of 800 N:

| Case | Movement | Energy stored | Lesson |
| --- | --- | --- | --- |
| A: spring with $k = 2000$ N/m | 0.4 m | $\frac12 \times 800 \times 0.4 = 160$ J | Stretches far, holds more |
| B: spring with $k = 4000$ N/m | 0.2 m | $\frac12 \times 800 \times 0.2 = 80$ J | Same force, half the stretch, half the energy |
| Non-example: push on an ideal wall that does not move | 0 m | 0 J | A force without movement does no work |

A real wall gives very slightly, so it stores a very small amount. The comparison between A and B is the surprising one: **at the same force, the part that stretches more holds more energy**.

#### Containing a release

Some garage doors use long stretched springs with a **safety cable** threaded through the middle. The cable does not reduce the stored energy. It limits where the broken pieces can travel.

<!-- tapestry-visual:start id=ch00.it04.v1 -->
![Two snapped springs side by side: without a cable a piece flies off, with a cable threaded through the coils the pieces stay on it.](Attachments/ch00_it04_v1.webp)
*The cable does not remove the energy; it restricts where the broken pieces can go.*
<!-- tapestry-visual:end id=ch00.it04.v1 -->

The same reasoning applies to the tow strap: keep people out of the path a broken end could take.

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Without quoting the formula, explain why doubling a spring's stretch gives four times the stored energy.

> [!check]- Answer & Why  
> Twice the stretch means the force acts over **twice the distance**, and the force reached is **twice as large**, so the average force also doubles. Work is force times distance, giving $2 \times 2 = 4$. On the graph, the triangle's base and height have both doubled.

> [!question] 2. Discrimination  
> How much work is done in each case?
>
> - (a) Holding a 200 N crate still for a minute
> - (b) Lifting that crate steadily by 1 m
> - (c) Stretching a spring from relaxed by 1 m, ending at 200 N

> [!check]- Answer & Why
>
> - (a) **0 J on the crate.** It does not move. Your arms tire because your muscles use energy to hold on, but no work is done on the crate.
> - (b) $200 \times 1 =$ **200 J**, a steady force through a distance.
> - (c) $\frac12 \times 200 \times 1 =$ **100 J**. The force grew from zero, so its average was only 100 N.

> [!question] 3. Novel transfer  
> A tensioning spring on a conveyor belt ($k = 20\,000$ N/m) is normally stretched 0.10 m. A mechanic adjusts it to 0.25 m, and it later snaps. The report says: "The stored hazard rose 2.5 times. The break then used up the energy." Judge both claims and suggest one protection. Assume the force–stretch line stayed straight up to the break.

> [!check]- Answer & Why  
> **First claim: wrong.** Energy was $\frac12 \times 20\,000 \times 0.10^2 = 100$ J and became $\frac12 \times 20\,000 \times 0.25^2 = 625$ J. That is **6.25 times**, or $2.5^2$. The 2.5 describes the rise in stretch and force, not energy.
>
> **Second claim: misleading.** Breaking can take some of the energy, but the rest goes into moving pieces, noise and warmth. The report does not show that little was left to throw a fragment.
>
> **Protection:** a guard or a restraining cable that can hold the pieces, plus a clear limit on the adjustment so the stretch cannot creep upward.

> [!question] 4. Spiral link: reading a curve  
> A strap's force–stretch curve rises steeply at first, then levels off, ending at 400 N and 0.25 m. Each grid square is 100 N tall and 0.05 m wide, and you count 14 squares under the curve. How much work was done? Why would $\frac12 F x$ mislead you, and what does the changing slope tell you?

> [!check]- Answer & Why  
> Each square is $100 \times 0.05 = 5$ J, so the work is $14 \times 5 =$ **70 J**.
>
> $\frac12 \times 400 \times 0.25 = 50$ J is **too low**, because this curve bulges above the straight line joining its ends, leaving extra area underneath.
>
> The slope is the extra force per extra metre. It is large at first and smaller later, so each added bit of stretch raises the force by less. The 70 J is the work put in; how much comes back depends on whether the strap returns along the same path.

### Retention Anchors

**Primitives**

- **Work:** force × distance moved along the force, in joules.
- **Stored elastic energy:** work held in a stretched part that can spring back; the area under its force–stretch line.
- **Energy release:** stored energy leaving as motion, noise, warmth and damage.

**Causal edges**

- Pulling through a distance → work → stored energy.
- Straight line from zero → triangle → $E = \frac12 Fx = \frac12 kx^2$.
- Stretch × 2 → force × 2 → energy × 4.
- Same force, more stretch → more stored energy.
- Sudden break → energy released → check where pieces can go.

**Refuted**

- ✗ "The energy vanishes when the part breaks." ✓ It changes form and can do damage.
- ✗ "Energy is final force × stretch." ✓ For a straight line from zero, it is half that.
- ✗ "Twice the stretch, twice the danger." ✓ The stored energy is four times as large.
