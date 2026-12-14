## Phasors: Sinusoids as Rotating Arrows

### Advance Organizer

**Goal.** By the end of this unit you can add two same-frequency sinusoids, such as $3\sin(\omega t)$ and $4\sin(\omega t + 90^\circ)$, without sketching a messy plot. You turn each into an arrow, add the arrows like vectors, and read the answer off the result. You will also be able to say which wave "leads" and which "lags."

**What you already have (one-line refreshers):**

- **Vectors (ch00.it03).** An arrow has a length and a direction. You add arrows tip-to-tail, or by adding their $x$-components and $y$-components separately.
- **Oscillation (ch00.it13).** A sinusoid $A\sin(\omega t + \varphi)$ has amplitude $A$, angular frequency $\omega$ (in rad/s), and phase $\varphi$. The phase says where in its cycle the wave is at $t = 0$.
- **Alternating sources and RMS (ch06.it01).** An AC source's voltage swings sinusoidally. Its RMS value is its peak divided by $\sqrt{2}$.

**Three new ideas (all of them introduced here):**

1. **Phasor** (*phase* + *vector*): a rotating arrow whose vertical shadow is a sinusoid.
2. **Phase lead and lag**: which of two waves reaches its peak earlier.
3. **Adding same-frequency sinusoids as vectors.**

**When to use this procedure.** Use it when two or more sinusoidal voltages (or other sinusoidal quantities) share one frequency and you need their sum. Series sources, where the loop rule says the voltages add, are the first example.

> [!question] Entry Prediction  
> Two AC sources are connected in series. By the loop rule, the total voltage is $v = v_A + v_B$ at every instant.
>
> - Source A: $v_A = 3\sin(\omega t)$ volts.
> - Source B: $v_B = 4\sin(\omega t + 90^\circ)$ volts. B reaches each of its peaks a quarter of a cycle *before* A reaches its own.
>
> What is the largest value the total voltage $v$ ever reaches?
>
> (a) 7 V (b) 5 V (c) 1 V (d) Cannot be known without plotting.
>
> Commit to an answer and a one-sentence reason before opening the key.

> [!check]- Answer & Why  
> **(b) 5 V.** The naive move is to add the peaks, $3 + 4 = 7$. That would only work if both waves peaked at the same instant. Here they peak a quarter cycle apart, so when one is at its maximum the other is at zero, and the two are never at their maxima together. The total peaks below 7 V. Neither the peak sum nor the difference ($4 - 3 = 1$, which would need opposite peaks) is the answer. The rest of this unit shows why the answer is exactly 5, using the 3-4-5 right triangle.

### Conceptual Why + Worked Example

#### Concrete first: the shadow of a clock hand

Picture a clock hand of length 3 sweeping counter-clockwise around its pivot. A lamp far to the side casts the hand's tip onto a vertical wall, so the shadow slides up and down. Measure the angle $\theta$ from the horizontal (the "3 o'clock" direction). The height of the tip above the pivot is $3\sin\theta$.

| Hand angle $\theta$ | Shadow height $3\sin\theta$ |
| --- | --- |
| $0^\circ$ | $0$ |
| $30^\circ$ | $1.5$ |
| $90^\circ$ | $3$ (top of the swing) |
| $150^\circ$ | $1.5$ |
| $180^\circ$ | $0$ |
| $270^\circ$ | $-3$ (bottom of the swing) |

