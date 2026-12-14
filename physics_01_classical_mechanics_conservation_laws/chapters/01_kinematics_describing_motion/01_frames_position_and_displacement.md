## Frames, Position, and Displacement

### Advance Organizer

**Where this sits.** Mechanics is the study of how objects move and why. You are at the start of **kinematics**, which means *describing* motion without yet asking what causes it.

**The problem it solves.** Suppose a friend texts, "I'm at 6 metres." You cannot find them. Six metres from where, in which direction, and at what time? This unit gives you a way to make position numbers mean something, and to tell which numbers depend on your choices and which do not.

**Refresher (ch00.it06).** A vector is an arrow with a length and a direction, which you can write as signed components along axes, add tip-to-tail, and subtract to get the change arrow Δ.

You will learn three ideas:

1. **Reference frame**: the agreement that turns a location into numbers.
2. **Displacement and distance travelled**: two different answers to "how far?"
3. **Point-particle model**: when you may treat a whole object as one dot.

---

> [!question] Entry Prediction  
> A straight hallway runs west to east. A water fountain is 4 m east of a door.
>
> Ben measures positions from the **door**. Cara measures from the **fountain**. Both count eastward as positive.
>
> Ana starts 2 m east of the door, walks to 9 m east of the door, turns around, and stops 6 m east of the door.
>
> Which of these will Ben and Cara **disagree** about? Write down your choices before reading on.
>
> 1. The number for Ana's start
> 2. The number for Ana's finish
> 3. How far, and which way, her finish is from her start
> 4. The total metres she walked

> [!check]- Answer & Why  
> They disagree about **1 and 2** and agree about **3 and 4**.
>
> Items 1 and 2 are measured *from each person's zero*, so different zeros give different numbers. Items 3 and 4 are about Ana's start, finish and route. Moving a zero mark on a ruler does not move Ana or her footsteps.

---

### Intuition to Formalism (Concreteness Fading)

#### Worked Example 1: one walk, two rulers

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 220" width="100%" role="img" aria-label="Two rulers, one walk (svg_diagram)" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Two rulers, one walk (svg_diagram)</title>  
<text x="10" y="18" font-weight="bold">Two rulers, one walk (svg_diagram)</text>  
<line x1="210" y1="55" x2="552" y2="55" stroke="currentColor" stroke-width="2" />  
<polygon points="560,55 550,50 550,60" />  
<text x="385" y="47" text-anchor="middle">leg 1: +7 m</text>  
<line x1="560" y1="85" x2="418" y2="85" stroke="currentColor" stroke-width="2" />  
<polygon points="410,85 420,80 420,90" />  
<text x="485" y="78" text-anchor="middle">leg 2: −3 m</text>  
<line x1="210" y1="118" x2="400" y2="118" stroke="currentColor" stroke-width="4" stroke-dasharray="8 5" />  
<polygon points="410,118 398,111 398,125" />  
<text x="310" y="108" text-anchor="middle">displacement: +4 m</text>  
<line x1="100" y1="145" x2="625" y2="145" stroke="currentColor" />  
<path d="M110 140v10M160 140v10M210 140v10M260 140v10M310 140v10M360 140v10M410 140v10M460 140v10M510 140v10M560 140v10M610 140v10" stroke="currentColor" fill="none" />  
<text x="10" y="167">Ben (m)</text>  
<g text-anchor="middle"><text x="110" y="167">0</text><text x="160" y="167">1</text><text x="210" y="167">2</text><text x="260" y="167">3</text><text x="310" y="167">4</text><text x="360" y="167">5</text><text x="410" y="167">6</text><text x="460" y="167">7</text><text x="510" y="167">8</text><text x="560" y="167">9</text><text x="610" y="167">10</text></g>  
<text x="10" y="187">Cara (m)</text>  
<g text-anchor="middle"><text x="110" y="187">−4</text><text x="160" y="187">−3</text><text x="210" y="187">−2</text><text x="260" y="187">−1</text><text x="310" y="187">0</text><text x="360" y="187">1</text><text x="410" y="187">2</text><text x="460" y="187">3</text><text x="510" y="187">4</text><text x="560" y="187">5</text><text x="610" y="187">6</text></g>  
<text x="110" y="210" text-anchor="middle">door</text>  
<text x="310" y="210" text-anchor="middle">fountain</text>  
</svg>

