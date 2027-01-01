## Derive the Warming: Forcing ÷ Restoring Strength

### Advance Organizer

**Goal.** Given a forcing, work out how much warming it takes to bring Earth back into balance, and how wide the honest range around that answer is.

**You already have:**

- **Forcing** (ch02.it02): the size of the nudge to Earth's energy balance, in W/m², counted before the temperature has responded.
- **Loops** (ch02.it03): reinforcing feedbacks amplify a change, and balancing feedbacks damp it.
- **Rearranging:** you can solve an equation for one unknown by doing the same operation to both sides.

**New term: restoring strength.** This is the *extra* heat Earth loses to space, per square metre, for each 1 °C it warms, after all the loops have acted. Its unit is W/m² per °C.

**Use this procedure when** a forcing is added, then held steady, and you want the global average warming at which Earth stops gaining energy.

> [!question] Entry Prediction  
> A steady forcing of 3.9 W/m² is applied. Each 1 °C of warming sends an extra 1.3 W/m² to space.
>
> 1. At what warming does Earth stop gaining energy?
> 2. Suppose 1.3 could really be anywhere from 0.8 to 1.8 (0.5 either way). Will the warming be uncertain by the same amount above and below your answer?

> [!check]- Answer & Why
>
> 1. **3.0 °C**, because 3 × 1.3 = 3.9, so the extra loss then cancels the forcing.
> 2. **No.** The warming runs from about 2.2 °C to 4.9 °C. That is 0.8 °C below the middle but 1.9 °C above it. You are *dividing* by the uncertain number, and dividing by a small number stretches the result. The rest of this unit shows why.

### Conceptual Why + Worked Example

#### Start with a balance sheet

The forcing is a steady 3.9 W/m² of surplus. Warming "pays it back," because warmer things glow harder (ch01.it04). Take a restoring strength of 1.3.

| Warming so far (°C) | Forcing (W/m²) | Extra heat lost (W/m²) | Imbalance left (W/m²) | What happens |
| --- | --- | --- | --- | --- |
| 0 | 3.9 | 0.0 | +3.9 | Gaining energy, warms |
| 1 | 3.9 | 1.3 | +2.6 | Still warming |
| 2 | 3.9 | 2.6 | +1.3 | Still warming |
| **3** | 3.9 | 3.9 | **0.0** | **Settles** |
| 4 | 3.9 | 5.2 | −1.3 | Losing energy, would cool |

The settling point is the row where the imbalance is zero. The table also shows why it is stable: below 3 °C the planet warms toward it, and above 3 °C it cools back.

```mermaid
flowchart LR
    F["Steady forcing F"] --> N["Imbalance N = F − λ × ΔT"]
    N -->|"while N is above zero"| T["Warming ΔT grows"]
    T -->|"times restoring strength λ"| L["Extra heat lost to space"]
    L -->|"subtracts from F"| N
```

#### Now write it in symbols

- $F$ is the forcing.
- $\Delta T$ is the warming ($\Delta$, "delta," means "change in").
- $\lambda$ ("lambda") is the restoring strength.
- $N$ is the imbalance still left.

$$
N = F - \lambda \, \Delta T
$$

Settling means **no imbalance**, so set $N = 0$:

$$
0 = F - \lambda \, \Delta T
$$

Add $\lambda \Delta T$ to both sides, then divide both sides by $\lambda$:

$$
\boxed{\Delta T = \frac{F}{\lambda}}
$$

This is the **equilibrium warming**. The units cancel correctly: (W/m²) ÷ (W/m² per °C) = °C. The formula tells you *where* the temperature settles. It says nothing about *how long* that takes.

#### Where restoring strength comes from

Restoring strength is a net tally. Warmer-glows-harder removes heat, and reinforcing loops claw some of that removal back. These are rounded teaching values:

| Process | Contribution to λ (W/m² per °C) | Loop type |
| --- | --- | --- |
| Warmer surface and air glow harder | +3.2 | Balancing |
| Water vapour (with related changes up through the air) | −1.3 | Reinforcing |
| Ice and snow reflect less | −0.3 | Reinforcing |
| Cloud changes | −0.3 | Reinforcing on balance |
| **Net λ** | **1.3** | Still balancing |

With glow alone, doubled CO₂ would give 3.9 ÷ 3.2 ≈ **1.2 °C**. With the loops included, it gives 3.9 ÷ 1.3 = **3.0 °C**. The reinforcing loops never add to $F$ here. They work by shrinking $\lambda$.

(Scientific reports call λ the *net feedback parameter* and often write it as a negative number, because it removes energy. Here it is kept positive.)

#### Worked example: warming from doubled CO₂, with its range

