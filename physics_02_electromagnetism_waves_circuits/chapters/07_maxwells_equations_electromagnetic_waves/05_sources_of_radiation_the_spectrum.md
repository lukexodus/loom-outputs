## Sources of Radiation & the Spectrum

### Advance Organizer

**Where we are.** Two earlier units give us what we need:

- **From ch05.it07 (LC oscillation):** charge sloshes back and forth between a capacitor and an inductor at $f = 1/(2\pi\sqrt{LC})$, and resistance drains the energy (damping).
- **From ch07.it04 (Maxwell to light):** a changing $E$ makes a $B$ (Ampère-Maxwell), a changing $B$ makes an $E$ (Maxwell-Faraday), and together they travel as a wave at $c = 1/\sqrt{\mu_0\varepsilon_0}$, with $E = cB$ and $v = \lambda f$.

**The missing piece.** Maxwell's laws say a wave *can* travel. They do not say who *starts* one. This unit answers that, then lines up every kind of electromagnetic wave on one axis.

**Three new ideas (and only three):**

1. Accelerating charges radiate. *Radiate* means "launch a wave that carries energy away."
2. The dipole antenna is the simplest working launcher.
3. The spectrum is the ordering of all these waves by frequency and wavelength.

> [!question] Entry Prediction  
> Using only ch07.it04 and what you know about charges, make three predictions:  
> (a) Does a single charge sitting still launch a wave?  
> (b) Does a steady current in a long straight wire launch one?  
> (c) What would a charge have to do to launch one?
>
> Commit to answers before opening the key.

> [!check]- Answer & Why  
> (a) **No.** A still charge has a fixed $E$ field and no $B$ field. Nothing changes, so there is no changing $E$ or $B$ to feed the Maxwell loop.  
> (b) **No.** A steady current gives a fixed $B$ around the wire, as in the ch04 field of a long straight wire. Fixed fields mean no changes and no wave.  
> (c) **Change its motion.** The fields must change in time, so the charge must *accelerate* (speed up, slow down, or turn). That is idea 1 below.

---

### Chunked Structure & Dual Coding

#### Chunk 1: Why accelerating charges radiate

A charge's field describes where the charge *is*, but distant space learns about changes only at speed $c$. If the charge suddenly jerks, nearby field lines update first and far-away lines still point at the old position. Between them is a kink in the field that moves outward at $c$. That kink is a changing $E$, which creates a changing $B$ by Ampère-Maxwell, which creates a changing $E$ by Maxwell-Faraday, and so on. It is the self-sustaining wave from ch07.it04.

A charge moving at **constant velocity** has no kink to announce: its field just rides along with it. So the rule is:

> **No acceleration, no radiation. Acceleration (including turning) means radiation.**

```mermaid
flowchart LR
  A["Oscillator drives charges back and forth"] --> B["Charges accelerate"]
  B --> C["E and B near the charges keep changing"]
  C --> D["Each changing field creates the other"]
  D --> E["Wave leaves at speed c, frequency = oscillator frequency"]
```

#### Chunk 2: The dipole antenna

An **oscillator** is a circuit that produces a voltage alternating at a chosen frequency $f$. An **antenna** is a conductor shaped to launch (or catch) waves. The simplest launcher is two straight rods end to end with the oscillator across the small gap between them.

| Moment in the cycle | Top rod | Bottom rod | Charges' motion | Field picture |
| --- | --- | --- | --- | --- |
| Start | $+$ | $-$ | Pushed toward ends, slowing to a stop | A dipole map (ch01.it05), pointing one way |
| Half cycle later | $-$ | $+$ | Rushing back through the middle | The same dipole map, flipped |
| Full cycle | $+$ | $-$ | Back to start | The flipping repeats $f$ times per second |

The charges move like $x = A\sin\omega t$, so their acceleration is $a = -\omega^2 x$ (ch05). It is nonzero almost the whole cycle, so the antenna radiates continuously. The wave has **the same frequency as the charge oscillation**, which is $f = \omega/2\pi$.

This is the LC circuit from ch05.it07 with the capacitor plates pulled apart into rods. The field now spreads into space and energy leaves with the wave. From the oscillator's side, that loss acts like damping, so the oscillator must keep driving.

**Rule of thumb** (stated without derivation here): an antenna launches waves well when its total length is comparable to the wavelength, with $\tfrac{1}{2}\lambda$ the classic choice. A wire much shorter than $\lambda$ radiates very weakly.

