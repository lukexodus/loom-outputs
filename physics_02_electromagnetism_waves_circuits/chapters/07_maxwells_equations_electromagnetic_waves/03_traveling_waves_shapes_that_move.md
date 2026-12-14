## Traveling Waves: Shapes That Move

### Advance Organizer

**Where this fits.** Chapter 7 builds toward one claim: changing fields can sustain themselves and travel through empty space. Before Maxwell's equations can say that, you need a precise way to talk about *anything* that travels as a shape, whether it is a pulse on a rope, a ripple on a pond, or a sound in air. This unit supplies that language and uses only a rope.

**The problem it solves.** A moving shape depends on two things at once, position $x$ and time $t$. This unit shows how to write that as one compact expression, how to read it as a snapshot or as a stopwatch trace, and how its numbers (wavelength, frequency, speed) are tied together.

**Two quick refreshers.**

- *ch00.it07:* The chain rule for a scaled input says that the rate of $\sin(ku)$ with respect to $u$ is $k\cos(ku)$, because the scale factor comes out front.
- *ch00.it13:* A sinusoid $A\sin(\omega t + \phi)$ has amplitude $A$, angular frequency $\omega$ (radians per second), and phase $\phi$. Its rate of change is a cosine, which leads by a quarter cycle.

**New terms, defined as they appear.** A *pulse* is a single bump. The *medium* is the stuff the wave travels through (the rope). *Transverse* means the medium moves perpendicular to the direction the wave travels.

> [!question] Entry Prediction  
> A long rope lies on the floor, and you tie a bright knot 3 m from your hand. You flick your hand up and down once, quickly, and a bump runs down the rope. Commit to answers for these three questions before reading on.
>
> 1. Where does the knot end up after the bump passes it: still near the 3 m mark, or carried far down the rope?
> 2. Next time you flick *twice as fast*. Does the bump travel faster, slower, or at the same speed?
> 3. What does flicking faster change about the bump?
>
> > [!check]- Answer & Why
> >
> > 1. The knot stays near 3 m. It lifts and drops as the bump passes, and the rope's material does not travel with the pulse. What travels is the *shape*.
> > 2. The speed is the same. It is set by the rope itself (how tight it is, how heavy per metre), not by how you flick.
> > 3. A faster flick makes a *narrower* bump. The bump's length is its speed times the flick duration. At 10 m/s, a 0.1 s flick makes a bump 1 m long, and a 0.05 s flick makes one 0.5 m long.
>
> The rest of the unit makes these three answers precise.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1 (Concrete): a pulse you can track

Suppose the bump on the rope is shaped like $y = \dfrac{1}{1+x^2}$ at the instant $t=0$. Here $y$ is the rope's height in metres and $x$ is position along the rope in metres. The peak (height 1 m) is at $x=0$. The bump moves right at $v = 2\ \text{m/s}$.

**Worked Example 1: where is the shape at later times?**

*Goal:* find a single formula $y(x,t)$ that gives the height at any place and time.

1. **Track the peak.** At time $t$ the peak has traveled a distance $vt$ to the right, so it sits at $x = vt$. That is $x=0$ at $t=0$, $x=2$ m at $t=1$ s, and $x=4$ m at $t=2$ s.
2. **Ask what the new shape is.** The whole bump is the old bump slid right by $vt$. A point at position $x$ now has the height that the point $vt$ *to its left* had before. Heights come from the *old* position $x - vt$.
3. **Write it.** Put the old shape's formula in terms of that old position:

$$
y(x,t) = \frac{1}{1+(x-vt)^2}
$$

4. **Check.** At $t=0$ it gives $\frac{1}{1+x^2}$, the original shape. At $x = vt$ the denominator is $1$, so $y=1$, the peak. Both checks pass.

#### Step 2 (Representational): the same pulse, two snapshots

(svg_diagram) Two snapshots of one pulse, drawn in dashed and solid outline:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 150" role="img" aria-labelledby="t1 d1" width="100%">  
 <title id="t1">(svg_diagram) Pulse sliding right without changing shape</title>  
 <desc id="d1">A bump centered at x = 0 at t = 0 (dashed) and the identical bump centered at x = 2 m at t = 1 s (solid). The horizontal scale is 50 pixels per metre.</desc>  
 <line x1="20" y1="100" x2="400" y2="100" stroke="currentColor" stroke-width="1" />  
 <path d="M60 100 C85 100,85 40,100 40 C115 40,115 100,140 100" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
 <path d="M160 100 C185 100,185 40,200 40 C215 40,215 100,240 100" fill="none" stroke="currentColor" stroke-width="2" />  
 <line x1="100" y1="25" x2="196" y2="25" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
 <text x="122" y="18" font-size="12" fill="currentColor">vΔt = 2 m</text>  
 <text x="60" y="122" font-size="12" fill="currentColor">t = 0 s (dashed)</text>  
 <text x="160" y="122" font-size="12" fill="currentColor">t = 1 s (solid)</text>  
 <text x="90" y="140" font-size="12" fill="currentColor">x = 0</text>  
 <text x="190" y="140" font-size="12" fill="currentColor">x = 2 m</text>  
