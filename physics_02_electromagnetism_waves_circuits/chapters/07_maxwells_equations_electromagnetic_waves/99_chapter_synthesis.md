## Chapter 7 Synthesis: Maxwell's Equations & Electromagnetic Waves

Constants used below: $c = 3.00\times10^{8}$ m/s, $\mu_0 c \approx 377\ \Omega$, $\mu_0 = 4\pi\times10^{-7}$ T·m/A.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  SRC["Charges and currents"]
  G1["Law 1: E flux comes from charge"]
  G2["Law 2: B flux is always zero"]
  FAR["Law 3: E circulation comes from changing B flux"]
  AM["Law 4: B circulation comes from I plus displacement current"]
  DISP["Displacement current: eps0 times rate of E flux"]
  CONS["Charge conservation"]
  KVL["Circuit rules: KVL and junction rule (steady limits)"]
  ACC["Accelerating charges: oscillating or circling"]
  WAVE["Wave language: shape f of x minus vt, v = nu times lambda"]
  FRONT["Moving front: changing B makes E, changing E makes B"]
  SPEED["One speed c = 1 over sqrt of mu0 eps0, and E = cB"]
  SPEC["Spectrum: lambda = c over f, radio to gamma"]
  POY["Energy flow: E cross B direction, intensity proportional to E0 squared"]
  PRESS["Light force: IA over c absorbed, 2IA over c reflected"]
  POL["Polarization: I0 cos squared theta, unpolarized gives one half"]

  SRC -->|"sets"| G1
  SRC -->|"sets"| AM
  AM -->|"repaired by"| DISP
  G1 -->|"with Law 4"| CONS
  AM -->|"with Law 1"| CONS
  FAR -->|"steady B flux"| KVL
  G1 -->|"no pile-up"| KVL
  FAR --> FRONT
  AM --> FRONT
  ACC -->|"launches"| FRONT
  WAVE -->|"describes"| FRONT
  FRONT -->|"both laws must hold"| SPEED
  ACC -->|"wave frequency = charge frequency"| SPEC
  SPEED --> SPEC
  SPEED --> POY
  POY --> PRESS
  POY -->|"E projected onto axis, then squared"| POL