The shadow's heights are exactly the values of the sinusoid $3\sin\theta$, signed numbers that swing between $+3$ and $-3$. If the hand turns at a steady rate, $\theta = \omega t + \varphi$, and the shadow height is $3\sin(\omega t + \varphi)$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 280 200" role="img" aria-label="(svg_diagram) Rotating arrow and its vertical shadow" style="max-width:100%;height:auto;font-family:sans-serif;font-size:11px">  
 <title>(svg_diagram) A phasor of length A at angle ωt+φ; its vertical projection is the sinusoid</title>  
 <circle cx="100" cy="100" r="60" fill="none" stroke="currentColor" stroke-opacity="0.35" />  
 <line x1="100" y1="100" x2="170" y2="100" stroke="currentColor" stroke-dasharray="3 3" stroke-opacity="0.6" />  
 <line x1="100" y1="100" x2="146" y2="61.4" stroke="currentColor" stroke-width="2" marker-end="url(#ah1)" />  
 <line x1="146" y1="61.4" x2="215" y2="61.4" stroke="currentColor" stroke-dasharray="3 3" stroke-opacity="0.6" />  
 <line x1="215" y1="30" x2="215" y2="170" stroke="currentColor" stroke-width="1.5" />  
 <line x1="215" y1="100" x2="225" y2="100" stroke="currentColor" />  
 <circle cx="215" cy="61.4" r="4" fill="currentColor" />  
 <path d="M 125 100 A 25 25 0 0 0 122 88" fill="none" stroke="currentColor" />  
 <text x="128" y="94">ωt+φ</text>  
 <text x="108" y="72">A</text>  
 <text x="222" y="65">shadow</text>  
 <text x="228" y="104">0</text>  
 <text x="130" y="185">shadow height = A sin(ωt+φ)</text>  
</svg>

#### The idea, named

A **phasor** is this rotating arrow, drawn as a "freeze-frame" at one reference moment. Its **length** is the sinusoid's peak amplitude $A$. Its **angle** at the freeze-frame is the phase $\varphi$. Its **projection** (its vertical shadow) is the actual voltage. The arrow turns counter-clockwise at $\omega$.

**Phase lead and lag.** Take two phasors, where B sits $90^\circ$ counter-clockwise from A. As both rotate counter-clockwise, B's tip reaches the top first. B **leads** A by $90^\circ$, and A **lags** B by $90^\circ$. In time, the lead is $\Delta t = \Delta\varphi/\omega$. At 60 Hz, $\omega = 2\pi(60) \approx 377$ rad/s. A $90^\circ$ lead is a quarter of the 16.7 ms period, so $\Delta t \approx 4.2$ ms.

#### Why adding arrows works

1. Each wave is the **vertical component** of its own arrow.
2. From vectors you know that the vertical component of a sum equals the sum of the vertical components. So the sum of the two waves is the vertical component of the **sum of the two arrows**.
3. Both arrows turn at the same $\omega$, so the angle between them never changes. The two-arrow shape rotates as a rigid object, and the sum arrow has a fixed length and a fixed angle.
4. So the total is a sinusoid at the same $\omega$. Its amplitude is the sum arrow's length, and its phase is the sum arrow's angle.

Step 3 is where **same frequency** is essential. If the arrows turned at different rates, the shape would keep changing.

#### Worked example: $3\sin(\omega t) + 4\sin(\omega t + 90^\circ)$

**Step 1. Draw each wave's arrow at the freeze-frame $\omega t = 0$.** Arrow A has length 3 at angle $0^\circ$. Arrow B has length 4 at angle $90^\circ$. *Why:* the angle of each arrow is that wave's phase $\varphi$.

**Step 2. Resolve into components.**

- A: $(3\cos 0^\circ,\ 3\sin 0^\circ) = (3,\ 0)$
- B: $(4\cos 90^\circ,\ 4\sin 90^\circ) = (0,\ 4)$

*Why:* components make the addition plain arithmetic, with no angle-between-arrows geometry to get wrong.

**Step 3. Add component by component.** Sum $= (3 + 0,\ 0 + 4) = (3,\ 4)$.

**Step 4. Convert back to length and angle.**

- Length: $\sqrt{3^2 + 4^2} = 5$.
- Angle: $\tan^{-1}(4/3) = 53.13^\circ$.

*Why:* the length is the new amplitude, and the angle is the new phase.

