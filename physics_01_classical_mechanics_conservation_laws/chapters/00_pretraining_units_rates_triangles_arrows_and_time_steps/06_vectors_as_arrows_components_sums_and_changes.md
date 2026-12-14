## Vectors as Arrows: Components, Sums, and Changes

### Advance Organizer

**Where you are:** Chapter 0, unit 6 of 52, the pre-training toolkit for mechanics.

**Refresher from the triangles unit:** in a right triangle, Pythagoras links the three sides, while sine, cosine and tangent link an angle to ratios of those sides.

**Problem this unit solves:** some quantities need a direction as well as a size. "Walk 3 m" does not say where you end up, but "walk 3 m east" does.

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Scalar** | A quantity with size only | a mass of 2 kg |
| **Vector** | A quantity with size and direction, drawn as an arrow | 3 m east |
| **Magnitude** | The size of a vector (the length of its arrow), never negative | the "3 m" in "3 m east" |

A vector is written with a small arrow on top, $\vec A$. Its magnitude is written as plain $A$.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. You walk 3 m east, then 4 m north. How far are you from where you started, in a straight line?
> 2. A puck slides at 5 m/s east, bounces, and slides at 5 m/s west. How big is the change?

> [!check]- Answer & Why
>
> 1. **5 m**, not 7 m. The two walks are at right angles, so the straight line back to the start is the longest side of a right triangle: $\sqrt{3^2+4^2}=5$ m.
> 2. **10 m/s, toward the west**, not zero. The size stayed the same, but the direction reversed. Getting from "5 east" to "5 west" takes a change of 10 toward the west.

### Concrete-to-Abstract Model

#### 1. A walk drawn as arrows

Draw each walk as an arrow whose length matches its size. Start the second arrow where the first one ends. The single arrow from the very start to the very end is the **sum**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 290" width="100%" style="max-width:420px" role="img">  
<title>Walking 3 m east then 4 m north, added tip to tail (svg_diagram)</title>  
<line x1="60" y1="250" x2="200" y2="250" stroke="`#2f7fd1`" stroke-width="3" />  
<polygon points="210,250 198,244 198,256" fill="`#2f7fd1`" />  
<line x1="210" y1="250" x2="210" y2="60" stroke="`#d9730d`" stroke-width="3" />  
<polygon points="210,50 204,62 216,62" fill="`#d9730d`" />  
<line x1="60" y1="250" x2="204" y2="58" stroke="`#2e9e5b`" stroke-width="3" />  
<polygon points="210,50 207.6,63.2 198,56" fill="`#2e9e5b`" />  
<text x="135" y="272" text-anchor="middle" font-size="13" fill="currentColor">3 m east</text>  
<text x="220" y="155" font-size="13" fill="currentColor">4 m north</text>  
<text x="120" y="140" text-anchor="end" font-size="13" fill="currentColor">sum: 5 m</text>  
<line x1="290" y1="250" x2="332" y2="250" stroke="currentColor" stroke-width="2" />  
<polygon points="340,250 330,245 330,255" fill="currentColor" />  
<line x1="290" y1="250" x2="290" y2="208" stroke="currentColor" stroke-width="2" />  
<polygon points="290,200 285,210 295,210" fill="currentColor" />  
<text x="342" y="268" text-anchor="middle" font-size="13" fill="currentColor">x̂</text>  
<text x="276" y="206" text-anchor="middle" font-size="13" fill="currentColor">ŷ</text>  
</svg>

Your feet covered 7 m of ground, yet you ended only 5 m from the start.

#### 2. Components: describing any arrow with two signed numbers

Choose two reference arrows of length 1, at right angles. These are **basis vectors**, the same idea as in linear algebra. Here $\hat x$ points east and $\hat y$ points north.

Any flat arrow can be built from some amount of $\hat x$ plus some amount of $\hat y$:

$$
\vec A = A_x\,\hat x + A_y\,\hat y
$$

