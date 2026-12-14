## Reflection & Refraction from Wavefronts

### Advance Organizer

**Where you are.** You have shown that light is an electromagnetic wave moving at $c = 1/\sqrt{\mu_0\varepsilon_0}$ in vacuum. This unit asks what happens when that wave reaches a new material, such as air meeting water or glass.

**What you need (quick refreshers).**

- **Triangles (ch00.it02):** in a right triangle, $\sin\theta$ = (side opposite $\theta$) ÷ (hypotenuse, the longest side).
- **From Maxwell to Light (ch07.it04):** changing electric and magnetic fields sustain each other and travel as a wave.
- **Traveling waves (ch07.it03):** speed, wavelength and frequency obey $v = \lambda f$.

**Problem this solves.** Given a wave hitting a flat boundary, you will find the direction, speed and wavelength of what comes out, and tell when nothing gets through.

> [!question] Entry Prediction  
> A green laser beam in air strikes still water at $40^\circ$, measured from a line perpendicular to the surface. Water slows light down. Commit to both answers, with a reason for each:
>
> 1. In the water, is the light's frequency higher, lower or the same?
> 2. Does the beam tilt closer to that perpendicular line, or farther from it?

> [!check]- Answer & Why
>
> 1. **The same.** Wave crests cannot pile up or disappear at the surface, so as many leave each second as arrive. The *wavelength* is what shrinks.
> 2. **Closer.** The side of the wave that enters the water first slows first, which swivels the wave toward the perpendicular. The angle becomes about $29^\circ$.

### Concrete-to-Abstract Model

#### 1. Concrete: a marching rank meets mud

A **rank** is a row of marchers side by side. This rank is 4.0 m wide, walks on pavement at 1.5 m/s, and reaches a straight patch of mud at a slant. In mud each marcher manages only 1.0 m/s. A drum keeps everyone at 2 steps per second.

- Marcher **A**, at one end, reaches the mud first.
- Marcher **B**, at the other end, still has 3.0 m of pavement to cover, to a point **C** on the mud's edge.
- B needs $t = 3.0 / 1.5 = 2.0$ s to get there.
- In those same 2.0 s, A gets only $1.0 \times 2.0 = 2.0$ m into the mud.

One end advanced 3 m and the other 2 m, so **the rank has swivelled**. The drum has not changed, but each stride has shrunk from $1.5/2 = 0.75$ m to $1.0/2 = 0.50$ m.

#### 2. Representational: draw it

Three terms first:

- **Wavefront:** a line joining points that are at the same stage of the wave, such as all along one crest. The rank plays this role.
- **Ray:** an arrow showing which way the wave travels. It is at $90^\circ$ to the wavefront.
- **Normal:** an imaginary line at $90^\circ$ to the boundary. Angles of rays are measured from it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 370" width="100%" role="img">  
<title>Wavefront bending at a boundary (svg_diagram)</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<line x1="20" y1="200" x2="580" y2="200" stroke-width="3" />  
<line x1="150" y1="60" x2="150" y2="345" stroke-dasharray="3 5" />  
<line x1="150" y1="200" x2="342" y2="56" stroke-width="3" />  
<line x1="198" y1="310" x2="450" y2="200" stroke-width="3" />  
<line x1="342" y1="56" x2="450" y2="200" stroke-dasharray="8 4" />  
<line x1="150" y1="200" x2="198" y2="310" stroke-dasharray="8 4" />  
<line x1="60" y1="80" x2="150" y2="200" />  
<path d="M 108 130 L 111 144 M 108 130 L 120 137" />  
<path d="M 270 200 A 120 120 0 0 1 30 200" stroke-width="1" />  
<path d="M 195 200 A 45 45 0 0 0 186 173" />  
<path d="M 395 200 A 55 55 0 0 0 400 222" />  
</g>  
<g fill="currentColor" font-size="14">  
<text x="136" y="218">A</text>  
<text x="346" y="48">B</text>  
<text x="456" y="218">C</text>  
<text x="202" y="330">D</text>  
<text x="180" y="110">old front AB</text>  
<text x="330" y="274">new front DC</text>  
<text x="404" y="124">BC = v₁t = 3 m</text>  
<text x="180" y="256">AD = v₂t = 2 m</text>  
<text x="200" y="192">θ₁</text>  
<text x="373" y="217">θ₂</text>  
<text x="133" y="118">θ₁</text>  
<text x="155" y="292">θ₂</text>  
<text x="450" y="60">medium 1 (fast)</text>  
<text x="450" y="340">medium 2 (slow)</text>  
<text x="20" y="362">Huygens construction (svg_diagram)</text>  
</g>  
</svg>