**Given:** $F = 3.9$ W/m². Restoring strength is 1.3 as a middle value, with a teaching range of 0.8 to 1.8.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. State the balance | $N = 3.9 - \lambda \Delta T$ | Puts forcing and response on one balance sheet |
| 2. Set $N = 0$ and solve | $\Delta T = 3.9 / \lambda$ | "Settled" means no further energy gain |
| 3. Middle value | 3.9 ÷ 1.3 = 3.0 °C | Gives the central estimate |
| 4. Weak restoring | 3.9 ÷ 0.8 = **4.9 °C** | Small λ gives the *high* end |
| 5. Strong restoring | 3.9 ÷ 1.8 = **2.2 °C** | Large λ gives the *low* end |
| 6. Check closure | 0.8 × 4.875 = 3.9 | Extra loss really does cancel the forcing |
| 7. Report | 3.0 °C, range 2.2 to 4.9 °C | A middle value without its range hides the risk |

#### Why the high end stretches

Think of repaying a 3.9 debt in instalments of size λ, one instalment per degree. Smaller instalments mean more degrees. Cutting λ from 1.3 to 0.8 raises warming by about 63%. Raising λ from 1.3 to 1.8 lowers it by only about 28%.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 310" width="100%" role="img" aria-label="Curve of warming equals 3.9 divided by restoring strength">  
<title>Equal steps in restoring strength, unequal steps in warming (svg_diagram)</title>  
<rect x="0" y="0" width="560" height="310" fill="`#ffffff`" />  
<g stroke="`#333333`" stroke-width="1.5" fill="none">  
<path d="M60 36 V260 H460" />  
</g>  
<polyline fill="none" stroke="`#c0392b`" stroke-width="3" points="80,52 100,81.7 120,104 160,135.2 220,164 260,176.8 320,190.7 380,200.6 440,208" />  
<g stroke="`#777777`" stroke-width="1" stroke-dasharray="4 4" fill="none">  
<path d="M120 260 V104 H470" />  
<path d="M220 260 V164 H470" />  
<path d="M320 260 V190.7 H470" />  
</g>  
<g fill="`#222222`">  
<circle cx="120" cy="104" r="4" />  
<circle cx="220" cy="164" r="4" />  
<circle cx="320" cy="190.7" r="4" />  
</g>  
<g stroke="`#c0392b`" stroke-width="4"><path d="M470 104 V164" /></g>  
<g stroke="`#2471a3`" stroke-width="4"><path d="M470 164 V190.7" /></g>  
<g font-family="sans-serif" font-size="13" fill="`#222222`">  
<text x="14" y="22">Warming ΔT (°C) = 3.9 ÷ λ</text>  
<text x="52" y="108" text-anchor="end">4.9</text>  
<text x="52" y="168" text-anchor="end">3.0</text>  
<text x="52" y="195" text-anchor="end">2.2</text>  
<text x="120" y="278" text-anchor="middle">0.8</text>  
<text x="220" y="278" text-anchor="middle">1.3</text>  
<text x="320" y="278" text-anchor="middle">1.8</text>  
<text x="260" y="300" text-anchor="middle">Restoring strength λ (W/m² per °C)</text>  
<text x="480" y="139">+1.9 °C</text>  
<text x="480" y="183">−0.8 °C</text>  
</g>  
</svg>

#### Climate sensitivity is a range

**Climate sensitivity** (formally *equilibrium climate sensitivity*) is the equilibrium warming produced by doubling CO₂.

