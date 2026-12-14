## Capstone: Diagnose the Regime, Then Solve

### Advance Organizer

**Goal.** Given an unfamiliar electromagnetism problem, you will decide which simplified description is allowed, name the law and why it applies, solve, and then check the answer independently.

**Three new ideas**

- **Regime selection.** A *regime* is a set of conditions under which a particular simplification is valid. Here there are three: static, quasi-static and wave.
- **Charge and energy audit.** An *audit* is a second count, done a different way, of where the charge and the energy went.
- **Limiting-case verification.** A *limiting case* pushes one quantity to an extreme (zero or very large), where you already know what must happen.

**One term to learn first.** A **lumped circuit** treats each part (resistor, capacitor, coil) as a single point-like block, joined by ideal wires with no time delay.

**Prerequisite refreshers**

| Idea | One-sentence refresher |
| --- | --- |
| Conductors at equilibrium | Inside the conducting material $E=0$, excess charge sits on surfaces, and the conductor is at one potential. |
| Multi-loop circuits | Write independent junction equations (charge) and loop equations (energy per charge), then solve them together. |
| Induced electric fields | A changing magnetic flux gives $\oint\vec E\cdot d\vec l=-d\Phi_B/dt$, so voltage can depend on the path. |
| Resonance | At $\omega_0=1/\sqrt{LC}$, the voltages across a series $L$ and $C$ cancel. |
| Maxwell's four laws | Two laws relate flux to sources, and two relate circulation to currents and changing flux. |
| Gratings and resolution | Path differences set where light is bright, and aperture size limits how fine a detail can be separated. |

**When to use this procedure:** whenever a problem does not announce which chapter it came from.

> [!question] Entry Prediction  
> A signal source drives a straight 1.0 m wire. Take the signal speed as $c=3.00\times10^8$ m/s, with the wave travelling one way and no reflections. At one instant, is the current the same at the start, middle and end of the wire:  
> (a) at 60 Hz? (b) at 900 MHz?

> [!check]- Answer & Why  
> Use $\lambda=c/f$.  
> (a) At 60 Hz, $\lambda=5.0\times10^6$ m. The wire is a tiny fraction of one wave, so the current is essentially the same everywhere.  
> (b) At 900 MHz, $\lambda=0.333$ m. The wire holds 3 wavelengths. When the start is at $+$peak, the middle is at $-$peak and the end is at $+$peak again.
>
> Matching ends do **not** show that the whole wire is uniform. The one-current-in-a-series-path rule fails in (b).

You can run this prediction:

```python
import math
c = 3.00e8  # signal speed, m/s
for f in (60, 900e6):
    wavelength = c / f
    print(f"f = {f:.0e} Hz, wavelength = {wavelength:.3g} m")
    for x in (0.0, 0.5, 1.0):
        # current at t = 0, as a fraction of its peak
        i = math.cos(2 * math.pi * x / wavelength)
        print(f"   x = {x} m   i = {i:+.3f}")
```

At 60 Hz it prints `+1.000` three times. At 900 MHz it prints `+1.000`, `-1.000`, `+1.000`.

### Conceptual Why + Worked Example

#### Why the regime comes first

A change made at one end of a device reaches the other end only after a delay of about $d/v$, where $d$ is the size and $v$ is the signal speed. The source meanwhile repeats with period $T=1/f$.

If the delay is tiny compared with the period, every part responds to nearly the same moment of the source:

$$
\frac{d}{v}\ll T \quad\Longleftrightarrow\quad d\ll vT=\lambda
$$

So the test compares **size with wavelength**. Frequency alone does not decide it, and neither does size alone.

| Regime | Test | What you may use |
| --- | --- | --- |
| **Static** | Fields do not change in time (charges at rest, or steady currents) | Coulomb, Gauss, potential; for steady currents, Kirchhoff and magnetic field laws |
| **Quasi-static** | Things change, but $d<\lambda/10$ | Lumped circuits; Faraday for changing flux; $i=C\,dv/dt$ and $v=L\,di/dt$ |
| **Wave** | $d\gtrsim\lambda/10$ | Delay and phase across space: $v=f\lambda$, interference, diffraction, radiation |

