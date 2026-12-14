## Displacement Current: Repairing Ampère

### Advance Organizer

You have two rules about fields going around closed loops:

- **Ampère's law:** a current through a loop goes with a magnetic field $\vec B$ circling it.
- **Maxwell-Faraday law:** a changing magnetic flux goes with an electric field $\vec E$ circling it.

Ampère's law was built from **steady** currents. A charging capacitor is not steady, and there the law gives two contradictory answers. This unit finds the contradiction, adds the one missing term, and uses it to compute $B$ between the plates. The next unit places the repaired law beside three you already know.

**Four tools to bring with you**

- **Electric flux** $\Phi_E=\int\vec E\cdot d\vec A$ measures how much electric field pierces a surface.
- **A parallel-plate capacitor** holding charge $\pm q$ on plates of area $A$ has a nearly uniform gap field $E=q/(\varepsilon_0A)$.
- **RC charging** from a battery $V_0$ gives a fading current $i=(V_0/R)\,e^{-t/RC}$.
- **Ampère's law** says $\oint\vec B\cdot d\vec l=\mu_0 I_{enc}$, where $I_{enc}$ is the signed current enclosed by the loop.

**Two words to pin down**

- **Spanning surface:** any surface whose edge is your loop. Picture soap film on a bubble wand: the film can be flat or blown into a long bag, and the rim stays the same. "Enclosed current" means current piercing such a surface.
- **Conduction current:** ordinary current, meaning charge that actually moves, $i=dq/dt$.

> [!question] Entry Prediction  
> A capacitor with a vacuum gap is charging. You measure the magnetic field at a point **between the plates**, off the central axis. No charge crosses the gap. Which do you expect?
>
> (A) $B=0$, because no current flows there.  
> (B) $B\neq0$, with a size comparable to the field near the wire.  
> (C) $B\neq0$ only if the gap contains an insulating material.

> [!check]- Answer & Why  
> **(B).** The vacuum gap has a magnetic field while the capacitor charges. The electric field there is *changing*, and that enters the loop law the way a current does. (A) is what the old Ampère's law suggests if you pick one particular surface. A different surface on the same loop suggests otherwise, which is the problem to solve. (C) fails because no material is needed.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one loop, two surfaces

Current $i$ flows rightward along a wire into the left plate of a capacitor. Draw a circular loop $C$ around that wire. Take rightward as positive.