**Step 1. Declare the frame before writing any position.** *Why:* a number like "2" has no meaning until you say what it is measured from and which way counts as positive.

- **Origin** (the zero point): the door for Ben, the fountain for Cara.
- **Axis** (the line you measure along): the hallway, called $x$.
- **Positive direction**: east.
- **Clock**: $t = 0$ when Ana starts walking.

**Step 2. Record the position at each key moment.** *Why:* the turnaround matters, because her direction changes there. Say she turns at $t = 7$ s and stops at $t = 10$ s.

| Moment | $t$ | Ben's $x$ | Cara's $x$ |
| --- | --- | --- | --- |
| Start | 0 s | +2 m | −2 m |
| Turnaround | 7 s | +9 m | +5 m |
| Finish | 10 s | +6 m | +2 m |

**Step 3. Compare finish with start.** *Why:* "change" always means final minus initial. The letter $i$ marks initial and $f$ marks final.

- Ben: $\Delta x = x_f - x_i = 6 - 2 = +4$ m
- Cara: $\Delta x = 2 - (-2) = +4$ m

**Step 4. Add up the ground covered.** *Why:* her feet covered both legs, and walking back does not un-walk anything. So add the *sizes* of the legs, ignoring their signs.

$$
\text{distance} = 7 + 3 = 10 \text{ m}
$$

#### Naming what you just did

A **reference frame** is your declared origin, axes, positive directions and clock. **Position** is where something is, as measured in that frame.

**Displacement** is the change in position, from start to finish. It has a direction.

**Distance travelled** is the total length of the route. It has no direction and is never negative.

We also drew Ana as a single location, ignoring her arms, legs and width. That is the **point-particle model**: replace an object with one dot that has a position but no size, shape or facing direction. A *model* is a deliberately simplified stand-in that keeps what your question needs.

#### Worked Example 2: the same idea on a flat floor

A delivery cart moves across a warehouse floor. It drives 6 m east, then 8 m north.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 380" width="70%" role="img" aria-label="Path and displacement on a floor (svg_diagram)" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Path and displacement on a floor (svg_diagram)</title>  
<line x1="60" y1="340" x2="395" y2="340" stroke="currentColor" />  
<line x1="60" y1="340" x2="60" y2="25" stroke="currentColor" />  
<text x="290" y="362">x, east (m)</text>  
<text x="66" y="22">y, north (m)</text>  
<text x="40" y="362">origin (0, 0)</text>  
<line x1="90" y1="280" x2="262" y2="280" stroke="currentColor" stroke-width="2" />  
<polygon points="270,280 260,275 260,285" />  
<line x1="270" y1="280" x2="270" y2="48" stroke="currentColor" stroke-width="2" />  
<polygon points="270,40 265,50 275,50" />  
<line x1="90" y1="280" x2="262" y2="51" stroke="currentColor" stroke-width="3" stroke-dasharray="8 5" />  
<polygon points="270,40 266,55 257,48" />  
<circle cx="90" cy="280" r="4" />  
<text x="90" y="299" text-anchor="middle">start (1, 2)</text>  
<text x="195" y="299" text-anchor="middle">6 m east</text>  
<text x="278" y="165">8 m north</text>  
<text x="180" y="140" text-anchor="end">displacement</text>  
<text x="278" y="36">finish (7, 10)</text>  
<text x="60" y="15" font-weight="bold">Path and displacement (svg_diagram)</text>  
</svg>

