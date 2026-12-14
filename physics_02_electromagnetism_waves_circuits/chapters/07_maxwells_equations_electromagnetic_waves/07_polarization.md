## Polarization

### Advance Organizer

You know from [ch07.it04, From Maxwell to Light] that light is a travelling pair of fields. The electric field $\mathbf E$ and magnetic field $\mathbf B$ are perpendicular to each other and to the direction of travel. From ch07.it06 you know how much energy the wave carries. This unit asks a new question: **which way does $\mathbf E$ point, and what happens when a material responds to only one direction?**

This explains polarizing sunglasses, some screen filters, and why turning a radio antenna can weaken its signal.

```mermaid
flowchart LR
    A["Maxwell: E is perpendicular<br/>to travel direction"] --> B["E still has a choice<br/>of direction in that plane"]
    B --> C["A polarizer keeps<br/>one component of E"]
    C --> D["Energy goes as E squared,<br/>so intensity changes"]
```

**Two refreshers**

- **Dot product (ch00.it06):** $\mathbf E\cdot\hat n = E\cos\theta$ is the amount of $\mathbf E$ along the unit vector $\hat n$, where $\theta$ is the angle between them.
- **Intensity (ch07.it06):** intensity $I$ is time-averaged power per unit area, and for a light wave $I=\tfrac12 c\varepsilon_0E_0^2$, where $E_0$ is the amplitude (peak value) of the electric field.

> **Same word, new meaning.** In electrostatics, "polarization" meant charges in matter shifting apart slightly. Here it describes the **direction in which a wave's electric field oscillates**.

**New terms**

| Term | Plain meaning |
| --- | --- |
| Polarizer | A filter that passes the part of $\mathbf E$ along one special direction |
| Transmission axis | That special direction |
| Linearly polarized | $\mathbf E$ swings back and forth along one fixed line |
| Unpolarized | The direction of $\mathbf E$ changes rapidly and randomly |

> [!question] Entry Prediction  
> A lamp shines through sheet A (axis vertical) and then sheet C (axis horizontal). Almost no light comes out.
>
> You slide a third sheet B, with its axis at $45^\circ$, **between** A and C. Does the output (a) stay dark, or (b) become brighter? If brighter, what fraction of the lamp's intensity gets through? Write down your guess.

> [!check]- Answer & Why  
> **(b). Light reappears, at $1/8$ of the lamp's intensity** for ideal sheets. Sheet B turns the direction of $\mathbf E$ to $45^\circ$, so the field reaching C now has a horizontal component. You will derive the $1/8$ below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete case with two antennas

A vertical dipole antenna (a metal rod in which charges are driven up and down) sends microwaves toward a second rod, the receiver. At the receiver, $\mathbf E$ oscillates vertically.

| Receiver rod angle from vertical | Field component along the rod | What the receiver detects |
| --- | --- | --- |
| $0^\circ$ | $E_0$ | Strongest signal |
| $60^\circ$ | $0.5E_0$ | Half the driving voltage |
| $90^\circ$ | $0$ | Ideally nothing |

**Why:** the force on an electron is $\mathbf F=q\mathbf E$, and the electron can only travel far **along** the rod. Only the component of $\mathbf E$ along the rod drives a current.

The **polarization direction** of a wave is the line along which its $\mathbf E$ oscillates. Here it is vertical. It is a line rather than a one-way arrow, because $\mathbf E$ reverses every half cycle.

#### Step 2: The picture

Look straight into the oncoming beam. Split $\mathbf E$ into two vector components: one along the transmission axis and one across it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 290" role="img" style="max-width:440px;width:100%;font-family:sans-serif">  
<title>Projecting E onto a transmission axis (svg_diagram)</title>  
<rect x="0" y="0" width="440" height="290" rx="10" fill="`#ffffff`" />  
<line x1="150" y1="35" x2="150" y2="260" stroke="`#6b7280`" stroke-width="1.5" stroke-dasharray="5 5" />  
<text x="92" y="28" font-size="13" fill="`#374151`">transmission axis</text>  
<line x1="150" y1="230" x2="247" y2="91" stroke="`#1d4ed8`" stroke-width="3" marker-end="url(#pk)" />  
<text x="220" y="165" font-size="14" fill="`#1d4ed8`">incoming E₀</text>  
<line x1="146" y1="230" x2="146" y2="92" stroke="`#15803d`" stroke-width="4" marker-end="url(#pg)" />  
<text x="20" y="135" font-size="13" fill="`#15803d`">passes:</text>  
<text x="20" y="153" font-size="13" fill="`#15803d`">E₀ cos θ</text>  
<line x1="150" y1="90" x2="244" y2="90" stroke="`#b91c1c`" stroke-width="3" stroke-dasharray="7 4" marker-end="url(#pr)" />  
<text x="256" y="86" font-size="13" fill="`#b91c1c`">removed:</text>  
<text x="256" y="104" font-size="13" fill="`#b91c1c`">E₀ sin θ</text>  
<path d="M150 185 A45 45 0 0 1 176 193" fill="none" stroke="`#111827`" stroke-width="1.5" />  
<text x="158" y="178" font-size="14" fill="`#111827`">θ</text>  
<text x="220" y="278" font-size="12" text-anchor="middle" fill="`#374151`">Head-on view of the field (svg_diagram)</text>  
</svg>