#### Worked Example: sizing an FM antenna

**Problem.** An FM station broadcasts at $f = 100\ \text{MHz}$. Find $\lambda$ and the rod lengths of a half-wave dipole.

1. **Convert units.** $f = 100\ \text{MHz} = 1.00\times10^{8}\ \text{Hz}$. *Why:* SI units keep $v = \lambda f$ consistent with $c$ in m/s.
2. **Use $v = \lambda f$ with $v = c$.** $\lambda = c/f = \dfrac{3.00\times10^{8}\ \text{m/s}}{1.00\times10^{8}\ \text{s}^{-1}} = 3.00\ \text{m}$. *Why:* every electromagnetic wave in empty space moves at $c$.
3. **Half-wave total length.** $\tfrac{1}{2}\lambda = 1.50\ \text{m}$. *Why:* that matches the rule of thumb above.
4. **Per rod.** The two rods share this length, so each is about $0.75\ \text{m}$.
5. **Dimension check.** $\text{m/s} \div \text{s}^{-1} = \text{m}$, so the units work.

#### Faded Example 1

**Problem.** An AM station broadcasts at $1000\ \text{kHz}$. Find $\lambda$ and the half-wave length.

Steps 1 and 2 are given: $f = 1.00\times10^{6}\ \text{Hz}$, and $\lambda = c/f$.

> [!question]  
> Complete the calculation. What are $\lambda$ and $\tfrac12\lambda$? Why are AM towers so tall?

> [!check]- Answer & Why  
> $\lambda = \dfrac{3.00\times10^{8}}{1.00\times10^{6}} = 300\ \text{m}$, so $\tfrac12\lambda = 150\ \text{m}$. Lower frequency means longer wavelength, and a good antenna must be comparable in size to $\lambda$. That is why AM towers are far taller than a FM rod of about 1.5 m.

#### Chunk 3: The spectrum on one axis

All electromagnetic waves obey the same laws and travel at $c$. They differ only in $f$ (and so in $\lambda = c/f$).

**(svg_diagram) Spectrum on a log axis: frequency (top) and wavelength (bottom)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 185" role="img" style="width:100%;max-width:720px;color:inherit">  
<title>Electromagnetic spectrum axis (svg_diagram)</title>  
<g font-family="sans-serif" font-size="11" fill="currentColor" stroke="currentColor">  
<rect x="40" y="60" width="168" height="40" fill-opacity="0.08" stroke-width="1" />  
<rect x="208" y="60" width="113" height="40" fill-opacity="0.18" stroke-width="1" />  
<rect x="321" y="60" width="118" height="40" fill-opacity="0.08" stroke-width="1" />  
<rect x="439" y="60" width="10" height="40" fill="`#e0a800`" fill-opacity="0.9" stroke-width="1" />  
<rect x="449" y="60" width="60" height="40" fill-opacity="0.08" stroke-width="1" />  
<rect x="509" y="60" width="113" height="40" fill-opacity="0.18" stroke-width="1" />  
<rect x="622" y="60" width="57" height="40" fill-opacity="0.08" stroke-width="1" />  
<g stroke="none" text-anchor="middle">  
<text x="124" y="85">Radio</text>  
<text x="264" y="85">Microwave</text>  
<text x="380" y="85">Infrared</text>  
<text x="479" y="85">UV</text>  
<text x="565" y="85">X-ray</text>  
<text x="650" y="85">Gamma</text>  
<text x="444" y="40">Visible</text>  
</g>  
<line x1="444" y1="44" x2="444" y2="60" stroke-width="1" />  
<g stroke-width="1">  
<line x1="40" y1="100" x2="40" y2="106" /><line x1="115" y1="100" x2="115" y2="106" /><line x1="190" y1="100" x2="190" y2="106" /><line x1="266" y1="100" x2="266" y2="106" /><line x1="341" y1="100" x2="341" y2="106" /><line x1="416" y1="100" x2="416" y2="106" /><line x1="491" y1="100" x2="491" y2="106" /><line x1="566" y1="100" x2="566" y2="106" /><line x1="642" y1="100" x2="642" y2="106" />  
</g>  
<g stroke="none" text-anchor="middle">  
<text x="40" y="120">10⁴</text><text x="115" y="120">10⁶</text><text x="190" y="120">10⁸</text><text x="266" y="120">10¹⁰</text><text x="341" y="120">10¹²</text><text x="416" y="120">10¹⁴</text><text x="491" y="120">10¹⁶</text><text x="566" y="120">10¹⁸</text><text x="642" y="120">10²⁰</text>  
<text x="360" y="137" font-style="italic">frequency f in Hz (log scale, higher to the right)</text>  
<text x="40" y="158">30 km</text><text x="190" y="158">3 m</text><text x="341" y="158">0.3 mm</text><text x="491" y="158">30 nm</text><text x="642" y="158">3 pm</text>  
<text x="360" y="177" font-style="italic">wavelength λ = c/f (shorter to the right)</text>  
</g>  
</g>  
</svg>