The two amounts, $A_x$ and $A_y$, are the **components**. They carry the arrow's unit (m, m/s, and so on). The sign gives the direction: $A_x=-8$ m means 8 m **opposite** to $\hat x$, which is west.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 260" width="100%" style="max-width:420px" role="img">  
<title>A 10 m arrow at 36.9 degrees north of west split into components (svg_diagram)</title>  
<line x1="300" y1="220" x2="70" y2="220" stroke="`#2f7fd1`" stroke-width="3" stroke-dasharray="7 4" />  
<polygon points="60,220 72,214 72,226" fill="`#2f7fd1`" />  
<line x1="60" y1="220" x2="60" y2="50" stroke="`#d9730d`" stroke-width="3" stroke-dasharray="7 4" />  
<polygon points="60,40 54,52 66,52" fill="`#d9730d`" />  
<line x1="300" y1="220" x2="68" y2="46" stroke="`#2e9e5b`" stroke-width="3" />  
<polygon points="60,40 73.2,42.4 66,52" fill="`#2e9e5b`" />  
<path d="M255,220 A45,45 0 0,1 264,193" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="232" y="212" text-anchor="middle" font-size="13" fill="currentColor">36.9°</text>  
<text x="180" y="244" text-anchor="middle" font-size="13" fill="currentColor">Ax = −8.0 m</text>  
<text x="68" y="168" font-size="13" fill="currentColor">Ay = +6.0 m</text>  
<text x="196" y="118" font-size="13" fill="currentColor">A = 10 m</text>  
</svg>

You need to travel both ways between the arrow and its components.

**Arrow to components.** Use the angle $\theta$ between the arrow and the east-west line. The side next to the angle uses cosine, and the side across from it uses sine. Then attach signs by looking at where the arrow points.

$$
A_x = \pm A\cos\theta \qquad A_y = \pm A\sin\theta
$$

For the picture: $A_x=-10\cos 36.9^\circ=-8.0$ m and $A_y=+10\sin 36.9^\circ=+6.0$ m.

**Components to arrow.** Pythagoras gives the length, and inverse tangent gives the angle from the east-west line. Feed in the sizes without signs, then use the signs to name the direction.

$$
A=\sqrt{A_x^2+A_y^2} \qquad \theta=\tan^{-1}\left(\frac{\text{size of }A_y}{\text{size of }A_x}\right)
$$

For the picture: $\sqrt{(-8)^2+6^2}=10$ m and $\tan^{-1}(6/8)=36.9^\circ$. West and north signs give "36.9° north of west".

#### 3. Adding: tip to tail

To find $\vec A+\vec B$, put the tail (blunt end) of $\vec B$ on the tip (pointed end) of $\vec A$. The sum runs from the first tail to the last tip.

In numbers, add matching components:

$$
(\vec A+\vec B)_x = A_x+B_x \qquad (\vec A+\vec B)_y = A_y+B_y
$$

**Why this works:** moving east or west never changes how far north you are, and the reverse is also true. Each perpendicular direction keeps its own separate tally.

#### 4. Subtracting: the change arrow Δ

You already know that a change is $\Delta = \text{after} - \text{before}$. Arrows follow the same rule:

$$
\Delta\vec A = \vec A_{\text{after}} - \vec A_{\text{before}}
$$

This is the same statement as $\vec A_{\text{before}} + \Delta\vec A = \vec A_{\text{after}}$. So, graphically, draw "before" and "after" **from the same tail**. Then $\Delta\vec A$ runs from the **tip of before** to the **tip of after**.

Subtracting an arrow is also the same as adding its reverse: $-\vec B$ has the length of $\vec B$ and points the opposite way.

#### The invariant

Components on the same basis add and subtract like ordinary signed numbers. Magnitudes generally do not.

```mermaid
flowchart LR
  A["Arrows: size and direction"] -->|"cosine, sine, signs"| B["Signed x and y components"]
  B -->|"add or subtract x with x, y with y"| C["Result components"]
  C -->|"Pythagoras, inverse tangent, signs"| D["Result arrow: size and direction"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: adding two arrows

**Problem:** walk $\vec A$ = 10 m at 36.9° north of east, then $\vec B$ = 10 m at 53.1° north of west. Where do you end up?

**Step 1. Sketch first**, so you know which signs and roughly what size to expect. To solve it purely by drawing, use a scale such as 1 cm = 2 m, draw both arrows tip to tail with a protractor, then measure the sum.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 290" width="100%" style="max-width:400px" role="img">  
<title>Tip-to-tail sum of two 10 m arrows (svg_diagram)</title>  
<line x1="130" y1="260" x2="242" y2="176" stroke="`#2f7fd1`" stroke-width="3" />  
<polygon points="250,170 244,182 236.8,172.4" fill="`#2f7fd1`" />  
<line x1="250" y1="170" x2="165" y2="57" stroke="`#d9730d`" stroke-width="3" />  
<polygon points="160,50 172,56 162.4,63.2" fill="`#d9730d`" />  
<line x1="130" y1="260" x2="158.5" y2="60" stroke="`#2e9e5b`" stroke-width="3" />  
<polygon points="160,50 164.2,62.7 152.4,61" fill="`#2e9e5b`" />  
<text x="200" y="236" font-size="13" fill="currentColor">A: 10 m</text>  
<text x="215" y="102" font-size="13" fill="currentColor">B: 10 m</text>  
<text x="134" y="150" text-anchor="end" font-size="13" fill="currentColor">A + B</text>  
</svg>