#### Step 3: Worked Example 1 (one polarizer)

A vertically polarized beam has $E_0=100\ \text{V/m}$. An ideal polarizer has its axis $60^\circ$ from vertical. Find the output.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Input intensity | $I_0=\tfrac12(3.00\times10^8)(8.85\times10^{-12})(100)^2=13.3\ \text{W/m}^2$ | Sets the energy budget |
| 2. Project the field | $E_{out}=100\cos60^\circ=50\ \text{V/m}$ | Only the component along the axis passes |
| 3. New direction | $\mathbf E$ now oscillates at $60^\circ$ | The surviving component lies along the axis |
| 4. Output intensity | $I=\tfrac12 c\varepsilon_0(50)^2=3.32\ \text{W/m}^2$ | Energy depends on field **squared** |
| 5. Ratio | $I/I_0=0.25=\cos^260^\circ$ | Half the field gives a quarter of the energy |

#### Step 4: The abstract rule, called Malus's law

For linearly polarized light entering an ideal polarizer with unit axis $\hat n$:

$$
\mathbf E_{out}=(\mathbf E\cdot\hat n)\,\hat n \qquad\Longrightarrow\qquad \boxed{I=I_0\cos^2\theta}
$$

Here $\theta$ is the angle between the **incoming polarization** and the **transmission axis**.

| $\theta$ | $0^\circ$ | $30^\circ$ | $45^\circ$ | $60^\circ$ | $90^\circ$ |
| --- | --- | --- | --- | --- | --- |
| $I/I_0$ | 1 | 0.75 | 0.50 | 0.25 | 0 |

#### Step 5: Unpolarized light

An ordinary incandescent lamp contains enormous numbers of charges accelerating independently, in random directions. Each sets its own direction of $\mathbf E$. The detector averages over very many of these random changes.

So we average Malus's factor over all angles:

- $\cos^2\theta+\sin^2\theta=1$ at every angle.
- Over all angles, $\cos^2\theta$ and $\sin^2\theta$ have the same average, since one is the other shifted by $90^\circ$.
- Therefore each average is $\tfrac12$.

$$
\boxed{I=\tfrac12 I_u}
$$

$I_u$ is the unpolarized input intensity. The result is the same for **any** axis angle, and the light comes out **linearly polarized along that axis**.

#### Step 6: Worked Example 2 (three sheets)

Let $I_u=80\ \text{W/m}^2$, with axes at $0^\circ$, $45^\circ$ and $90^\circ$ from vertical. Take one sheet at a time.

| After | Rule | Intensity | Polarization | Why |
| --- | --- | --- | --- | --- |
| Lamp | given | $80$ | random | No fixed direction |
| A | $80\times\tfrac12$ | $40$ | $0^\circ$ | Unpolarized input |
| B | $40\cos^2(45^\circ-0^\circ)$ | $20$ | $45^\circ$ | Angle from the light's **current** direction |
| C | $20\cos^2(90^\circ-45^\circ)$ | $10$ | $90^\circ$ | The light has forgotten that it was ever vertical |

The output is $10/80=1/8$. Without B, the angle between the light and C is $90^\circ$, so the output is $40\cos^290^\circ=0$.

You can check this numerically:

```python
from math import cos, radians

def through_sheets(I_lamp, axes):
    I = I_lamp / 2                 # first sheet, unpolarized input
    direction = axes[0]
    for axis in axes[1:]:
        I *= cos(radians(axis - direction)) ** 2
        direction = axis           # light now points along this axis
    return I

print(round(through_sheets(80, [0, 90]), 2))       # 0.0
print(round(through_sheets(80, [0, 45, 90]), 2))   # 10.0

avg = sum(cos(radians(a)) ** 2 for a in range(360)) / 360
print(round(avg, 3))                               # 0.5
```