A **medium** is whatever the wave travels through. D is found by drawing a circle of radius 2 m around A (everywhere A could have reached), then drawing the line from C that just touches it.

#### 3. From marchers to waves: Huygens wavelets

**Huygens wavelets** are a construction rule:

1. Treat every point on a wavefront as a source of a small circular ripple (spherical in 3D).
2. Each ripple spreads at the speed of the medium it is in.
3. The new wavefront is the line that just touches all the ripples, on the forward side. That is where they superpose constructively.

Check a middle point. Halfway along AC, the old front arrives at $t/2 = 1.0$ s. Its ripple then has 1.0 s to spread in the slow medium, reaching radius 1.0 m. By similar triangles, the line DC passes exactly 1.0 m from that point. Every ripple touches the same straight front.

**Reflection** uses the same rule. A also sends a ripple *back* into medium 1. Its radius is $v_1 t = 3$ m, equal to BC. The reflected triangle is a mirror image of the incoming one, so

$$
\theta_{\text{reflected}} = \theta_{\text{incident}}
$$

(**Incident** means incoming.)

#### 4. What stays fixed and what changes

The drum beat is the **frequency**. At a stationary boundary, every crest that arrives must leave. So $f$ is the same on both sides, and $\lambda = v/f$ must change with the speed.

The physical cause: the incoming fields shake the charges bound in the material at frequency $f$. Those accelerating charges radiate at that same $f$. Their waves add to the original, and the total wave advances at a different speed. In $kx - \omega t$ language, $\omega$ stays put while $k = 2\pi/\lambda$ changes.

#### 5. Naming the slowdown: index of refraction

**Refraction** is the change of direction when a wave crosses into a new medium. The **index of refraction** says how much a material slows light:

$$
n = \frac{c}{v}
$$

| Medium | $n$ (visible light, approx.) | Speed |
| --- | --- | --- |
| Vacuum | 1 (exactly) | $c$ |
| Air | 1.0003 | almost $c$ |
| Water | 1.33 | $0.75c$ |
| Ordinary glass | 1.50 | $0.67c$ |
| Diamond | 2.42 | $0.41c$ |

A dielectric replaces $\varepsilon_0$ with $\kappa\varepsilon_0$, so for a non-magnetic material $v = c/\sqrt{\kappa}$ and $n = \sqrt{\kappa}$. Here $\kappa$ must be measured *at the light's frequency*. Water's static $\kappa \approx 80$ would wrongly give $n \approx 9$, because its molecules cannot reorient about $10^{14}$ times per second.

#### 6. Abstract: Snell's law

In the diagram, the two right triangles share the hypotenuse AC. The angle between a front and the boundary equals the angle between its ray and the normal. Therefore

$$
\sin\theta_1 = \frac{v_1 t}{AC}, \qquad \sin\theta_2 = \frac{v_2 t}{AC}
$$

Divide one by the other. Both $t$ and AC cancel:

$$
\frac{\sin\theta_1}{\sin\theta_2} = \frac{v_1}{v_2} = \frac{n_2}{n_1} \quad\Longrightarrow\quad \boxed{n_1 \sin\theta_1 = n_2 \sin\theta_2}
$$

This is **Snell's law**. The quantity $n\sin\theta$ is the same on both sides of a flat boundary. For the marchers, $\sin\theta_1 = 3/5$ gives $\theta_1 = 36.9^\circ$, and $\sin\theta_2 = 2/5$ gives $\theta_2 = 23.6^\circ$.

#### 7. When no refracted front can be drawn

Send the rank the other way, from mud (1.0 m/s) to pavement (1.5 m/s), keeping AC = 5 m.

| $\sin\theta_1$ | B's distance BC | Time for B | A's ripple radius | Can a line from C touch the circle? |
| --- | --- | --- | --- | --- |
| 0.6 | 3 m | 3 s | 4.5 m | Yes: $\sin\theta_2 = 4.5/5$ |
| 0.8 | 4 m | 4 s | 6.0 m | **No:** C is inside the circle |