**Step 1. Frame.** Origin at the south-west corner, $+x$ east, $+y$ north, $t = 0$ at departure.

**Step 2. Positions as vectors.** A position is the arrow from the origin to the object, written $\vec r = (x, y)$. Here $\vec r_i = (1, 2)$ m and $\vec r_f = (7, 10)$ m.

**Step 3. Displacement.** Subtract component by component, because east-west and north-south changes are separate pieces of the arrow.

$$
\Delta\vec r = \vec r_f - \vec r_i = (7-1,\; 10-2) = (6, 8) \text{ m}
$$

**Step 4. Its length and direction.** The components are the two legs of a right triangle.

$$
|\Delta\vec r| = \sqrt{6^2 + 8^2} = 10 \text{ m}, \qquad \theta = \tan^{-1}\!\left(\tfrac{8}{6}\right) \approx 53^\circ \text{ north of east}
$$

The bars $|\;|$ mean "length of the arrow", also called its **magnitude**.

**Step 5. Distance.** Follow the route: $6 + 8 = 14$ m.

#### Faded Example: you finish the steps

A cleaning robot uses a frame with $+x$ east and $+y$ north. It starts at $(-3, 1)$ m, drives straight to $(5, 1)$ m, then straight to $(5, -5)$ m.

> [!question] Faded step A  
> The east-west change is done for you: $\Delta x = 5 - (-3) = +8$ m. Find $\Delta y$, then the magnitude of the displacement.

> [!check]- Answer & Why  
> $\Delta y = -5 - 1 = -6$ m. The minus sign says the robot ended further south than it began.
>
> $|\Delta\vec r| = \sqrt{8^2 + (-6)^2} = 10$ m. Squaring removes the sign because a length cannot be negative.

> [!question] Faded step B  
> Find the distance travelled. Then move the origin to the robot's starting point and recompute all three positions and $\Delta\vec r$.

> [!check]- Answer & Why  
> Distance is $8 + 6 = 14$ m, the sum of the two leg lengths.
>
> The new positions are $(0,0)$, $(8,0)$ and $(8,-6)$ m. So $\Delta\vec r = (8, -6)$ m, exactly as before. Every position shifted by the same amount, and subtraction removed that shift.

#### The abstract rule

Place a second origin at $\vec d$, as measured in the first frame, keeping the same axis directions. Every new position is $\vec r\,' = \vec r - \vec d$. Then:

$$
\Delta\vec r\,' = (\vec r_f - \vec d) - (\vec r_i - \vec d) = \vec r_f - \vec r_i = \Delta\vec r
$$

The $\vec d$ cancels. A quantity that stays the same when you change your description is called **invariant**. Displacement is invariant under a move of origin, and position is not.

```mermaid
flowchart TD
    F["Declare frame: origin, axes, positive directions, clock"] --> P["Positions at start and finish"]
    P -->|"subtract"| D["Displacement"]
    W["Route actually taken"] -->|"add every step length"| S["Distance travelled"]
    O["Move the origin"] -.->|"changes"| P
    O -.->|"leaves unchanged"| D
    O -.->|"leaves unchanged"| S
```

---

### First-Principles Mechanism & Misconceptions

#### Why the two "how far" answers differ

Picture the route chopped into many tiny steps, each a small arrow. You can total them in two ways:

- **Add the arrows** tip-to-tail. All the in-between points join up, leaving one arrow from start to finish. That is displacement.
- **Add the lengths** of the arrows. Nothing can cancel, because lengths are never negative. That is distance.

As a loop over the steps:

- new displacement = old displacement + step arrow
- new distance = old distance + step length

A straight line is the shortest route between two points, so distance is always at least $|\Delta\vec r|$. The two are equal only when every step points the same way.

#### Misconception 1: "Displacement is just the distance travelled"

> [!question] Predict  
> A runner completes exactly one lap of a 400 m track, finishing where she started. What is her distance travelled, and what is her displacement?

