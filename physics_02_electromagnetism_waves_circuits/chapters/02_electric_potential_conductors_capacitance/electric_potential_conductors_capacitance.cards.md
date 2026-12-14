---
deck: Learning::physics_02_electromagnetism_waves_circuits
tags: [weave, ch02]
status: draft
---

Q: [Electric Potential / Voltage] Why can $\Delta V$ describe two points without saying which charge moves between them?

A: Dividing $\Delta U$ by $q$ cancels the moving charge, leaving a property set by the source charges and the two points.

Extra: $\Delta V=\Delta U/q$ is energy per unit charge, not energy.

---

Q: [Electric Potential / Negative Charges] An electron is released from rest and only the electric force acts. Does it move toward higher or lower $V$?

A: Toward higher $V$.

Extra: Its potential energy $U=qV$ still falls, because $q<0$.

---

Q: [Electric Potential / Energy vs Speed] A proton and an electron are each accelerated from rest through potential differences of equal size, in the appropriate directions. Compare their kinetic energies and speeds.

A: Equal kinetic energies, but the electron is much faster.

Extra: $|\Delta K|=|q\,\Delta V|$ does not depend on mass, while speed does.

---

Q: [Field and Potential / Forward] A uniform field $E_x=+200$ V/m points along $+x$. What is $V(0.5\text{ m})-V(0)$?

A: $-100$ V.

Extra: $\Delta V$ is minus the signed area under the $E_x$ graph.

---

Q: [Field and Potential / Backward] If $V(x)=5x^2$ (SI units), what is $E_x$ at $x=2$ m?

A: $-20$ V/m.

Extra: $E_x=-dV/dx=-10x$, so the field points toward falling $V$.

---

Q: [Field and Potential / Equipotentials] Why can't a static $\vec E$ have a component along an equipotential surface?

A: That component would do work on a charge moving along the surface, so $V$ would change.

Extra: Therefore $\vec E$ is perpendicular to every equipotential.

---

Q: [Field and Potential / Contour Maps] On an equipotential map with equal voltage steps, where is the field strongest?

A: Where the contours are closest together.

Extra: The same $\Delta V$ over a shorter distance means a steeper slope.

---

Q: [Many Charges / $V$ vs $E$] At the midpoint between equal charges $+q$ and $-q$, what are $V$ and $\vec E$ (with $V=0$ at infinity)?

A: $V=0$, but $\vec E\neq0$.

Extra: The signed potentials cancel, while the two field vectors point the same way.

---

Q: [Many Charges / $E$ vs $V$] At the midpoint between two equal positive charges, $\vec E=0$. Why is $V$ not zero there?

A: Both charges contribute positive scalar potential, and only their field vectors cancel.

Extra: $E$ depends on the slope of $V$, not on its value.

---

Q: [Assembly Energy / Pair Counting] How many pair-energy terms make up $U$ for four point charges?

A: Six.

Extra: Each pair counts once, giving $N(N-1)/2$ terms.

---

Q: [Assembly Energy / Factor of Half] Why does $U=\tfrac12\sum q_iV_i$ need the $\tfrac12$, where $V_i$ is the potential at charge $i$ due to the others?

A: The sum counts every interacting pair twice.

Extra: The pair $ij$ appears once through $q_iV_i$ and again through $q_jV_j$.

---

Q: [Assembly Energy / Sign] What does a negative total $U$ say about the external work needed to pull all the charges infinitely far apart from rest to rest?

A: It is positive, equal to $-U$.

Extra: Negative $U$ means the system is bound overall, relative to $U=0$ at infinite separation.

---

Q: [Potential / Infinite Sources] Why is $V=0$ at infinity a poor reference for an infinitely long line charge?

A: The potential difference between a finite point and infinity diverges.

Extra: Choose a finite reference point and report $\Delta V$.

---

Q: [Conductors / Equilibrium] Why must $E=0$ inside conducting material in electrostatic equilibrium?

A: Any nonzero field would keep pushing the mobile charges, so they would not be in equilibrium.

Extra: This fails when current is sustained, as in a circuit.

---

Q: [Conductors / Field vs Potential] A charged, isolated conductor has $E=0$ inside. Must its interior have $V=0$?

A: No. $V$ is constant there, but it need not be zero.

Extra: Zero field means zero change in $V$ from point to point.

---

Q: [Conductors / Cavity Charge] A neutral, ungrounded conducting shell has $+q$ inside its cavity. What charge appears on its outer surface?

A: $+q$.

Extra: The inner wall takes $-q$ to keep $E=0$ in the metal, and neutrality puts $+q$ outside.

---

Q: [Conductors / Shielding Direction] A shell surrounds $+q$. What change stops that charge from producing a field outside the shell?

A: Grounding the shell.

