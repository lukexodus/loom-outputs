## Why Divide by Four: A Disk of Sunlight on a Sphere

### Advance Organizer

**Where you are.** In "The Planet's Bank Statement", Earth's account had an inflow (incoming sunlight) and an outflow (outgoing infrared heat radiation). This unit puts a number on the inflow line.

**What you bring.** Power is measured in watts (W), and W/m² is power landing on each square metre. From map scale, you know that area grows with the square of length.

**The problem.** Satellites measure sunlight at Earth's average distance from the Sun at about **1361 W on every square metre held facing the Sun**, out in space above the air. Yet climate budgets start from about **340 W/m²**. Areas alone explain the gap.

Two words first:

- The **solar beam** is the stream of sunlight arriving at Earth. The Sun is so far away that its rays are very nearly parallel.
- To **intercept** light is to catch it by standing in its way.

> [!question] Entry Prediction  
> Spread all the sunlight Earth catches evenly over its whole surface, day side and night side. How much lands on each square metre: about 1361, 680 or 340 W? Commit to one, and write down your reason.

> [!check]- Answer & Why  
> **About 340 W/m².**
>
> - **1361** applies only to a surface squarely facing the Sun. Most of Earth's surface is tilted or facing away.
> - **680** shares the light over the lit half only, and leaves out the night half.
> - **340** shares the same light over the whole globe, whose area is four times the area of the circle that catches it.

### Concrete-to-Abstract Model

#### Step 1: What does Earth catch?

Hold a ball in a narrow, parallel beam that is wider than the ball, with a wall behind it. The shadow is a flat **circle**, not a sphere. The light missing from the wall is exactly the light the ball caught.

So Earth catches as much sunlight as a flat circular disk with the same radius would. This is the **sunlight-intercepting disk**. The **radius**, $r$, is the distance from the centre to the edge, and the disk's area is $\pi r^2$ (with $\pi$ about 3.14).

<!-- tapestry-visual:start id=ch01.it02.v1 -->
![Parallel sunlight strikes a globe lit on one side and dark on the other; behind it, a screen shows a circular shadow as wide as the globe.](Attachments/ch01_it02_v1.webp)
*Earth catches a disk's worth of sunlight, and a whole sphere's surface shares it.*
<!-- tapestry-visual:end id=ch01.it02.v1 -->

In the picture, the **intercepting disk** sets how much of the **parallel sunbeam** is caught. The **full curved surface**, both **day side** and **night side**, is what shares it over time as Earth turns.

#### Step 2: How big is the sphere compared with the disk?

**Try it with an orange.** Cut it in half and trace the cut face four times on paper. Peel both halves and press small pieces of peel into the circles. The peel fills roughly all four. This is a demonstration, with gaps and squashing, so here is why the answer is exactly four.

Put a ball of radius 10 cm inside a snug tube, open at both ends, with radius 10 cm and height 20 cm.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 290" role="img" aria-label="Side view of a ball inside a snug tube, comparing a thin band on the ball with the band at the same height on the tube (svg_diagram)" width="100%" style="max-width:460px" font-family="sans-serif" font-size="13">  
<title>Ball inside a snug tube (svg_diagram)</title>  
<text x="10" y="22" fill="currentColor" font-weight="bold">Ball in a snug tube, side view (svg_diagram)</text>  
<circle cx="170" cy="160" r="100" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="60" x2="70" y2="260" stroke="currentColor" stroke-width="1.5" />  
<line x1="270" y1="60" x2="270" y2="260" stroke="currentColor" stroke-width="1.5" />  
<line x1="170" y1="50" x2="170" y2="270" stroke="currentColor" stroke-dasharray="3 4" />  
<line x1="170" y1="75" x2="270" y2="75" stroke="currentColor" stroke-dasharray="2 3" />  
<line x1="170" y1="85" x2="270" y2="85" stroke="currentColor" stroke-dasharray="2 3" />  
<path d="M222.7 75 A100 100 0 0 1 236.1 85" fill="none" stroke="currentColor" stroke-width="6" />  
<line x1="270" y1="75" x2="270" y2="85" stroke="currentColor" stroke-width="6" />  
<line x1="170" y1="160" x2="230" y2="80" stroke="currentColor" stroke-width="1.5" />  
<text x="204" y="130" fill="currentColor">10</text>  
<text x="156" y="125" fill="currentColor">8</text>  
<text x="194" y="100" fill="currentColor">6</text>  
<line x1="231" y1="76" x2="285" y2="50" stroke="currentColor" />  
<text x="290" y="48" fill="currentColor">band on ball</text>  
<text x="290" y="64" fill="currentColor">(shorter loop, wider strip)</text>  
<line x1="275" y1="81" x2="288" y2="96" stroke="currentColor" />  
<text x="290" y="105" fill="currentColor">band on tube</text>  
<text x="290" y="121" fill="currentColor">(longer loop, narrower strip)</text>  
<text x="280" y="255" fill="currentColor">tube height = 20</text>  
</svg>

