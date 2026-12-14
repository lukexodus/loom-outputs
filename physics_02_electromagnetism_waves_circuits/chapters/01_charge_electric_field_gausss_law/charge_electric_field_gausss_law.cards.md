---
deck: Learning::physics_02_electromagnetism_waves_circuits
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Charge: neutrality] A coin is electrically neutral. Why does this not mean it contains no charge?
A: It holds equal amounts of positive and negative charge, which sum to zero.
Extra: $Q_{\text{net}}=(N_p-N_e)e$ is zero when the counts match, however large they are.

---

Q: [Ch1 / Charge: counting] A neutral rod is rubbed and ends with $-8.0$ nC. How many electrons did it gain?
A: $n=|\Delta Q|/e\approx 5.0\times10^{10}$ electrons.
Extra: Convert nC to C first ($8.0\times10^{-9}$ C). The negative sign tells you electrons moved onto the rod.

---

Q: [Ch1 / Charge: conservation] Two neutral objects are rubbed together. Why do they end with equal and opposite charges, assuming no leakage?
A: Every electron gained by one was lost by the other.
Extra: Rubbing transfers existing electrons, so the pair's total stays zero.

---

Q: [Ch1 / Charge: system boundary] A charged sphere slowly loses charge in humid air. Why does this not violate conservation of charge?
A: The sphere alone is not isolated, and charge is passing to its surroundings.
Extra: Conservation applies to the total of an isolated system, not to each object in it.

---

Q: [Ch1 / Induction: attraction] Why is a neutral metal can attracted to a charged rod?
A: Opposite charge gathers on the near side and like charge on the far side, so the nearer attraction beats the farther repulsion.
Extra: This works for either sign of rod because the can's charges rearrange to match.

---

Q: [Ch1 / Conductor vs insulator] How does the charge response of an insulator near a charged rod differ from that of a conductor?
A: In an insulator, bound charges shift only slightly within molecules (polarization). In a conductor, mobile charges travel across the object (induced charge).
Extra: Mobile charge can move through the material, while bound charge stays with its molecule.

---

Q: [Ch1 / Conductors: what moves] How can one side of a metal become positive if its positive charges do not flow?
A: Electrons leave that side, exposing the positive charge already there.
Extra: In a metal, the mobile charge carriers are electrons.

---

Q: [Ch1 / Grounding] A positive rod is held near a neutral metal sphere. You ground the sphere, disconnect the ground, then remove the rod. What sign is left on the sphere?
A: Negative.
Extra: The rod draws electrons up from the Earth, and cutting the path traps them.

---

Q: [Ch1 / Grounding: order] In charging by induction, what happens if you remove the rod while the sphere is still grounded?
A: The sphere returns to neutral.
Extra: The extra or missing electrons can still travel to or from the Earth once the rod no longer holds them in place.

---

Q: [Ch1 / Coulomb: scaling] The distance between two point charges is tripled. What happens to the force on each?
A: It becomes $1/9$ as large.
Extra: $F\propto 1/r^2$, assuming the charges stay fixed in size and point-like.

---

Q: [Ch1 / Coulomb: force pair] A $+5\ \mu$C charge and a $+1\ \mu$C charge repel. Which feels the larger force?
A: Neither. The forces are equal in size and opposite in direction.
Extra: Both forces come from the same product $q_1q_2$. Equal forces need not give equal accelerations.

---

Q: [Ch1 / Superposition of forces] A target charge feels 3.0 N east from one charge and 4.0 N north from another. What is the size of the net force?
A: 5.0 N.
Extra: Forces add as vectors, so perpendicular components combine as $\sqrt{3^2+4^2}$, not $3+4$.

---

Q: [Ch1 / Coulomb: boundary] Why can $F=k|q_1q_2|/r^2$ fail for two charged metal spheres that are nearly touching, with $r$ measured between centers?
A: Their mobile charges rearrange, so they no longer act like point charges at the centers.
Extra: The point-charge model works well when the objects are small compared with their separation.

---

Q: [Ch1 / Field vs force] At a fixed point, you double a small positive test charge. What happens to the force on it and to the field there?
A: The force doubles and the field is unchanged.
Extra: $\vec E=\vec F/q$ belongs to the source arrangement and the location, provided the probe does not disturb the sources.

---

Q: [Ch1 / Field: direction of push] An electron is in a field that points east. Which way does it accelerate due to that field?
A: West.
Extra: $\vec a=q\vec E/m$, and a negative $q$ reverses the direction.

---

Q: [Ch1 / Field: acceleration vs velocity] A proton is moving west in a uniform field that points east. What happens to it at first?
A: It slows down while still moving west.
Extra: The field sets the acceleration, not the current velocity.

---

Q: [Ch1 / Dipole: midpoint] Charges $+q$ and $-q$ are separated by $d$. What is the field at the midpoint?
A: $8kq/d^2$, pointing from $+q$ toward $-q$.
Extra: Each charge gives $4kq/d^2$ in the same direction. This is opposite to the dipole moment $\vec p$, which points from $-$ to $+$.

---

Q: [Ch1 / Dipole: far field] Why does a dipole's field fall off faster ($1/r^3$) than a single charge's ($1/r^2$)?
A: Far away, the fields of the opposite charges nearly cancel, and the cancellation improves with distance.
Extra: This holds for $r\gg d$, where $d$ is the charge separation.

---

Q: [Ch1 / Field lines: crossing] Why can't two electric field lines cross?
A: A crossing would give two field directions at one point, but the net field there is a single vector.
Extra: Where the net field is zero, there is no defined direction.

---