The $\lambda/10$ line is an engineering rule of thumb, not a law of nature. Near it, expect noticeable error. For a switching transient with no single frequency, compare $d/v$ with the fastest time over which the signal changes, such as $\tau$.

**Quasi-static is not static.** Induction and displacement current still operate. They are packaged inside the inductors and capacitors.

(svg_diagram) Size divided by wavelength, on a logarithmic scale

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" role="img" aria-label="(svg_diagram) Size divided by wavelength for five examples">  
 <rect x="0" y="0" width="640" height="170" fill="`#ffffff`" />  
 <rect x="60" y="72" width="390" height="16" fill="`#cfe3ff`" />  
 <rect x="450" y="72" width="130" height="16" fill="`#ffd9b3`" />  
 <line x1="450" y1="45" x2="450" y2="115" stroke="#222" stroke-width="2" stroke-dasharray="4 3" />  
 <g fill="#222" font-family="sans-serif" font-size="12" text-anchor="middle">  
 <text x="240" y="84">quasi-static (lumped)</text>  
 <text x="560" y="84">wave</text>  
 <text x="450" y="132">d/λ = 0.1</text>  
 <circle cx="80" cy="80" r="5" /><text x="80" y="62">wire, 60 Hz</text>  
 <circle cx="204" cy="80" r="5" /><text x="204" y="62">charging pad</text>  
 <circle cx="467" cy="80" r="5" /><line x1="467" y1="80" x2="430" y2="38" stroke="#222" /><text x="400" y="32">coating film</text>  
 <circle cx="496" cy="80" r="5" /><line x1="496" y1="80" x2="505" y2="38" stroke="#222" /><text x="505" y="32">antenna</text>  
 <circle cx="546" cy="80" r="5" /><line x1="546" y1="80" x2="590" y2="55" stroke="#222" /><text x="584" y="48">wire, 900 MHz</text>  
 <text x="320" y="158">size divided by wavelength (each step to the right is larger by a factor)</text>  
 </g>  
</svg>

#### The five-step procedure

```mermaid
flowchart TD
    A["1. Diagnose: what changes, how fast, how big?"] --> B{"Do the fields change in time?"}
    B -- "No" --> S["Static"]
    B -- "Yes" --> C{"Is d much smaller than the wavelength?"}
    C -- "Yes" --> Q["Quasi-static"]
    C -- "No" --> W["Wave"]
    S --> N["2. Name the law and the cause it describes"]
    Q --> N
    W --> N
    N --> V["3. Solve in symbols, then numbers"]
    V --> U["4. Audit charge and energy"]
    U --> L["5. Test units and limiting cases"]
    L -- "A test fails" --> A
```

Step 2 prevents the most common mistake: **picking whichever formula contains the given symbols.** A film thickness $d$ and a wavelength $\lambda$ also appear to fit $d\sin\theta=m\lambda$. In that equation, however, $d$ is the spacing between two slits. A film has no slits. Choose by *what causes what*.

| What is happening | Law to name | Why |
| --- | --- | --- |
| Highly symmetric fixed charge | Gauss's law | Symmetry makes the flux simple |
| Less symmetric fixed charge | Superposition of $dq$ | Each charge adds its own field or potential |
| Several resistors and sources | Junction and loop rules | Charge and energy are conserved |
| Changing flux through a loop | Faraday's law | Changing $B$, area or angle drives an EMF |
| Two or more light paths | Phase difference | Path length and reflections set the addition |
| Light changing material | Snell's law | Speed changes while frequency stays fixed |