</svg>

| Time $t$ (s) | Peak position $x = vt$ (m) | Peak height (m) |
| --- | --- | --- |
| 0 | 0 | 1 |
| 1 | 2 | 1 |
| 2 | 4 | 1 |

The position changes and the height and shape do not.

> [!question] Optional experiment: let a script find the peak
>
> 
>
```python
v = 2.0
def f(u): return 1 / (1 + u * u)
for t in (0, 1, 2):
    peak_x = max((x / 10 for x in range(-100, 101)), key=lambda x: f(x - v * t))
    print(t, peak_x)
```
>
> Predict the three printed lines before running it.
>
> > [!check]- Answer & Why  
> > It prints `0 0.0`, `1 2.0`, `2 4.0`. The script scans positions from −10 m to +10 m in steps of 0.1 m and keeps the one where $f(x-vt)$ is largest. That is where $x - vt = 0$, so the peak sits at $x=vt$.

#### Step 3 (Abstract): the invariant rule

Any shape that slides rightward at speed $v$ without changing has the form

$$
y(x,t) = f(x - vt).
$$

A shape sliding *left* is $f(x+vt)$. The function $f$ can be anything (a bump, a sine, a sawtooth). Only the combination $x - vt$ matters.

---

### Wavelength, Frequency, and the Phase $kx - \omega t$

Now let $f$ be a sinusoid, a repeating wiggle. This is the wave you get by shaking a rope end up and down steadily.

**Two ways to look at it.**

- **Freeze time** (a photograph). The rope shows repeating hills and valleys. The distance between neighboring identical points, such as crest to crest, is the **wavelength** $\lambda$ (metres).
- **Freeze position** (watch one spot). One piece of rope bobs up and down. The time for one full bob is the **period** $T$ (seconds). The **frequency** is $f_{\text{freq}} = 1/T$, the number of bobs per second (hertz). To avoid clashing with the shape function $f$, this unit writes frequency as $\nu$ or spells it out.

**Why $v = \lambda\nu$.** In one period, the wave pattern slides forward exactly one wavelength: the crest that was at $x_0$ is replaced by the next crest, one $\lambda$ behind it. So

$$
v = \frac{\lambda}{T} = \lambda\nu.
$$

**Packaging into radians.** The radian is arc length over radius, so one full turn is $2\pi$ radians. A full cycle of a sine takes its argument through $2\pi$.

- The **wave number** $k = \dfrac{2\pi}{\lambda}$ (rad/m) says how many radians of phase you pick up per metre.
- The **angular frequency** is $\omega = 2\pi\nu = \dfrac{2\pi}{T}$ (rad/s).

Write the sinusoid as $y = A\sin\big(k(x - vt)\big) = A\sin(kx - \omega t)$ with $\omega = kv$. The argument $kx - \omega t$ is the **phase**, the "dial reading" of the sine.

**Why $v = \omega/k$ follows.** Follow one crest. A crest is a spot where the phase stays at one fixed value, so $kx - \omega t = \text{const}$. Solving for position gives $x = \dfrac{\omega}{k}t + \text{const}$, a point moving at speed $\omega/k$. That equals $\dfrac{2\pi\nu}{2\pi/\lambda} = \lambda\nu$, matching the photograph-and-stopwatch argument.

---

### Rate in $x$ Versus Rate in $t$

A wave has two slopes, depending on which variable you hold still. A curly d, as in $\partial y/\partial x$, only reminds you that the other variable is frozen.

```mermaid
flowchart TD
  W["y = f(x − vt)"] --> S["Freeze t: photograph"]
  W --> P["Freeze x: watch one spot"]
  S --> SX["Slope of the rope shape: ∂y/∂x"]
  P --> PT["Up-down velocity of that rope piece: ∂y/∂t"]
  SX --> R["Link: ∂y/∂t = −v · ∂y/∂x"]
  PT --> R
```

