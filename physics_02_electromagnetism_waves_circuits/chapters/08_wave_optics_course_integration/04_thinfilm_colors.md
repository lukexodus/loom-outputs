## Thin-Film Colors

### Advance Organizer

**Goal.** Given a thin transparent layer, such as a soap film, an oil slick or a lens coating, decide which colors of light come back bright and which come back dark, and compute the film thickness that produces a chosen result.

**What you already have (one-line refreshers).**

- *Superposition & Coherence (ch08.it01):* Two waves of the same frequency that keep a fixed timing relationship add up. If one lags the other by a whole number of cycles they reinforce (**constructive**), and if it lags by a half-integer number of cycles they cancel (**destructive**).
- *Reflection & Refraction (ch08.it02):* In a material of refractive index $n$, light slows to $c/n$. Its **frequency stays the same**, so its wavelength shrinks to $\lambda/n$.

**Notation.** $\lambda$ always means the wavelength in air or vacuum, the number printed on a color chart. The wavelength inside a film of index $n$ is $\lambda/n$.

**New ideas this unit adds (three):**

1. **Optical path length**: a way to count wave cycles that accounts for the slower, shorter-wavelength light inside the film.
2. **Half-cycle shift on reflection from a higher index**: a reflection can turn a wave upside down.
3. **Film interference conditions**: the bright and dark rules that combine the two ideas above.

**When this applies.** A thin layer (roughly the size of a wavelength of light, hundreds of nanometres) lit by light arriving close to head-on, where you see colors or a mirror-like dimming in the reflected light.

> [!question] Entry Prediction  
> A soap bubble is drifting upward in sunlight. Just before it pops, its wall becomes so thin (say 10 nm, far less than one wavelength of visible light) that the top and bottom surfaces are almost the same place. A reflected beam from the top surface and one from the bottom surface travel almost the same distance. Does the bubble wall look **bright** or **black** in reflection at that moment? Commit to a guess before opening the key.

> [!check]- Answer & Why  
> It looks **black**, and this is what is observed in real bubbles. The naive argument says that if the two beams travel equal distances, they are in step and reinforce, so the wall should look brightest. That argument forgets that one of the two reflections turns the wave upside down and the other does not. With almost no extra distance left to compensate, a wave and its upside-down copy cancel. Path difference alone does not decide bright or dark. The rest of this unit builds the bookkeeping that makes this prediction automatic.

---

### Conceptual Why + Worked Example

#### Idea 1: Count cycles, not metres (optical path length)

When light hits a film, part of it reflects from the top surface (call this beam **A**). Part enters, reflects from the bottom surface and comes back out (beam **B**). Both beams head back toward your eye, and they are made from the same original wave, so they are coherent and can interfere. At near-normal incidence, B travels down a distance $t$ and back up a distance $t$, so its extra geometric distance is $2t$.

Here is a concrete case: $\lambda = 600$ nm, film index $n = 1.33$, $t = 300$ nm. The extra trip is $2t = 600$ nm.

| Counting method | Calculation | Cycles of extra travel |
| --- | --- | --- |
| Naive: use the air wavelength | $600 / 600$ | 1.00 |
| Correct: use the wavelength *inside* the film, $\lambda/n = 451$ nm | $600 / 451$ | 1.33 |

The correct count is 1.33 cycles, which is a different answer. The film wavelength is shorter, so more wave cycles fit into the same physical distance. Notice that $\dfrac{L}{\lambda/n} = \dfrac{nL}{\lambda}$.

**Optical path length** (OPL) is the geometric distance multiplied by the index, $\text{OPL} = nL$. Dividing OPL by the air wavelength $\lambda$ gives the true number of wave cycles. For beam B's extra trip, $\text{OPL} = n(2t) = 2nt$.

This refutes the second misconception directly: **the vacuum wavelength does not apply inside the film.** The frequency is unchanged, but the wavelength inside is $\lambda/n$.

#### Idea 2: A reflection can flip the wave

A rope analogy gives the intuition. Send a pulse along a thin, light rope tied to a thick, heavy rope. At the knot, the reflected pulse comes back **upside down**: a crest returns as a trough. If the pulse travels from the heavy rope to the light one, it reflects **right-side up**. Waves travel slower on the heavy rope, much like light travels slower in a higher-index material.

Light behaves the same way. The rope is only an analogy, and the optical rule itself follows from how the electric field must match across a boundary, which we use here without deriving.

> **Rule.** When light traveling in a medium of index $n_\text{a}$ reflects from a medium of **higher** index $n_\text{b} > n_\text{a}$, the reflected wave is inverted. This is a **half-cycle shift**, the same effect as having traveled an extra half-wavelength. If $n_\text{b} < n_\text{a}$, there is no shift.

Only the *reflected* wave flips. A beam passing through a boundary is not inverted.