Look at one thin band going all the way round the ball, 8 cm above the middle. There the ball's surface is 6 cm from the central axis, compared with 10 cm for the tube.

| Compare the ball's band with the tube's band | Factor | Why |
| --- | --- | --- |
| Length of the loop | × 6/10 | The loop is closer to the axis |
| Width of the strip | × 10/6 | The ball's surface slants, so more of it fits between the same two heights |
| Area (length × width) | × 1 | The two effects cancel |

The same cancelling happens at every height. Stack all the bands and the ball has the same area as the tube's wall. Unroll that wall into a rectangle: its length is the distance round the circle, $2\pi r$, and its height is $2r$.

$$
\text{sphere area} = 2\pi r \times 2r = 4\pi r^2 = 4 \times \text{disk area}
$$

#### Step 3: The invariant

```mermaid
flowchart LR
    B["Solar beam<br/>1361 W per m² facing the Sun"] -->|"multiply by disk area"| T["Total power caught<br/>(watts)"]
    T -->|"divide by sphere area<br/>(4 disks)"| A["Global average input<br/>about 340 W per m²"]
```

$$
\text{global average input} = \frac{\text{beam} \times \pi r^2}{4\pi r^2} = \frac{\text{beam}}{4}
$$

The $\pi r^2$ cancels. **The 4 comes from the shape, not the size.**

**Map-scale link.** On a 1 : 100,000,000 globe, Earth's radius is about 6.37 cm. Lengths scale up by $10^8$ to reach the real planet, so areas scale up by $10^{16}$. That factor applies to the disk and the sphere alike, so their ratio stays 4.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Earth

Take the beam as 1361 W/m² and $r = 6.37 \times 10^6$ m.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Disk area | $\pi r^2 = 1.275 \times 10^{14}\ \text{m}^2$ | Only the disk sets how much beam is caught |
| 2. Power caught | $1361\ \tfrac{\text{W}}{\text{m}^2} \times 1.275 \times 10^{14}\ \text{m}^2 = 1.74 \times 10^{17}\ \text{W}$ | m² cancels, leaving total watts |
| 3. Sphere area | $4 \times 1.275 \times 10^{14} = 5.10 \times 10^{14}\ \text{m}^2$ | The whole surface shares the light over time |
| 4. Average | $\dfrac{1.74 \times 10^{17}\ \text{W}}{5.10 \times 10^{14}\ \text{m}^2} \approx 340\ \text{W/m}^2$ | The same watts, spread over more square metres |

#### Faded step: Mars

> [!question] Your turn  
> At Mars, the beam is about 590 W/m². Mars's radius is about $3.39 \times 10^6$ m.
>
> 1. Disk area (done): $3.61 \times 10^{13}\ \text{m}^2$
> 2. Power caught (done): $590 \times 3.61 \times 10^{13} = 2.13 \times 10^{16}$ W
> 3. Surface area of Mars: ?
> 4. Average input: ?
>
> Then find a one-line shortcut.

