## Energy Stored in the Field

### Advance Organizer

**Where this fits.** In the previous unit you learned that a capacitor (two conductors separated by a gap) satisfies $C = Q/V$: more stored charge means proportionally more voltage across the gap. Here we ask a new question: **how much energy does it cost to charge one, and where does that energy end up?**

**Problem it solves.** Voltage is energy per unit charge, so the energy to move charge across a gap is "charge × voltage." The catch is that the voltage changes as charge piles up. This unit turns that catch into a precise answer and shows that the energy is best thought of as living in the field in the gap.

**Quick refreshers you will use:**

- *Antiderivatives of powers* (ch00.it10): $\int q\,dq = \tfrac12 q^2$.
- *Capacitance* (ch02.it05): at any moment, voltage $V = q/C$ where $q$ is the charge currently separated. For parallel plates, $C = \varepsilon_0 A/d$ and the field in the gap is $E = V/d$.
- *Voltage* (ch02.it01): moving a small charge $dq$ across a voltage $V$ costs energy $V\,dq$.

**New ideas (three):** the energy-by-accumulation integral, $U = \tfrac12 CV^2$, and energy density $u = \tfrac12\varepsilon_0E^2$.

---

> [!question] Entry Prediction  
> A capacitor starts uncharged. You ferry charge from one plate to the other until the plates hold $+Q$ and $-Q$ with a final voltage $V$ across the gap. Which is the total work you did?  
> (a) $QV$ (b) $\tfrac12 QV$ (c) $\tfrac13 QV$  
> Commit to a guess and a one-sentence reason before opening the answer.
>
> > [!check]- Answer & Why  
> > (b) $\tfrac12 QV$. Choice (a) would be right only if every bit of charge were lifted across the *final* voltage $V$. But the first bit of charge crosses an almost-zero voltage, because nothing has built up yet. Only the last bits face the full $V$. The average voltage you work against is therefore about half the final one, giving $\tfrac12 QV$. The rest of this unit makes that "about half" exact.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (four packets, one capacitor)

Take a capacitor with $C = 2.0\ \mu\text{F}$ (microfarads, $10^{-6}$ F). We want to end with $Q = 20\ \mu\text{C}$, so the final voltage is $V = Q/C = 10$ V. Ferry the charge in **four equal packets** of $5\ \mu\text{C}$.

Before each packet, the plates already hold some charge $q$, so the voltage you push against is $q/C$.

| Packet | Charge already on plates $q$ | Voltage now $q/C$ | Work for this packet ($\Delta q \times$ voltage) |
| --- | --- | --- | --- |
| 1 | 0 | 0 V | $5\ \mu\text{C} \times 0 = 0\ \mu\text{J}$ |
| 2 | 5 µC | 2.5 V | $12.5\ \mu\text{J}$ |
| 3 | 10 µC | 5.0 V | $25.0\ \mu\text{J}$ |
| 4 | 15 µC | 7.5 V | $37.5\ \mu\text{J}$ |
| **Total** |  |  | **75 µJ** |

Each packet is priced at the voltage *before* it moves, which slightly underestimates, because the voltage climbs during the packet. Pricing at the voltage *after* each packet overestimates: $12.5 + 25 + 37.5 + 50 = 125\ \mu\text{J}$. The truth lies between, at 100 µJ (the midpoint of 75 and 125). Compare $QV = 20\ \mu\text{C} \times 10\ \text{V} = 200\ \mu\text{J}$: the real cost is exactly half.

#### Stage 2: Representational (the same table as a picture)

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 250" role="img" aria-labelledby="t1 d1" style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">  
 <title id="t1">(svg_diagram) Voltage versus accumulated charge: staircase of packets under the line V = q/C</title>  
 <desc id="d1">Horizontal axis is charge q on the plates, vertical axis is voltage. The line V = q/C rises from the origin to the point (Q, V). Four rectangles show the work of each packet. The triangle under the line has area one half Q times V; the dashed rectangle has area Q times V.</desc>  
 <rect x="110" y="165" width="60" height="35" fill="currentColor" fill-opacity="0.18" stroke="currentColor" />  
 <rect x="170" y="130" width="60" height="70" fill="currentColor" fill-opacity="0.18" stroke="currentColor" />  
 <rect x="230" y="95" width="60" height="105" fill="currentColor" fill-opacity="0.18" stroke="currentColor" />  
 <rect x="50" y="60" width="240" height="140" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
 <line x1="50" y1="200" x2="330" y2="200" stroke="currentColor" stroke-width="1.5" />  
 <line x1="50" y1="200" x2="50" y2="30" stroke="currentColor" stroke-width="1.5" />  
 <line x1="50" y1="200" x2="290" y2="60" stroke="currentColor" stroke-width="2" />  
 <text x="325" y="220">q</text>  
 <text x="26" y="38">V</text>  
 <text x="283" y="218">Q</text>  
 <text x="22" y="64">V</text>  
 <text x="140" y="105">V = q / C</text>  
 <text x="200" y="238">shaded steps: work per packet = (voltage) × (packet size)</text>  
 <text x="62" y="78">dashed box: QV</text>  