**Step 5. Write the result.** $v = 5\sin(\omega t + 53.13^\circ)$ volts.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 260 200" role="img" aria-label="(svg_diagram) Phasor addition of 3 and 4 at 90 degrees" style="max-width:100%;height:auto;font-family:sans-serif;font-size:11px">  
 <title>(svg_diagram) Tip-to-tail addition: A (3 at 0°) plus B (4 at 90°) gives 5 at 53.13°</title>  
 <line x1="50" y1="170" x2="140" y2="170" stroke="currentColor" stroke-width="2" marker-end="url(#ah2)" />  
 <line x1="50" y1="170" x2="50" y2="50" stroke="currentColor" stroke-width="2" marker-end="url(#ah2)" />  
 <line x1="140" y1="170" x2="140" y2="50" stroke="currentColor" stroke-dasharray="4 3" stroke-opacity="0.6" />  
 <line x1="50" y1="50" x2="140" y2="50" stroke="currentColor" stroke-dasharray="4 3" stroke-opacity="0.6" />  
 <line x1="50" y1="170" x2="140" y2="50" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah2)" />  
 <path d="M 80 170 A 30 30 0 0 0 68 146" fill="none" stroke="currentColor" />  
 <text x="84" y="162">53.13°</text>  
 <text x="85" y="188">A = 3 at 0°</text>  
 <text x="6" y="115">B = 4</text>  
 <text x="6" y="127">at 90°</text>  
 <text x="150" y="105">sum: 5 at 53.13°</text>  
</svg>

**Step 6. Check at two instants (the plotted-sum check, done by hand).**

- At $\omega t = 0$: $v_A + v_B = 0 + 4 = 4$. Formula: $5\sin 53.13^\circ = 5(0.8) = 4$. ✓
- At $\omega t = 90^\circ$: $v_A + v_B = 3 + 4\sin 180^\circ = 3$. Formula: $5\sin 143.13^\circ = 5(0.6) = 3$. ✓

The units are volts throughout, so the dimensional check passes.

#### Run it: does the plotted sum really peak at 5?

```python
import math

best_val, best_deg = -1.0, 0.0
for tenth in range(3600):            # 0.0 to 359.9 degrees
    deg = tenth / 10
    th = math.radians(deg)
    vA = 3 * math.sin(th)
    vB = 4 * math.sin(th + math.pi / 2)
    total = vA + vB
    if total > best_val:
        best_val, best_deg = total, deg

print(f"peak of sum = {best_val:.3f} at wt = {best_deg:.1f} deg")
```

Expected output: `peak of sum = 5.000 at wt = 36.9 deg`.

The loop samples the sum at 3600 angles, then reports the largest value and where it occurred. The peak is 5, not 7. It occurs at $\omega t \approx 36.9^\circ$, which equals $90^\circ - 53.13^\circ$. That is where $\sin(\omega t + 53.13^\circ)$ equals 1, so the phasor answer matches the brute-force plot.

#### Misconception refuted: "A phasor points in a real direction in space"

The arrow's angle is a **phase**, a point in the wave's *timing cycle*. It is not a compass direction in the room or along the wire. A voltage on a wire is a single signed number at each instant, which is a scalar with no spatial direction. The phasor plane is a drawing board where we borrow the geometry of arrows because the *arithmetic* is identical. The $90^\circ$ between A and B means "a quarter cycle apart in time," not "perpendicular wires."

### Faded Example

Same procedure, with fewer steps given.

> [!question] Faded Example: two equal sources, $120^\circ$ apart  
> Two sources in series: $v_1 = 10\sin(\omega t)$ and $v_2 = 10\sin(\omega t + 120^\circ)$ volts. Find the total as a single sinusoid.
>
> **Step 1 (given).** Arrow 1 has length 10 at $0^\circ$. Arrow 2 has length 10 at $120^\circ$. Arrow 2 leads arrow 1 by $120^\circ$.
>
> **Step 2 (partly given).** Components:
>
> - Arrow 1: $(10,\ 0)$.
> - Arrow 2: $(10\cos 120^\circ,\ 10\sin 120^\circ) = (\;?\;,\ \;?\;)$. Use $\cos 120^\circ = -0.5$ and $\sin 120^\circ \approx 0.866$.
>
> **Step 3 (yours).** Add the components.
>
> **Step 4 (yours).** Find the length and angle of the sum.
>
> **Step 5 (yours).** Write $v(t)$, then check it at $\omega t = 0$.
>
> Also predict: should the answer be closer to $20$ or to $0$? Why?