Band edges are conventions and neighboring bands overlap, so treat the numbers as approximate.

| Band | Typical $f$ | Typical $\lambda$ | Where it comes from |
| --- | --- | --- | --- |
| Radio | below $\sim 10^{9}$ Hz | metres to km | Oscillating currents in antennas |
| Microwave | $10^{9}$–$10^{11}$ Hz | mm to 10s of cm | Oscillating circuits (Wi-Fi, radar, ovens) |
| Infrared | $10^{11}$–$4\times10^{14}$ Hz | $\mu$m to mm | Jiggling charges in warm matter |
| Visible | $4$–$7.5\times10^{14}$ Hz | $\sim 400$–$700$ nm | Electrons in hot or excited atoms |
| Ultraviolet | $\sim 10^{15}$–$10^{16}$ Hz | 10s of nm | Electrons in atoms, very hot matter |
| X-ray | $\sim 10^{16}$–$10^{19}$ Hz | $\sim 0.1$–$10$ nm | Fast electrons stopped abruptly (large deceleration) |
| Gamma | above $\sim 10^{19}$ Hz | below $\sim 0.1$ nm | Atomic nuclei |

Every source in the last column is charges accelerating, only at wildly different rates.

#### Faded Example 2

**Problem.** Green light has $\lambda = 550\ \text{nm}$. Find $f$ and confirm the band.

Step 1 is given: $550\ \text{nm} = 5.50\times10^{-7}\ \text{m}$.

> [!question]  
> Rearrange $v = \lambda f$ for $f$ and compute it. Is the answer inside the visible band?

> [!check]- Answer & Why  
> $f = c/\lambda = \dfrac{3.00\times10^{8}}{5.50\times10^{-7}} \approx 5.45\times10^{14}\ \text{Hz}$. This lies between $4$ and $7.5\times10^{14}\ \text{Hz}$, so it is visible. Cross-check with the axis: $5.45\times10^{14}$ sits just right of the $10^{14}$ tick, inside the thin amber band.

#### Try it (short script)

```python
c = 3.00e8
for name, f in [("AM radio", 1.0e6), ("FM radio", 1.0e8),
                ("Wi-Fi", 2.4e9), ("Green light", 5.5e14)]:
    print(f"{name:12s} f={f:.2e} Hz  lambda={c/f:.3g} m")
```

> [!question]  
> Before running it, predict the *trend* of $\lambda$ down the list. Then check against the printed values.

> [!check]- Answer & Why  
> $\lambda$ falls steadily: 300 m, 3 m, 0.125 m, then $5.45\times10^{-7}$ m. Since $\lambda = c/f$ with $c$ fixed, $\lambda$ and $f$ are inversely related, so each step to higher frequency shrinks the wavelength.

---

### Discriminative Contrast

| Confusable twins | Radiates? / Same? | Why |
| --- | --- | --- |
| **Steady current** vs **oscillating current** in a wire | Steady: no. Oscillating: yes (weakly if the wire is much shorter than $\lambda$) | Steady $I$ means constant drift velocity, so no acceleration and a fixed $B$. Oscillating $I$ means accelerating charges and changing fields. |
| **Radio wave** vs **visible light** | Same kind of wave | Same Maxwell laws, same $c$, same $E = cB$. They differ in $f$ and $\lambda$, and in how they are produced and detected. |
| **Constant speed in a line** vs **constant speed in a circle** | Line: no. Circle: yes | A circle is acceleration (centripetal, ch03), so the field must keep changing. |
| **Order by $f$** vs **order by $\lambda$** | Opposite orders | $\lambda = c/f$: higher $f$ means shorter $\lambda$. |

**Misconception 1: "Radio waves and light are different phenomena."** Fix: they are one phenomenon. A radio dipole and a glowing atom are both accelerating charges, and the only change along the axis is how fast the charges shake. The eye responds only to a narrow slice, which makes the slice seem special.