</svg>

Read the picture: each shaded bar has area (voltage) × (packet charge) = the work for that packet. Adding the bars gives the total work, which is the area under the staircase. Use smaller packets and the staircase hugs the sloped line. In the limit, the total is the **area of the triangle** under the line: $\tfrac12 \times Q \times V$. The dashed rectangle ($QV$) is twice as large, so it is the wrong answer.

#### Stage 3: Abstract (the invariant rule)

In the limit of infinitely small packets $dq$, the sum becomes an integral. With $V(q) = q/C$:

$$
U = \int_0^Q V\,dq = \int_0^Q \frac{q}{C}\,dq = \frac{1}{C}\cdot\frac{Q^2}{2} = \frac{Q^2}{2C}.
$$

Substituting $Q = CV$ gives three equivalent forms:

$$
\boxed{U = \tfrac12 QV = \tfrac12 CV^2 = \frac{Q^2}{2C}}
$$

Check the units: farad × volt² = (C/V)·V² = C·V = joule. ✓

---

#### Worked Example: where is the energy in the gap?

**Setup.** Parallel plates, each $A = 0.010\ \text{m}^2$ (10 cm × 10 cm), gap $d = 1.0$ mm, charged to $V = 100$ V. Use $\varepsilon_0 = 8.85\times10^{-12}$ F/m.

**Step 1: capacitance.** $C = \varepsilon_0 A/d = (8.85\times10^{-12})(0.010)/(1.0\times10^{-3}) = 8.85\times10^{-11}$ F (about 89 pF).  
*Why:* the geometry alone fixes $C$.

**Step 2: stored energy.** $U = \tfrac12 CV^2 = \tfrac12(8.85\times10^{-11})(100)^2 = 4.4\times10^{-7}$ J.  
*Why:* the integral result applies because $C$ stays constant as charge accumulates.

**Step 3: field in the gap.** $E = V/d = 100/(1.0\times10^{-3}) = 1.0\times10^{5}$ V/m.  
*Why:* the field between close parallel plates is uniform, and potential falls linearly across the gap.

**Step 4: energy per volume.** The gap volume is $Ad = (0.010)(1.0\times10^{-3}) = 1.0\times10^{-5}\ \text{m}^3$. So $U/\text{volume} = 4.4\times10^{-7}/1.0\times10^{-5} = 4.4\times10^{-2}\ \text{J/m}^3$.  
*Why:* dividing by the region where the field exists tells us how densely energy is packed.

**Step 5: compare with $\varepsilon_0E^2$.** $\tfrac12\varepsilon_0E^2 = \tfrac12(8.85\times10^{-12})(1.0\times10^{5})^2 = 4.4\times10^{-2}\ \text{J/m}^3$. ✓

**General derivation of the match:**

$$
u = \frac{U}{Ad} = \frac{\tfrac12 \left(\varepsilon_0 A/d\right)(Ed)^2}{Ad} = \tfrac12\varepsilon_0E^2.
$$

The plate area and gap size cancel completely, so only the *field strength* remains. That is why the result is called an **energy density** ($u$, joules per cubic meter): at any point where there is an electric field in vacuum, there is stored energy $\tfrac12\varepsilon_0E^2$ per unit volume.

```mermaid
flowchart LR
  A["Ferry one packet dq between plates"] --> B["Voltage at that moment: V = q/C"]
  B --> C["Work for the packet = V dq"]
  C --> D["Add all packets: integral of (q/C) dq from 0 to Q"]
  D --> E["U = Q²/2C = ½CV² = ½QV"]
  E --> F["Divide by gap volume A·d, using C = ε₀A/d and V = E·d"]
  F --> G["u = ½ ε₀ E² : energy density of the field"]
```

---

#### Faded Example (you finish the reasoning)