**Worked Example 2: the numbers for a steady rope wave.** A rope is shaken at $\nu = 5\ \text{Hz}$ and the crests in a photograph are $\lambda = 0.8\ \text{m}$ apart. The amplitude is $A = 0.02\ \text{m}$.

1. **Speed:** $v = \lambda\nu = 0.8 \times 5 = 4\ \text{m/s}$.
2. **Wave number:** $k = 2\pi/0.8 \approx 7.85\ \text{rad/m}$.
3. **Angular frequency:** $\omega = 2\pi \times 5 \approx 31.4\ \text{rad/s}$.
4. **Consistency check:** $\omega/k = 31.4/7.85 = 4\ \text{m/s}$, matching step 1.
5. **Equation** for a rightward wave: $y = 0.02\sin(7.85\,x - 31.4\,t)$.
6. **Rate in $x$** (slope of the photograph) at $x=0,\ t=0$: by the chain rule, $\partial y/\partial x = 0.02 \times 7.85\cos(0) = 0.157$ (metres per metre, so unitless).
7. **Rate in $t$** (velocity of the rope piece at $x=0$): $\partial y/\partial t = -0.02 \times 31.4 \cos(0) = -0.628\ \text{m/s}$.
8. **Ratio:** $\dfrac{-0.628}{0.157} = -4 = -v$.

The ratio $-v$ is general for any $f(x-vt)$. Slope in $t$ is $-v$ times slope in $x$ because the chain rule pulls out the inner rates, $+1$ for $x$ and $-v$ for $t$.

**What the sign means.** Take the rightward pulse from Example 1. Ahead of the peak the shape slopes *down* as $x$ increases (negative slope), so $\partial y/\partial t = -v \times (\text{negative}) > 0$. The rope piece ahead of the peak is *rising*, because the peak is about to arrive.

> [!question] Faded Example 1  
> A rope wave is $y = 0.03\sin(4\pi x - 8\pi t)$, with $x$ in metres and $t$ in seconds. Find (a) $k$ and $\lambda$, (b) $\omega$ and the frequency $\nu$, (c) $v$ two ways, and (d) the direction of travel.
>
> > [!check]- Answer & Why  
> > (a) Matching $kx$ gives $k = 4\pi\ \text{rad/m}$, so $\lambda = 2\pi/k = 0.5\ \text{m}$. (b) Matching $\omega t$ gives $\omega = 8\pi\ \text{rad/s}$, so $\nu = \omega/2\pi = 4\ \text{Hz}$. (c) $v = \lambda\nu = 0.5\times4 = 2\ \text{m/s}$ and $\omega/k = 8\pi/4\pi = 2\ \text{m/s}$, so the two ways agree. (d) The phase is $kx - \omega t$ with a minus sign, which is the $f(x - vt)$ form, so the wave moves toward $+x$. A crest where the phase is constant must have $x$ growing as $t$ grows.

> [!question] Faded Example 2  
> A pulse is $y = \dfrac{1}{1+(x+3t)^2}$, with $x$ in metres and $t$ in seconds. (a) Which way does it go, and how fast? (b) Where is the peak at $t=2\ \text{s}$? (c) At a spot just to the *left* of the peak, is the rope rising or falling at that instant?
>
> > [!check]- Answer & Why  
> > (a) The form is $f(x+vt)$ with $v=3$, so it moves left at 3 m/s. (b) The peak is where $x+3t=0$, so $x=-6\ \text{m}$ at $t=2$ s. (c) Left of the peak is the side *behind*... not so: the pulse moves left, so the left side is the *front*. The front slopes upward toward the peak as $x$ increases, so the slope in $x$ is positive. For a left-mover, $\partial y/\partial t = +v\,\partial y/\partial x$, which is positive. The rope is *rising* there, because the peak is arriving.

---

### First-Principles Mechanism & Misconceptions

**Why does the shape travel while the material does not?** Each piece of rope is tied to its neighbors. When one piece is lifted, it pulls on the next, which lifts that one a moment later, and so on. Every piece only does a local up-and-down motion, and the *timing* of when each piece reaches its peak shifts steadily along the rope. That shifting pattern of timing is the wave.

Setting $x = x_0$ fixed in $y = A\sin(kx - \omega t)$ gives $y = A\sin(kx_0 - \omega t)$, a plain oscillation in time at fixed location. Nothing in the formula moves any rope piece sideways along the rope.

#### Misconception 1: "The medium travels along with the wave"

