## Cold Steel and Welded Hulls: The Wartime Ship Fractures

### Advance Organizer

You know that a crack becomes dangerous when it reaches the **critical crack size**, and that **fracture toughness** sets that size. This unit adds a catch: **in many common steels, toughness is not a fixed number. It can collapse when the steel gets cold.**

In January 1943 the new tanker *SS Schenectady* cracked nearly in two while tied up at its dock in Portland, Oregon. The water was calm. The air was about −3 °C. The estimated stress in the deck was only about 70 MPa, while ship steel of that kind typically began to yield at about 235 MPa.

This was part of a wider pattern. American yards were building welded ships at great speed, including about 2,700 Liberty cargo ships, and roughly a thousand welded merchant ships logged fracture damage. A few broke completely apart.

The problem you will learn to solve: **is a steel that seems tough in a warm room safe in a cold, notched, welded structure, and what test would tell you?**

> [!question] Entry Prediction  
> A plate of ship steel bends and stretches nicely when tested at 20 °C. The same plate is built into a hull and cooled to −3 °C. Which do you expect?
>
> A. It becomes a little stronger and stays about as tough.  
> B. It becomes a little stronger but may lose most of its toughness.  
> C. It becomes weaker, so it breaks.
>
> Commit to one, and say why.

> [!check]- Answer & Why  
> **B.** Cooling *raises* the yield strength of this kind of steel, so "it got weak" is not the explanation. The higher resistance to yielding is part of the trouble: the metal has a harder time deforming, so at a sharp flaw it can split before it stretches. Stronger and more brittle can happen together.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. Hit a notched bar and see what it soaks up

The **impact test**, usually called the **Charpy test**, uses a small square bar, 10 mm × 10 mm in cross-section, with a V-shaped notch cut in one face. A swinging hammer strikes the face opposite the notch.

The hammer starts at a known height. After breaking the bar, it swings up the other side. **The lower it rises, the more energy the bar absorbed.**

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![A pendulum hammer falls from a high release position, breaks a notched bar on two supports, and swings up to a lower height on the other side.](Attachments/ch02_it04_v1.jpg)
*Energy absorbed by the bar equals the energy the hammer no longer has: less rise means a tougher bar.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

**Worked example.** A 20 kg hammer is released from 1.50 m.

| Bar temperature | Rise height | Height lost | Energy absorbed $= mg \times$ height lost |
| --- | --- | --- | --- |
| Warm | 0.50 m | 1.00 m | $20 \times 9.81 \times 1.00 \approx 196$ J |
| Cold | 1.40 m | 0.10 m | $20 \times 9.81 \times 0.10 \approx 20$ J |

*Why this works:* $mg$ is the hammer's weight, a force, and force × distance is work. The missing height is the work spent breaking the bar. These illustrative results show a bar absorbing about one tenth as much energy when cold.

#### Step 2: Representational. Test at many temperatures

Break a set of identical bars, each at a different temperature, and plot the energy. The numbers below are **illustrative**, not data from a particular ship.

| Temperature (°C) | −40 | −20 | 0 | +20 | +40 | +60 |
| --- | --- | --- | --- | --- | --- | --- |
| Steel A, energy (J) | 6 | 10 | 18 | 55 | 110 | 130 |
| Steel B, energy (J) | 35 | 90 | 160 | 190 | 195 | 195 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 330" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Charpy energy against temperature for steels A and B (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none"><path d="M70 20 V270 H560" /></g>  
<line x1="70" y1="237.6" x2="560" y2="237.6" stroke="#888" stroke-dasharray="6 4" />  
<text x="470" y="231" fill="currentColor">27 J level</text>  
<line x1="247.6" y1="30" x2="247.6" y2="270" stroke="#888" stroke-dasharray="2 4" />  
<text x="241" y="45" text-anchor="end" fill="currentColor">service: −3 °C</text>  
<polyline points="70,262.8 166,258 262,248.4 358,204 454,138 550,114" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<polyline points="70,228 166,162 262,78 358,42 454,36 550,36" fill="none" stroke="`#3b82c4`" stroke-width="3" />  
<text x="470" y="105" fill="`#d9534f`">Steel A</text>  
<text x="470" y="58" fill="`#3b82c4`">Steel B</text>  
<g fill="currentColor" text-anchor="middle"><text x="70" y="290">−40</text><text x="166" y="290">−20</text><text x="262" y="290">0</text><text x="358" y="290">20</text><text x="454" y="290">40</text><text x="550" y="290">60</text><text x="315" y="315">Temperature (°C)</text></g>  
<g fill="currentColor" text-anchor="end"><text x="62" y="274">0</text><text x="62" y="154">100</text><text x="62" y="34">200</text></g>  
<text x="18" y="150" fill="currentColor" text-anchor="middle" transform="rotate(-90 18 150)">Energy absorbed (J)</text>  
</svg>