> [!question] Quick Triage  
> Name the regime and law for each:
>
> 1. A charge $+q$ at rest at the centre of a neutral, thick, conducting spherical shell. Find $E$ everywhere.
> 2. Two batteries and three resistors with shared branches, long after connection.
> 3. White light hits 5000 lines per centimetre ruled on glass.

> [!check]- Answer & Why
>
> 1. **Static.** Use Gauss's law with spherical surfaces, plus $E=0$ in the metal. The inner surface holds $-q$ and the outer holds $+q$. So $E=kq/r^2$ in the cavity, $0$ in the metal and $kq/r^2$ outside.
> 2. **Static** (steady currents). Use junction and loop rules, because one series/parallel shortcut may not reduce a network with two sources.
> 3. **Wave.** Use grating maxima $d\sin\theta=m\lambda$, with $d=1/5000$ cm $=2.0\ \mu$m. Here $d$ really is a slit (line) spacing.

#### Worked Example A: the wireless charging pad

A pad coil makes a changing magnetic field through a phone coil.

**Given (model values):** $N=10$ turns, radius $r=2.0$ cm, field through the coil $B=B_0\sin\omega t$ with $B_0=1.0$ mT, $f=125$ kHz, coil inductance $L=10\ \mu$H, load $R=10\ \Omega$, capacitor $C$ in series.

**Assumed:** the field is uniform over the coil, the pad's field is unaffected by the phone, and coil resistance is zero.

**Find:** the value of $C$ for resonance, and the average power delivered to $R$.

(svg_diagram) Field coupling between the coils, and the phone's equivalent circuit

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img" aria-label="(svg_diagram) Changing field linking pad and phone coils, with series L C R circuit">  
 <rect x="0" y="0" width="640" height="230" fill="`#ffffff`" />  
 <ellipse cx="140" cy="170" rx="90" ry="18" fill="none" stroke="`#b35900`" stroke-width="4" />  
 <ellipse cx="140" cy="75" rx="70" ry="14" fill="none" stroke="#222" stroke-width="4" />  
 <g stroke="`#1d5fbf`" stroke-width="2" marker-end="url(#a)">  
 <line x1="105" y1="172" x2="105" y2="40" /><line x1="140" y1="172" x2="140" y2="35" /><line x1="175" y1="172" x2="175" y2="40" />  
 </g>  
 <g fill="#222" font-family="sans-serif" font-size="12" text-anchor="middle">  
 <text x="140" y="208">pad coil (changing current)</text>  
 <text x="252" y="79">phone coil</text>  
 <text x="140" y="22">B(t), shown at an upward instant</text>  
 <text x="360" y="122">EMF ℰ(t)</text>  
 <text x="490" y="40">L = 10 μH</text>  
 <text x="588" y="122">C</text>  
 <text x="490" y="208">R = 10 Ω (load)</text>  
 </g>  
 <g fill="none" stroke="#222" stroke-width="2">  
 <path d="M400,100 V55 H460 M520,55 H560 V108 M560,128 V180 H520 M460,180 H400 V140" />  
 <circle cx="400" cy="120" r="20" />  
 <path d="M460,55 q7,-14 15,0 q7,-14 15,0 q7,-14 15,0 q7,-14 15,0" />  
 <path d="M545,108 H575 M545,128 H575" />  
 <path d="M460,180 l5,-9 10,18 10,-18 10,18 10,-18 10,18 5,-9" />  
 <path d="M390,120 q5,-10 10,0 q5,10 10,0" />  
 </g>  
</svg>

**Step 1, Diagnose.** $\lambda=c/f=2400$ m, and the coils are about 0.04 m across. So $d/\lambda\approx 2\times10^{-5}$: **quasi-static**. Delay and radiation can be neglected. Induction cannot, since it is how the pad works.

**Step 2, Name the law.** Faraday's law, because the flux changes while nothing moves. ($B\ell v$ needs motion. $B=\mu_0 nI$ gives a solenoid's field, not an EMF.) Then the loop rule applies to the lumped circuit, with the pad's effect shown as $\mathcal E(t)$ and the coil's own flux as $L$.