#### Step 7: Faded Example (you supply the missing steps)

> [!question] Complete the chain  
> A **vertically polarized** beam of $120\ \text{W/m}^2$ passes through sheet P at $30^\circ$ and then sheet Q at $90^\circ$, both measured from vertical.
>
> 1. Angle between the input and P: $30^\circ$. Intensity after P: ______
> 2. Polarization direction after P: ______
> 3. Angle to use at Q: ______
> 4. Final intensity: ______

> [!check]- Answer & Why
>
> 1. $120\cos^230^\circ=90\ \text{W/m}^2$. The input is already polarized, so there is no factor of $\tfrac12$.
> 2. $30^\circ$, along P's axis.
> 3. $90^\circ-30^\circ=60^\circ$. The angle is measured from the light reaching Q.
> 4. $90\cos^260^\circ=22.5\ \text{W/m}^2$.

---

### First-Principles Mechanism & Misconceptions

#### Why a sheet removes one component

Picture a grid of thin parallel metal wires, spaced much closer than one wavelength, in a microwave beam.

- **$\mathbf E$ along the wires:** electrons are pushed along the metal and a current flows. The wave's energy is partly turned into heat and partly sent back as reflection.
- **$\mathbf E$ across the wires:** electrons cannot travel far, so the wave passes almost unaffected.

The transmission axis is therefore **perpendicular to the wires**. Do not picture a rope slipping between fence slats, which gives the opposite answer. A plastic polarizing sheet works similarly, using long aligned molecules in place of wires.

Energy is conserved: an ideal sheet passes $I_0\cos^2\theta$, and the remaining $I_0\sin^2\theta$ is absorbed or reflected.

#### Misconception 1: "Adding a polarizer can only reduce the light"

- **Predict:** by this idea, a third sheet between crossed sheets must leave the screen dark.
- **Refute:** Worked Example 2 gives $0$ without sheet B and $10\ \text{W/m}^2$ with it.
- **Repair:** a polarizer removes one component **and resets the polarization direction**. The new direction can have a component along the next axis. The sheet adds no energy: the light after B is still weaker than the light before it. A sheet added **after the last one** can never increase the output, but a sheet inserted **between** two others can.

#### Misconception 2: "The transmitted intensity is $I_0\cos\theta$"

- **Predict:** at $45^\circ$, this rule passes $0.71I_0$.
- **Refute:** the perpendicular component is also at $45^\circ$ from its own direction, so it would carry another $0.71I_0$. The total would be $1.41I_0$, more energy than arrived.
- **Repair:** $\cos\theta$ applies to the **field**. Intensity goes as field squared, so it takes $\cos^2\theta$. The two shares are then $0.5I_0+0.5I_0=I_0$.

#### When the model applies and when it breaks

| Condition | What to do |
| --- | --- |
| Linearly polarized input, ideal sheet | Use $I_0\cos^2\theta$ |
| Unpolarized input, ideal sheet | Use $\tfrac12 I_u$ |
| Real sheet | Expect some loss even along the axis and some leakage across it |
| Other kinds of polarization, such as a mixture of polarized and unpolarized light, or an $\mathbf E$ arrow that turns like a clock hand | Do not apply Malus's law directly to the whole beam |

---

### Contrasting Cases

Each beam below meets a sheet whose axis is $30^\circ$ from vertical.

|  | Case 1 | Case 2 | Case 3 |
| --- | --- | --- | --- |
| Input, $50\ \text{W/m}^2$ | Vertically polarized | Polarized at $120^\circ$ | Unpolarized |
| $\theta$ | $30^\circ$ | $90^\circ$ | No single value |
| Output | $37.5\ \text{W/m}^2$ | $0$ | $25\ \text{W/m}^2$ |
| Output direction | $30^\circ$ | No light | $30^\circ$ |

**A quick diagnostic:** rotate one sheet in front of a beam.

- Brightness falls to zero at some angle: the beam is linearly polarized.
- Brightness varies but never reaches zero: the beam is neither purely linear nor purely unpolarized.
- Brightness stays constant: this is consistent with unpolarized light, although a steadily rotating $\mathbf E$ also does this.

**Non-example: sound in air.** Air moves back and forth **along** the direction sound travels (a *longitudinal* wave). There is no sideways direction to choose, so sound in air cannot be polarized. Light can be, because its fields are *transverse* (perpendicular to travel).

