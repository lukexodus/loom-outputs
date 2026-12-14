## Waves and Light: Wavelength, Frequency, and the Speed Relation

### Advance Organizer

**Where you are:** this is a pre-training unit on a physical idea that chemistry borrows. Later, chemists use light given off or absorbed by matter to work out what is happening inside it.

**The problem this solves:** radio signals, the warmth you feel from a fire, the colour green and a medical X-ray seem unrelated. They are one kind of wave, and one short equation connects the numbers that describe them.

**Two refreshers:**

- **Unit-factor method:** multiply by a fraction equal to 1, arranged so that the unwanted unit cancels.
- **Isolating an unknown:** do the same operation to both sides of an equation until the unknown stands alone.

> [!question] Entry Prediction  
> Red light and violet light leave the same lamp at the same instant and cross a **vacuum** (space with nothing in it). Red has a repeat length of about 700 nm and violet about 400 nm.
>
> 1. Which one arrives first?
> 2. Which one delivers more waves to a detector each second?
>
> Write both answers and one reason before opening the key.

> [!check]- Answer & Why
>
> 1. **They arrive together.** In a vacuum, all colours of light travel at the same speed.
> 2. **Violet delivers more.** Its waves are shorter, so more of them fit into the stretch of light that arrives in one second.
>
> If you chose "violet arrives first because it has more waves", you treated the number of waves per second as a speed. The next section separates the two.

### Concrete-to-Abstract Model

#### Step 1: A concrete case (a shaken rope)

Stretch a long rope and shake one end up and down steadily. Humps travel along it. The top of each hump is a **crest**, and the bottom of each dip is a **trough**.

Now put a fixed marker beside the rope and measure two things:

- Neighbouring crests are **0.50 m** apart.
- **4.0 crests** pass the marker each second.

How fast does the pattern travel? Each passing crest means another 0.50 m of pattern has gone by.

| Time watched | Crests past the marker | Length of pattern gone by |
| --- | --- | --- |
| 1.0 s | 4 | 4 × 0.50 m = 2.0 m |
| 2.0 s | 8 | 4.0 m |
| 3.0 s | 12 | 6.0 m |

The pattern moves 2.0 m every second, so its speed is **2.0 m/s**. The rope itself does not travel to the far end. Each bit of rope moves up and down while the *pattern* moves along.

#### Step 2: The picture and its names