Extra: An ungrounded closed shell blocks outside fields from an empty cavity, but does not hide charge placed inside.

---

Q: [Capacitance / Geometry] You double the voltage across an ideal vacuum capacitor with fixed geometry. What happens to $C$?

A: It stays the same.

Extra: $Q$ doubles with $V$, and $C=\varepsilon_0A/d$ depends only on geometry.

---

Q: [Capacitance / Supply Connected] A parallel-plate capacitor stays connected to a battery while its gap is doubled. What happens to $Q$?

A: It halves.

Extra: Fixed $V$ over twice the distance halves $E=V/d$, and therefore $\sigma$.

---

Q: [Capacitance / Isolated] A charged, isolated parallel-plate capacitor has its gap doubled. What happens to $V$?

A: It doubles.

Extra: Trapped $Q$ keeps $E$ fixed while $d$ doubles, assuming the gap stays small compared with the plate width.

---

Q: [Stored Energy / Factor of Half] Why is the energy of a charged capacitor $\tfrac12QV$ rather than $QV$?

A: The voltage rises from zero during charging, so the average voltage per packet of charge is $V/2$.

Extra: $U=\int_0^Q (q/C)\,dq$ is the triangular area under the voltage-charge line.

---

Q: [Stored Energy / Transfer] The plates of an isolated charged capacitor are pulled farther apart. Where does the added stored energy come from?

A: From the external work done against the plates' attraction.

Extra: At fixed $Q$, $U=Q^2/2C$ rises as $C$ falls.

---

Q: [Energy Density / Field] In vacuum, the field strength in a region triples. By what factor does the electric energy density change?

A: It increases ninefold.

Extra: $u=\tfrac12\varepsilon_0E^2$, and it also holds for time-varying vacuum fields (correction: the anchor's fixed-geometry, slow-charging limits belong to the capacitor derivation, not to $u$).

---

Q: [Dielectrics / Mechanism] Why does a dielectric reduce the field inside it at fixed free charge?

A: Polarization creates bound surface charge whose field opposes the applied field.

Extra: The bound charge stays in its molecules and does not cross the gap.

---

Q: [Dielectrics / Bound Charge] A dielectric with $\kappa=4$ fills a capacitor. How large is the bound surface charge density compared with the free density $\sigma_f$?

A: $\tfrac34\sigma_f$.

Extra: $|\sigma_b|=\sigma_f(1-1/\kappa)$, with sign opposite to the adjacent plate's free charge.

---

Q: [Dielectrics / Isolated] A slab with $\kappa=4$ fully fills an isolated charged capacitor. What happens to the stored energy?

A: It falls to one quarter.

Extra: $Q$ is fixed and $C$ quadruples, so $U=Q^2/2C$ falls.

---

Q: [Dielectrics / Battery Connected] A slab with $\kappa=4$ fully fills a capacitor that stays connected to a battery. What happens to the stored energy?

A: It quadruples.

Extra: $V$ is fixed and $C$ quadruples, with the battery supplying the extra charge and energy.

---

Q: [Dielectrics / Layer Across Gap] A slab with $\kappa=3$, covering the full plate area but only half the gap thickness, is inserted. What is the new $C$ in terms of $C_0$?

A: $C=1.5\,C_0$.

Extra: The voltages of the two layers add, so they act in series.

---

Q: [Dielectrics / Partial Area] A slab with $\kappa=3$, filling the full gap but only half the plate area, is inserted. What is the new $C$ in terms of $C_0$?

A: $C=2C_0$.

Extra: The two regions share $V$ and act in parallel (correction: the anchor's "add $E\times$ distance" rule applies to layers across the gap, not side-by-side regions).

---

Q: [Series and Parallel / Why Equal Charge] Why do two initially uncharged capacitors in series acquire equal charge magnitudes?

A: The isolated island between them must remain neutral.

Extra: A third wire at the junction or pre-existing island charge breaks this rule.

---

Q: [Series and Parallel / Voltage Split] A 2 µF and a 6 µF capacitor, initially uncharged, are in series across 12 V. What is the voltage across the 2 µF capacitor?

A: 9 V.

Extra: With equal $Q$, $V=Q/C$ gives the smaller capacitor the larger voltage.

---

Q: [Series and Parallel / Charge Split] A 2 µF and a 6 µF capacitor are in parallel across 12 V. Which holds more charge?

A: The 6 µF capacitor.

Extra: With equal $V$, $Q=CV$ grows in proportion to $C$.

---

Q: [Series and Parallel / Sanity Check] A calculation gives $C_{eq}=8$ µF for a 2 µF and a 6 µF capacitor in series. Why must it be wrong?

A: A series equivalent must be smaller than the smallest capacitor, here below 2 µF.

Extra: The correct value is 1.5 µF, from reciprocal addition.