---

#### Idea 3: Combining them (film interference conditions)

Name the three layers from top to bottom: index $n_1$ (where the light comes from), film $n_2$ (thickness $t$) and $n_3$ below.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 320" role="img" aria-labelledby="film-title">  
<title id="film-title">Two reflected beams from a thin film (svg_diagram)</title>  
<rect x="10" y="20" width="540" height="90" fill="`#cfe8ff`" fill-opacity="0.35" />  
<rect x="10" y="110" width="540" height="80" fill="`#ffe9a8`" fill-opacity="0.55" />  
<rect x="10" y="190" width="540" height="110" fill="`#c8c8c8`" fill-opacity="0.35" />  
<line x1="10" y1="110" x2="550" y2="110" stroke="currentColor" stroke-width="1.5" />  
<line x1="10" y1="190" x2="550" y2="190" stroke="currentColor" stroke-width="1.5" />  
<text x="20" y="42" font-size="13" fill="currentColor">Medium 1 (light starts here), index n₁</text>  
<text x="20" y="132" font-size="13" fill="currentColor">Film, index n₂, thickness t</text>  
<text x="20" y="214" font-size="13" fill="currentColor">Medium 3 (below), index n₃</text>  
<line x1="150" y1="22" x2="190" y2="110" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<line x1="190" y1="110" x2="230" y2="22" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<line x1="190" y1="110" x2="205" y2="190" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#arr)" />  
<line x1="205" y1="190" x2="220" y2="110" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#arr)" />  
<line x1="220" y1="110" x2="260" y2="22" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#arr)" />  
<text x="236" y="34" font-size="15" font-weight="bold" fill="currentColor">A</text>  
<text x="266" y="34" font-size="15" font-weight="bold" fill="currentColor">B</text>  
<text x="80" y="62" font-size="12" fill="currentColor">incoming</text>  
<text x="300" y="76" font-size="12" fill="currentColor">A flips if n₂ &gt; n₁ (top surface)</text>  
<text x="300" y="166" font-size="12" fill="currentColor">B flips if n₃ &gt; n₂ (bottom surface)</text>  
<text x="300" y="148" font-size="12" fill="currentColor">B's extra trip: down t + up t = 2t</text>  
<line x1="520" y1="112" x2="520" y2="188" stroke="currentColor" stroke-width="1.5" marker-start="url(#arr)" marker-end="url(#arr)" />  
<text x="528" y="155" font-size="14" fill="currentColor">t</text>  
<text x="20" y="290" font-size="11" fill="currentColor">Rays drawn tilted so they can be told apart; the formulas assume near-normal incidence.</text>  
</svg>

Beam B differs from beam A in two ways. B has $2nt/\lambda$ extra cycles of travel, and the two beams may differ in whether they were flipped. Count the flips on each surface and compare them. **Only a difference in flips matters**, since a flip shared by both beams cancels out.

The test for being "in step" is whether the total offset is a whole number of cycles or a half-integer number. Writing $m = 0, 1, 2, \dots$ for a whole-number counter:

| Flips at the two surfaces | Net shift between A and B | Bright (reinforce) | Dark (cancel) |
| --- | --- | --- | --- |
| **Exactly one** surface flips | half cycle | $2nt = (m + \tfrac12)\lambda$ | $2nt = m\lambda$ |
| **Zero or two** surfaces flip | none | $2nt = m\lambda$ (with $m \ge 1$) | $2nt = (m+\tfrac12)\lambda$ |

Here $n$ is the film index $n_2$, and $\lambda$ is the air wavelength.

```mermaid
flowchart TD
  S["Step 1: top surface. Compare n1 and n2"] --> T["A flips if n2 is greater than n1"]
  T --> U["Step 2: bottom surface. Compare n2 and n3"]
  U --> V["B flips if n3 is greater than n2"]
  V --> W{"Step 3: exactly one of the two flipped?"}
  W -- "Yes" --> X["Bright: 2nt = (m + 1/2) x wavelength<br/>Dark: 2nt = m x wavelength"]
  W -- "No: zero or two flips" --> Y["Bright: 2nt = m x wavelength<br/>Dark: 2nt = (m + 1/2) x wavelength"]
```

The entry prediction now resolves. For a soap film in air ($n_1 = 1$, $n_2 = 1.33$, $n_3 = 1$), the top surface flips (air to higher index) and the bottom does not (film to lower index), so exactly one flips. As $t \to 0$, we get $2nt \to 0 = m\lambda$ with $m = 0$, which is the **dark** condition. This resolves the first misconception: path difference alone does not decide it.

---

#### Worked Example: why a soap film shows green

**Problem.** A soap film ($n = 1.33$) in air has thickness $t = 300$ nm. White light (400–700 nm) hits it near-normally. Which visible wavelengths are strongly reflected, and what color results?