**Predict.** A cork floats on a rope-like ripple moving right at 2 m/s. After 10 s, where is the cork?

> [!question] Commit to an answer.
>
> > [!check]- Answer & Why  
> > It is still near where it started, having bobbed up and down several times. The *crest* moved 20 m, but the cork only followed the local vertical oscillation. At fixed $x_0$ the formula gives a height that repeats with period $T$, and $x_0$ never changes.

**Refute.** The tempting picture is a conveyor belt, where objects ride along with the motion. Compare a wave to a bucket brigade: the buckets stay with their people, while the *delivery of water* moves down the line. A traveling wave transmits a pattern and energy, not the parcel of material.

**Repair.** Two velocities, never to be confused:

- **Wave speed** $v$: how fast the *shape* moves along $x$. It is the same for every piece.
- **Piece velocity** $\partial y/\partial t$: how fast one rope piece moves up and down. It varies with place and time, and its maximum is $\omega A$.

In Worked Example 2, $v = 4\ \text{m/s}$ but the largest piece speed is $\omega A = 31.4\times0.02 = 0.628\ \text{m/s}$.

#### Misconception 2: "Raising the source frequency makes the wave travel faster"

**Predict.** A rope has $v = 20\ \text{m/s}$. You shake it at 5 Hz, then at 10 Hz. What changes?

> [!question] Commit to an answer.
>
> > [!check]- Answer & Why  
> > Only the wavelength changes. Using $\lambda = v/\nu$, at 5 Hz it is 4 m and at 10 Hz it is 2 m. The speed stays at 20 m/s. The rope's properties set $v$, so shaking faster just packs *more crests into each metre*.

**Refute.** Shaking faster does not push the wave along faster. Think of a conveyor belt moving at a fixed speed: loading boxes onto it more often makes boxes closer together, not the belt faster.

**Repair.** Use the triple $v=\lambda\nu$ as a budget. The medium fixes $v$, the source fixes $\nu$, and $\lambda$ is whatever remains.

#### Boundary conditions: when does $f(x-vt)$ fail?

The rule assumes the shape moves *without changing*, which needs a **non-dispersive** medium. That means one in which every wiggle size travels at the same speed. If wiggles of different wavelength traveled at different speeds, a pulse would spread and smear as it moves, and no single $v$ would describe it. Real ropes also lose a little energy to friction, so the bump slowly shrinks. The rule is an excellent model when spreading and friction are small, and it is the right model for the cases in this chapter.

---

### Contrasting Cases

| Case | Formula | What moves along $x$ | What stays at its place | Fits $f(x-vt)$? |
| --- | --- | --- | --- | --- |
| Rope pulse, rightward | $\dfrac{1}{1+(x-2t)^2}$ | Peak and shape, at 2 m/s | Each rope piece's $x$ | Yes, $v=+2$ |
| Left-moving rope wave | $0.1\sin(3x+6t)$ | Crests, at 2 m/s leftward | Each rope piece's $x$ | Yes, as $f(x+vt)$ with $v=2$ |
| Sound in air, 440 Hz | pressure pattern $\propto\sin(kx-\omega t)$ | Compressions, at about 343 m/s | Each air molecule's average position | Yes, with $\lambda = 343/440 \approx 0.78$ m |
| **Non-example:** buckets on a belt | position of a bucket $=x_0+vt$ | *The objects themselves* | Nothing | No, this is transport, not a wave |
| **Non-example:** $0.1\sin(3x)\cos(6t)$ | zeros stay at fixed $x$ | Nothing (stays in place, swelling and shrinking) | Zeros at $x=0,\ \pi/3,\dots$ | No, no $x-vt$ combination |

**Notes on the cases.** In sound, air molecules move back and forth *along* the direction of travel (called **longitudinal** motion), while the rope moves across it. The pattern still travels at $v=\lambda\nu$ without the air itself drifting. The final non-example has the time and space parts multiplied apart, so the pattern never slides; the crest-follow test fails because no spot has a constant phase moving along $x$.

**The discriminating question.** Does some point of constant shape (a peak, a zero, a crest) move steadily along $x$? If yes, it is a traveling wave. If its position stays fixed, it is not.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why replacing $x$ with $x - vt$ in a function makes its graph slide *right*. Use the peak of a bump in your explanation.
>
> > [!check]- Answer & Why  
> > If the original bump peaks where its input is $0$, the new bump peaks where $x - vt = 0$, which is $x = vt$. That position increases with time, so the peak moves right at speed $v$. Every other point of the shape moves with it, so the whole shape slides without changing.