**Step 3, Solve.** Differentiate the flux linkage:

$$
\mathcal E=-\frac{d}{dt}\big(NAB_0\sin\omega t\big)=-NAB_0\,\omega\cos\omega t
$$

The minus sign records opposition to the flux change. The amplitude, with $A=\pi r^2=1.26\times10^{-3}$ m² and $\omega=2\pi f=7.85\times10^5$ s⁻¹, is

$$
\mathcal E_0=NAB_0\omega=9.87\text{ V}
$$

Resonance removes the opposition from $L$:

$$
C=\frac{1}{\omega^2L}=162\text{ nF},\qquad I_0=\frac{\mathcal E_0}{R}=0.987\text{ A}
$$

$$
\bar P=\tfrac12 I_0^2R=4.87\text{ W}
$$

The factor $\tfrac12$ converts a sinusoid's peak square into its average.

**Step 4, Audit.**

- *Charge:* this is one series loop, so the same current passes through every part. The capacitor plates hold $+q$ and $-q$.
- *Power:* the source supplies $\tfrac12\mathcal E_0I_0=4.87$ W, equal to the load's intake.
- *Storage:* peak $\tfrac12LI_0^2=4.87\ \mu$J. Peak $V_C=I_0/\omega C=7.75$ V, so $\tfrac12CV_C^2=4.87\ \mu$J. The energy swaps fully between coil and capacitor.

Across the air gap, energy travels in the fields, described by the Poynting vector.

**Step 5, Limits.**

- As $f\to0$, $\mathcal E_0\to0$. A steady magnet charges nothing.
- With no capacitor, $Z=\sqrt{R^2+(\omega L)^2}=12.7\ \Omega$ and $\bar P=3.01$ W. Resonance helps, as it should.
- As $R\to0$ at resonance, $I_0\to\infty$. This signals that the neglected coil resistance would then matter.
- Units: T·m²/s = V.

#### Worked Example B: the radio antenna

A dipole antenna 1.5 m long radiates an average 1.0 kW at 100 MHz. **Estimate** the peak electric field 2.0 km away, assuming equal spread in all directions.

**1. Diagnose.** $\lambda=3.0$ m, so the antenna is $\lambda/2$: **wave**. Its current is largest at the centre and zero at the tips. One lumped "series current" does not exist.

**2. Law.** Accelerating charges radiate. Far away, conservation of energy spreads the power over a sphere.

**3. Solve.**

$$
I_{avg}=\frac{P}{4\pi r^2}=1.99\times10^{-5}\text{ W/m}^2
$$

$$
I_{avg}=\tfrac12 c\varepsilon_0E_0^2\ \Rightarrow\ E_0=\sqrt{\frac{2I_{avg}}{c\varepsilon_0}}=0.122\text{ V/m}
$$

Then $B_0=E_0/c=4.1\times10^{-10}$ T.

**4. Audit.** *Energy:* $I_{avg}\times4\pi r^2$ returns 1.0 kW. *Charge:* charge moves back and forth between the arms. It piles up along them, but the antenna's net charge stays zero. Charge is still conserved even though the current varies along the wire.

**5. Limits.** Doubling $r$ quarters the intensity and halves $E_0$. A straight receiving rod at angle $\theta$ to $\vec E$ responds to $E_0\cos\theta$, which vanishes at $90^\circ$.

**Model limit:** a real dipole sends more in some directions and none along its own axis, so 0.122 V/m is a representative estimate.

### Faded Example: the coated glass surface

A film with $n_f=1.38$ coats glass with $n_g=1.52$. Light arrives from air ($n=1.00$), head-on. Find the thinnest film that suppresses reflection at a vacuum wavelength of 550 nm.

