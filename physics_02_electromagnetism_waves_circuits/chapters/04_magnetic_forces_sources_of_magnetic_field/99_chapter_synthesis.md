## Chapter 4 Synthesis: Magnetic Forces & Sources of Magnetic Field

This chapter has one idea in two directions. Moving charges feel a magnetic force, and moving charges (currents) make a magnetic field. Both directions rely on a cross product, so the answers always involve perpendicular directions. Both also come back to the same fact: magnetic field lines have no beginning or end.

### Cross-Unit Mental Model Map

```mermaid
graph TD
    A["Moving charge in B<br/>F = q v x B"] --> B["F is perpendicular to v<br/>no work, speed constant"]
    B --> C["Circle or helix<br/>r = mv/qB, T = 2 pi m/qB"]
    A --> D["Add an electric field E<br/>crossed E and B: v = E/B"]
    A -->|"many charges in a wire"| E["Force on a current<br/>F = I L x B"]
    E --> F["Opposite forces on opposite sides<br/>torque = mu x B"]
    F --> G["Motor: commutator keeps<br/>the torque one way"]
    H["Currents make B<br/>Biot-Savart: slice and add"] --> I["One wire's B acts on a neighbor<br/>parallel currents attract"]
    E --> I
    H --> J["High symmetry shortcut<br/>Ampere: circulation = mu0 I_enc"]
    J --> K["Solenoid: B = mu0 n I inside, 0 outside"]
    H --> L["B lines are closed loops<br/>flux through closed surface = 0"]
    L --> M["No monopoles<br/>cut magnet gives two magnets"]
    M --> N["Magnet = aligned tiny current loops<br/>dipole moment mu"]
    N --> F
    N --> H
```

How to read it: the top-left branch (force on charges, then orbits, then loops and motors) is "field acts on current". The bottom branch (Biot–Savart, then Ampère, then flux) is "current makes field". The two meet at wire-to-wire forces, where one current makes a field and the neighbor's current feels it. They meet again at the magnet, which is a collection of tiny loops that both feel and make fields.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Typical failure mode |
| --- | --- | --- | --- |
| **Magnetic force vs electric force** on a charge | A: $q\vec v\times\vec B$. It needs $v\neq0$, is perpendicular to $\vec v$, and only turns the charge. | B: $q\vec E$. It acts on a charge at rest or moving, and it can speed the charge up or slow it down. | Saying $\vec B$ "accelerates" a particle's speed. It changes direction only. |
| **Force on a charge vs force on a wire** | A: $\vec F=q\vec v\times\vec B$ for a single particle. | B: $\vec F=I\vec L\times\vec B$ for a straight current segment. $\vec L$ points along conventional current. | Using the electron's drift direction for $\vec L$. Use conventional current. |
| **Net force vs torque** on a loop | A: zero net force in a uniform field for a closed loop. | B: torque $\vec\tau=\vec\mu\times\vec B$ whenever $\vec\mu$ is not parallel or antiparallel to $\vec B$. | Saying "no net force, so nothing happens". The loop still rotates. |
| **Stable vs unstable alignment** | A: $\vec\mu\parallel\vec B$ is stable, and a small tilt is corrected. | B: $\vec\mu$ opposite to $\vec B$ is unstable, and a small tilt grows. | Treating both zero-torque cases as the same. |
| **Biot–Savart vs Ampère** | A: Biot–Savart for any shape (short wire, square loop, single circular loop). Slice, add the pieces as vectors, integrate. | B: Ampère when symmetry lets you pull $B$ out of the integral (long wire, solenoid, toroid). | Using Ampère on a short wire or a single loop and pulling $B$ out without a symmetry reason. |
| **Straight wire vs loop center** | A: $\mu_0I/(2\pi s)$, with $s$ the distance to the wire. | B: $\mu_0I/(2R)$ for a full loop's center. | Mixing up the $2\pi$ and the $2$. |
| **$s$ vs $D$** | A: $s$ is the distance from a wire to the point where you want $\vec B$. | B: $D$ is the separation between two wires, used for the force between them. | Using the wrong distance, or letting a wire's own field push itself. |
| **$N$ vs $n$** | A: $n$ is turns per metre, used in $B=\mu_0nI$. | B: $N$ is total turns, used in $\mu=NIA$ and in $n=N/L$. | Plugging $N$ into $B=\mu_0nI$. |
| **$\vec B$ lines vs $\vec E$ lines** | A: $\vec B$ lines are closed loops and circle the current. $\oint\vec B\cdot d\vec A=0$. | B: $\vec E$ lines can start and end on charges. $\oint\vec E\cdot d\vec A=q_{\text{enc}}/\varepsilon_0$. | Drawing $\vec B$ radially outward from a wire, or imagining a free "magnetic charge" inside a surface. |
| **Like charges vs like currents** | A: like charges repel. | B: parallel currents attract. Antiparallel currents repel. | Carrying "like repels like" over to currents. |