**Misconception 2: "A steady current in a straight wire radiates."** Fix: steady $I$ makes a steady $B$ and nothing is changing. A power line carries 60 Hz, which has $\lambda = c/f = 5\times10^{6}\ \text{m}$ (5000 km). The wires are far shorter than that, so they radiate very little. The brief change when a current is switched on or off does radiate, because the charges are accelerating then.

**Boundary.** This classical picture works well for antennas, where huge numbers of electrons move together in step. It does **not** explain:

- why atoms emit only particular colors (atomic line spectra);
- effects that treat light as countable packets (photon effects).

Those need quantum theory, beyond this unit.

---

### Exit Check (Retrieval & Discrimination)

> [!question]  
> **1.** For each charge motion, say whether it radiates and give the reason in one phrase: (a) at rest; (b) constant velocity in a straight line; (c) constant speed around a circle; (d) steady current in a wire; (e) oscillating back and forth.

> [!check]- Answer & Why  
> (a) No, nothing changes. (b) No, the field simply moves along. (c) **Yes**, turning is acceleration. (d) No, constant drift velocity and a static $B$. (e) **Yes**, it is accelerating nearly all the time. The deciding question is always "is the field changing because the charge accelerates?"

> [!question]  
> **2.** A Wi-Fi router transmits at $2.4\ \text{GHz}$. Find $\lambda$, name the band, and estimate the length of a half-wave dipole.

> [!check]- Answer & Why  
> $f = 2.4\times10^{9}\ \text{Hz}$, so $\lambda = \dfrac{3.00\times10^{8}}{2.4\times10^{9}} = 0.125\ \text{m}$ (12.5 cm). That is the microwave band. A half-wave dipole is $\tfrac12\lambda \approx 6\ \text{cm}$, which is why router antennas are small.

> [!question]  
> **3.** Order from **longest to shortest wavelength**: X-ray, visible, radio, infrared, ultraviolet. Then state the order by frequency.

> [!check]- Answer & Why  
> Longest to shortest $\lambda$: radio, infrared, visible, ultraviolet, X-ray. Frequency is exactly reversed (X-ray highest), because $\lambda = c/f$ is an inverse relation and all of these travel at $c$.

> [!question]  
> **4.** A classmate says, "An AM broadcast is an electromagnetic wave, but red light is something else, since only one of them comes from circuits." Give two properties they share and say what actually differs.

> [!check]- Answer & Why  
> They share the speed $c = 1/\sqrt{\mu_0\varepsilon_0}$ in empty space and the relation $E = cB$ with $E$ and $B$ in phase (also mutually perpendicular to each other and to the travel direction). Both obey $v = \lambda f$. What differs is $f$ and $\lambda$, and what makes them: antenna charges for AM, atomic electrons for red light.

> [!question]  
> **5.** Which of these can the classical accelerating-charge picture explain, and which can it not? (i) why a longer antenna suits a lower-frequency station; (ii) why hydrogen gas glows with a few specific colors.

> [!check]- Answer & Why  
> (i) **Yes**: antenna size is tied to $\lambda = c/f$ through classical radiation. (ii) **No**: specific atomic line colors need quantum theory, which is the stated boundary of this model.

---

### Retention Anchors

- **No acceleration, no wave. Acceleration means wave.** Steady $I$ and constant velocity do not radiate. Oscillation and circling do.
- **Wave frequency = frequency of the charge's oscillation.**
- **Antenna rule of thumb:** radiates well when its length is $\sim \tfrac12\lambda$. The 100 MHz FM case gives $\lambda = 3\ \text{m}$ and rods of about $0.75\ \text{m}$ each.
- **$\lambda = c/f$ with $c = 3.00\times10^{8}\ \text{m/s}$.** Higher $f$ means shorter $\lambda$.
- **Order (low $f$ to high $f$):** Radio, Microwave, Infrared, Visible, Ultraviolet, X-ray, Gamma. Mnemonic: *"Rabbits Mate In Very Unusual eXpensive Gardens."*
- **Contrast pairs:** steady vs oscillating current; radio vs light (same wave, different $f$); line vs circle at constant speed; $f$-order vs $\lambda$-order.
- **Boundary:** classical radiation explains antennas. It does not explain atomic line spectra or photon effects.
- **Next unit:** ch07.it06 asks how much energy these waves carry.