Steel A has a low "shelf" when cold, a high shelf when warm, and a climb between them. The temperature region where behaviour switches is the **ductile-to-brittle transition temperature**. ("Ductile" means it deforms before breaking; "brittle" means it snaps with little deformation.)

Because the switch is usually gradual, engineers pin it down with an agreed energy level. Here we use **27 J**, a level common in structural steel specifications.

**Worked example: where does Steel A cross 27 J?**

1. It absorbs 18 J at 0 °C and 55 J at 20 °C, so the crossing lies between them.
2. It needs $27 - 18 = 9$ J of the $55 - 18 = 37$ J rise.
3. Assuming a straight line between points: $0 + 20 \times \frac{9}{37} \approx 5$ °C.

*Why it matters:* service at −3 °C is **below** A's transition temperature of about 5 °C. A room-temperature result of 55 J says nothing reassuring about that hull.

> [!question] Faded Example  
> Using the table and graph: (1) Does Steel A pass 27 J at +20 °C? (2) Estimate its energy at −3 °C, assuming a straight line between −20 °C and 0 °C. (3) What can you say about Steel B's 27 J transition temperature?

> [!check]- Answer & Why
>
> 1. **Yes**, 55 J is above 27 J.
> 2. −3 °C is 17 of the 20 degrees from −20 to 0, so $10 + 8 \times \frac{17}{20} \approx 17$ J. **It fails at service temperature.**
> 3. B still absorbs 35 J at −40 °C, so its crossing is **below −40 °C**. The data do not say how far below, because nothing colder was tested.

#### Step 3: Abstract. The rule

> **A toughness value belongs to a temperature.** Judge a steel at the coldest temperature at which it can be stressed, not the temperature at which it was convenient to test.

### First-Principles Mechanism & Misconceptions

#### Why cold steel snaps: a race between two stresses

At the tip of a flaw, stress climbs until one of two things happens:

- **Slip:** dislocations (line-shaped defects in the atomic rows) move, the metal yields, and the flaw tip blunts.
- **Cleavage:** atomic bonds fail across a flat plane, splitting grain after grain.

Iron in ordinary structural steel has a **body-centred cubic** arrangement: an atom at each corner of a cube and one in the middle. In this arrangement, moving a dislocation takes help from the atoms' thermal jiggling. Cool the steel, the jiggling weakens, and the stress needed for slip **rises steeply**. The stress needed for cleavage **changes little**. Whichever is reached first wins.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 310" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Yield stress and cleavage stress against temperature, schematic (svg_diagram)</title>  
<path d="M60 20 V260 H560" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M75 45 C150 130 260 190 545 215" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<path d="M75 135 L545 122" fill="none" stroke="`#3b82c4`" stroke-width="3" />  
<line x1="163" y1="30" x2="163" y2="260" stroke="#888" stroke-dasharray="5 4" />  
<text x="105" y="50" fill="`#d9534f`">Stress needed to yield</text>  
<text x="360" y="112" fill="`#3b82c4`">Stress needed to cleave</text>  
<text x="112" y="245" fill="currentColor" text-anchor="middle">Brittle side</text>  
<text x="370" y="245" fill="currentColor" text-anchor="middle">Ductile side: yields first</text>  
<text x="163" y="278" fill="currentColor" text-anchor="middle">transition</text>  
<text x="300" y="300" fill="currentColor" text-anchor="middle">Colder ← Temperature → Warmer</text>  
<text x="25" y="140" fill="currentColor" text-anchor="middle" transform="rotate(-90 25 140)">Stress</text>  
</svg>

A **notch** makes this worse twice over. It concentrates stress, and the bulk metal around its root holds that small region so it cannot easily flow sideways. Slip is delayed, and the local stress can climb to the cleavage level. Thick plate and sudden loading push the same way.