```

### Side-by-Side Discrimination Table

| Pair | Use A when... | Use B when... | Typical failure mode |
| --- | --- | --- | --- |
| **A:** conduction current $I$ vs **B:** displacement current $I_d$ | A: charges actually cross the surface (wires). | B: the electric flux through the surface is changing (capacitor gap, vacuum). | Picturing charge hopping across the gap. Also forgetting that a steady $E$, however strong, gives $I_d=0$. |
| **A:** flux (closed surface) vs **B:** circulation (closed loop) | A: asking what pokes out of a closed surface (Laws 1 and 2). | B: asking what runs along a closed loop (Laws 3 and 4). | Reading "zero flux or circulation" as "zero field." It only means the contributions cancel. |
| **A:** Law 3 (Faraday) vs **B:** Law 4 (Ampère-Maxwell) | A: a changing $B$ flux, which gives $E$ circulation. | B: current or a changing $E$ flux, which gives $B$ circulation. | Saying the fields "take turns." All four laws hold at every instant, everywhere. |
| **A:** wave speed $v$ vs **B:** frequency $\nu$ vs **C:** wavelength $\lambda$ | A: set by the medium. | B: set by the source. C: $\lambda=v/\nu$ follows from both. | Thinking a higher source frequency makes a faster wave. It makes a shorter wavelength. |
| **A:** steady or constant-velocity charge vs **B:** accelerating charge | A: steady $I$ or constant velocity gives no radiation. | B: oscillating or circling charge gives radiation at the same frequency. | Expecting any moving charge to radiate. |
| **A:** amplitude $E_0$ vs **B:** $E_{rms}$ vs **C:** intensity $I$ | A: the peak field. B: $E_0/\sqrt2$, which is what $E_{rms}=\sqrt{\mu_0cI}$ gives. C: power per area, $I\propto E_0^2$. | Use C for power and force questions, and A or B for field questions. | Using $E_0$ where $E_{rms}$ belongs (factor of 2). Doubling $E_0$ gives **4×** the intensity. |
| **A:** absorbed light vs **B:** reflected light | A: force $=IA/c$. | B: force $=2IA/c$. | Using one formula for both. |
| **A:** unpolarized input vs **B:** polarized input | A: first polarizer passes $\tfrac12 I_u$. | B: Malus's law, $I=I_0\cos^2\theta$. | Writing $\cos\theta$ for intensity. The cosine belongs to the field, and its square to intensity. |
| **A:** free wave in vacuum vs **B:** circuit or capacitor | A: $E=cB$ and $\vec E\times\vec B$ along travel. | B: find $E$ and $B$ separately from the sources. | Using $E=cB$ near wires and capacitors. |

### Interleaved Practice Set

> [!question]  
> **Problem 1: the FM station.** An idealized 50 kW station broadcasts at 100 MHz equally in all directions, with no absorption. (a) Find the wavelength and the length of each rod of a half-wave antenna. (b) Find the intensity 10 km away. (c) Find $E_0$ and $B_0$ there. (d) What happens to the intensity and to $E_0$ at 20 km?

> [!check]- Answer & Why  
> (a) $\lambda=c/f=3.00\times10^8/1.00\times10^8=3.0$ m. A good antenna is about $\tfrac12\lambda$ long, which is 1.5 m in total, or about 0.75 m per rod. It radiates because charges in it oscillate (accelerate), at 100 MHz.
>
> (b) Spread the power over a sphere: $I=P/4\pi r^2=5.0\times10^4/[4\pi(1.0\times10^4)^2]\approx4.0\times10^{-5}$ W/m².
>
> (c) $E_{rms}=\sqrt{\mu_0cI}=\sqrt{377\times3.98\times10^{-5}}\approx0.12$ V/m. Then $E_0=\sqrt2\,E_{rms}\approx0.17$ V/m and $B_0=E_0/c\approx5.8\times10^{-10}$ T. Using $E=cB$ is fine here because this is a free wave far from the source.
>
> (d) Doubling $r$ cuts the intensity to $\tfrac14$, about $1.0\times10^{-5}$ W/m². The amplitude falls as $1/r$, so $E_0$ halves to about 0.087 V/m.

> [!question]  
> **Problem 2: three sheets.** Unpolarized light of intensity 80 W/m² hits polarizer P1 (axis vertical), then P2 (axis 45° from vertical), then P3 (axis horizontal, 90° from vertical). (a) Find the intensity after each sheet. (b) What is the intensity if P2 is removed? (c) By what factor is the electric-field amplitude after P3 smaller than after P1? (d) A student computes the step through P2 as $40\cos45^\circ\approx28$ W/m². What went wrong?

> [!check]- Answer & Why  
> (a) After P1: $\tfrac12(80)=40$ W/m². After P2: $40\cos^2 45^\circ=20$ W/m². After P3: $20\cos^2 45^\circ=10$ W/m². The 45° steps work because each sheet resets the light's direction to its own axis, and the next angle is measured from that **new** direction.
>
> (b) Without P2, the light after P1 is vertical and P3 is horizontal: $40\cos^2 90^\circ=0$. An added polarizer in the middle restores the light.
>
> (c) $I\propto E_0^2$, and the intensity fell from 40 to 10, a factor of 4. So the field amplitude is smaller by a factor of 2.
>
> (d) The cosine applies to the field. Intensity needs the cosine **squared**, giving 20, not 28.

> [!question]  
> **Problem 3: the charging capacitor.** A parallel-plate capacitor has circular plates of radius $R=5.0$ cm. It is charged by a steady wire current $I=2.0$ A. Ignore edge effects. (a) Find $B$ at $r=3.0$ cm inside the gap. (b) Find $B$ at $r=10$ cm outside the plates. (c) In which direction does energy flow at the rim of the gap? (d) The plates are then held at constant charge. What is $B$ in the gap?

> [!check]- Answer & Why  
> (a) The gap field is uniform, so the displacement current through a loop of radius $r$ is $I(r^2/R^2)=2.0\,(0.03/0.05)^2=0.72$ A. Ampère-Maxwell gives $B=\mu_0I_{d,enc}/2\pi r=(2\times10^{-7})(0.72)/0.03\approx4.8\times10^{-6}$ T. This is the "$B\propto r$ inside" case.
>
> (b) Outside, the loop encloses the whole displacement current, which equals the wire current: $B=\mu_0I/2\pi r=(2\times10^{-7})(2.0)/0.10=4.0\times10^{-6}$ T. This is the "$B\propto1/r$ outside" case. The same $I+I_d$ passes through any surface spanning the loop.
>
> (c) $\vec E$ points along the axis, from the positive plate to the negative one, and $\vec B$ circles the axis. By the right-hand rule, $\vec E\times\vec B$ points **radially inward**. The field energy flows in from the sides and fills the gap. It is not carried by electrons crossing the gap.
>
> (d) With $E$ steady, $I_d=0$, so there is no magnetic field from the gap, however strong $E$ is.

> [!question]  
> **Problem 4: reading a wave.** A wave in vacuum has $E_y=E_0\sin(kx-\omega t)$ with $\omega=3.77\times10^{15}$ rad/s and $k=1.26\times10^{7}$ rad/m. (a) Which way does it travel? (b) Find $\nu$, $\lambda$, and the part of the spectrum. (c) At an instant when $E$ points in $+y$, which way does $B$ point? (d) When $E$ is at its maximum at some spot, is $B$ there at its maximum, or zero?

> [!check]- Answer & Why  
> (a) The pattern depends on $kx-\omega t$, which is the form $f(x-vt)$, so it moves toward **+x**. A crest keeps the phase constant, so its speed is $\omega/k=3.77\times10^{15}/1.26\times10^{7}\approx3.0\times10^8$ m/s $=c$.
>
> (b) $\nu=\omega/2\pi\approx6.0\times10^{14}$ Hz, and $\lambda=c/\nu=5.0\times10^{-7}$ m $=500$ nm. That is **visible light** (green). It is the same kind of wave as radio, just at a much higher frequency.
>
> (c) $\vec E\times\vec B$ must point along travel (+x). Since $\hat y\times\hat z=\hat x$, $\vec B$ points along **+z**, and its size is $E/c$.
>
> (d) $B$ is at its maximum too. In a free wave, $E$ and $B$ carry the same shape and equal energy density, so they peak and vanish together. They do not alternate.

### Novel Transfer Challenge

> [!question]  
> A laser pointer emits a linearly polarized beam of total power 5.0 mW. The beam is a uniform circle 2.0 mm in diameter. It passes through an ideal polarizer whose axis is 30° from the beam's polarization direction. The transmitted beam then hits a perfectly absorbing black card. Assume the beam keeps its width. (a) Find the intensity after the polarizer. (b) Find $E_0$ and $B_0$ of the transmitted beam. (c) Find the force of the light on the card. (d) The card is swapped for a perfect mirror. What happens to the force? (e) In what direction does the transmitted field oscillate?

> [!check]- Answer & Why  
> (a) Beam area $A=\pi(1.0\times10^{-3})^2\approx3.14\times10^{-6}$ m², so $I_0=5.0\times10^{-3}/3.14\times10^{-6}\approx1.6\times10^{3}$ W/m². The input is **polarized**, so use Malus's law: $I=I_0\cos^230^\circ=0.75\,I_0\approx1.2\times10^{3}$ W/m² (power about 3.75 mW). Don't use the unpolarized $\tfrac12$ rule here.
>
> (b) $E_{rms}=\sqrt{\mu_0cI}=\sqrt{377\times1.19\times10^{3}}\approx6.7\times10^{2}$ V/m. Then $E_0=\sqrt2\,E_{rms}\approx9.5\times10^{2}$ V/m and $B_0=E_0/c\approx3.2\times10^{-6}$ T. As a check, the field before the polarizer was about $1.1\times10^{3}$ V/m, and multiplying by $\cos30^\circ=0.87$ gives the same $9.5\times10^{2}$ V/m. The field gets the cosine, and the intensity gets its square.
>
> (c) The light is absorbed, so $F=IA/c=P/c=3.75\times10^{-3}/3.00\times10^{8}\approx1.3\times10^{-11}$ N. This is tiny, but it exists because the beam carries energy in its fields, along $\vec E\times\vec B$.
>
> (d) A perfect mirror reflects the light, so the force doubles to $2IA/c\approx2.5\times10^{-11}$ N.
>
> (e) Along the polarizer's axis, 30° from the original direction. The sheet projects the field onto its axis, and the light now points that way. Any further polarizer would measure its angle from this new direction.

**Next Steps**

- Re-read each unit's Retention Anchors, then redo Problems 1–4 without looking at the answers.
- Mark which row of the discrimination table each wrong step falls under.