```mermaid
flowchart LR
    I["Incoming light in air, n = 1.00"] --> T["Top surface"]
    T -- "reflection 1" --> O["Reflected waves overlap in air"]
    T -- "enters film, n = 1.38" --> Bm["Film-glass surface"]
    Bm -- "reflection 2, after crossing the film twice" --> O
    Bm -- "continues into glass, n = 1.52" --> G["Transmitted light"]
```

**1. Diagnose (done).** The thickness is comparable to the wavelength of light, so this is the **wave** regime.

**2. Law (your turn).** Which relationship applies? Which reflections have a half-cycle shift?

**3. Solve (your turn).** Find $t$.

**4. Audit (your turn).** If less light reflects, where does its energy go?

**5. Limit (your turn).** What should happen as $t\to0$?

> [!question] Fill steps 2 to 5  
> Write an answer with a reason for each step before opening the key.

> [!check]- Answer & Why  
> **2.** Film interference. Both reflections are off a higher index, so **both** shift by half a cycle. The shifts cancel as a relative difference, leaving only the path inside the film.
>
> **3.** Cancellation needs half a cycle of optical path difference:
>
> $$
> 2n_ft=\frac{\lambda}{2}\ \Rightarrow\ t=\frac{550\text{ nm}}{4(1.38)}=99.6\text{ nm}
> $$
>
> **4.** It is transmitted into the glass (assuming no absorption). Interference redistributes energy and does not destroy it.
>
> **5.** With $t\to0$ the path difference vanishes. The two reflections are in step and add, so there is no suppression. This is correct for an essentially uncoated surface.
>
> **Why coated lenses can look purplish:** the 99.6 nm film gives $2n_ft=275$ nm. That is exactly half a cycle only at 550 nm, so red and violet cancel less well. Even at 550 nm, the two reflections are not exactly equal in strength, so a small remnant survives.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| $d\gtrsim\lambda/10$ | Lumped junction and series reasoning applied across the whole device | Track phase with position; treat as waves |
| Switching faster than the crossing time $d/v$ allows | "The whole wire changes at once" | Include delay |
| Changing flux threads a loop outside any coil you modelled | Ordinary loop rule; voltmeter reading depends on lead path | Apply Faraday to that exact loop |
| Very small resistance when a capacitor is switched | Simple RC predicts a huge, sudden current | Include loop inductance, which allows oscillation |
| Aperture much larger than $\lambda$ | Nothing breaks; diffraction spread is just small | Straight rays may suffice |

**Refuting "circuit rules work at any size":** the 900 MHz wire has opposite currents at two points 0.5 m apart. Charge accumulates and drains along the wire. Charge conservation still holds, but the lumped shortcut does not.

Being small is necessary for the lumped model, but not sufficient. You must also account for stray changing flux and stray capacitance when they are significant.

### Exit Check (Unassisted Problem & Transfer)

Work both on paper, using all five steps.

```mermaid
flowchart LR
    C1["C1 = 3.0 pF, charged to 1.2 V"] --- SW["Switch closes at t = 0"]
    SW --- R["R = 2.0 kΩ"]
    R --- C2["C2 = 1.0 pF, uncharged"]
    C2 --- W["Return wire"]
    W --- C1
```

> [!question] Problem 1: charge sharing on a chip  
> The circuit above is about 10 μm across. Signal speed is $1.5\times10^8$ m/s. Find:  
> (a) the regime,  
> (b) the final voltage,  
> (c) the energy turned into heat,  
> (d) the time for $C_2$'s voltage to reach half its final value.  
> Then audit, and test $C_2\to0$ and $C_2\to\infty$.