#### What lower toughness does to the critical crack

For a crack running right through a wide plate, with total length $2a$:

$$
a_c = \frac{1}{\pi}\left(\frac{K_c}{\sigma}\right)^2
$$

Here $K_c$ is fracture toughness (in MPa√m), $\sigma$ is the pulling stress, and $a_c$ is the critical half-length (in m).

**Worked example** with illustrative values and $\sigma = 100$ MPa:

| Condition | $K_c$ | $a_c$ | Critical total length $2a_c$ |
| --- | --- | --- | --- |
| Warm | 100 | $\frac{1}{\pi}(1.0)^2 = 0.318$ m | about 64 cm |
| Cold | 40 | $\frac{1}{\pi}(0.4)^2 = 0.051$ m | about 10 cm |

Toughness fell by a factor of 2.5, so critical size fell by $2.5^2 = 6.25$. Welding can also leave **residual stress**: stress locked into the metal as hot weld material cools and tries to shrink while its surroundings hold it. If that and a sharp corner raise the local $\sigma$ to about 200 MPa, the cold estimate drops to about **2.5 cm**. (This is a rough estimate, since the formula assumes a uniform stress.)

> [!question] Faded Example  
> A plate has $K_c = 120$ MPa√m warm and 50 MPa√m cold, with $\sigma = 150$ MPa. Find the critical total crack length in each case.

> [!check]- Answer & Why  
> Warm: $a_c = \frac{1}{\pi}(0.8)^2 \approx 0.204$ m, so $2a_c \approx$ **41 cm**.  
> Cold: $a_c = \frac{1}{\pi}(0.333)^2 \approx 0.035$ m, so $2a_c \approx$ **7 cm**.  
> *Why:* toughness enters as a square. A 7 cm crack that was far from critical in warm weather is about critical in the cold.

#### Why welding changed the outcome

A **riveted** hull joins overlapping plates with metal pins. A **welded** hull melts the joint edges so they freeze into one continuous piece. This gives the key difference between **welded and riveted crack paths**: a crack reaching the edge of a riveted plate has no continuous metal to run into, while a welded joint offers a bridge to the next plate.

```mermaid
flowchart TD
    C["Steel is below its transition temperature"] --> I["Fast brittle crack starts"]
    N["Sharp flaw: square corner or weld defect"] --> I
    S["Pulling stress: loads plus locked-in weld stress"] --> I
    I --> J{"Crack reaches a plate joint"}
    J -->|"Welded: continuous metal"| R["Can run into the next plate and split the hull"]
    J -->|"Riveted: separate plates"| T["Tends to stop unless a new crack starts"]
```

Welding was not the sole cause. Sharp hatch corners, weld defects and steel with poor cold toughness all contributed. Remedies included rounding and reinforcing corners, better welding, riveted "crack stopper" straps and tougher steel. Ships today are still welded.

#### Misconception: "Tough in a warm lab means tough anywhere"

> [!question] Predict  
> A supplier's certificate shows that a steel plate passed its strength, stretch and 20 °C impact requirements. The plate will be welded into a frame used at −25 °C. Is every box ticked enough to approve it?

> [!check]- Answer & Why  
> **Refute:** No. Each box can be truthfully ticked while the plate is brittle at −25 °C. Steel A above passes at +20 °C with 55 J and has only about 9 J at −25 °C.
>
> **Repair:** Ask whether the test conditions cover the service conditions. A passed checklist only answers the questions written on it.

A related trap is **"stronger means tougher."** Cooling this steel raises its yield strength while lowering its toughness.

#### The test data that would settle it

| Ask for | Reason |
| --- | --- |
| Impact results at the temperature the specification requires for your coldest service | Toughness depends on temperature |
| Bars from the actual production batch of plate | Composition and grain size shift the transition |
| Bars from the weld metal and the metal right beside it | Welding heat can change toughness locally |
| Bars cut in the relevant direction | Rolled plate is anisotropic: toughness differs with direction |
| Allowance for plate thickness | A small bar is less restrained than a thick plate |
| A fracture toughness test if you must calculate crack size | Charpy joules cannot be put into the formula as $K_c$ |

