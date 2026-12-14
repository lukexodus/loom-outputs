## Series RLC: Impedance & Phase Angle

### Advance Organizer

**Goal.** Given a resistor $R$, inductor $L$ and capacitor $C$ wired in one loop with a sinusoidal source, you will compute three things for unseen values:

- the **current amplitude** $I_m$ (the peak value of the current),
- the **total opposition to current**, called the *impedance magnitude* $Z$ (measured in ohms),
- the **source phase angle** $\varphi$, which says how far the source voltage is ahead of or behind the current.

**When this procedure applies.** All three parts sit in a single loop, so one current flows through all of them. The source is a steady sinusoid at one frequency.

**Refreshers (one sentence each).**

- *Triangles (ch00.it02):* In a right triangle with legs $a$ and $b$, the hypotenuse is $\sqrt{a^2+b^2}$, and the angle $\theta$ opposite leg $b$ satisfies $\tan\theta = b/a$. The *arctan* button on a calculator is the undo-button for $\tan$: it turns a ratio back into an angle.
- *Loop rule (ch03.it05):* Going once around a closed loop, the voltage rises and drops add to zero, so the source voltage equals the sum of the element voltages at every instant.
- *Reactance (ch06.it03):* $X_L=\omega L$ and $X_C = 1/(\omega C)$ are the amplitude ratios $V/I$ (in ohms) for a coil and a capacitor. The coil's voltage leads its current by 90°, the capacitor's voltage lags its current by 90°, and a resistor's voltage is in phase with its current.
- *Phasors (ch06.it02):* A phasor is a rotating arrow whose horizontal shadow is the sinusoid. Two same-frequency sinusoids add by adding their arrows tip to tail.

Series circuit used throughout (the same current passes every part):

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 210" role="img" aria-label="Series RLC schematic (svg_diagram)" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Series RLC loop: one current i(t) flows through source, R, L and C (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<path d="M60 85 V40 H110" />  
<rect x="110" y="28" width="50" height="24" />  
<path d="M160 40 H200" />  
<rect x="200" y="28" width="50" height="24" />  
<path d="M250 40 H300" />  
<path d="M300 25 V55" />  
<path d="M312 25 V55" />  
<path d="M312 40 H360 V170 H60 V115" />  
<circle cx="60" cy="100" r="15" />  
<path d="M52 100 q4 -8 8 0 t8 0" />  
</g>  
<text x="130" y="20">R</text>  
<text x="221" y="20">L</text>  
<text x="302" y="20">C</text>  
<text x="8" y="104">v</text><text x="14" y="108" font-size="9">s</text>  
<text x="90" y="195" font-size="12">one loop, so the same current i(t) passes every part</text>  
</svg>

---

> [!question] Entry Prediction  
> Take $R = 30\ \Omega$, $X_L = 80\ \Omega$ and $X_C = 40\ \Omega$ at $\omega = 1000$ rad/s, with a source of peak voltage $100$ V.
>
> (a) A classmate says "total opposition is $Z = R + X_L + X_C$, so $I_m = V_m/Z$." What current amplitude does that give?  
> (b) Can the peak voltage across the inductor alone be larger than the 100 V the source supplies?
>
> Commit to answers before opening the key.

> [!check]- Answer & Why  
> (a) The classmate's rule gives $Z = 30+80+40 = 150\ \Omega$, so $I_m = 100/150 \approx 0.67$ A. This is wrong. The correct current is 2.0 A, three times larger, as the worked example shows.  
> (b) Yes. The inductor peak is 160 V, and the source is only 100 V.  
> Both results come from the same fact. The three voltages are *not aligned in time*, so their peak sizes cannot be added like plain numbers. The rest of the unit shows why.

---

### Conceptual Why + Worked Example

#### Why one shared current is the natural reference

In a single loop, charge has nowhere else to go. The same current flows through $R$, $L$ and $C$ at every instant. That current is the one quantity all three parts have in common, so we use it as the **common-current reference phasor**. We draw it as an arrow at angle $0^\circ$ and measure every voltage's angle *relative to it*.

Each element's voltage is then a fixed recipe, using the lead/lag rules you already know:

| Element | Voltage amplitude | Angle relative to current |
| --- | --- | --- |
| Resistor | $I_m R$ | $0^\circ$ (in phase) |
| Inductor | $I_m X_L$ | $+90^\circ$ (leads) |
| Capacitor | $I_m X_C$ | $-90^\circ$ (lags) |

The loop rule says the source voltage equals the sum of these three at every instant. In phasor language, the source phasor is the **tip-to-tail sum** of the three arrows.

#### Worked Example (complete)

**Given:** $R = 30\ \Omega$, $L = 80$ mH, $C = 25\ \mu$F, $\omega = 1000$ rad/s, source peak $V_m = 100$ V.