> [!check]- Answer & Why  
> **Law:** charge conservation fixes the end state, and the loop rule with $i=C\,dv/dt$ fixes the timing.
>
> **(b)** $Q=C_1V_0=3.6$ pC. Current stops when both capacitor voltages match:
>
> $$
> V_f=\frac{Q}{C_1+C_2}=0.90\text{ V}
> $$
>
> **(c)** $U_i=\tfrac12C_1V_0^2=2.16$ pJ and $U_f=\tfrac12(C_1+C_2)V_f^2=1.62$ pJ. So **0.54 pJ** becomes heat.
>
> **(d)** With $q_2$ the charge on $C_2$, the loop rule gives
>
> $$
> R\frac{dq_2}{dt}=\frac{Q-q_2}{C_1}-\frac{q_2}{C_2}
> $$
>
> so $\tau=R\dfrac{C_1C_2}{C_1+C_2}=1.5$ ns. The two capacitors are in series around the loop. Then $t_{1/2}=\tau\ln2=1.04$ ns.
>
> **(a)** Crossing time is $d/v\approx 6.7\times10^{-14}$ s, far less than 1.5 ns: **quasi-static**.
>
> **Independent energy audit:** the starting current is $V_0/R=0.60$ mA and decays as $e^{-t/\tau}$. Then $\int_0^\infty i^2R\,dt=i_0^2R\tau/2=0.54$ pJ. It matches.
>
> **Charge audit:** $C_1$ keeps 2.7 pC and $C_2$ gains 0.9 pC, for a total of 3.6 pC.
>
> **Limits:** $C_2\to0$ gives $V_f\to1.2$ V and no heat. $C_2\to\infty$ gives $V_f\to0$, all 2.16 pJ lost, and $\tau\to RC_1=6$ ns, an ordinary discharge.
>
> **Common trap:** assuming energy is conserved *within the capacitors* gives $V_f\approx1.04$ V. That is wrong, because $R$ removes energy. Changing $R$ changes how long the transfer takes, not how much heat this model produces.

> [!question] Problem 2 (transfer): a "slow" signal  
> A classmate says: "Mains frequency is only 60 Hz, so the current must be the same at both ends of any line." Test this for a 1500 km power line. Take signal speed $c$, one-way travel and no reflections. Then say what changes for a 3 km line.

> [!check]- Answer & Why  
> $\lambda=c/f=5000$ km, so $d/\lambda=0.30$: **wave** treatment is needed.
>
> The delay is $d/c=5.0$ ms, against a period of 16.7 ms. The phase difference is $0.30\times360^\circ=108^\circ$. When the source end is at $+$peak, the far end is at $\cos108^\circ=-0.31$ of peak, flowing the opposite way.
>
> The classmate looked only at frequency. The test is size **relative to** wavelength.
>
> For 3 km, $d/\lambda=6\times10^{-4}$ and the phase difference is about $0.2^\circ$. A quasi-static treatment is good.
>
> **Limit check:** as $d/\lambda\to0$, the phase difference goes to zero and the lumped rule returns.

**Pass standard:** you chose each law by its physical cause, your two audits agreed, and you explained each limit. If you missed the regime, rerun the Python script with your own $f$ and positions. If you missed an audit, rework Worked Example A's Step 4.

### Retention Anchors

**Decision triggers**

| You notice | You think |
| --- | --- |
| Nothing changes in time | Static; look for symmetry or steady-current rules |
| Changes in time, and $d\ll\lambda$ | Lumped circuit; keep $L$, $C$ and induced EMF |
| $d$ comparable to or larger than $\lambda$ | Phase varies with position |
| A switch and a resistor with $C$ or $L$ | Initial value, final value, $\tau$ |
| Two light paths | Optical path plus reflection shifts |

**Invariants**

- Charge is conserved in every regime.
- Energy is conserved when you count all of it: stored, heated, delivered and radiated.
- Frequency stays fixed when light enters a new material.

**Error traps**

- Matching symbols is not matching mechanisms.
- Low frequency does not guarantee lumped behaviour.
- Quasi-static does not mean induction is absent.
- A correct unit does not prove a correct answer, so also test a limit.

**The capstone in one line:** *diagnose, name the cause, solve, audit, push to an extreme.*