**Step 2. Split each arrow**, because only components can be added directly.

| Arrow | x (east +) | y (north +) |
| --- | --- | --- |
| $\vec A$ | $+10\cos36.9^\circ=+8.0$ m | $+10\sin36.9^\circ=+6.0$ m |
| $\vec B$ | $-10\cos53.1^\circ=-6.0$ m | $+10\sin53.1^\circ=+8.0$ m |
| **Sum** | $+2.0$ m | $+14.0$ m |

**Step 3. Rebuild the arrow**, because the question asks where you end up.

$$
R=\sqrt{2.0^2+14.0^2}=14.1\text{ m} \qquad \theta=\tan^{-1}(14.0/2.0)=81.9^\circ
$$

The result is **14.1 m at 81.9° north of east**.

**Step 4. Check.** The answer points almost due north, matching the sketch. It is also shorter than $10+10=20$ m, as it must be for arrows that are not aligned.

#### Worked example 2: finding a change

**Problem:** a wind changes from 6.0 m/s east to 8.0 m/s north. What is $\Delta$?

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 275" width="100%" style="max-width:400px" role="img">  
<title>Change arrow from the tip of before to the tip of after (svg_diagram)</title>  
<line x1="110" y1="240" x2="250" y2="240" stroke="`#2f7fd1`" stroke-width="3" />  
<polygon points="260,240 248,234 248,246" fill="`#2f7fd1`" />  
<line x1="110" y1="240" x2="110" y2="50" stroke="`#d9730d`" stroke-width="3" />  
<polygon points="110,40 104,52 116,52" fill="`#d9730d`" />  
<line x1="260" y1="240" x2="116" y2="48" stroke="`#2e9e5b`" stroke-width="3" />  
<polygon points="110,40 122,46 112.4,53.2" fill="`#2e9e5b`" />  
<text x="185" y="262" text-anchor="middle" font-size="13" fill="currentColor">before: 6 m/s</text>  
<text x="102" y="145" text-anchor="end" font-size="13" fill="currentColor">after: 8 m/s</text>  
<text x="195" y="130" font-size="13" fill="currentColor">Δ: 10 m/s</text>  
</svg>

1. **Write components**, so direction is carried by signs: before $=(+6.0,\ 0)$ and after $=(0,\ +8.0)$ m/s.
2. **Take after minus before**, in that order, because a change describes what must be added to the starting arrow: $\Delta=(0-6.0,\ 8.0-0)=(-6.0,\ +8.0)$ m/s.
3. **Rebuild:** $\sqrt{6^2+8^2}=10$ m/s at $\tan^{-1}(8/6)=53.1^\circ$ north of west.
4. **Check** that before + Δ gives after: $(6-6,\ 0+8)=(0,\ 8)$. It does.

The magnitude grew by only 2 m/s, but the change arrow is 10 m/s long.

#### Faded practice

> [!question] Faded step A: addition  
> Three walks: $\vec A$ = 13 m at 22.6° north of east, $\vec B$ = 4.0 m west, $\vec C$ = 11 m south.  
> You are given $\vec A=(+12,\ +5.0)$ m. Write $\vec B$ and $\vec C$ in components, add all three, and state the result as a length and direction.

> [!check]- Answer & Why  
> $\vec B=(-4.0,\ 0)$ m and $\vec C=(0,\ -11)$ m. An arrow lying along one basis direction has zero component along the other.
>
> Sum: $(12-4+0,\ \ 5+0-11)=(+8.0,\ -6.0)$ m.
>
> Length $\sqrt{8^2+6^2}=10$ m, angle $\tan^{-1}(6/8)=36.9^\circ$. Positive x and negative y mean **36.9° south of east**.