Q: [Ch1 / Field lines vs paths] Why does a released charge not necessarily follow a curved field line?
A: The line gives the direction of the field, which sets acceleration, while the path follows velocity.
Extra: A charge starting from rest does follow a straight field line when only the electric force acts.

---

Q: [Ch1 / Continuous charge: vector sum] When finding the field of a charged rod or arc, why can't you simply integrate the magnitudes $dE$?
A: The slices' fields point in different directions, so you must add components.
Extra: Mirror-image slices show which components cancel before you integrate.

---

Q: [Ch1 / Charged arc: density] A charge $Q$ is spread uniformly over a semicircle of radius $R$. What is its linear charge density $\lambda$?
A: $\lambda=Q/(\pi R)$.
Extra: Divide by the length that actually holds charge, not the full circumference.

---

Q: [Ch1 / Charged ring: symmetry] Why is the field zero at the center of a uniformly charged ring?
A: Each slice's field is canceled by that of the slice directly opposite.
Extra: Zero field does not mean there is no charge nearby.

---

Q: [Ch1 / Charged disk: slicing] To find the field on the axis of a uniformly charged disk, why slice it into thin rings?
A: All charge in one ring is the same distance from the point, and its sideways fields cancel.
Extra: Each ring carries $dq=\sigma\,2\pi r\,dr$, where $\sigma$ is charge per area.

---

Q: [Ch1 / Continuous charge: far check] How should the field of a finite charged object with net charge $Q\neq0$ behave very far away?
A: It should approach $kQ/r^2$, like a point charge.
Extra: "Far" means compared with the object's size. Use this to check your integral.

---

Q: [Ch1 / Flux: angle] A uniform 200 N/C field crosses a $0.50\ \text{m}^2$ flat patch. The field is $60^\circ$ from the patch's normal. What is the flux?
A: $50\ \text{N·m}^2/\text{C}$.
Extra: $\Phi_E=EA\cos\theta$, with $\theta$ measured from the normal (the perpendicular to the surface), not from the surface itself.

---

Q: [Ch1 / Flux vs field] A surface sits in a strong field but has zero flux. How can this happen with a flat surface in a uniform field?
A: The field runs parallel to the surface, so none of it crosses.
Extra: Flux counts only the field component along the normal.

---

Q: [Ch1 / Flux: closed surface] A closed box sits in a uniform field with no charge inside. Why is the net flux zero even though the field is not?
A: The inward (negative) flux cancels the outward (positive) flux.
Extra: For a closed surface, the normal points outward everywhere.

---

Q: [Ch1 / Gauss: radius] A point charge sits at the center of a sphere. Why does doubling the sphere's radius leave the net flux unchanged?
A: The field drops to one quarter while the area grows four times.
Extra: This cancellation comes from the $1/r^2$ form of Coulomb's law.

---

Q: [Ch1 / Gauss: outside charge] A charge is brought near a closed surface but stays outside. What changes: the field on the surface, the net flux, or both?
A: The field on the surface changes, but the net flux does not.
Extra: The outside charge's contribution that enters the surface also leaves it.

---

Q: [Ch1 / Gauss: enclosed charge] A closed surface holds $+3$ nC and $-1$ nC, with $+5$ nC just outside. What is the net flux?
A: About $+2.3\times10^{2}\ \text{N·m}^2/\text{C}$.
Extra: $\Phi_E=Q_{\text{enc}}/\varepsilon_0$, where $Q_{\text{enc}}=+2$ nC is the signed charge inside.

---

Q: [Ch1 / Gauss: usefulness] A point charge is at the center of a cube. Why can't you find $E$ on a face from flux divided by total area?
A: The field's size and angle vary across each face, so $E$ cannot be pulled out of the integral.
Extra: Gauss's law still gives the correct net flux. It is the shortcut to $E$ that fails.

---

Q: [Ch1 / Symmetry: solid ball] For a uniformly charged ball of radius $R$, how does $E$ at $r=R/2$ compare with $E$ at the surface?
A: It is half as large.
Extra: The enclosed charge is $1/8$ of the total, while the $1/r^2$ factor is 4 times larger.

---

Q: [Ch1 / Symmetry: shell] Why is the field zero everywhere inside a uniformly charged thin spherical shell with no other charges present?
A: A concentric sphere inside encloses no charge, and symmetry makes $E$ the same all over it.
Extra: Zero enclosed charge alone gives only zero net flux. Symmetry is what makes $E$ itself zero.

---

Q: [Ch1 / Symmetry: line end caps] For a cylinder drawn around a very long charged line, why do the end caps contribute no flux?
A: The field points radially, so it runs parallel to the caps.
Extra: Only the curved side, with area $2\pi rL$, contributes.

---

Q: [Ch1 / Symmetry: line falloff] Why does the field of a very long charged line fall as $1/r$?
A: The enclosed charge is fixed for a given length, while the curved area grows in proportion to $r$.
Extra: $E=\lambda/(2\pi\varepsilon_0 r)$, valid when $r$ is small compared with the line's length and away from its ends.

---

Q: [Ch1 / Symmetry: sheet caps] For a very wide, thin, uniformly charged sheet, why is $E=\sigma/(2\varepsilon_0)$ rather than $\sigma/\varepsilon_0$?
A: The pillbox has flux leaving through two caps, one on each side.
Extra: $2EA=\sigma A/\varepsilon_0$.

---

Q: [Ch1 / Symmetry: validity] You are very far from a finite charged square sheet. Why should you not use $E=\sigma/(2\varepsilon_0)$?
A: The sheet no longer looks infinite, and its field approaches that of a point charge.
Extra: The constant-field result applies close to the sheet compared with its width, away from the edges.
