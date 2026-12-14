## Chapter 2 Synthesis: Electric Potential, Conductors & Capacitance

**The chapter in one line:** charges make a field, the field does work, and work per charge is voltage. Conductors force that voltage to be constant, and capacitors use two conductors to store separated charge and energy in the field between them.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Source charges at rest"] --> B["Electric field E and force qE"]
  B --> C["Field does work, so U changes: dU = q dV"]
  C --> D["Divide by q: potential V, a property of two points"]
  B -->|"sum forward: dV = minus area under E"| D
  D -->|"slope back: E = minus slope of V"| B
  A -->|"scalar sum: V = sum of kq/r"| D
  A --> M["Assembly energy: sum over each pair of kqq/r"]
  B --> F["Conductor in equilibrium: E = 0 inside, one V throughout"]
  F --> G["Capacitor: C = Q/V = eps0 A/d"]
  D --> G
  G --> H["Stored energy: U = 1/2 CV^2, density u = 1/2 eps0 E^2"]
  M -.->|"charging a capacitor is assembly"| H
  G --> I["Dielectric: C becomes kappa times C0"]
  I --> H
  G --> J["Networks: parallel shares V, series shares Q"]
  J --> H
```

**How to read it:** the top half (A to D) is the "field and voltage" story. Conductors (F) are the bridge, because they turn a messy shape into a single voltage. The bottom half is what you can build with that: capacitance (G), then energy (H), then the modifications (I, J) that change $C$ and $U$.

### Side-by-Side Discrimination Table

| Confusable pair | Use **A** when… | Use **B** when… | Failure mode to avoid |
| --- | --- | --- | --- |
| **Voltage $V$ vs. energy $U$** | You want a property of two points, with no moving charge involved: $\Delta V=\Delta U/q$ (J/C) | You want the energy a particular charge gains or loses: $\Delta U=q\,\Delta V$ (J) | Saying "voltage is energy." A $-q$ charge flips the sign of $\Delta U$ but not of $\Delta V$. |
| **Potential $V$ vs. field $E$** | You want the "height" at a point | You want the "steepness" (slope) of that height | Reading $V=0$ as $E=0$, or $E=0$ as $V=0$. |
| **Sum forward vs. slope back** | You have $E(x)$ and want $V$: $\Delta V=-$(signed area) | You have $V(x)$ or contours and want $E$: $E_x=-$(slope) | Dropping the minus sign. Tight contours mean strong $E$. |
| **$V$ from many charges vs. $E$ from many charges** | Finding $V$: add signed numbers, $\sum kq_i/r_i$ | Finding $E$: add vectors, with components and directions | Using arrows for $V$, or adding magnitudes for $E$. |
| **Assembly energy $U$ vs. $\sum q_iV_i$** | Sum $kq_iq_j/r_{ij}$ once per pair, which gives $N(N-1)/2$ terms | Use $\tfrac12\sum q_iV_i$ if $V_i$ already includes every other charge | Forgetting the $\tfrac12$ (counting each pair twice). |
| **Inside metal vs. inside a cavity** | Inside the metal itself, $E=0$ always (static) | In an empty cavity, $E=0$ too, but a charge $q$ in the cavity induces $-q$ on the wall | Thinking an ungrounded shell hides what's inside. The outer surface still carries $+q$, so the outside field survives. |
| **Isolated vs. battery-connected capacitor** | Isolated: $Q$ is fixed, so $V$ and $E$ adjust | Battery on: $V$ is fixed, so $Q$ and $E$ adjust | Holding the wrong quantity fixed, which gets every "what happens if…" answer backwards. |
| **Series vs. parallel** | Parallel (both plate pairs on the same two wires): same $V$, $C=C_1+C_2$ | Series (a neutral island between): same $Q$, $1/C=1/C_1+1/C_2$ | Adding capacitances in series, or assuming equal $V$ in series. The smaller $C$ gets the larger $V$. |
| **Stored energy $\tfrac12QV$ vs. $QV$** | Capacitor charging: $V$ rises from 0, so the average cost is half | Moving one packet across a fixed $V$ (a battery doing work): $dq\cdot V$ | Writing $U=QV$ for a capacitor. |
| **Dielectric with $Q$ fixed vs. $V$ fixed** | Isolated: $V$ falls, $U$ falls | Battery on: $Q$ rises, $U$ rises | "A dielectric always raises the energy." Either way, $C$ goes up by $\kappa$. |

### Interleaved Practice Set

> [!question] **Problem 1 — A proton, a graph, and a field**  
> Along a straight line, the potential falls steadily from $V=300$ V at $x=0$ to $V=100$ V at $x=0.040$ m.   
> (a) What are the size and direction of $E$ in this region?   
> (b) A proton is released from rest at $x=0$. How much kinetic energy does it have at $x=0.040$ m, in eV and in joules?   
> (c) An electron is released from rest at $x=0.040$ m. Which way does it move, and how much kinetic energy does it gain by the time it reaches the other end?

> [!check]- Answer & Why  
> **(a)** Slope back: $E_x=-\Delta V/\Delta x=-(100-300)/0.040=+5000$ V/m. The field points in $+x$, toward falling $V$.
>
> **(b)** $\Delta K=-q\,\Delta V=-(+e)(-200\text{ V})=+200$ eV. In joules: $200\times1.602\times10^{-19}\approx3.2\times10^{-17}$ J. The proton moves toward lower $V$, so it speeds up.
>
> **(c)** A negative charge speeds up toward *higher* $V$, so the electron moves toward $x=0$. It gains $200$ eV as well, the same size as the proton, because $|q\,\Delta V|$ is the same. Because the electron has a much smaller mass, it ends up far faster.

> [!question] **Problem 2 — Zero voltage, nonzero field**  
> A $+3.0$ nC charge sits at $x=-0.10$ m and a $-3.0$ nC charge sits at $x=+0.10$ m.   
> (a) What is $V$ at the origin?   
> (b) What is $E$ at the origin (size and direction)?   
> (c) How much work does it take to bring a $+1.0$ nC charge from far away to the origin?   
> (d) What is the assembly energy of just the two original charges? What does its sign tell you?

> [!check]- Answer & Why  
> **(a)** $V=kq_1/r+kq_2/r=k(3\times10^{-9})/0.10+k(-3\times10^{-9})/0.10=0$. The signed numbers cancel. $V$ is a scalar, so no directions are involved.
>
> **(b)** Each charge contributes $kq/r^2=(8.99\times10^9)(3.0\times10^{-9})/(0.10)^2\approx2.7\times10^3$ N/C. The field points away from $+$ and toward $-$, so both contributions point in $+x$. Total: $\approx5.4\times10^3$ N/C toward $+x$. So $V=0$ does *not* mean $E=0$.
>
> **(c)** $W=q\,\Delta V=(1.0\text{ nC})(0-0)=0$. Even though the field is not zero, nothing is spent *overall* if the potential at the end equals the potential at the start (the reference at infinity).
>
> **(d)** One pair, so $U=kq_1q_2/r=(8.99\times10^9)(-9.0\times10^{-18})/0.20\approx-4.0\times10^{-7}$ J. The negative sign means net attraction: the system gave up energy as it was assembled.

> [!question] **Problem 3 — A series pair, then a slab slides in**  
> A $6\ \mu$F capacitor and a $3\ \mu$F capacitor are connected in series across a $12$ V battery (the middle island started neutral).   
> (a) Find the charge on each and the voltage across each.   
> (b) With the battery still connected, a dielectric with $\kappa=2$ completely fills the $3\ \mu$F capacitor. Find the new charge and voltages.   
> (c) Check that the total stored energy equals $\tfrac12C_{eq}V^2$ in both cases. Did the energy go up or down, and why does that make sense?

> [!check]- Answer & Why  
> **(a)** Series: $C_{eq}=\dfrac{6\times3}{6+3}=2\ \mu$F, so $Q=C_{eq}V=24\ \mu$C on each (same charge in series). Then $V_1=24/6=4$ V and $V_2=24/3=8$ V. They add to 12 V, and the smaller capacitor gets the larger voltage.
>
> **(b)** $C_2$ becomes $\kappa\times3=6\ \mu$F, so $C_{eq}=\dfrac{6\times6}{12}=3\ \mu$F and $Q=36\ \mu$C. Now $V_1=V_2=6$ V.
>
> **(c)** Before: $\tfrac12(6\mu)(4^2)+\tfrac12(3\mu)(8^2)=48+96=144\ \mu$J, and $\tfrac12(2\mu)(12^2)=144\ \mu$J ✓. After: $108+108=216\ \mu$J, and $\tfrac12(3\mu)(12^2)=216\ \mu$J ✓. The energy went *up*, which is correct for a battery-connected capacitor where the dielectric raises $C$: $V$ is held fixed, so $Q$ rises, and the battery supplies the extra energy.

> [!question] **Problem 4 — Pulling the plates apart**  
> A parallel-plate capacitor is charged and then disconnected, so it is isolated. You pull the plates apart until the gap doubles.   
> (a) What happens to $Q$, $C$, $E$, $V$, and $U$?   
> (b) Where does the extra energy come from?   
> (c) Repeat (a) if the battery had stayed connected the whole time.

> [!check]- Answer & Why  
> **(a)** Isolated means $Q$ is fixed, so $\sigma=Q/A$ is unchanged and $E=\sigma/\varepsilon_0$ is **unchanged**. $C=\varepsilon_0A/d$ **halves**. $V=Ed$ **doubles**. $U=Q^2/2C$ **doubles**.
>
> **(b)** You supplied it by doing work against the attraction between the plates. The same answer comes from the energy density: $u=\tfrac12\varepsilon_0E^2$ is unchanged, but the field now fills twice the volume, so there is twice the energy. The energy is in the field, not "on the plates."
>
> **(c)** Battery on means $V$ is fixed. $C$ halves, so $Q$ **halves**. $E=V/d$ **halves**, and $U=\tfrac12CV^2$ **halves**. Everything that was held fixed before is now free to change, and vice versa.

### Novel Transfer Challenge

> [!question] **The metal slab in the gap**  
> A parallel-plate capacitor has plate area $A=0.010$ m² and gap $d=5.0$ mm of air. It is charged to $Q=17.7$ nC and then disconnected, so it is isolated (this gives $V_0\approx1000$ V and $E_0\approx2.0\times10^5$ V/m, which you may use).   
> You then slide a **neutral metal slab** 3.0 mm thick into the gap, parallel to the plates, without touching either plate.   
> (a) What charge appears on each face of the slab?   
> (b) What is $E$ inside the slab, and what is $E$ in the remaining air gaps?   
> (c) What is the new voltage across the plates, and the new capacitance?   
> (d) Does the stored energy go up or down? Will the slab be pulled in or have to be pushed in?

> [!check]- Answer & Why  
> **(a)** Metal in equilibrium has $E=0$ inside, so the slab must cancel the field there. The face toward the $+$ plate gets $-17.7$ nC and the face toward the $-$ plate gets $+17.7$ nC (the same size as the plate charge $Q$). The slab stays neutral overall.
>
> **(b)** Inside the slab, $E=0$. In the air gaps, the plate charge density $\sigma$ is unchanged, because the plates are isolated and $Q$ is fixed. So $E$ there is still $\approx2.0\times10^5$ V/m. The slab only deletes some of the region where the field lives.
>
> **(c)** Sum forward, region by region. The slab contributes nothing ($E=0$), and the air gaps total $5.0-3.0=2.0$ mm. So $V=(2.0\times10^5)(0.0020)\approx400$ V. Then $C=Q/V=17.7\text{ nC}/400\text{ V}\approx44$ pF, which matches $\varepsilon_0A/(2.0\text{ mm})$. The slab acts like removing 3.0 mm from the gap. Its position inside the gap does not matter, only its thickness.
>
> **(d)** Before: $U=\tfrac12QV_0=\tfrac12(17.7\text{ nC})(1000\text{ V})\approx8.9\ \mu$J. After: $U=\tfrac12(17.7\text{ nC})(400\text{ V})\approx3.5\ \mu$J. Energy goes **down**, which agrees with the energy-density picture: $u=\tfrac12\varepsilon_0E^2\approx0.18$ J/m³ is unchanged, but the volume of air holding the field shrank from $5.0\times10^{-5}$ m³ to $2.0\times10^{-5}$ m³. A system that can lower its energy by moving gets *pulled* in, so the fringing fields drag the slab inward (the same behavior as a dielectric at fixed $Q$). A metal slab behaves like a dielectric with $\kappa\to\infty$.