> [!question] Faded step B: change  
> A cart moving at 3.0 m/s north ends up moving at 4.0 m/s west. Before $=(0,\ +3.0)$ m/s. Find $\Delta$ as a magnitude and direction.

> [!check]- Answer & Why  
> After $=(-4.0,\ 0)$ m/s, so $\Delta=(-4.0-0,\ \ 0-3.0)=(-4.0,\ -3.0)$ m/s.
>
> Magnitude 5.0 m/s, **36.9° south of west**. The change must remove all the northward part (hence south) and create the westward part (hence west).

#### Misconception repair

**Wrong idea 1: "Magnitudes add like ordinary numbers."** Take the same 3 m and 4 m walks in different arrangements:

| Arrangement | Length of the sum |
| --- | --- |
| Both east (parallel, same way) | 7 m |
| East, then north (right angle) | 5 m |
| East, then west (parallel, opposite ways) | 1 m |

Only the first arrangement gives $3+4$. For two arrows, the sum's length always lies between the difference and the total of their lengths, here between 1 m and 7 m.

**Wrong idea 2: "Equal lengths mean equal vectors."** 5 m/s east is $+5\,\hat x$ and 5 m/s west is $-5\,\hat x$. They have equal magnitudes but are **different vectors**, and they differ by 10 m/s. Two vectors are equal only when both length and direction match. Where you draw the arrow on the page does not matter.

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] 1. Explain the cause  
> Why can you add x-components as ordinary signed numbers, but not the magnitudes of two arbitrary arrows?

> [!check]- Answer & Why  
> All x-components lie along one line, so each either reinforces or cancels another, and its sign records which. The y-direction is perpendicular and has no effect on that tally. Arbitrary arrows point along different lines, so part of their lengths may act in different directions or cancel. Adding magnitudes throws that direction information away.

> [!question] 2. New situation: a bouncing puck  
> A puck moving at 10 m/s, 36.9° north of east, bounces off a wall that runs north-south. It leaves at 10 m/s, 36.9° north of west. Find the change arrow.

> [!check]- Answer & Why  
> Before $=(+8.0,\ +6.0)$ m/s and after $=(-8.0,\ +6.0)$ m/s.
>
> $\Delta=(-16,\ 0)$ m/s, so the change is **16 m/s due west**.
>
> Only the component pointing into the wall reversed. The component along the wall stayed the same, so it cancels in the subtraction. The magnitude was 10 m/s both times, yet the change is far from zero.

> [!question] 3. Work backwards  
> A robot drives 10 m at 53.1° south of east, then 3.0 m west. What single third drive returns it to its start?

> [!check]- Answer & Why  
> First drive $=(+6.0,\ -8.0)$ m and second $=(-3.0,\ 0)$ m, giving a total of $(+3.0,\ -8.0)$ m.
>
> Returning to the start means all three sum to zero, so the third drive is the reverse of that total: $(-3.0,\ +8.0)$ m.
>
> Length $\sqrt{73}=8.5$ m, angle $\tan^{-1}(8/3)=69.4^\circ$, direction **69.4° north of west**.
>
> Typing $8/(-3)$ into a calculator's inverse tangent gives $-69.4^\circ$, which would point south of east, exactly backwards. The ratio alone cannot tell opposite directions apart, so always check the component signs.

### Retention Anchors

**Core primitives**

- A vector is a magnitude plus a direction.
- Components are signed amounts along chosen basis vectors.
- A sum is drawn tip to tail.
- $\Delta$ is after minus before, drawn from the tip of before to the tip of after when both share a tail.

**Causal edges**

- Perpendicular basis directions do not affect each other → add each component separately.
- Components form the two short sides of a right triangle → Pythagoras and trigonometry convert both ways.
- A change in direction alone changes the components → $\Delta\vec A$ can be nonzero while the magnitude is constant.

**Boundary conditions**

- Magnitudes add directly only for parallel arrows pointing the same way.
- $\sqrt{A_x^2+A_y^2}$ requires perpendicular basis vectors.
- Add or subtract only the same kind of quantity, in the same units, on the same basis.
- Inverse tangent gives an angle, and the component signs tell you which way it faces.