### Interleaved Practice Set

> [!question]  
> **Problem 1: from voltage to orbit.** A proton ($m=1.67\times10^{-27}$ kg, $q=1.60\times10^{-19}$ C) starts at rest and is accelerated through $\Delta V=1.0$ kV. It then enters a region of uniform $\vec B$ of 0.10 T, perpendicular to its velocity. (a) Find its speed on entering the field. (b) Find the radius of its orbit and its period. (c) If $\Delta V$ were quadrupled, what happens to $r$ and to $T$?

> [!check]- Answer & Why  
> (a) Only the electric field can change the proton's kinetic energy, so $\tfrac12mv^2=q\Delta V$ gives $v=\sqrt{2q\Delta V/m}\approx4.4\times10^5$ m/s.
>
> (b) Inside $\vec B$ the force is perpendicular to $\vec v$, so it does no work and the speed stays constant. The magnetic force acts as the centripetal force: $qvB=mv^2/r$, so $r=mv/(qB)\approx0.046$ m (about 4.6 cm). The period is $T=2\pi m/(qB)\approx6.6\times10^{-7}$ s. Check: $2\pi r/v$ gives the same value.
>
> (c) Quadrupling $\Delta V$ doubles $v$ (since $v\propto\sqrt{\Delta V}$). Then $r\propto v$ doubles, to about 9.1 cm. $T$ has no $v$ in it, so $T$ is unchanged. A bigger circle is traversed faster, and the lap time stays the same.

> [!question]  
> **Problem 2: two wires.** Two long, straight, parallel wires are 4.0 cm apart. Wire 1 carries 10 A and wire 2 carries 20 A, in the same direction. (a) What is the magnitude of the field from wire 1 at the location of wire 2? (b) What is the force per metre on wire 2, and is it attractive or repulsive? (c) What changes if wire 2's current is reversed?

> [!check]- Answer & Why  
> (a) Use the long-wire result with $s=D=0.040$ m: $B_1=\mu_0I_1/(2\pi D)=(2\times10^{-7})(10)/0.040=5.0\times10^{-5}$ T. Wire 1's field circles around it, and at wire 2 it is perpendicular to wire 2.
>
> (b) Field of one, then force on the other: $F/L=I_2B_1=(20)(5.0\times10^{-5})=1.0\times10^{-3}$ N/m. Wire 2's own field is not included, because a wire cannot push itself. Parallel currents attract, so the force is attractive.
>
> (c) The magnitude stays $1.0\times10^{-3}$ N/m but the direction flips, so the wires now repel. Reversing a current reverses its field and the force it feels, but each wire's force is still set by the other wire's field.

> [!question]  
> **Problem 3: a coil inside a solenoid.** A long solenoid has 1000 turns spread over 0.50 m and carries 2.0 A. A small coil of 50 turns and area $4.0\times10^{-4}$ m² carrying 0.50 A is placed inside it. (a) What is $B$ inside the solenoid? (b) What is the largest torque on the small coil? (c) What is the flux through one turn of the coil when its area vector is parallel to the solenoid axis, and what is the torque then?

> [!check]- Answer & Why  
> (a) Ampère's law with symmetry gives $B=\mu_0nI$, where $n=N/L=1000/0.50=2000$ turns/m. So $B=(4\pi\times10^{-7})(2000)(2.0)\approx5.0\times10^{-3}$ T. Use $n$, not total $N$.
>
> (b) The dipole moment is $\mu=NIA=(50)(0.50)(4.0\times10^{-4})=1.0\times10^{-2}$ A·m². The torque $\tau=\mu B\sin\theta$ is largest at $\theta=90^\circ$: $\tau_{\max}\approx(1.0\times10^{-2})(5.0\times10^{-3})=5.0\times10^{-5}$ N·m. The net force is zero because the field is uniform inside.
>
> (c) $\Phi_B=BA\cos0^\circ=(5.0\times10^{-3})(4.0\times10^{-4})=2.0\times10^{-6}$ Wb per turn. When the area vector is parallel to $\vec B$, $\vec\mu\parallel\vec B$, so the torque is zero. Maximum flux and zero torque happen at the same alignment, which is the stable one.