> [!question] 2. Discrimination  
> For each, state whether it is a traveling wave of fixed shape. If so, give direction and speed.  
> (a) $y = 0.1\sin(3x+6t)$  
> (b) $y = 0.1\sin(3x)\cos(6t)$  
> (c) $y = e^{-(x-5t)^2}$  
> (d) "Doubling the frequency of a rope shaker doubles the wave speed."
>
> > [!check]- Answer & Why  
> > (a) Yes. It equals $0.1\sin\big(3(x+2t)\big)$, a **left-mover at 2 m/s**. (b) No. The $x$ and $t$ parts are separate factors, so the zeros never move. (c) Yes. It is a bump moving **right at 5 m/s**. (d) False, since $v$ is set by the medium. Doubling $\nu$ halves $\lambda$ and leaves $v$ the same.

> [!question] 3. Novel transfer  
> A cork on a lake bobs up and down 12 times in 30 s. Neighboring wave crests are 5.0 m apart. The bobbing amplitude is $A = 0.30\ \text{m}$. Find (a) the wave speed, (b) $k$ and $\omega$ and a check that $\omega/k=v$, (c) an equation for a wave moving toward $+x$, and (d) the cork's maximum vertical speed.
>
> > [!check]- Answer & Why  
> > (a) $\nu = 12/30 = 0.40\ \text{Hz}$ and $\lambda=5.0\ \text{m}$, so $v = \lambda\nu = 2.0\ \text{m/s}$. (b) $k = 2\pi/5.0 \approx 1.26\ \text{rad/m}$, $\omega = 2\pi(0.40)\approx 2.51\ \text{rad/s}$, and $\omega/k \approx 2.0\ \text{m/s}$ ✓. (c) $y = 0.30\sin(1.26\,x - 2.51\,t)$. (d) The cork's peak up-down speed is $\omega A = 2.51\times0.30 \approx 0.75\ \text{m/s}$. It is **not** the 2.0 m/s wave speed. This is the two-velocities distinction in action.

> [!question] 4. Spiral link (ch00.it04 and ch00.it13)  
> Fix $x=0$ in $y = A\sin(kx-\omega t)$. (a) Write the cork-at-a-spot motion $y(t)$. (b) Show that its rate of change in time is a cosine and that its rate of *that* has the form $y'' = -\omega^2 y$. (c) When the piece is passing through $y=0$, is its speed largest or smallest, and what is its acceleration?
>
> > [!check]- Answer & Why  
> > (a) $y(t) = A\sin(-\omega t) = -A\sin\omega t$. (b) The first rate, by the chain rule for a scaled input, is $-A\omega\cos\omega t$, a cosine that leads the sine by a quarter cycle. The second rate is $A\omega^2\sin\omega t = -\omega^2\,y$. This is exactly the simple-harmonic-motion equation from ch00.it13, because each rope piece is a small oscillator. (c) At $y=0$ the cosine is $\pm1$, so the speed is **largest** ($\omega A$) while the acceleration $-\omega^2 y$ is **zero**.

---

### Retention Anchors

**Lean primitives.**

- A traveling shape is $y=f(x-vt)$ (rightward) or $f(x+vt)$ (leftward). Sliding means replacing $x$ by $x\mp vt$.
- $\lambda$ is crest-to-crest in a photograph, and $T$ is one bob at a fixed spot.
- $v=\lambda\nu = \omega/k$, with $k=2\pi/\lambda$ and $\omega=2\pi\nu$.
- The phase $kx-\omega t$ stays constant along a moving crest, which is why the crest speed is $\omega/k$.

**Causal edges.**

- The medium's properties (tightness, mass per length) $\to$ the speed $v$.
- The source $\to$ the frequency $\nu$.
- $v$ and $\nu$ together $\to$ the wavelength $\lambda=v/\nu$.
- Rate in $t$ equals $-v\times$ rate in $x$ for $f(x-vt)$, so the up-down piece velocity comes from the slope of the shape.

**Refuted misconceptions.**

- ✗ "The medium rides along with the wave." ✓ Each piece oscillates in place, and only the pattern travels.
- ✗ "Higher source frequency means faster wave." ✓ $v$ is fixed by the medium, and higher $\nu$ means shorter $\lambda$.

**Boundary.** An unchanging shape assumes a non-dispersive, low-loss medium.

**Next.** ch07.it04 (*From Maxwell to Light*) builds on this wave language.