**Step 1: Convert $L$ and $C$ to reactances.**  
$X_L = \omega L = 1000(0.080) = 80\ \Omega$.  
$X_C = 1/(\omega C) = 1/(1000 \cdot 25\times10^{-6}) = 1/0.025 = 40\ \Omega$.  
*Why:* this turns every part into "ohms of opposition at this frequency," so the three parts can be compared.

**Step 2: Fix the reference.** Put the current phasor at $0^\circ$ with unknown size $I_m$.  
*Why:* the current is the one shared quantity, so the diagram has no unknown angles, only the unknown scale $I_m$.

**Step 3: Draw the voltage triangle.** Start at the origin and add arrows tip to tail:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 300" role="img" aria-label="Voltage triangle phasor diagram (svg_diagram)" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Voltage triangle: V_R along the current, V_L up, V_C down, source as the closing arrow (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="60" y1="250" x2="240" y2="250" stroke-dasharray="6 4" stroke-width="1.5" marker-end="url(#ahB)" />  
<line x1="60" y1="250" x2="132" y2="250" marker-end="url(#ahB)" />  
<line x1="132" y1="250" x2="132" y2="58" marker-end="url(#ahB)" />  
<line x1="148" y1="58" x2="148" y2="154" marker-end="url(#ahB)" />  
<line x1="132" y1="58" x2="148" y2="58" stroke-dasharray="2 3" stroke-width="1" />  
<line x1="148" y1="154" x2="132" y2="154" stroke-dasharray="2 3" stroke-width="1" />  
<line x1="60" y1="250" x2="132" y2="154" stroke-width="3" marker-end="url(#ahB)" />  
<path d="M100 250 A40 40 0 0 0 84 218" stroke-width="1.5" />  
</g>  
<text x="190" y="242">I (reference, 0°)</text>  
<text x="62" y="270">V_R = 60 V, in phase with I</text>  
<text x="140" y="215">V_L = 160 V, leads I by 90°</text>  
<text x="158" y="110">V_C = 80 V, lags I by 90°</text>  
<text x="6" y="190">V_s = 100 V</text>  
<text x="88" y="243" font-size="11">φ</text>  
</svg>

*(V_C is drawn slightly to the right of V_L only so the two vertical arrows do not overlap. They lie on the same line.)*

*Why:* $V_L$ points up and $V_C$ points down, so they **partly cancel**. The net vertical leg is $160-80 = 80$ V.

**Step 4: Apply Pythagoras to the triangle.** The horizontal leg is $I_mR$ and the vertical leg is $I_m(X_L - X_C)$, so

$$
V_m = I_m\sqrt{R^2 + (X_L - X_C)^2}.
$$

The square root is the **impedance magnitude**:

$$
Z = \sqrt{R^2 + (X_L - X_C)^2} = \sqrt{30^2 + (80-40)^2} = \sqrt{900+1600} = 50\ \Omega.
$$

*Why:* dividing the whole voltage triangle by $I_m$ leaves a similar triangle with legs $R$ and $X_L-X_C$ and hypotenuse $Z$. This is why $Z$ plays the role of "resistance" in $I_m = V_m/Z$.

**Step 5: Current amplitude.** $I_m = V_m/Z = 100/50 = 2.0$ A.

**Step 6: Source phase angle.** This is the angle of the source arrow above the current arrow:

$$
\tan\varphi = \frac{X_L - X_C}{R} = \frac{40}{30} \;\Rightarrow\; \varphi = \arctan(1.333) \approx +53.1^\circ.
$$

*Why:* in the triangle, the vertical leg is the "opposite" side and the horizontal leg is the "adjacent" side. A positive $\varphi$ means the source voltage is **ahead of** the current.

**Step 7: Element voltage amplitudes and a check.**  
$V_R = 2(30) = 60$ V, $V_L = 2(80) = 160$ V, $V_C = 2(40) = 80$ V.  
Check: $\sqrt{60^2 + (160-80)^2} = \sqrt{3600+6400} = 100$ V ✓.

**Step 8: Write it in time.** Take $i(t) = 2.0\cos(1000\,t)$ A. Then $v_s(t) = 100\cos(1000\,t + 53.1^\circ)$ V.  
Time lead: $\varphi$ in radians is $0.927$, so the source peak arrives $0.927/1000 \approx 0.93$ ms before the current peak.

> **Instant check (loop rule on plain numbers).** At $\omega t = 90^\circ$: $v_R = 0$, $v_L = -160$ V, $v_C = +80$ V, so the sum is $-80$ V. The source gives $100\cos(143.1^\circ) = -80$ V ✓. The loop rule holds instant by instant, even though the inductor's voltage is momentarily bigger than the source's *peak*.

#### Verify with a short script

```python
import math
R, L, C, w, Vm = 30, 0.080, 25e-6, 1000, 100
XL, XC = w*L, 1/(w*C)
Z   = math.hypot(R, XL - XC)          # sqrt(R^2 + (XL-XC)^2)
Im  = Vm / Z
phi = math.degrees(math.atan2(XL - XC, R))
print(XL, XC, Z, Im, round(phi, 1))   # 80.0 40.0 50.0 2.0 53.1
print(Im*R, Im*XL, Im*XC)             # 60.0 160.0 80.0
```

#### Two traps, tested against these numbers

**Trap 1: "$Z = R + X_L + X_C$."** This would give $150\ \Omega$ and a current three times too small. It fails because the three oppositions are *not in the same direction*: the coil and capacitor arrows point opposite ways, and both are at $90^\circ$ to the resistor's arrow. Adding lengths of arrows only works if they point the same way. The correct rule is the Pythagorean combination of the sideways part ($R$) and the net upward part ($X_L - X_C$).

**Trap 2: "No element voltage can exceed the source."** This is a habit from DC loops of resistors, where every drop is in phase, so the drops add as plain numbers and each is smaller than the total. Here $V_L = 160$ V exceeds the 100 V source, because the inductor's and capacitor's voltages are $180^\circ$ apart and largely cancel in the sum. The loop rule still holds, as the instant check showed.

---

### Faded Example

**Given:** $R = 40\ \Omega$, $L = 5$ mH, $C = 12.5\ \mu$F, $\omega = 2000$ rad/s, $V_m = 100$ V.

1. Reactances. $X_L = \omega L = 2000(0.005) = 10\ \Omega$. $X_C = 1/(\omega C) = $ ______ $\Omega$.
2. Net reactive part. $X_L - X_C = $ ______ $\Omega$ (note the sign).
3. Impedance. $Z = \sqrt{R^2 + (X_L - X_C)^2} = $ ______ $\Omega$.
4. Current amplitude. $I_m = V_m/Z = $ ______ A.
5. Phase angle. $\varphi = \arctan!\big[(X_L - X_C)/R\big] = $ ______ . Is the source voltage ahead of or behind the current?
6. Element voltages. $V_R, V_L, V_C = $ ______ . Does any exceed 100 V? Check with the Pythagorean combination.

> [!question]  
> Fill in all six blanks before opening the key. Pay special attention to the sign in steps 2 and 5.

> [!check]- Answer & Why
>
> 1. $X_C = 1/(2000 \cdot 12.5\times10^{-6}) = 1/0.025 = 40\ \Omega$.
> 2. $X_L - X_C = 10 - 40 = -30\ \Omega$. The negative sign means the capacitor's downward arrow wins.
> 3. $Z = \sqrt{40^2 + 30^2} = \sqrt{2500} = 50\ \Omega$. Squaring removes the sign, so only the *size* of the net reactance matters for $Z$.
> 4. $I_m = 100/50 = 2.0$ A.
> 5. $\varphi = \arctan(-30/40) = -36.9^\circ$. The sign matters here: negative $\varphi$ means the source voltage is **behind** the current, so the current leads. Dropping the sign would give the wrong time relationship.
> 6. $V_R = 80$ V, $V_L = 20$ V, $V_C = 80$ V. Check: $\sqrt{80^2 + (20-80)^2} = \sqrt{6400+3600} = 100$ V ✓. This time *no* element exceeds the source. The inductor and capacitor still partly cancel, but $X_C$ here is not large enough compared with $R$ to push either voltage past 100 V. Element voltages can exceed the source, but they don't have to. The correct check is always the triangle.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Adding the numbers $60 + 160 + 80$ to get the source | The numbers are sizes of arrows pointing in different directions, so this gives 300 V instead of 100 V. | Add the **arrows** (or the instantaneous values), never the bare magnitudes. |
| Mixing peak and RMS | $Z = V/I$ is a ratio, so it is the same for peak or RMS as long as numerator and denominator use the *same* kind. | Convert all amplitudes to one kind before dividing. |
| Calculator in the wrong angle mode | $\arctan(1.333)$ returns $0.927$ in radians or $53.1$ in degrees. | Decide in advance which you need and check the mode. |
| Sign of $X_L - X_C$ dropped | $Z$ is unchanged, but $\varphi$ gets the wrong sign. | Compute $X_L - X_C$ first, keep its sign, then use it only in $\tan\varphi$. |
| Not a single loop | If the current splits, there is no single shared current to use as reference. | This method needs one series path. The next unit handles branches. |
| Just after switching on | A decaying start-up transient adds to the steady behavior, and resistance damps it away. | This unit describes what remains *after* the transient has died. |
| Several frequencies at once | $X_L$ and $X_C$ depend on $\omega$, so there is no single $Z$. | This unit assumes one frequency. |
| Real, non-ideal parts | A real coil has wire resistance, and real parts behave differently at very high frequency. | The model assumes ideal $R$, $L$, $C$. |

**Sanity check on the formula.** If $X_L$ happened to equal $X_C$, the formula would give $Z = R$, while the wrong sum would give $R + 2X$. Checking limiting cases like this catches Trap 1 quickly. (This chapter returns to that situation later.)

---

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Unassisted problem.** A series circuit has $R = 12\ \Omega$, $L = 72$ mH, $C = 100\ \mu$F, driven at $\omega = 500$ rad/s with source peak $V_m = 40$ V.  
> Find $X_L$, $X_C$, $Z$, $I_m$, $\varphi$ (with sign), the largest element-voltage amplitude, and whether it exceeds the source. Then write $v_s(t)$ if $i(t) = I_m\cos(500\,t)$.

> [!check]- Answer & Why  
> $X_L = 500(0.072) = 36\ \Omega$ and $X_C = 1/(500 \cdot 100\times10^{-6}) = 1/0.05 = 20\ \Omega$.  
> Net reactive part: $+16\ \Omega$.  
> $Z = \sqrt{12^2+16^2} = 20\ \Omega$, so $I_m = 40/20 = 2.0$ A.  
> $\varphi = \arctan(16/12) = +53.1^\circ$: the source voltage is ahead of the current.  
> Element voltages: $V_R = 24$ V, $V_L = 72$ V, $V_C = 40$ V. Check: $\sqrt{24^2 + (72-40)^2} = \sqrt{576+1024} = 40$ V ✓.  
> The largest is $V_L = 72$ V, which **does** exceed the 40 V source because $V_L$ and $V_C$ oppose each other.  
> $v_s(t) = 40\cos(500\,t + 53.1^\circ)$ V.  
> Why each step works: the reactances come from $\omega$, the triangle gives $Z$ and $\varphi$, and the current's amplitude is just $V_m/Z$.

> [!question]  
> **Novel case: working backwards from meter readings.** A technician measures a series R–L–C circuit with RMS voltmeters: across the resistor 30 V, across the inductor 90 V, across the capacitor 50 V. The RMS current is 2.0 A. What is the RMS source voltage, the impedance magnitude $Z$, and the sign of $\varphi$? A colleague says "30 + 90 + 50 = 170 V." What is wrong with that?

> [!check]- Answer & Why  
> Treat the three readings as phasor lengths relative to the current. The net reactive voltage is $90 - 50 = 40$ V, so  
> $V_{s,\text{rms}} = \sqrt{30^2 + 40^2} = 50$ V.  
> $Z = V_{s,\text{rms}}/I_{\text{rms}} = 50/2.0 = 25\ \Omega$ (same-kind ratio: RMS over RMS).  
> $\tan\varphi = 40/30 > 0$, so $\varphi \approx +53.1^\circ$. The source voltage leads the current.  
> Cross-check from component values: $R = 15\ \Omega$, $X_L = 45\ \Omega$, $X_C = 25\ \Omega$, so $Z = \sqrt{15^2 + 20^2} = 25\ \Omega$ ✓.  
> The colleague added bare RMS magnitudes. That ignores the $90^\circ$ and $-90^\circ$ angles, so it overcounts by a factor of more than 3. The loop rule applies to instantaneous values or to phasors, not to meter readings treated as plain numbers.

---

### Retention Anchors

**Decision triggers**

- One loop with one shared current: put the **current at $0^\circ$** and measure all voltage angles from it.
- Need current size: compute $Z = \sqrt{R^2 + (X_L - X_C)^2}$, then $I_m = V_m/Z$.
- Need the time relationship: compute $\varphi = \arctan\!\big[(X_L - X_C)/R\big]$ and keep the sign. Positive means the source voltage leads, and negative means it lags.

**Invariants**

- The voltage triangle has legs $I_mR$ and $I_m(X_L-X_C)$ and hypotenuse $V_m$. Dividing by $I_m$ gives the impedance triangle with legs $R$, $X_L - X_C$ and hypotenuse $Z$.
- The loop rule always holds for instantaneous voltages. Phasors are only a shortcut for adding them.

**Error traps**

| Trap | Correction |
| --- | --- |
| $Z = R + X_L + X_C$ | Reactances oppose each other and are perpendicular to $R$, so combine with Pythagoras. |
| "An element voltage can't exceed the source" | $V_L$ and $V_C$ are $180^\circ$ apart, so each can be larger than the source. |
| Adding RMS or peak numbers around the loop | Add arrows or instantaneous values, never bare magnitudes. |
| Losing the sign of $X_L - X_C$ | $Z$ ignores it, but $\varphi$ needs it. |

**Next unit.** Parallel AC branches: the elements no longer share one current, so you will have to decide again what is shared and what to use as the reference.