> [!question]  
> **Problem 4: cutting a magnet.** A student draws a closed spherical surface around only the north end of a long bar magnet (so the surface cuts through the middle of the magnet). The student says: "Field lines leave through the sphere near the N end, so the outward flux is positive, which proves there is an isolated north pole inside." Evaluate the claim. What does the field do where the sphere cuts the magnet?

> [!check]- Answer & Why  
> The claim is wrong. Field lines of $\vec B$ do not stop at the poles. Inside the magnet they continue from S to N. At the cut, those lines point toward the N end, so they enter the sphere through the cut cross-section. The outward flux through the rest of the sphere equals the inward flux at the cut, so the net flux is zero, as $\oint\vec B\cdot d\vec A=0$ requires. Nothing inside the sphere is a free magnetic charge. If the student cut the magnet in half, they would get two complete magnets with new N and S faces, not a separated pole.

### Novel Transfer Challenge

> [!question]  
> A device for sorting ions works in two stages. **Stage 1:** singly charged ions ($q=+e$) move through a region where $E=5.0\times10^3$ V/m and $B=0.050$ T are perpendicular to each other and to the ions' velocity, and only ions that go straight through exit a narrow slit. **Stage 2:** the ions leave the slit and enter a wide region with the same $B=0.050$ T, perpendicular to their velocity, where each ion follows a semicircle and lands on a detector plate. The field in Stage 2 comes from a long solenoid with $n=10{,}000$ turns/m.
>
> (a) What speed do the ions have after Stage 1, and does it depend on the ion's mass or charge?  
> (b) Two isotopes, with masses 20 u and 22 u ($1\ \text{u}=1.66\times10^{-27}$ kg), both singly charged, pass through. How far apart do they land on the plate?  
> (c) A doubly charged ion ($q=+2e$) of mass 40 u also passes through. Where does it land compared with the 20 u singly charged ion?  
> (d) What solenoid current produces the 0.050 T field?

> [!check]- Answer & Why  
> (a) Undeflected means the electric and magnetic forces cancel: $qE=qvB$, so $v=E/B=(5.0\times10^3)/0.050=1.0\times10^5$ m/s. Charge $q$ cancels, and mass never appeared, so every ion that gets through has this speed whatever its mass or charge. This only works if the two forces point in opposite directions, which the field arrangement is set up to do.
>
> (b) In Stage 2 the magnetic force is the centripetal force, so $r=mv/(qB)$. For 20 u: $r=(3.32\times10^{-26})(1.0\times10^5)/\big((1.60\times10^{-19})(0.050)\big)\approx0.415$ m. For 22 u: $r\approx0.457$ m. The ions land at the far end of a semicircle, so the landing distance from the slit is $2r$: about 0.83 m and 0.91 m. The separation is $2\Delta r\approx0.083$ m, about 8.3 cm. The speed is the same for both, so the heavier ion's larger orbit comes only from its mass.
>
> (c) $r\propto m/q$ at fixed $v$ and $B$. For the 40 u, $+2e$ ion, $m/q=40/2=20$ in the same units as the 20 u, $+e$ ion. The radius is the same, so it lands at the same spot. This is a real limit of the method: the plate position fixes $m/q$, not $m$.
>
> (d) Inside a long solenoid, $B=\mu_0nI$, so $I=B/(\mu_0n)=0.050/\big((4\pi\times10^{-7})(10{,}000)\big)\approx4.0$ A. Symmetry gives the field's shape (uniform inside, zero outside), and the enclosed current sets its size.
>
> Each unit contributes one step: the Lorentz force with a balance of forces selects the speed, the circular-orbit result sorts by $m/q$, and Ampère's law builds the field. The magnetic force does no work throughout, so the ions' speed never changes in Stage 2.