> [!check]- Answer & Why  
> **Step 2:** Arrow 2 $= (-5,\ 8.66)$.
>
> **Step 3:** Sum $= (10 - 5,\ 0 + 8.66) = (5,\ 8.66)$.
>
> **Step 4:** Length $= \sqrt{25 + 75} = \sqrt{100} = 10$. Angle $= \tan^{-1}(8.66/5) = 60^\circ$.
>
> **Step 5:** $v = 10\sin(\omega t + 60^\circ)$ V. Check at $\omega t = 0$: $v_1 + v_2 = 0 + 10(0.866) = 8.66$, and $10\sin 60^\circ = 8.66$. ✓
>
> **Prediction:** Neither extreme. The arrows are $120^\circ$ apart, so they partly cancel. Two equal arrows $120^\circ$ apart plus their sum form an equilateral triangle, so the sum has the same length as each arrow (10). The sum's phase is halfway between $0^\circ$ and $120^\circ$, which is $60^\circ$. Adding peaks ($10 + 10 = 20$) would double the true value.

### Boundary Conditions & Failure Modes

The general rule for two arrows of lengths $A$ and $B$ separated by phase gap $\Delta\varphi$ follows from the same components. The sum has $x = A + B\cos\Delta\varphi$ and $y = B\sin\Delta\varphi$, so

$$
R^2 = A^2 + B^2 + 2AB\cos\Delta\varphi.
$$

| Phase gap $\Delta\varphi$ | Sum amplitude $R$ | For $A=3,\ B=4$ |
| --- | --- | --- |
| $0^\circ$ (in step) | $A + B$ | 7 |
| $90^\circ$ | $\sqrt{A^2 + B^2}$ | 5 |
| $180^\circ$ (opposite) | $\lvert A - B\rvert$ | 1 |

The arithmetic sum is only the *special case* $\Delta\varphi = 0$. That is why the 7 V answer in the entry prediction fails.

**Where the procedure breaks:**

- **Different frequencies.** At $\omega$ and $2\omega$ the arrows turn at different rates, so the angle between them keeps changing. The sum is not a single sinusoid and no fixed sum arrow exists.
- **Products and squares.** The shadow of an arrow is linear, so sums work. A product such as $\sin\theta\cdot\sin\theta$ contains a component at frequency $2\omega$, so you cannot multiply arrows to get it. Phasors handle linear sums, not instantaneous power.
- **Not yet steady.** Right after a switch closes, extra decaying terms (like the exponentials in RC and RL transients) are present. One rotating arrow describes only the steady, repeating part.
- **Mixed conventions.** If one wave is written with $\sin$ and another with $\cos$, convert one first (for example $\cos\theta = \sin(\theta + 90^\circ)$). Whether you project onto the vertical or horizontal axis, apply the same rule to every wave. The amplitude of the sum does not change, and every phase shifts by the same amount.
- **Mixed amplitude units.** Make every arrow length a peak value, or make every one an RMS value. Do not mix them.
- **Degrees versus radians.** Set your calculator to match the angles you type.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A: a lagging source  
> Two sources are in series: $v_1 = 6\sin(\omega t)$ V and $v_2 = 8\sin(\omega t - 90^\circ)$ V.
>
> (a) Which source leads, and by how many degrees?  
> (b) Write the total as $V\sin(\omega t + \varphi)$ with $V$ and $\varphi$ found from components.  
> (c) What wrong peak would you get by adding amplitudes?  
> (d) Check your formula at $\omega t = 0$.