A capacitor with $C = 4.0\ \mu\text{F}$ is charged to $V = 50$ V.

> [!question] Faded Step 1  
> Find the stored energy $U$ in millijoules.
>
> > [!check]- Answer & Why  
> > $U = \tfrac12 CV^2 = \tfrac12 (4.0\times10^{-6})(50)^2 = \tfrac12(4.0\times10^{-6})(2500) = 5.0\times10^{-3}$ J = **5.0 mJ**. The factor $\tfrac12$ appears because the voltage rose from 0 to 50 V *during* the charging; the average opposing voltage was about 25 V.

> [!question] Faded Step 2  
> What is the final charge $Q$, and what would the wrong formula $QV$ give? Say how far off it is.
>
> > [!check]- Answer & Why  
> > $Q = CV = (4.0\times10^{-6})(50) = 2.0\times10^{-4}$ C = 200 µC. Then $QV = (2.0\times10^{-4})(50) = 1.0\times10^{-2}$ J = 10 mJ, which is **twice** the true 5.0 mJ. $QV$ would charge every bit of charge at the full 50 V, but most of the charge crossed lower voltages.

> [!question] Faded Step 3  
> The plates are 2.0 mm apart. If the same 50 V is applied, what is the field $E$, and what energy *density* would you get from $\tfrac12\varepsilon_0E^2$? (Use $\varepsilon_0 = 8.85\times10^{-12}$ F/m.)
>
> > [!check]- Answer & Why  
> > $E = V/d = 50/(2.0\times10^{-3}) = 2.5\times10^4$ V/m. Then $u = \tfrac12(8.85\times10^{-12})(2.5\times10^4)^2 = \tfrac12(8.85\times10^{-12})(6.25\times10^{8}) = 2.8\times10^{-3}\ \text{J/m}^3$. The field is what sets the density, so you did not need the plate area at all. (To get total energy from this you would multiply by the gap volume.)

---

#### Run It: watch the staircase converge

```python
C = 2.0e-6      # farads
Q = 20e-6       # coulombs (final charge)
for N in (4, 10, 100, 1000):
    dq = Q / N
    U = 0.0
    for i in range(N):
        q = i * dq            # charge already on the plates
        U += (q / C) * dq     # voltage now × packet size
    print(N, round(U * 1e6, 3), "microjoules")
```

> [!question] Predict the Output  
> The exact answer is 100 µJ. For $N = 4$ the script reproduces your table's 75 µJ. Predict the result for $N = 100$, and the general pattern as $N$ grows.
>
> > [!check]- Answer & Why  
> > About 99 µJ for $N=100$ (and about 90 µJ for $N=10$, about 99.9 µJ for $N=1000$). Because each packet is priced at the voltage before it moves, the sum is $\tfrac{Q^2}{2C}\left(1-\tfrac1N\right)$: always a little below the exact value, and approaching it as packets shrink. This is the Riemann sum from ch00.it08 doing physical work.

---

### First-Principles Mechanism & Misconceptions

**Why the one half?** Two facts combine. (1) The cost of moving $dq$ across voltage $V$ is $V\,dq$, because voltage is energy per unit charge. (2) The voltage you must overcome is created by the charge already moved, since separated $+$ and $-$ charge repel the next packet and attract it back. So each packet costs more than the last, rising in a straight line from 0 up to $V$. A straight line from 0 to $V$ has average height $V/2$; hence $U = Q\cdot\tfrac{V}{2}$.

**Why is the energy "in the gap"?** Inside the metal of each plate the field is zero (established earlier: conductors are equipotentials with no interior field). The field is nonzero only in the gap, and $u = \tfrac12\varepsilon_0E^2$ is proportional to field squared. Integrating $u$ over the gap volume reproduces $\tfrac12 CV^2$ exactly, so the metal contributes nothing to the total.

#### Misconception 1: "Stored energy is $QV$"

> [!question] Predict → Refute → Repair  
> A friend says: "Charge $Q$ sits at potential $V$, so the energy is $QV$, like a mass $m$ at height $h$ storing $mgh$." What is wrong with this analogy, and what test exposes it?
>
> > [!check]- Answer & Why  
> > **Refute.** The $mgh$ analogy holds when $g$ stays fixed while you lift. Here the "gravity" you work against is created by the very charge you are lifting, so it grows from zero. The 4-packet table gave 75 µJ (low estimate) and 125 µJ (high estimate), bracketing 100 µJ, not 200 µJ. The area test (triangle versus dashed rectangle in the diagram) shows $QV$ is double the triangle.  
> > **Repair.** $QV$ is the work for moving a charge $Q$ across a voltage $V$ that *does not change* while it moves. For a capacitor being charged, use $\tfrac12 QV$.