- **Surface $S_1$** is the flat disk inside the loop. The wire pierces it.
- **Surface $S_2$** is a bag with the same rim. It stretches around the left plate, and its bottom passes through the gap. No wire touches it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 285" width="100%" role="img" aria-label="Two surfaces on one loop (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Two surfaces sharing one loop at a charging capacitor (svg_diagram)</title>  
<path d="M150,95 C200,95 225,55 295,55 C335,55 347,70 347,95 L347,205 C347,230 335,245 295,245 C225,245 200,205 150,205" fill="`#e8872b`" fill-opacity="0.10" stroke="`#e8872b`" stroke-width="2.5" stroke-dasharray="7 5" />  
<ellipse cx="150" cy="150" rx="15" ry="55" fill="`#3b82f6`" fill-opacity="0.25" stroke="`#3b82f6`" stroke-width="3" />  
<line x1="20" y1="150" x2="296" y2="150" stroke="currentColor" stroke-width="3" />  
<line x1="398" y1="150" x2="620" y2="150" stroke="currentColor" stroke-width="3" />  
<rect x="296" y="80" width="9" height="140" fill="currentColor" />  
<rect x="389" y="80" width="9" height="140" fill="currentColor" />  
<polygon points="70,142 90,150 70,158" fill="currentColor" />  
<polygon points="515,142 535,150 515,158" fill="currentColor" />  
<g stroke="`#16a34a`" stroke-width="2"><line x1="307" y1="115" x2="380" y2="115" /><line x1="307" y1="185" x2="380" y2="185" /><line x1="307" y1="150" x2="380" y2="150" /></g>  
<g fill="`#16a34a`"><polygon points="378,110 388,115 378,120" /><polygon points="378,145 388,150 378,155" /><polygon points="378,180 388,185 378,190" /><text x="361" y="105">E</text></g>  
<text x="65" y="133" fill="currentColor">current i</text>  
<text x="272" y="75" fill="currentColor">+q</text>  
<text x="402" y="75" fill="currentColor">−q</text>  
<text x="118" y="85" fill="`#3b82f6`">loop C</text>  
<text x="30" y="235" fill="`#3b82f6`">S1: flat disk (wire pierces it)</text>  
<text x="300" y="272" fill="`#e8872b`">S2: bag (bottom lies in the gap)</text>  
<text x="450" y="115" fill="currentColor">positive direction →</text>  
</svg>

The loop is the same, and the magnetic field along it is the same. So $\oint\vec B\cdot d\vec l$ is **one number**. Yet the old law says:

- using $S_1$: $\oint\vec B\cdot d\vec l=\mu_0 i$
- using $S_2$: $\oint\vec B\cdot d\vec l=0$

This is the **two-surface capacitor paradox**. One number cannot be both, so the law is incomplete.

#### What does pierce the bag?

No charge crosses $S_2$, but electric field does, and that field is growing.

1. The gap field is $E=q/(\varepsilon_0A)$.
2. The flux through the bag's bottom is $\Phi_E=EA=q/\varepsilon_0$.
3. The charge grows at the rate the wire delivers it, $dq/dt=i$. So $d\Phi_E/dt=i/\varepsilon_0$.
4. Multiply by $\varepsilon_0$:

$$
\varepsilon_0\frac{d\Phi_E}{dt}=i
$$

The missing amount was there all along, in the changing flux.

#### Representational: the ledger

| Through the surface | $S_1$ (wire) | $S_2$ (gap) |
| --- | --- | --- |
| Conduction current $I$ | $i$ | $0$ |
| $\varepsilon_0\,d\Phi_E/dt$ | $\approx 0$ | $i$ |
| **Sum** | $i$ | $i$ |

(The $\approx0$ treats the field inside and around the wire as negligible.)

#### Abstract: the invariant rule

The quantity $I_d=\varepsilon_0\,d\Phi_E/dt$ is called the **displacement current**. Adding it gives the **Ampère-Maxwell law**:

$$
\oint\vec B\cdot d\vec l=\mu_0\left(I_{enc}+\varepsilon_0\frac{d\Phi_E}{dt}\right)
$$

- **Same surface for both terms:** $I_{enc}$ and $\Phi_E$ are measured through one spanning surface, and you may choose which.
- **Signs:** curl your right fingers along the loop direction. Your thumb gives the positive direction through the surface.
- **Units:** $\varepsilon_0\Phi_E$ is in coulombs, so its rate is in amperes.

### First-Principles Mechanism & Misconceptions

#### Why the two surfaces must agree

```mermaid
graph LR
    A["Current i reaches the plate"] --> B["Plate charge grows: dq/dt = i"]
    B --> C["Gap field E grows"]
    C --> D["Flux through S2 grows"]
    D --> E["Displacement current in gap = i"]
```

The agreement does not depend on ideal plates. Put $S_1$ and $S_2$ together and you get a closed surface around the left plate. Gauss's law gives

$$
\Phi_{S_2}-\Phi_{S_1}=\frac{q}{\varepsilon_0}
$$

(the minus sign appears because "rightward" points *into* the closed surface at $S_1$). Differentiate, multiply by $\varepsilon_0$, and use $dq/dt=I_1-I_2$ (charge in minus charge out):

$$
I_1+\varepsilon_0\frac{d\Phi_{S_1}}{dt}=I_2+\varepsilon_0\frac{d\Phi_{S_2}}{dt}
$$

The sum is the same for both surfaces, even if the field spills past the plate edges (called **fringing**).

#### Worked Example: $B$ in the gap

**Given:** circular plates of radius $a=10$ cm, charging current $i=0.50$ A. Find $B$ in the gap at $r=5.0$ cm and at $r=20$ cm from the axis. Assume a uniform field between the plates and none outside.

**Step 1. Pick a circular loop of radius $r$ centred on the axis.**  
*Why:* the setup looks the same after any rotation about the axis, so $B$ has one size all around the circle and $\oint\vec B\cdot d\vec l=B\,(2\pi r)$.

**Step 2. Use the flat disk inside the loop, in the gap.**  
*Why:* no conduction current crosses it, so only the flux term remains.

**Step 3. Find the flux through *this loop's* disk ($r\le a$).**  
*Why:* only field inside the loop counts.

$$
\Phi_E=E\,\pi r^2=\frac{q}{\varepsilon_0\pi a^2}\,\pi r^2=\frac{q\,r^2}{\varepsilon_0a^2}\quad\Rightarrow\quad I_d=\varepsilon_0\frac{d\Phi_E}{dt}=i\,\frac{r^2}{a^2}
$$

**Step 4. Apply the law.**

$$
B(2\pi r)=\mu_0\,i\,\frac{r^2}{a^2}\quad\Rightarrow\quad B=\frac{\mu_0 i\,r}{2\pi a^2}
$$

With $\mu_0/2\pi=2\times10^{-7}$ T·m/A, at $r=0.050$ m this gives $B=0.50\ \mu\text{T}$.

**Step 5. Outside the plates ($r>a$), the flux stops growing with $r$.**  
*Why:* there is no field beyond radius $a$, so $I_d=i$ in full.

$$
B=\frac{\mu_0 i}{2\pi r}=0.50\ \mu\text{T at }r=0.20\text{ m}
$$

| $r$ (cm) | 0 | 5 | 10 | 20 |
| --- | --- | --- | --- | --- |
| $B$ in gap plane ($\mu$T) | 0 | 0.50 | 1.00 | 0.50 |

Outside radius $a$, the result matches the long straight wire. **Direction:** point your right thumb along the *increase* in $\vec E$ (here rightward), and your fingers curl along $\vec B$.

> [!question] Faded Example  
> The same plates ($a=10$ cm) are charged through $R=1.0\ \text{k}\Omega$ by a 12 V source. The capacitance is about 278 pF, so $\tau=RC\approx278$ ns. Find $B$ in the gap at $r=5.0$ cm.
>
> **Given step 1:** for $r\le a$, $B=\mu_0 i r/(2\pi a^2)$, which here is $B=(1.0\times10^{-6}\ \text{T/A})\times i$.  
> **Given step 2:** $i(t)=(12\ \text{mA})\,e^{-t/\tau}$.  
> **Your step 3:** find $B$ at $t=0^+$ and at $t=\tau$.  
> **Your step 4:** find $B$ long after $\tau$, and say why, given that $E$ is then at its largest.

> [!check]- Answer & Why  
> At $t=0^+$: $B=12$ nT. At $t=\tau$: $i=12e^{-1}=4.4$ mA, so $B=4.4$ nT. Long after: $B\to0$.
>
> *Why:* $B$ follows the **rate** of change of $E$, not the size of $E$. A full capacitor has a strong field that has stopped changing.

#### Misconception 1: "Displacement current is charge crossing the gap"

**Predict:** if electrons did cross a vacuum gap at rate $i$, what would happen to $+q$ and $-q$?

**Refute:** charge arriving on one side would cross and cancel charge on the other. The plates could not build up $\pm q$, and no capacitor could store charge. The gap here is empty.

**Repair:** displacement current is $\varepsilon_0$ times the rate of change of electric flux. It has the unit of current and takes current's place in the loop law, but nothing travels. The name is a historical leftover from a 19th-century picture of a medium being displaced.

#### Misconception 2: "Magnetic fields arise only where charges flow"

**Predict:** a loop of radius 5 cm lies entirely in the vacuum gap. Is $\oint\vec B\cdot d\vec l$ zero?

**Refute:** from the worked example it is $B(2\pi r)=(0.50\ \mu\text{T})(0.314\ \text{m})\approx1.6\times10^{-7}$ T·m. It is not zero, although no charge crosses the disk.

**Repair:** a changing electric field also goes with a circulating magnetic field, including in empty space.

**Care with the word "cause":** for this slowly charging capacitor, adding up current-element fields from the wires and from charge spreading over the plates gives the same gap field. The Ampère-Maxwell law is a relation that must hold on every loop. It does not require you to picture each bit of changing $E$ as a separate little wire.

#### Boundary conditions

**When can you drop the new term?** It is zero when electric flux is constant. Inside a good conductor it is tiny compared with the conduction current. For a sinusoidal field, compare amplitudes per unit area, with $J=E/\rho$ and $\omega=2\pi f$:

$$
\frac{\varepsilon_0\,|dE/dt|_{max}}{|J|_{max}}=\omega\varepsilon_0\rho
$$

For copper ($\rho=1.7\times10^{-8}\ \Omega\cdot$m) this is about $6\times10^{-17}$ at 60 Hz and $10^{-9}$ at 1 GHz (order-of-magnitude estimates). Ordinary Ampère's law is excellent inside wires.

**When must you keep it?** In a capacitor gap it is the entire term. A small value inside copper says nothing about the gap.

**What limits the worked formula?** $B=\mu_0ir/(2\pi a^2)$ needs circular plates, leads on the axis, and negligible fringing. The Ampère-Maxwell law still holds without these, but you can no longer pull a single $B$ out of the integral.

### Contrasting Cases

In each case the loop sits in the capacitor gap.

| Case | $E$ | $dE/dt$ | $B$ around the loop |
| --- | --- | --- | --- |
| Charging | growing rightward | rightward | present |
| Discharging | rightward, shrinking | leftward | present, **reversed** |
| Fully charged (non-example) | large, steady | zero | **zero** |
| Sinusoidal drive, at the instant $E=0$ | zero | maximum | **maximum** |

The last two rows are the sharpest contrast: a large field can give no $B$, and a momentarily zero field can give the most.

**Add an insulator (dielectric constant $\kappa$) with the same wire current $i$.** The gap field drops to $1/\kappa$ of its vacuum value, so $\varepsilon_0\,d\Phi_E/dt=i/\kappa$. The remaining $i(1-1/\kappa)$ is real current from **bound charges** shifting slightly as the material polarizes. It belongs in $I_{enc}$. The total is still $i$, and no charge travels plate to plate.

**Link to induced fields.** In the Maxwell-Faraday unit, a changing $B$ broke the voltage loop rule because $E$ could circulate. Here a changing $E$ enters the magnetic loop law:

$$
\oint\vec E\cdot d\vec l=-\frac{d\Phi_B}{dt}\qquad\qquad\oint\vec B\cdot d\vec l=\mu_0I_{enc}+\mu_0\varepsilon_0\frac{d\Phi_E}{dt}
$$

Note the minus sign on the left and the plus sign on the right.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why $\oint\vec B\cdot d\vec l=\mu_0I_{enc}$ fails at a charging capacitor, and show that the added term removes the failure.

> [!check]- Answer & Why  
> One loop bounds both a disk pierced by the wire ($I_{enc}=i$) and a bag through the gap ($I_{enc}=0$). The left side is a single number, so it cannot equal both $\mu_0i$ and $0$. In the gap, $\Phi_E=q/\varepsilon_0$, so $\varepsilon_0\,d\Phi_E/dt=dq/dt=i$. Both surfaces now give $\mu_0i$.

> [!question] 2. Discrimination  
> Which have a nonzero displacement current through the stated surface at the stated instant?  
> (a) A charged capacitor left connected to its battery for a long time; surface in the gap.  
> (b) A capacitor discharging through a resistor; surface in the gap.  
> (c) A long wire with steady current; surface cutting the wire.  
> (d) A capacitor on an AC source at the moment its voltage crosses zero; surface in the gap.

> [!check]- Answer & Why  
> **(b) and (d).** Both have changing flux. In (a), $E$ is strong but constant. In (c), the field driving the steady current is constant, so only conduction current counts. (d) is the trap: zero *value* does not mean zero *rate*.

> [!question] 3. Novel transfer: AC drive  
> Circular plates of radius 5.0 cm, separated by 2.0 mm of vacuum, have voltage $v=(100\ \text{V})\sin(2\pi f t)$ with $f=1.0$ MHz. Find the peak $B$ at the plate edge in the gap, and state the voltage at the instant of that peak. Ignore fringing.

> [!check]- Answer & Why  
> $E=v/d$, so $I_d=\varepsilon_0 A\,dE/dt=(\varepsilon_0A/d)\,dv/dt$.
>
> $C=\varepsilon_0\pi(0.050)^2/0.0020=34.8$ pF, and $\omega=6.28\times10^6$ rad/s.
>
> $I_{d,max}=C\omega(100)=21.8$ mA.
>
> At $r=a$: $B=(2\times10^{-7})(0.0218)/0.050\approx87$ nT.
>
> The peak occurs when **$v=0$**, where the sine changes fastest.

> [!question] 4. Novel transfer: a leaking ball  
> A charged metal ball sits in a weakly conducting material (treat its permittivity as $\varepsilon_0$). Charge leaks radially outward, equally in all directions, with total current $I$. Take a loop on a sphere of radius $r$ around the ball, spanned by the cap of that sphere covering a fraction $f$ of its area. Find $\oint\vec B\cdot d\vec l$.

> [!check]- Answer & Why  
> Take outward as positive. The conduction current through the cap is $fI$. The flux through it is $fq/\varepsilon_0$, where $q$ is the charge inside radius $r$, and $dq/dt=-I$. So $\varepsilon_0\,d\Phi_E/dt=-fI$.
>
> The sum is $fI-fI=0$, so $\oint\vec B\cdot d\vec l=\mathbf{0}$.
>
> *Why it makes sense:* charge is flowing, yet the two terms cancel. A perfectly spherical flow also gives $B$ no preferred direction to circle. Current present does not guarantee a magnetic field.

> [!question] 5. Spiral link  
> A cylindrical region holds a uniform $E$ along its axis, increasing at rate $dE/dt$, with no conduction current. Derive $B(r)$ inside. Then compare it with the induced $E$ inside a solenoid whose $B$ is increasing.

> [!check]- Answer & Why  
> $B(2\pi r)=\mu_0\varepsilon_0\,(\pi r^2)\,dE/dt$, so $B=\dfrac{\mu_0\varepsilon_0 r}{2}\dfrac{dE}{dt}$.
>
> The solenoid gives $|E_{ind}|=\dfrac{r}{2}\dfrac{dB}{dt}$.
>
> Both grow linearly with $r$ because the enclosed flux grows as $r^2$ while the path grows as $r$. The magnetic version carries the extra factor $\mu_0\varepsilon_0$. It circles right-handedly about the increase in $E$, while the induced $E$ circles left-handedly about the increase in $B$.

### Retention Anchors

**Primitives**

- Displacement current: $I_d=\varepsilon_0\,d\Phi_E/dt$.
- Ampère-Maxwell law: $\oint\vec B\cdot d\vec l=\mu_0(I_{enc}+I_d)$.
- In a circular vacuum gap, ideal case: $B\propto r$ inside the plate radius and $B\propto1/r$ outside.

**Causal edges**

- Wire current → plate charge grows → gap $E$ grows → changing flux equals the wire current.
- Same loop, any spanning surface → same total $I+I_d$.
- $E$ steady → $I_d=0$, however strong $E$ is.

**Refuted**

- ~~Displacement current is charge crossing the gap.~~ It is a rate of change of electric flux.
- ~~Magnetic fields arise only where charges flow.~~ A vacuum gap with changing $E$ has one.