> [!check]- Answer & Why  
> **(a)** Source 1 leads source 2 by $90^\circ$. Source 2 has a negative phase, so it sits clockwise from arrow 1 and reaches its peak later.
>
> **(b)** Arrow 1 is $(6,\ 0)$. Arrow 2 is $(8\cos(-90^\circ),\ 8\sin(-90^\circ)) = (0,\ -8)$. The sum is $(6,\ -8)$. Its length is $\sqrt{36 + 64} = 10$ and its angle is $\tan^{-1}(-8/6) = -53.13^\circ$. So $v = 10\sin(\omega t - 53.13^\circ)$ V. The negative angle means the sum lags source 1, because it is dragged toward the lagging arrow.
>
> **(c)** $6 + 8 = 14$ V, wrong by 4 V. The true peak is 10 V.
>
> **(d)** At $\omega t = 0$: $v_1 + v_2 = 0 + 8\sin(-90^\circ) = -8$. Formula: $10\sin(-53.13^\circ) = -8$. ✓

> [!question] Problem B (transfer): RMS and three arrows  
> (i) Two series sources each supply 120 V RMS, and one leads the other by $90^\circ$. What RMS voltage does the series pair supply? (Hint: the RMS value is a fixed fraction of the peak, so arrows of RMS length add by the same vector rule.)
>
> (ii) Three sources in series are $10\sin(\omega t)$, $10\sin(\omega t - 120^\circ)$, and $10\sin(\omega t + 120^\circ)$ volts. Find the total.

> [!check]- Answer & Why  
> **(i)** $120\sqrt{2} \approx 170$ V RMS, not 240 V. The RMS scaling is the same for every wave, so RMS arrows add like peak arrows. A $90^\circ$ gap gives $\sqrt{120^2 + 120^2} = 120\sqrt{2} \approx 169.7$ V. Check with peaks: each source peaks at $120\sqrt{2} \approx 169.7$ V, so the peak of the sum is $\sqrt{169.7^2 + 169.7^2} \approx 240$ V, and $240/\sqrt{2} \approx 169.7$ V. ✓
>
> **(ii)** The total is zero at every instant. The three arrows have equal length and sit $120^\circ$ apart, so they form a closed triangle. Components: $x = 10 + 10\cos(-120^\circ) + 10\cos(120^\circ) = 10 - 5 - 5 = 0$. $y = 0 + 10\sin(-120^\circ) + 10\sin(120^\circ) = -8.66 + 8.66 = 0$. A sum arrow of length 0 means a sinusoid of amplitude 0. The arrows still turn, but their shadows cancel at every moment.

### Retention Anchors

| Decision trigger | Do this |
| --- | --- |
| Two or more sinusoids, same $\omega$, to be added | Draw arrows: length = amplitude, angle = phase |
| Phase gap other than $0^\circ$ | Use components, or $R^2 = A^2 + B^2 + 2AB\cos\Delta\varphi$ |
| Asked "who leads?" | The arrow ahead counter-clockwise leads; it peaks earlier |
| Phasor answer found | Check at $\omega t = 0$ against the sum of the original waves |

**Invariants (always true):**

- A phasor's length is the sinusoid's amplitude, and its vertical shadow is the voltage.
- For same-frequency waves, the angle between the arrows is constant, so the sum is a sinusoid at the same $\omega$.
- The sum amplitude lies between $\lvert A - B\rvert$ and $A + B$, and equals $A + B$ only when the phase gap is $0^\circ$.

**Common error traps:**

- **Adding peaks directly.** Peaks add only when the waves are in step. Otherwise use the vector sum.
- **Reading the angle as a spatial direction.** It is a timing offset within the cycle.
- **Mixing convention, units, or degrees and radians.** Convert every wave to the same sine form, the same amplitude type (peak or RMS), and the same angle unit before drawing the arrows.
- **Using the method outside its limits.** The method needs one common frequency, a linear sum, and steady state. Products, powers, and beat patterns are outside it.

**Spiral link.** The rate of $\sin\theta$ is $\cos\theta = \sin(\theta + 90^\circ)$, which is the same wave with its arrow turned $90^\circ$ ahead. The next unit, ch06.it03, asks what rotated arrows mean for specific circuit elements. This unit supplies the tool for adding and comparing them.