> [!check]- Answer & Why  
> **Refute:** distance is 400 m, but displacement is **zero**. Since $\vec r_f = \vec r_i$, the difference is $(0,0)$. If the two quantities were the same, this would require $400 = 0$.
>
> **Repair:** displacement compares only the two end positions. Distance keeps a running total along the route. Zero displacement does not mean "did not move".

#### Misconception 2: "A negative position means moving backwards"

> [!question] Predict  
> You stand at $x = -5$ m and walk 3 m in the $+x$ direction. Is your final position positive or negative? Is your displacement positive or negative?

> [!check]- Answer & Why  
> **Refute:** you finish at $x = -2$ m, a negative position. Yet $\Delta x = -2 - (-5) = +3$ m, which is positive. You walked forwards the whole time while your position stayed negative.
>
> **Repair:** the sign of $x$ says **which side of the origin you are on**. The sign of $\Delta x$ says **which way you ended up shifting**.

#### Boundary conditions: where these ideas stop working

**Origin independence** assumes the two origins stay fixed relative to each other during the motion. If one origin rides on a moving train and the other sits on the platform, the offset $\vec d$ changes between start and finish. It no longer cancels, and the two observers get different displacements.

**The particle model** works when size, shape and turning do not affect the answer you need. It fails when they do. The test is to ask, "Would my answer change depending on which part of the object I tracked, or how it was turned?"

**Classical mechanics**, the whole framework of this course, is extremely accurate for everyday objects. It fails for motion near the speed of light, where *relativity* is needed, and at the scale of atoms, where *quantum mechanics* is needed.

---

### Contrasting Cases

#### Same hallway, different routes

All positions use Ben's frame (origin at the door, east positive).

| Case | Route ($x$ in m) | Distance | $\Delta x$ | What to notice |
| --- | --- | --- | --- | --- |
| One way east | 2 → 9 | 7 m | +7 m | Sizes match |
| Partial return | 2 → 9 → 6 | 10 m | +4 m | Reversal separates them |
| Out and back | 2 → 9 → 2 | 14 m | 0 m | Large distance, zero displacement |
| One way west | 9 → 2 | 7 m | −7 m | Sign carries direction |

#### Same walk, different frame choices

This is Ana's walk (2 → 9 → 6 in Ben's frame) with one choice changed at a time.

| Change | Positions | $\Delta x$ | Distance | Elapsed time |
| --- | --- | --- | --- | --- |
| Ben's original | 2, 9, 6 | +4 m | 10 m | 10 s |
| Move origin to fountain | −2, 5, 2 | +4 m | 10 m | 10 s |
| Make **west** positive | −2, −9, −6 | **−4 m** | 10 m | 10 s |
| Start clock 60 s earlier | 2, 9, 6 | +4 m | 10 m | 10 s |

Flipping the positive direction changes the sign of $\Delta x$, but not the physical fact: −4 m with west positive still means "4 m east". Resetting the clock changes the readings (60, 67 and 70 s) but not the elapsed time $\Delta t = t_f - t_i$.

#### Particle or not?

| Question | Particle model? | Reason |
| --- | --- | --- |
| Example: how far does a 12 m bus get on a 50 km trip? | Yes | 12 m is tiny compared with 50 km |
| Example: what path does Earth follow around the Sun in a year? | Yes | Earth spins, but the spin does not affect this answer |
| **Non-example:** will that bus fit in a 13 m parking bay at an angle? | No | Length, width and orientation decide it |
| **Non-example:** how does a point on a spinning wheel's rim move while the axle stays still? | No | One dot at the centre would report no motion at all |

---

### Exit Check (Unassisted Production)

Answer each one on paper before opening its key.

> [!question] 1. Mechanism recall  
> Without looking back, show with symbols why moving the origin leaves displacement unchanged. State the condition this relies on.