A common mistake is to say "climate sensitivity is 3 °C," as if it were a measured constant. It is a **best estimate inside a range**, because λ is not known exactly. The forcing has some uncertainty too: the Intergovernmental Panel on Climate Change (IPCC), the UN body that assesses the research, puts it at 3.93 ± 0.47 W/m² for doubled CO₂. [ipcc](https://www.ipcc.ch/report/ar6/wg1/chapter/chapter-7//)

The IPCC's 2021 assessment gives a best estimate of 3 °C and a likely range of 2.5 °C to 4 °C, with a very likely range of 2 °C to 5 °C. In IPCC wording, "likely" means at least a 66% chance and "very likely" at least 90%. Both ranges reach farther above 3 than below it. [mpimet.mpg.de](https://mpimet.mpg.de/en/communication/news/der-neueste-ipcc-bericht-ein-blick-hinter-die-kulissen)[unfccc](https://unfccc.int/sites/default/files/resource/Prsn_P1_IPCC.pdf)

Those published ranges combine several kinds of evidence, not only the simple division above. The division explains their lopsided shape.

### Faded Example

A projection applies a steady forcing of **2.6 W/m²**. Restoring strength is **1.3**, with a range of **0.7 to 1.9**.

> [!question] Fill the blanks
>
> 1. Balance: $N =$ ______
> 2. Set $N = 0$ and solve: $\Delta T =$ ______
> 3. Middle warming: ______ °C
> 4. Which λ gives the high end, and what is it? λ = ______, so ΔT = ______ °C
> 5. Low end: λ = ______, so ΔT = ______ °C
> 6. Distance above the middle: ______. Distance below: ______. Explain the difference in one sentence.

> [!check]- Answer & Why
>
> 1. $N = 2.6 - \lambda \Delta T$. The forcing is the surplus, and λΔT is what warming pays back.
> 2. $\Delta T = 2.6 / \lambda$.
> 3. 2.6 ÷ 1.3 = **2.0 °C**.
> 4. The **weakest** restoring, λ = 0.7, gives 2.6 ÷ 0.7 ≈ **3.7 °C**.
> 5. λ = 1.9 gives 2.6 ÷ 1.9 ≈ **1.4 °C**.
> 6. About **1.7 °C above** and **0.6 °C below**. Equal steps in a divisor do not make equal steps in the result, and the step toward zero changes it far more.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Forcing keeps changing | There is no single settling point for a moving push | State which forcing level is being held steady |
| Question asks "how warm by a given year?" | $F/\lambda$ has no time in it | Do not treat the answer as a date-stamped forecast |
| λ near zero | Tiny changes in λ swing ΔT enormously | Report that the high end is poorly limited |
| λ zero or negative | Warming never repays the forcing, so the formula gives no valid settling point | This simple model has broken down |
| λ changes as Earth warms (for example, ice runs out, or a new loop switches on) | One fixed divisor is wrong over a large temperature change | Treat $F/\lambda$ as an approximation near the conditions where λ was estimated |
| Several forcings act together | Solving with only the largest one biases the answer | Add them with their signs first, then divide |
| Question is about one region | ΔT here is a global average | Do not apply it directly to a local place |
| A feedback is counted in $F$ and also in λ | Double counting | Put outside pushes in $F$ and temperature-driven responses in λ |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: two forcings  
> Greenhouse gases supply +3.5 W/m². A haze of reflective particles supplies −0.5 W/m². Restoring strength is 1.2, with a range of 0.8 to 1.6. Both forcings are held steady.
>
> 1. Find the middle, low and high equilibrium warming.
> 2. How large must λ be for warming to stay at or below 2.0 °C?

> [!check]- Answer & Why
>
> 1. Add the forcings first: 3.5 − 0.5 = 3.0 W/m². Then:
>    - Middle: 3.0 ÷ 1.2 = **2.5 °C**
>    - Low: 3.0 ÷ 1.6 ≈ **1.9 °C**
>    - High: 3.0 ÷ 0.8 ≈ **3.8 °C**
>
>    The high side (+1.25 °C) is about twice the low side (about −0.6 °C).
> 2. From $3.0 / \lambda \le 2.0$, you get **λ ≥ 1.5**. The middle value of 1.2 does not meet this, so staying under 2.0 °C would depend on restoring being toward the strong end of its range.

> [!question] Transfer: audit a claim  
> A proposal to reflect more sunlight says: "Our method applies −1.3 W/m², so it will cancel exactly 1.0 °C of warming." Using λ from 0.8 to 1.8, with 1.3 in the middle, what is right and wrong with this claim? Assume the forcing figure is correct and the method is kept running.

> [!check]- Answer & Why  
> The arithmetic for the **middle** case is right: −1.3 ÷ 1.3 = −1.0 °C.
>
> The word **"exactly"** is wrong. The cooling is 1.3 ÷ 1.8 ≈ 0.7 °C at the strong-restoring end and 1.3 ÷ 0.8 ≈ 1.6 °C at the weak-restoring end. So the claim should read "about 1.0 °C, plausibly 0.7 to 1.6 °C."
>
> The result is also only a **global average**. It does not show that each region cools by that amount. And "cancel" applies only while the forcing is maintained.

### Retention Anchors

**Decision triggers**

- "How much warming from this forcing?" → Set the imbalance to zero, then compute $F/\lambda$.
- One warming number with no range → Ask what λ was assumed and how far it could differ.

**Invariants**

- Settled means $N = 0$: the extra heat lost equals the forcing.
- Reinforcing loops make λ smaller, and smaller λ means more warming.
- A symmetric range in λ gives a lopsided range in ΔT, with the longer side on the warm end (for a positive forcing).

**Error traps**

| Trap | Correction |
| --- | --- |
| "Climate sensitivity is exactly 3 °C" | 3 °C is a best estimate inside a range |
| Multiplying $F \times \lambda$ | Check the units: only division leaves °C |
| Pairing high λ with high warming | Strong restoring gives *less* warming |
| Averaging the two end temperatures to get the middle | Divide using the middle λ instead |
| Reading the equilibrium value as a forecast for a date | The formula contains no time |