#### Misconception 2: "The energy sits on the metal plates"

> [!question] Predict → Refute → Repair  
> Charge is on the plates, so shouldn't the energy be stored on (or in) the plates? What evidence from this unit says otherwise?
>
> > [!check]- Answer & Why  
> > **Refute.** The plates are where the charge *sits*, but the field is zero inside the metal, so $\tfrac12\varepsilon_0E^2$ is zero there. In Step 5 above, the gap volume alone, with density $\tfrac12\varepsilon_0E^2$, accounts for the entire $\tfrac12CV^2$ with nothing left over for the metal.  
> > **Repair.** Think "charge sets up the field, energy is stored in the field." Honest caveat: in purely static situations, "energy of charge pairs" and "energy of field" are two bookkeeping methods that give the same totals. The field picture earns its keep later, when fields change in time and carry energy through empty space as waves.

#### Boundary conditions (when the model applies and when it breaks)

- **Slow charging, constant $C$.** The derivation assumes charge is moved slowly enough to settle, and that $C$ does not change as $q$ builds up (true for fixed geometry).
- **Non-uniform fields.** $u = \tfrac12\varepsilon_0E^2$ is a *local* rule: at each point, energy density depends on the local $E$. For a nonuniform field, add up $u\,dV$ over all space, as in Case B below.
- **Vacuum (and air, which behaves nearly the same).** The constant $\varepsilon_0$ is the vacuum value. If matter fills the gap, that constant changes and so does $C$. The next unit (Dielectrics) takes this up; for now, assume the gap is empty or air.
- **Field strength limit.** Air breaks down (sparks) near $3\times10^6$ V/m, which sets a ceiling on stored energy density in air of roughly 40 J/m³ (computed below).

---

### Contrasting Cases

|  | **Case A: Parallel-plate capacitor** | **Case B: Charged conducting sphere** | **Non-example: Charged metal slab's interior** |
| --- | --- | --- | --- |
| Setup | $A=0.010\ \text{m}^2$, $d=1.0$ mm, $V=100$ V | Radius $R = 0.10$ m, $Q = 1.0\ \mu\text{C}$ | Region deep inside the metal |
| Field | Uniform, $E = 1.0\times10^5$ V/m in the gap | $E = kQ/r^2$ outside; $E=0$ inside | $E = 0$ |
| Energy location | Whole gap volume | All of space *outside* the sphere | None |
| Energy | $4.4\times10^{-7}$ J | $0.045$ J | $0$ |
| Method | $\tfrac12CV^2$ or $u\times$ volume | $\tfrac12 QV$ with $V=kQ/R$, or $\int u\,dV$ | $u=\tfrac12\varepsilon_0(0)^2=0$ |

**Case B detail.** The sphere's surface voltage is $V = kQ/R = (8.99\times10^{9})(10^{-6})/0.10 \approx 9.0\times10^{4}$ V, so $U = \tfrac12QV \approx 0.045$ J.  
Check by integrating the field energy: use thin shells of volume $4\pi r^2\,dr$:

$$
U = \int_R^\infty \tfrac12\varepsilon_0\left(\frac{kQ}{r^2}\right)^2 4\pi r^2\,dr = 2\pi\varepsilon_0k^2Q^2\int_R^\infty \frac{dr}{r^2} = \frac{2\pi\varepsilon_0k^2Q^2}{R} = \frac{kQ^2}{2R},
$$

using $k = 1/(4\pi\varepsilon_0)$ and $\int_R^\infty r^{-2}\,dr = 1/R$. Numerically, $kQ^2/2R = (8.99\times10^{9})(10^{-12})/(0.20) = 0.045$ J ✓. Two completely different routes (accumulate $V\,dq$; add up field energy in space) agree. The *energy-carrying region* in B is the space outside the sphere, which is strong evidence against "energy lives on the metal."

**Air-breakdown ceiling.** At $E = 3\times10^6$ V/m: $u = \tfrac12(8.85\times10^{-12})(3\times10^{6})^2 \approx 40\ \text{J/m}^3$. A cubic meter of the strongest field air can hold stores about 40 J, roughly the energy to lift a 4 kg bag a meter.