With no touching line, there is no refracted front, and the wave is entirely reflected. This is **total internal reflection**. (Real marchers would not bounce. The geometry is what carries over to waves.)

The switch happens at the **critical angle** $\theta_c$, where $\theta_2 = 90^\circ$:

$$
\sin\theta_c = \frac{n_2}{n_1} \qquad (\text{only if } n_1 > n_2)
$$

For water into air, $\theta_c = 48.8^\circ$:

| Angle in water $\theta_1$ | $20^\circ$ | $35^\circ$ | $48^\circ$ | $55^\circ$ |
| --- | --- | --- | --- | --- |
| Angle in air $\theta_2$ | $27.1^\circ$ | $49.7^\circ$ | $81.3^\circ$ | none |

Below $\theta_c$, **some light still reflects** while the rest refracts. Above $\theta_c$, all the energy returns. A weak field does cling within about a wavelength beyond the surface, but it carries no net energy away.

#### The causal chain

```mermaid
flowchart TD
    A["Wave meets a boundary"] --> B["Crests cannot pile up or vanish"]
    B --> C["Frequency is the same on both sides"]
    A --> D["Speed changes: v = c / n"]
    C --> E["Wavelength changes: λ = v / f"]
    D --> E
    E --> F["Fronts must still join along the boundary"]
    F --> G{"Is (n1 / n2) sin θ1 greater than 1?"}
    G -->|No| H["Refracted wave by Snell's law, plus partial reflection"]
    G -->|Yes| I["Total internal reflection"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: air into glass

Light of vacuum wavelength 600 nm (orange) travels in air ($n_1 = 1.00$) and hits glass ($n_2 = 1.50$) at $50^\circ$ from the normal. Find $f$, the speed and wavelength in glass, and both outgoing angles.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Predict | Slower medium, so toward the normal: $\theta_2 < 50^\circ$ | Catches a swapped $n_1$ and $n_2$ later |
| 2. Frequency | $f = \dfrac{3.00\times10^8}{600\times10^{-9}} = 5.00\times10^{14}$ Hz | Find $f$ first because it carries across |
| 3. Speed | $v_2 = c/1.50 = 2.00\times10^8$ m/s | Definition of $n$ |
| 4. Wavelength | $\lambda_2 = v_2/f = 400$ nm | Same $f$, lower speed |
| 5. Reflection | $\theta_r = 50^\circ$ | Same medium, same speed |
| 6. Snell | $\sin\theta_2 = \dfrac{1.00 \sin 50^\circ}{1.50} = 0.511$ | $n\sin\theta$ is unchanged |
| 7. Angle | $\theta_2 = \sin^{-1}(0.511) = 30.7^\circ$ | $\sin^{-1}$ asks which angle has this sine |

The result matches the prediction. Although 400 nm would look violet *in vacuum*, this light is still orange: its frequency, which sets the color signal, never changed.

#### Faded example: water into air

> [!question] Your turn  
> Light of vacuum wavelength 450 nm travels in water ($n_1 = 1.33$) toward air ($n_2 = 1.00$), at $35^\circ$ from the normal.
>
> 1. Predict the bend: air is faster, so the ray turns ______ the normal.
> 2. $f = c/\lambda_{\text{vac}} =$ ______
> 3. $\lambda_{\text{water}} = \lambda_{\text{vac}}/n_1 =$ ______ and $\lambda_{\text{air}} \approx$ ______
> 4. $\sin\theta_2 =$ ______ , so $\theta_2 =$ ______
> 5. Now raise $\theta_1$ to $55^\circ$. What happens, and how do you know?

> [!check]- Answer & Why
>
> 1. **Away from** the normal. The end of the front that exits first speeds up first.
> 2. $f = 6.67\times10^{14}$ Hz, the same in water and air.
> 3. $\lambda_{\text{water}} = 338$ nm and $\lambda_{\text{air}} \approx 450$ nm. Wavelength grows as the wave speeds up.
> 4. $\sin\theta_2 = 1.33\sin 35^\circ = 0.763$, so $\theta_2 = 49.7^\circ$.
> 5. $1.33\sin 55^\circ = 1.09$. No angle has a sine above 1, so there is **total internal reflection** at $55^\circ$. Equivalently, $55^\circ > \theta_c = 48.8^\circ$.

#### Misconception repair

**"Light's frequency changes when it enters glass."** Suppose it did in the worked example: $5.00\times10^{14}$ crests arrive each second, but only $3.33\times10^{14}$ move on into the glass. The surface would have to collect $1.67\times10^{14}$ extra crests every second, forever. A steady wave cannot do that. Speed and wavelength change; frequency does not.

**"Light bends away from the normal when it slows down."** Bending away would mean $\theta_2 > \theta_1$, so AD would have to be longer than BC. The slow end would cover *more* ground than the fast end in the same time, which is impossible. **Slower means toward the normal; faster means away.** A ray arriving along the normal ($\theta_1 = 0$) does not bend at all, though it still slows.

#### Where this model applies

- **Features much larger than the wavelength.** A ray is a good description for visible light and a lens or a window. When an opening or obstacle is comparable to $\lambda$, the wave spreads noticeably and a single ray direction fails.
- **Surfaces smooth on the scale of $\lambda$** give mirror reflection. Paper is rough on that scale, so it scatters light in many directions.
- **Same speed in every direction.** Circular ripples assume this. Some crystals, such as calcite, violate it.
- **One $n$ per frequency.** $n$ varies slightly with color, which is why a prism separates white light.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without quoting Snell's law, explain to someone why a wavefront entering a slower medium at a slant turns toward the normal, and why its wavelength shrinks.

> [!check]- Answer & Why  
> One end of the front reaches the boundary first and slows while the other end is still moving fast. In the same time interval the slow end covers less distance, so the front swivels until it is closer to parallel with the boundary. The ray is at $90^\circ$ to the front, so it swings closer to the normal.
>
> Crests arrive and leave at the same rate, so frequency is fixed. Each crest travels a shorter distance before the next one follows, so $\lambda = v/f$ shrinks.
>
> A complete answer has both **unequal distances in equal times** and **unchanged crest rate**.

> [!question] 2. Transfer: a glass mirror with no metal  
> A glass prism ($n = 1.50$) is shaped so that light inside it strikes its slanted back face at $45^\circ$ from that face's normal.
>
> - (a) In air ($n = 1.00$), what happens at that face?
> - (b) The prism is now submerged in water ($n = 1.33$), with the internal angle still $45^\circ$. What happens?
> - (c) Could you trust the same ray reasoning for microwaves with a 3 cm wavelength hitting a prism 2 cm across?

> [!check]- Answer & Why  
> **(a)** $\sin\theta_c = 1.00/1.50$, so $\theta_c = 41.8^\circ$. Since $45^\circ > 41.8^\circ$, there is total internal reflection. The face acts as a mirror, turning the beam by $90^\circ$ when it enters through one short face of a right-angle prism.
>
> **(b)** $\sin\theta_c = 1.33/1.50$, so $\theta_c = 62.5^\circ$. Now $45^\circ < \theta_c$, so light escapes into the water: $\sin\theta_2 = 1.50\sin45^\circ/1.33 = 0.797$, giving $\theta_2 = 52.9^\circ$. A weaker reflected beam remains. Total internal reflection depends on **both** materials, not on the glass alone.
>
> **(c)** **No.** The prism is smaller than the wavelength, so the wave spreads and does not follow narrow ray paths. You would have to treat it as a full wave problem.

### Retention Anchors

**Core primitives**

- Wavefront: a line of equal wave stage. Ray: the travel direction, at $90^\circ$ to the front.
- Huygens wavelets: each point on a front sends out a ripple; the new front touches them all.
- Index of refraction: $n = c/v$.
- Snell's law: $n_1\sin\theta_1 = n_2\sin\theta_2$, angles from the **normal**.

**Causal edges**

- Crests cannot accumulate → $f$ unchanged → $\lambda = \lambda_{\text{vac}}/n$.
- One end of the front changes speed first → the front swivels → the ray bends.
- Slower → toward the normal. Faster → away.
- Going faster at a steep enough angle → no refracted front → total internal reflection.

**Boundary conditions**

- Total internal reflection requires $n_1 > n_2$ and $\theta_1 > \theta_c$.
- Ray reasoning requires features much larger than $\lambda$.
- These rules assume a stationary boundary and ordinary materials with the same speed in all directions.