> [!check]- Answer & Why  
> 3. $4 \times 3.61 \times 10^{13} = 1.44 \times 10^{14}\ \text{m}^2$, because a sphere has four times the area of its disk.  
> 4. $2.13 \times 10^{16} \div 1.44 \times 10^{14} \approx 148\ \text{W/m}^2$.
>
> **Shortcut:** $590 \div 4 \approx 148$. The radius cancels, so Mars's smaller size changes the total watts but not the watts per square metre. The beam is weaker because Mars is farther from the Sun.

#### Misconception repair

**Tempting belief:** "Every square metre of Earth receives the full 1361 W all the time."

**It is false, for two separate reasons.**

1. **Night.** Half the globe faces away from the Sun at any moment and receives no direct sunlight.
2. **Slant.** On most of the day side, the ground is tilted relative to the beam, so the same light is smeared over more ground.

| 1 m² of beam lands on... | Power on each m² of ground (above the air) |
| --- | --- |
| 1 m² (Sun directly overhead) | 1361 W |
| 2 m² (Sun fairly low) | about 680 W |
| 5 m² (Sun near the horizon) | about 272 W |
| no ground (night side) | 0 W |

If the belief were true, Earth would catch four times as much power as it does.

**A second trap: 340 is not what each place gets.** It is an average over the whole globe. Over a year, places near the equator receive more and places near the poles receive less. Likewise, one reading at one place and moment describes **weather**, while **climate** describes averages and spread over many years, commonly 30. A dark, cold night somewhere does not change the global figure of 340.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without writing a formula first, explain to a friend why we divide by 4. Then say what happens to the 340 if Earth's radius doubled at the same distance from the Sun.

> [!check]- Answer & Why  
> Earth catches only as much light as a flat circle of its own radius. That light is shared, over day and night, by a ball-shaped surface with four times the circle's area. Same watts on four times the area means one quarter as many watts per square metre.
>
> Doubling the radius makes both the disk and the sphere 4 times larger. Total power caught becomes 4 times larger, but the average **stays about 340 W/m²**. If you answered that it rises, you counted the bigger disk and missed the bigger surface.

> [!question] 2. Audit an impact study  
> A study for a 2 km² solar farm says: "Sunlight arrives at 1361 W/m², so the site receives 2.72 billion W, day and night."
>
> (a) What is wrong?  
> (b) A reviewer replaces 1361 with 340 and gets 680 million W. Is that now a reliable figure for this site?

> [!check]- Answer & Why  
> **(a)** The conversion and multiplication are fine: $2\ \text{km}^2 = 2 \times 10^6\ \text{m}^2$, and $1361 \times 2 \times 10^6 = 2.72 \times 10^9$ W. The premise is wrong. 1361 W/m² applies to a surface squarely facing the Sun, above the air. A site on the ground has nights and slanted sunlight.
>
> **(b)** No. 340 is a whole-globe average above the air. It can serve as a rough sense of scale, but it ignores where the site is, the season and local conditions. The study needs long-term sunlight measurements at or near the site.

> [!question] 3. New shape  
> A flat panel in space is turned so that it always faces the Sun, at Earth's distance, and never enters shadow. Should you divide 1361 by 4?

> [!check]- Answer & Why  
> **No.** The area catching the light is the same as the area you are averaging over, the panel's face, so it averages 1361 W/m². The 4 belongs to a sphere: its whole surface is four times the disk that intercepts the beam.

### Retention Anchors

**Core primitives**

- **Intercepting disk:** area $\pi r^2$; it sets how much light is caught.
- **Sphere surface:** area $4\pi r^2$, or four disks; it shares that light.
- **Global average input:** $1361 \div 4 \approx 340$ W/m².

**Causal edges**

- Parallel beam meets a ball → a disk's worth of light is caught.
- Same watts spread over 4 times the area → 1/4 of the watts per m².
- Bigger planet → more total watts, same average.
- Farther from the Sun → weaker beam → lower average.

**Boundary conditions**

- 340 describes what **arrives**, measured above the air.
- It is an average over the whole globe and over day and night, not a reading for any particular place or moment.
- It treats Earth as a sphere at its average distance from the Sun.

**Next:** what happens to the 340 W/m² after it arrives.