**Boundary conditions.** Being below the transition does not guarantee fracture; a sufficient flaw and stress are still needed. Being above it does not make a part unbreakable; it can still tear from overload. A Charpy pass is a screening result, not proof that the whole structure is safe.

### Contrasting Cases

| Case | What happens in the cold | Deciding feature |
| --- | --- | --- |
| Welded structural steel hull with a sharp corner | High risk of a long, fast brittle crack | Steel has a transition; continuous path |
| Riveted assembly of the same steel | A crack can still start, but joints tend to limit its run | Same material, different crack path |
| Aluminium alloy or austenitic stainless steel tank (such as type 304) | No sharp ductile-to-brittle switch | Atoms are **face-centred cubic** (on cube corners and face centres), where slip depends much less on temperature |
| **Non-example:** a warm steel hook that stretches, thins and tears under excess load | Ductile overload failure | Visible deformation; cold brittleness is not the explanation |

The third row does not mean "any aluminium or stainless part is safe." Strength, flaws, welds and other failure causes still need checking. Some stainless steels are not austenitic and do show a transition.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why ordinary structural steel can yield when warm but cleave when cold.

> [!check]- Answer & Why  
> Cooling steeply raises the stress needed to move dislocations, while the stress needed to cleave changes little. Below the transition, the stress at a flaw can reach the cleavage level before enough slip occurs to blunt it. *A strong answer compares two stresses*; "cold makes things brittle" only restates the observation.

> [!question] 2. Discrimination  
> A welded bracket must work at −20 °C.
>
| Steel | Yield strength | Impact energy at 20 °C | At −20 °C |
| --- | --- | --- | --- |
| X | 420 MPa | 120 J | 9 J |
| Y | 300 MPa | 80 J | 60 J |
>
> Which is the better candidate, and what must you still check?

> [!check]- Answer & Why  
> **Y**, because it keeps useful energy absorption at service temperature. X wins on strength and warm toughness, but neither settles cold behaviour. Still check that 300 MPa gives enough strength for the design, and test the weld and the metal beside it.

> [!question] 3. Novel transfer  
> At a gas plant, a steel vessel that normally runs warm loses its flow of warm oil and chills to about −48 °C. Staff consider restarting the warm flow at once. The vessel's records show good toughness at room temperature. What is the danger, and what would you want in place?

> [!check]- Answer & Why  
> The steel may now be below its transition temperature, so a small flaw could be critical. Sudden rewarming expands some parts before others, adding stress while other parts are still cold. Keep people away, do not restart until engineers have assessed it, and follow a controlled depressurising and warming procedure. Better barriers include steel rated for the lowest credible temperature, a low-temperature alarm or automatic shutdown, and operator training on this hazard.
>
> This resembles the 1998 Longford gas plant disaster in Australia: warm oil was reintroduced to a badly chilled heat exchanger, it fractured, and the released gas ignited, killing two people.

> [!question] 4. Spiral link: below the limit, at a corner  
> *Schenectady* had an estimated deck stress of 70 MPa and a yield strength of about 235 MPa. What percentage of yield is that? Why could the ship still fail, and why would square openings matter?

> [!check]- Answer & Why  
> $70 \div 235 \approx$ **30%**. The average stress was well below yield, but corners crowd the force flow and raise the local stress, weld flaws act as notches, and locked-in stress adds to the load. In cold, low-toughness steel, a crack can then start and run without the whole deck ever yielding. Rounding a corner lowers the peak stress.

### Retention Anchors

**Primitives**

- **Ductile-to-brittle transition temperature:** the region where a material's behaviour switches as it cools.
- **Charpy test:** energy absorbed by a notched bar struck by a pendulum, at a stated temperature.
- **Welded vs. riveted crack path:** continuous metal can carry a crack onward; a plate edge tends to interrupt it.

**Causal edges**

- Colder structural steel → higher stress to slip → cleavage wins more easily.
- Lower $K_c$ → much smaller critical crack, since $a_c \propto K_c^2$ at fixed stress.
- Low toughness + flaw + pulling stress → possible brittle fracture.

**Refuted**

- "Tough when warm means tough in service."
- "Stronger means tougher."
- "Welding alone sank the ships."

**Carry forward:** ask *how cold, how sharp, how stressed, how connected, and tested how?* Next comes the Comet jetliner, where time becomes part of the failure.