**Figure 1: Wave anatomy (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 260" width="100%" role="img">  
<title>Wave anatomy (svg_diagram)</title>  
<line x1="40" y1="140" x2="600" y2="140" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
<path d="M60,140 C100,46.7 140,46.7 180,140 C220,233.3 260,233.3 300,140 C340,46.7 380,46.7 420,140 C460,233.3 500,233.3 540,140" fill="none" stroke="currentColor" stroke-width="3" />  
<line x1="120" y1="70" x2="120" y2="35" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="360" y1="70" x2="360" y2="35" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="120" y1="42" x2="360" y2="42" stroke="currentColor" stroke-width="1.5" />  
<polygon points="120,42 130,37 130,47" fill="currentColor" />  
<polygon points="360,42 350,37 350,47" fill="currentColor" />  
<text x="240" y="30" text-anchor="middle" font-size="15" fill="currentColor">wavelength λ (crest to next crest)</text>  
<line x1="360" y1="70" x2="590" y2="70" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="580" y1="70" x2="580" y2="140" stroke="currentColor" stroke-width="1.5" />  
<polygon points="580,70 575,80 585,80" fill="currentColor" />  
<polygon points="580,140 575,130 585,130" fill="currentColor" />  
<text x="590" y="102" font-size="14" fill="currentColor">amplitude</text>  
<text x="590" y="120" font-size="14" fill="currentColor">A</text>  
<text x="80" y="66" text-anchor="middle" font-size="13" fill="currentColor">crest</text>  
<text x="240" y="232" text-anchor="middle" font-size="13" fill="currentColor">trough</text>  
<text x="575" y="160" text-anchor="middle" font-size="12" fill="currentColor">rest line</text>  
<text x="330" y="254" text-anchor="middle" font-size="13" fill="currentColor">position along the rope →</text>  
</svg>

| Name | Symbol | Meaning | Unit | Rope value |
| --- | --- | --- | --- | --- |
| **Wavelength** | $\lambda$ ("lambda") | Length of one full repeat | m | 0.50 m |
| **Amplitude** | $A$ | Height from the **rest line** (undisturbed position) to a crest | depends on the wave | set by how far your hand moves |
| **Frequency** | $\nu$ ("nu") | Full repeats (**cycles**) passing a point each second | hertz, Hz | 4.0 Hz |
| **Period** | $T$ | Time for one full cycle to pass a point | s | 0.25 s |

The **hertz** is a name for "per second": $1\text{ Hz} = 1\text{ s}^{-1} = 1/\text{s}$. The Greek letter $\nu$ looks like the letter $v$, but $\nu$ is frequency and $v$ is speed.

Period and frequency are reciprocals. If 4 crests pass each second, each one takes a quarter of a second:

$$
T = \frac{1}{\nu} = \frac{1}{4.0\text{ s}^{-1}} = 0.25\text{ s}
$$

**Read the horizontal axis first.** On a snapshot (horizontal axis = position), one repeat is the wavelength. On a recording at one point (horizontal axis = time), one repeat is the period.

> [!question] Label check  
> A snapshot of a wave measures 12 cm vertically from crest to trough, and 15 cm horizontally from a crest to the *nearest trough*. Find $A$ and $\lambda$.

> [!check]- Answer & Why  
> $A = 6.0$ cm and $\lambda = 30$ cm. Amplitude is measured from the rest line, which is halfway between crest and trough. A crest to the nearest trough is only half a repeat, so the full wavelength is twice 15 cm.

#### Step 3: The invariant (what always holds)

The rope calculation was "length of one wave × number of waves per second":

$$
v = \lambda\nu \qquad \text{units: } \text{m} \times \text{s}^{-1} = \text{m/s}
$$

**Light** is also a wave, but it needs no rope, water or air. What rises and falls is the electric force that a charge would feel as the light passes, together with a matching magnetic effect. So for light, a wave drawing shows the changing strength of that force, not a wiggly path through space.

Light in a vacuum has a special speed, given the symbol $c$:

$$
c = \lambda\nu, \qquad c = 3.00 \times 10^{8}\text{ m/s}
$$

(The defined value is exactly 299 792 458 m/s. We use it rounded to three significant figures.)

Because $c$ is fixed, wavelength and frequency trade off:

| $\lambda$ | $\nu$ | $\lambda \times \nu$ |
| --- | --- | --- |
| 300 nm | $1.00 \times 10^{15}$ Hz | $3.00 \times 10^8$ m/s |
| 600 nm | $5.00 \times 10^{14}$ Hz | $3.00 \times 10^8$ m/s |
| 1200 nm | $2.50 \times 10^{14}$ Hz | $3.00 \times 10^8$ m/s |

Doubling $\lambda$ halves $\nu$. This is an **inverse** relationship.

#### Step 4: One family, the electromagnetic spectrum

All waves of this electric-and-magnetic kind are called **electromagnetic waves**. The full range, sorted by wavelength, is the **electromagnetic spectrum**. It is one continuous family, and the band names are labels for ranges of it.

| Band (longest λ first) | Approximate wavelength | Approximate frequency (Hz) | Familiar example |
| --- | --- | --- | --- |
| Radio | longer than 1 m | below $3 \times 10^{8}$ | FM broadcasts |
| Microwave | 1 mm to 1 m | $3 \times 10^{8}$ to $3 \times 10^{11}$ | microwave oven |
| Infrared | 700 nm to 1 mm | $3 \times 10^{11}$ to $4.3 \times 10^{14}$ | warmth from a fire |
| Visible | 400 to 700 nm | $4.3 \times 10^{14}$ to $7.5 \times 10^{14}$ | colours you see |
| Ultraviolet | 10 to 400 nm | $7.5 \times 10^{14}$ to $3 \times 10^{16}$ | sunburn |
| X-ray | 0.01 to 10 nm | $3 \times 10^{16}$ to $3 \times 10^{19}$ | bone images |
| Gamma ray | shorter than 0.01 nm | above $3 \times 10^{19}$ | some radioactive sources |

Going **down** the table, wavelength gets shorter and frequency gets higher. The band edges are conventions, not sharp physical walls, and some neighbouring names overlap. Microwaves are often counted as part of radio.

Within visible light the order is red (longest λ), orange, yellow, green, blue, violet (shortest λ). The names help: **infra**red lies *below* red in frequency, and **ultra**violet lies *beyond* violet.

### Worked -> Faded Practice + Misconception Repair

The value of $c$ is in metres per second, so a wavelength must be in **metres** before you use it. Otherwise nm and m will not cancel.

```mermaid
flowchart LR
    A["Wavelength in nm"] -->|"multiply by 10⁻⁹ m / 1 nm"| B["Wavelength in m"]
    B -->|"ν = c ÷ λ"| C["Frequency in s⁻¹ (Hz)"]
    C -->|"λ = c ÷ ν"| B
    B -->|"multiply by 1 nm / 10⁻⁹ m"| A
```

#### Worked Example A: wavelength to frequency

**Green light has λ = 530 nm (three significant figures). Find ν.**

**1. Convert to metres**, so that the length unit matches $c$:

$$
530\text{ nm} \times \frac{10^{-9}\text{ m}}{1\text{ nm}} = 5.30 \times 10^{-7}\text{ m}
$$

**2. Isolate the unknown.** Divide both sides of $c = \lambda\nu$ by $\lambda$:

$$
\nu = \frac{c}{\lambda}
$$

**3. Substitute with units**, so that the units can check your algebra:

$$
\nu = \frac{3.00 \times 10^{8}\text{ m/s}}{5.30 \times 10^{-7}\text{ m}} = 5.66 \times 10^{14}\text{ s}^{-1} = 5.66 \times 10^{14}\text{ Hz}
$$

Metres cancel, leaving "per second", which is right for a frequency.

**4. Check against the spectrum.** The result falls inside the visible range, as green light must.

#### Worked Example B: frequency to wavelength

**An FM station broadcasts at $9.95 \times 10^{7}$ Hz (99.5 on the dial, in millions of hertz). Find λ.**

**1. Rewrite Hz as s⁻¹** so the cancellation is visible: $9.95 \times 10^{7}\text{ s}^{-1}$.

**2. Isolate λ** by dividing both sides of $c = \lambda\nu$ by $\nu$: $\lambda = c/\nu$.

**3. Substitute:**

$$
\lambda = \frac{3.00 \times 10^{8}\text{ m/s}}{9.95 \times 10^{7}\text{ s}^{-1}} = 3.02\text{ m}
$$

**4. Check:** longer than 1 m, so it is a radio wave.

#### Faded Example 1: you supply the steps

> [!question] A microwave oven operates at $2.45 \times 10^{9}$ Hz
>
> 1. Rewrite the frequency: $\nu =$ ______ (unit: ______)
> 2. Rearranged equation: $\lambda =$ ______
> 3. Substitute and calculate: $\lambda =$ ______ m
> 4. Band check: ______

> [!check]- Answer & Why
>
> 1. $\nu = 2.45 \times 10^{9}\text{ s}^{-1}$, because Hz means per second.
> 2. $\lambda = c/\nu$, from dividing both sides by $\nu$.
> 3. $\lambda = (3.00 \times 10^{8}\text{ m/s}) \div (2.45 \times 10^{9}\text{ s}^{-1}) = 0.122$ m, about 12 cm.
> 4. Microwave, since it lies between 1 mm and 1 m.

#### Faded Example 2: less support

> [!question] A violet light has ν = $7.31 \times 10^{14}$ Hz  
> Find its wavelength **in nm**. Only the plan is given: find metres first, then convert.

> [!check]- Answer & Why
>
> $$
> \lambda = \frac{3.00 \times 10^{8}\text{ m/s}}{7.31 \times 10^{14}\text{ s}^{-1}} = 4.10 \times 10^{-7}\text{ m}
> $$
>
>
>
> $$
> 4.10 \times 10^{-7}\text{ m} \times \frac{1\text{ nm}}{10^{-9}\text{ m}} = 410\text{ nm}
> $$
>
> The conversion factor is flipped compared with Example A because now **m** must cancel. A result near 400 nm fits violet.

#### Misconception repair

**Misconception 1: "Higher frequency means longer wavelength."**

Return to the rope, where the speed stays at 2.0 m/s as long as you use the same rope at the same tightness. Shake 4 times a second and crests are 0.50 m apart. Shake 8 times a second and each new crest starts after half the time, so the previous one has moved only half as far. The spacing is now 0.25 m.

**Faster shaking packs crests closer. It does not make them travel faster.** At a fixed speed, higher ν means shorter λ.

**Misconception 2: "Different colours travel at different speeds in a vacuum."**

They do not. Compare the two ends of the visible range:

| Colour | λ | ν | λ × ν |
| --- | --- | --- | --- |
| Red | 700 nm | $4.29 \times 10^{14}$ Hz | $3.00 \times 10^{8}$ m/s |
| Violet | 400 nm | $7.50 \times 10^{14}$ Hz | $3.00 \times 10^{8}$ m/s |

Colours differ in λ and ν, while sharing $c$. The idea often comes from a glass prism spreading white light into colours. That happens because *inside glass*, different colours are slowed by slightly different amounts. Glass is not a vacuum.

#### Boundary conditions: when $c = \lambda\nu$ applies

| Situation | What to use |
| --- | --- |
| Any electromagnetic wave in a vacuum | $c = \lambda\nu$ |
| Light in air | $c = \lambda\nu$ is an excellent approximation (air slows light by about 0.03%) |
| Light in water or glass | $v = \lambda\nu$ with the slower speed $v$. Frequency stays the same, so wavelength shortens |
| Sound, rope or water waves | $v = \lambda\nu$ with **that wave's own speed**. Never use $c$ |

Sound is **not** part of the electromagnetic spectrum. It is a wave of squeezing and spreading in a material, and it travels at about 343 m/s in air at 20 °C.

### Exit Check (Production & Transfer)

Close the sections above. Use only a calculator, paper and $c = 3.00 \times 10^{8}$ m/s.

> [!question] 1. Produce from memory  
> Draw a wave and label wavelength and amplitude. Then list radio, infrared, visible, ultraviolet and X-ray from **longest to shortest wavelength**, and state what happens to frequency along your list.

> [!check]- Answer & Why
>
> - λ runs horizontally from one point to the matching point on the next wave, such as crest to crest. $A$ runs vertically from the rest line to a crest.
> - Order: **radio, infrared, visible, ultraviolet, X-ray**.
> - Frequency **increases** along the list, because all share $c$ and $\nu = c/\lambda$. A smaller divisor gives a larger result.

> [!question] 2. Explain the cause  
> Two waves travel at the same speed, and one has twice the frequency of the other. In two or three sentences, explain why its wavelength must be half as long. Do not answer with "because of the formula".

> [!check]- Answer & Why  
> The higher-frequency wave sends out a new crest after half as much time. In that time, the previous crest (moving at the same speed) covers only half the distance. So neighbouring crests are half as far apart.
>
> A complete answer mentions both the **equal speed** and the **shorter time between crests**.

> [!question] 3. New application  
> In a vacuum, source P emits at λ = 254 nm and source Q emits at ν = $2.83 \times 10^{13}$ Hz. Both switch on together, the same distance from a detector.
>
> 1. Find ν for P and λ for Q.
> 2. Name each band.
> 3. Which signal reaches the detector first?

> [!check]- Answer & Why  
> **P:** $254\text{ nm} = 2.54 \times 10^{-7}$ m, so $\nu = (3.00 \times 10^{8}) \div (2.54 \times 10^{-7}) = 1.18 \times 10^{15}$ Hz. This is **ultraviolet**.
>
> **Q:** $\lambda = (3.00 \times 10^{8}) \div (2.83 \times 10^{13}) = 1.06 \times 10^{-5}$ m, which is $1.06 \times 10^{4}$ nm. This is **infrared**.
>
> **Arrival:** at the same time. Both are electromagnetic waves in a vacuum, so both travel at $c$, however different their λ and ν are.

> [!question] 4. Find the error  
> For a 686 Hz sound in air at 20 °C, a student writes $\lambda = (3.00 \times 10^{8}) \div 686 = 4.37 \times 10^{5}$ m. Explain the mistake and correct it.

> [!check]- Answer & Why  
> The student used the speed of light for a sound wave. The relation "speed = λ × ν" holds, but the speed must belong to the wave in question:
>
> $$
> \lambda = \frac{343\text{ m/s}}{686\text{ s}^{-1}} = 0.500\text{ m}
> $$

If any item failed, redo the matching worked example on a blank page, then retry that item tomorrow without looking.

### Retention Anchors

**Core primitives**

- **Wavelength λ:** length of one repeat (m).
- **Amplitude A:** rest line to crest.
- **Frequency ν:** cycles per second (Hz = s⁻¹).
- **Period T:** seconds per cycle, $T = 1/\nu$.

**Causal edges**

- More crests per second at the same speed → crests packed closer → shorter λ.
- $v = \lambda\nu$ because (length per wave) × (waves per second) = length per second.
- nm must become m before using $c$, so that length units cancel.

**Spectrum (λ long → short, ν low → high)**

Radio → microwave → infrared → visible (red → violet) → ultraviolet → X-ray → gamma

**Boundary conditions**

- $c = 3.00 \times 10^{8}$ m/s is for electromagnetic waves in a vacuum (and, closely, in air).
- In other materials, or for other kinds of wave, use that wave's own speed.
- Amplitude does not appear in $v = \lambda\nu$.