**What varies and what stays invariant:** geometry, field shape, and the location of the stored energy all vary; the rule "energy is what you pay by accumulating $V\,dq$, equivalently $\int \tfrac12\varepsilon_0E^2\,dV$" does not.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain (without looking back) why charging a capacitor costs $\tfrac12QV$ and not $QV$. Your answer must mention how the voltage changes during charging.
>
> > [!check]- Answer & Why  
> > Each small packet $dq$ costs $V\,dq$, where $V=q/C$ is set by the charge *already* separated. It starts at 0 and rises linearly to $V$. The total is the area of a triangle with base $Q$ and height $V$: $\tfrac12QV$. $QV$ would assume every packet faced the final voltage.

> [!question] 2. Discrimination  
> For a capacitor charged to $Q$ at voltage $V$, which of these are correct statements of stored energy or its location?  
> (i) $U = Q^2/2C$ (ii) $U = QV$ (iii) $U = \tfrac12\varepsilon_0E^2\times(\text{gap volume})$ (iv) The energy is stored inside the metal of the plates.
>
> > [!check]- Answer & Why  
> > (i) and (iii) are correct. (ii) is the $QV$ misconception: double the true value. (iv) is false: the field inside the metal is zero, so $u=0$ there; the energy is accounted for entirely by the field in the gap. (For (iii), the gap is vacuum or air.)

> [!question] 3. Novel transfer  
> A $0.50\ \mu\text{F}$ capacitor is charged from 0 to 20 V, then from 20 V to 40 V. Compare the energy cost of the two stages. Then, separately: a region of air of volume $0.50\ \text{m}^3$ holds a uniform field $E = 2.0\times10^5$ V/m. How much energy is stored in it?
>
> > [!check]- Answer & Why  
> > Stage 1: $\tfrac12(0.50\times10^{-6})(20)^2 = 1.0\times10^{-4}$ J = 100 µJ. Stage 2: $\tfrac12(0.50\times10^{-6})(40^2-20^2) = \tfrac12(0.50\times10^{-6})(1200) = 3.0\times10^{-4}$ J = 300 µJ. The second stage costs **3×** the first, because energy scales as $V^2$ and later charge is pushed against a higher voltage. For the air: $u = \tfrac12(8.85\times10^{-12})(2.0\times10^5)^2 = 0.177\ \text{J/m}^3$, so $U = 0.177\times0.50 \approx 0.089$ J.

> [!question] 4. Spiral link (ch00.it08 and ch02.it01)  
> (a) In the four-packet table, the "before" pricing gave 75 µJ. What fraction of the exact answer is that, and what would the fraction be for just 2 packets? (b) Why is the cost of a packet $V\,dq$ in the first place?
>
> > [!check]- Answer & Why  
> > (a) The left-edge sum is $\left(1-\tfrac1N\right)$ of the exact value: for $N=4$, $75/100 = 75\%$; for $N=2$, $50\%$ (a single step of height 0 plus a step at half voltage). This is the Riemann-sum idea from ch00.it08: slivers approximate the area, converging as they shrink. (b) Voltage is energy per unit charge (ch02.it01), so moving charge $dq$ across voltage $V$ transfers energy $V\,dq$.

---

### Retention Anchors

**Primitives**

- Charging = ferrying packets $dq$; each costs $V\,dq$ with $V=q/C$ rising from 0.
- $U=\int_0^Q \tfrac{q}{C}\,dq = \tfrac{Q^2}{2C} = \tfrac12CV^2 = \tfrac12QV$.
- Energy density in vacuum or air: $u=\tfrac12\varepsilon_0E^2$ (J/m³); total energy $=\int u\,dV$.

**Causal edges**

- Charge already separated → voltage that opposes the next packet → cost rises linearly → area is a triangle → factor $\tfrac12$.
- $C=\varepsilon_0A/d$ and $V=Ed$ → area and gap cancel → only $E$ remains in the density.
- Field is zero inside conductors → no energy density in the metal → energy is accounted for in the gap (or surrounding space).

**Refuted misconceptions**

- ✗ "Stored energy is $QV$" → ✓ $\tfrac12QV$; the voltage grows as you charge.
- ✗ "Energy sits on the plates" → ✓ the energy is stored in the field, where $E\ne0$.

**Boundary to remember:** $\tfrac12\varepsilon_0E^2$ holds for vacuum/air with fixed geometry and slow charging. Matter filling the gap changes the constant; that is the subject of the next unit, ch02.it07 (Dielectrics: Matter Inside the Gap).