---

### Exit Check (Unassisted Production)

Work on paper before opening any answer.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why the factor is $\cos^2\theta$ and not $\cos\theta$. Then explain why unpolarized light gives $\tfrac12$.

> [!check]- Answer & Why  
> The polarizer passes the field component $E_0\cos\theta$. Intensity is proportional to field squared, giving $\cos^2\theta$. Unpolarized light samples all directions equally over the detector's averaging time, and the average of $\cos^2\theta$ is $\tfrac12$.

> [!question] 2. Discrimination  
> Beams X and Y look equally bright, at $40\ \text{W/m}^2$. As you rotate a polarizer, X stays at $20\ \text{W/m}^2$. Y swings between $40$ and $0$. A student says X must be polarized at $45^\circ$. Identify X and Y, and test the student's claim.

> [!check]- Answer & Why  
> Y is linearly polarized, since a $90^\circ$ setting removes it completely. X is consistent with unpolarized light. The claim is wrong: light polarized at $45^\circ$ would give $40\cos^2(\text{axis}-45^\circ)$, which changes from $40$ to $0$ as you rotate. It equals $20$ only at particular settings.

> [!question] 3. Novel transfer: turning the polarization  
> A vertically polarized beam of intensity $I_0$ must come out horizontally polarized. Compare the output for (a) one sheet at $90^\circ$, (b) sheets at $45^\circ$ then $90^\circ$, and (c) sheets at $30^\circ$, $60^\circ$, then $90^\circ$. What pattern do you see?

> [!check]- Answer & Why  
> (a) $I_0\cos^290^\circ=0$.
>
> (b) $I_0(\cos^245^\circ)^2=0.25I_0$.
>
> (c) $I_0(\cos^230^\circ)^3=(0.75)^3I_0\approx0.42I_0$.
>
> Turning in smaller steps loses less at each sheet, enough to outweigh having more sheets (for **ideal** sheets). Real sheets each add extra loss.

> [!question] 4. Novel transfer: where does the energy go?  
> A polarized beam of $600\ \text{W/m}^2$ covers $2.0\ \text{cm}^2$ of an ideal sheet at $\theta=60^\circ$. The sheet absorbs what it does not transmit. How much power heats the sheet?

> [!check]- Answer & Why  
> The absorbed intensity is $600\sin^260^\circ=450\ \text{W/m}^2$. The area is $2.0\times10^{-4}\ \text{m}^2$, so $P=450\times2.0\times10^{-4}=0.090\ \text{W}$. Conservation of energy requires transmitted ($150$) plus absorbed ($450$) to equal the input.

> [!question] 5. Spiral link: dot and cross products  
> A wave travels along $+\hat z$ with field amplitude $\mathbf E_0=(30\hat x+40\hat y)\ \text{V/m}$. It meets an ideal polarizer with axis $\hat n=0.8\hat x+0.6\hat y$. Find the output $\mathbf E$ amplitude, the fraction of intensity transmitted, and the output $\mathbf B$ amplitude with its direction.

> [!check]- Answer & Why
>
> - $\mathbf E_0\cdot\hat n=(30)(0.8)+(40)(0.6)=48\ \text{V/m}$, so $\mathbf E_{out}=48\hat n=(38.4\hat x+28.8\hat y)\ \text{V/m}$.
> - The input magnitude is $50\ \text{V/m}$, so $I/I_0=(48/50)^2\approx0.92$.
> - $B_0=48/(3.00\times10^8)=1.6\times10^{-7}\ \text{T}$, along $\hat z\times\hat n=-0.6\hat x+0.8\hat y$. This keeps $\mathbf E\times\mathbf B$ pointing along $+\hat z$, the direction of travel.

---

### Retention Anchors

**Primitives**

- Polarization direction is the line along which $\mathbf E$ oscillates.
- Polarized input: $I=I_0\cos^2\theta$.
- Unpolarized input: $I=\tfrac12 I_u$.

**Causal chain**

Project $\mathbf E$ onto the axis → the light now points along that axis → square the field to get intensity → repeat at the next sheet, using the **new** direction.

**Refuted ideas**

- ~~An added polarizer can only dim the light.~~ One inserted in the middle can restore it.
- ~~$I=I_0\cos\theta$.~~ The cosine applies to the field, and the cosine squared to intensity.

**Boundary**

Malus's law needs linearly polarized input. The simple formulas here assume ideal polarizers.