**Step 1: Name the layers.** Air (1.00), film (1.33), air (1.00). *Why:* the flip rule compares indices at each surface, so we need all three.

**Step 2: Count flips.**

- Top: $1.00 \to 1.33$ is a rise in index, so A **flips**.
- Bottom: $1.33 \to 1.00$ is a drop, so B does **not** flip.

*Why:* exactly one flip means a net half-cycle shift, so the "one flip" row of the table applies.

**Step 3: Compute the optical path.** $2nt = 2 \times 1.33 \times 300\ \text{nm} = 798\ \text{nm}$. *Why:* this is B's extra optical path, the quantity that is compared with $\lambda$ in the conditions.

**Step 4: Solve for the bright wavelengths.** Bright: $\lambda = \dfrac{798}{m + 1/2}$ nm.

| $m$ | $\lambda$ (nm) | Visible? |
| --- | --- | --- |
| 0 | 1596 | No (infrared) |
| 1 | **532** | **Yes (green)** |
| 2 | 319 | No (ultraviolet) |

**Step 5: Solve for the dark wavelengths.** Dark: $\lambda = 798/m$, which gives 798 nm ($m=1$, infrared) and 399 nm ($m=2$, right at the violet edge). Neither lies strongly inside 400–700 nm.

**Step 6: Conclude.** Within the visible range, green near 532 nm is the strongest reflection, so the film looks **green**. Red and blue are only partly reinforced.

**Check by running it.** This short script repeats Steps 3–5 so you can change $n$, $t$ or the flip count.

```python
n, t = 1.33, 300.0       # film index, thickness in nm
one_flip = True          # True when exactly one surface flips
opl = 2 * n * t          # optical path of B's extra trip, in nm (798.0)

for m in range(0, 8):
    half = opl / (m + 0.5)                       # half-integer condition
    whole = opl / m if m > 0 else float("inf")   # whole-integer condition
    bright, dark = (half, whole) if one_flip else (whole, half)
    for label, lam in (("bright", bright), ("dark", dark)):
        if 400 <= lam <= 700:                    # visible range only
            print(label, round(lam, 1), "nm")
```

Expected output: `bright 532.0 nm`. Set `one_flip = False` and rerun to see the table's other row, in which the roles of bright and dark swap.

---

### Faded Example

**Setup.** Two flat glass plates ($n = 1.50$) are held apart by a thin air gap of thickness $t = 825$ nm. Light of $\lambda = 550$ nm comes down through the upper plate near-normally. Here the *film* is the air gap, so $n_1 = 1.50$, $n_2 = 1.00$ and $n_3 = 1.50$. Beam A reflects at the glass-to-air surface, and beam B reflects at the air-to-glass surface below.

Steps 1 and 2 below are done for you. Fill in 3 to 5 yourself before opening the key.

- **Step 1 (done):** Layers are glass (1.50), air (1.00), glass (1.50).
- **Step 2 (done):** Top surface, light goes $1.50 \to 1.00$. Index drops, so A has **no** flip.
- **Step 3 (yours):** What happens at the bottom surface, and how many flips are there in total?
- **Step 4 (yours):** Compute $2nt/\lambda$ for the gap.
- **Step 5 (yours):** Is the gap bright or dark at 550 nm?

> [!question] Your turn  
> Complete Steps 3–5, then open the key.

> [!check]- Answer & Why  
> **Step 3:** Bottom surface: $1.00 \to 1.50$ is a rise in index, so B **flips**. A did not flip, so **exactly one** surface flips.
>
> **Step 4:** $2nt/\lambda = 2(1.00)(825\ \text{nm})/550\ \text{nm} = 1650/550 = 3.0$ cycles, a whole number.
>
> **Step 5:** With exactly one flip, the table gives dark for $2nt = m\lambda$. We have $2nt = 3\lambda$, so the gap is **dark**.
>
> **Why it matters:** if you ignored the flips, "whole number of cycles" would suggest bright. The half-cycle shift reverses the verdict. The same logic explains why the central contact spot in Newton's rings, where $t = 0$, is dark.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| **Light not near-normal** (steeply tilted) | The extra path is no longer simply $2t$, and the bend of the beam inside the film changes the geometry. | Do not use $2nt$ at glancing angles. These formulas are for near-normal incidence only. |
| **Film too thick** (a window pane, a thick plate) | Light has a **coherence length**: the longest delay over which a wave still keeps a fixed timing relationship with a delayed copy of itself. For white light this is only about a micrometre, and it depends on the source. If B's delay exceeds that, A and B no longer interfere. | Expect no colors from millimetre-thick glass in sunlight. A laser has a far longer coherence length, so thicker films can still show fringes. |
| **Using $\lambda$ inside the film** | You count cycles wrongly. | Use the air wavelength $\lambda$ together with $2nt$, or equivalently use $\lambda/n$ with $2t$. Never mix them. |
| **Only comparing path, ignoring flips** | The bright/dark verdict is reversed in half of all cases. | Always run both steps, the path count and the flip count. |
| **Equal indices at a surface** ($n_1 = n_2$) | No reflection occurs there, so no second beam exists. | The film is invisible. There is nothing to interfere. |
| **Uneven film** | Thickness varies across the surface. | Expect bands of color that follow lines of equal thickness. |
| **Metal-coated or absorbing surfaces** | Reflection phase shifts are different from the simple half-cycle rule. | This unit's rule does not apply. |
| **Strongly reflecting surfaces** | More than two beams contribute through repeated bounces. | The two-beam picture works best when each surface reflects only a small fraction of the light, as for glass and water. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: a thinner bubble  
> A soap bubble wall ($n = 1.33$) in air has thickness $t = 200$ nm and is lit near-normally by white light. (a) How many flips occur, and which row of the table applies? (b) Find the wavelengths in the visible range (400–700 nm) that reflect most **strongly** and **most weakly**. (c) What color does the wall look?