> [!check]- Answer & Why  
> With the new origin at $\vec d$, each position becomes $\vec r - \vec d$. Then $(\vec r_f - \vec d) - (\vec r_i - \vec d) = \vec r_f - \vec r_i$.
>
> The shift appears in both positions and cancels on subtraction. This needs $\vec d$ to be the **same at start and finish**, so the two origins must not move relative to each other.

> [!question] 2. Discrimination: particle or not?  
> For which of these is the particle model adequate?
>
> - (a) How far a cyclist is from home after a 20 km ride
> - (b) Whether a long ladder can be turned through a narrow corner
> - (c) How many somersaults a diver completes

> [!check]- Answer & Why  
> Only **(a)**. The bicycle's size is negligible next to 20 km.
>
> In (b) the ladder's length and angle are the whole question. In (c) you are counting turns, and a dot has no facing direction to turn.

> [!question] 3. Discrimination: two kinds of "how far"  
> A lift starts in a basement 6 m below ground level, rises to 9 m above ground level, then comes down to 3 m above. Declare a frame, then find the displacement and distance. Was the position ever negative while the lift was moving in the positive direction?

> [!check]- Answer & Why  
> One good frame: origin at ground level, $+y$ upward, $t = 0$ at departure. The positions are $-6$, $+9$ and $+3$ m.
>
> Displacement is $\Delta y = 3 - (-6) = +9$ m, meaning 9 m upward. Distance is $15 + 6 = 21$ m.
>
> Yes. During the first 6 m of the climb, $y$ was negative (below the origin) while $y$ was increasing. With a different origin your positions would differ, but +9 m and 21 m would not.

> [!question] 4. Novel transfer  
> Observer P records a rover moving from $x = +3$ m to $x = -5$ m. Observer Q uses the same positive direction and records its start as $x = +10$ m. Both origins are fixed. What does Q record for the finish, and where is Q's origin in P's frame?

> [!check]- Answer & Why  
> Displacement is shared: $\Delta x = -5 - 3 = -8$ m. So Q's finish is $10 + (-8) = +2$ m.
>
> For the origin, use $x_Q = x_P - d$. At the start, $10 = 3 - d$, so $d = -7$ m. Q's origin is at $x_P = -7$ m.
>
> Check the finish: $-5 - (-7) = 2$ m.

> [!question] 5. Spiral link: vectors as arrows  
> A drone flies $(+3, +4)$ m, then $(+5, -2)$ m, where the first number is east and the second is north. What third leg returns it to its start? After that leg, what are its total displacement and distance travelled?

> [!check]- Answer & Why  
> Tip-to-tail, the first two legs add to $(8, 2)$ m. To close the loop, the third leg must be the opposite arrow, $(-8, -2)$ m.
>
> Total displacement is $(0, 0)$ m. Distance adds the three lengths:
>
> $$
> \sqrt{3^2+4^2} + \sqrt{5^2+2^2} + \sqrt{8^2+2^2} \approx 5 + 5.39 + 8.25 \approx 18.6 \text{ m}
> $$
>
> You add *components* to get displacement and *lengths* to get distance.

---

### Retention Anchors

**Primitives**

- **Frame:** origin, axes, positive directions, clock. Declare it first.
- **Position** $\vec r$: the arrow from the origin to the object.
- **Displacement** $\Delta\vec r = \vec r_f - \vec r_i$: final minus initial.
- **Distance travelled:** the sum of all step lengths along the route.
- **Particle:** an object treated as one dot.

**Causal edges**

- Choosing a frame → positions get numbers.
- Subtracting two positions → a fixed origin shift cancels.
- Route bends or reverses → distance exceeds $|\Delta\vec r|$.
- Size, shape or turning affects the answer → the particle model fails.

**Refuted**

- "Displacement equals distance." One lap gives 0 m versus 400 m.
- "Negative position means moving backwards." Walking from −5 m to −2 m is motion in the $+x$ direction.