> [!check]- Answer & Why  
> **(a)** Air to film flips at the top, and film to air does not flip at the bottom. That is **one** flip, so use the first row: bright when $2nt = (m+\tfrac12)\lambda$, dark when $2nt = m\lambda$.
>
> **(b)** $2nt = 2(1.33)(200) = 532$ nm.
>
> - Bright: $\lambda = 532/(m+\tfrac12)$ gives 1064 nm ($m=0$) and about 355 nm ($m=1$). Neither is in the visible range, so no wavelength is strongly reinforced in 400–700 nm.
> - Dark: $\lambda = 532/m$ gives **532 nm** at $m = 1$, which is green. Green is cancelled.
>
> **(c)** Green is missing and red and blue remain, so the wall looks **pale magenta** or purplish. Note the contrast with the worked example: a different thickness removes a different color from the reflected light.

> [!question] Transfer: an anti-reflection coating  
> A camera lens has glass of index $1.52$, coated with a thin layer of magnesium fluoride ($n = 1.38$). The goal is to **minimize** the reflection of green light at $\lambda = 550$ nm at near-normal incidence. Find the **smallest** coating thickness that works, and say whether this is a "one flip" or "two flips" situation.

> [!check]- Answer & Why  
> **Flips:** Air $(1.00) \to 1.38$ is a rise, so A flips. Coating $(1.38) \to$ glass $(1.52)$ is also a rise, so B flips too. That is **two** flips, which gives no net half-cycle shift (second row of the table).
>
> **Condition:** In that row, dark (cancellation) needs $2nt = (m+\tfrac12)\lambda$. The smallest case is $m = 0$:
>
> $$
> t = \frac{\lambda}{4n} = \frac{550\ \text{nm}}{4 \times 1.38} \approx 99.6\ \text{nm} \approx 100\ \text{nm}.
> $$
>
> **Why:** With no net flip shift, B must fall exactly half a cycle behind A to cancel. B's extra optical path $2nt$ has to equal $\tfrac12\lambda$, so $nt = \lambda/4$. This is called a quarter-wave coating.
>
> **Trap check:** If you had used the soap-film rule (one flip), you would have found the *bright* condition and made a mirror-like coating instead. The flip count decides the design.
>
> **Side effect:** The coating is tuned to green. Red and blue are cancelled less completely, which is why coated lenses often look faintly purple.

---

### Retention Anchors

**Decision triggers**

- Thin transparent layer, near-normal light, colors or dimming seen in reflection: use this procedure.
- Always do **three steps in order**: (1) flips at the top, (2) flips at the bottom, (3) $2nt$ compared with $\lambda$.

**Invariants (true every time)**

- Frequency is fixed. Wavelength inside the film is $\lambda/n$.
- Number of cycles of extra travel $= 2nt/\lambda$, using the **air** wavelength with $2nt$.
- A flip happens only on reflection when the second medium has the **higher** index.
- Only the **difference** in flips between beams A and B matters: exactly one flip swaps the bright and dark rows of the table.

**Error traps**

- "Equal path means bright." Wrong whenever exactly one surface flips. A very thin soap film is the proof, because it is dark.
- Using the air wavelength for the wavelength inside the film.
- Flipping the transmitted beam. Only reflected waves flip.
- Forgetting that a film's colors depend on thickness, so uneven films show bands.
- Applying the rules to a thick pane or a glancing angle, where the formulas fail.

**Compact memory aid:** *Count the flips, then count the cycles. Same flips: whole cycles are bright. Different flips: half cycles are bright.*

**Looking ahead.** Next, in ch08.it05, we look at what happens when a single narrow opening, rather than a film, splits one wave into many contributions that interfere.
