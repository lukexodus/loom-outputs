## Chapter 1 Synthesis: Charge, Electric Field & Gauss's Law

This chapter tells one story. Charges exert forces, so we describe those forces as a field. We add fields from many sources, and Gauss's law links the field to the charge inside a closed surface. Use the map, table and problems below to practise moving between the steps.

### Cross-Unit Mental Model Map

Read the arrows as "leads to" or "makes possible". Solid arrows are the main chain, and dashed arrows are links or fallbacks.

```mermaid
flowchart TD
    A["Charge: two signs, counted in whole electrons, conserved"]
    B["Conductors and insulators: mobile vs bound charge, induced charge"]
    C["Coulomb's law: force between a pair, add forces as vectors"]
    D["Electric field: E = F/q, set by the source at every point"]
    E["Adding fields: field maps and the dipole"]
    F["Rings and rods: slice, then integrate"]
    G["Electric flux: only the field component along the normal counts"]
    H["Gauss's law: net flux = enclosed charge / epsilon_0"]
    I["Symmetry shortcuts: sphere, line, plane"]
    J["Next chapter: energy per unit charge"]

    A -->|"two signs give push and pull"| C
    A -->|"charge can move or shift"| B
    B -->|"induced charge explains neutral attraction"| C
    C -->|"divide by the probe charge q"| D
    D -->|"one arrow per source, add as vectors"| E
    E -->|"many tiny sources"| F
    D -->|"keep the part along the normal"| G
    G -->|"add over a closed surface"| H
    C -.->|"1/r^2 force and r^2 area cancel"| H
    H -->|"symmetry pulls E out of the flux sum"| I
    I -.->|"no symmetry: go back to slicing"| F
    I --> J
```

### Side-by-Side Discrimination Table

| Confusable pair | Use **A** when… | Use **B** when… | Failure mode if you swap them |
| --- | --- | --- | --- |
| **Conductor** vs **insulator** | A: charge must travel through the material, as in a metal. Mobile charge rearranges, giving large **induced charge** and the ability to charge by grounding. | B: charge is bound in its molecules. They only shift slightly (**polarization**), so deposited charge stays put. | Expecting rubbed charge to spread over an insulator, or expecting a neutral metal not to be attracted at all. |
| **Force** $F$ vs **field** $E$ | A (force): you know both charges and want the push on one of them, $F=k\lvert q_1\rvert\lvert q_2\rvert/r^2$. | B (field): you want a property of a *place*, independent of any probe, $E=kQ/r^2$ in N/C. Then $F=qE$ for any $q$. | Forgetting that $E$ has no $q$ in it, or saying a field "needs" a test charge to exist. |
| **Point-charge formula** vs **slice and integrate** | A: the source is tiny compared with the distance to it, or you are far from any object with net charge. | B: the source is a rod, arc, ring or disk and the point is close enough to feel its shape. Use $dq=\lambda\,ds$ and add vectors. | Putting all the charge at the center when the point is close, or adding $dE$ sizes instead of components. |
| **Field** $E$ vs **flux** $\Phi_E$ | A (field): a vector at a point, N/C. It gives force and direction. | B (flux): one number for a whole surface, N·m²/C. It counts how much field crosses the surface. | Saying "zero flux means zero field". A uniform field through a box gives zero net flux with nonzero field on every face. |
| **Gauss's law** vs **symmetry shortcut** | A (Gauss's law): always true for any closed surface and any charges. Use it to get net flux from $Q_{\text{enc}}$. | B (shortcut): only for sphere, long line or wide sheet symmetry. It turns the law into a formula for $E$ at a point. | Using $E=Q/(\varepsilon_0A)$ on a cube or on an irregular charge shape. |
| **Sphere** vs **cylinder** vs **pillbox** | Sphere: charge depends only on distance from a point. Area $4\pi r^2$, so $E\propto1/r^2$ outside. | Cylinder: very long line. Area $2\pi rL$ (side only), so $E\propto1/r$. Pillbox: wide sheet. Area $2A$ (caps only), so $E$ is constant. | Counting the cylinder's end caps, using total $Q$ instead of the enclosed part, or using an "infinite" result when the distance is as large as the object. |
| **Total charge** vs **each object's charge** | A (conservation): the isolated *system's* total stays fixed. | B (each object): one object's charge can change a lot as electrons move, so long as another object changes the opposite way. | Thinking an object's charge cannot change, or thinking charge was "created" because one object gained some. |

### Interleaved Practice Set

> [!question] Problem 1: Rubbing, Field and Flux  
> A small plastic sphere is rubbed with wool. The sphere gains $2.5\times10^{10}$ electrons. Treat it as a point charge.
>
> a) What is its charge?  
> b) What are the size and direction of the electric field $0.30$ m from it?  
> c) What is the net electric flux through an imaginary sphere of radius $0.30$ m centered on it? What if the radius is $0.60$ m?  
> d) A proton is released at $0.30$ m. In which direction does it start to accelerate, and how large is the acceleration? (Proton mass $1.67\times10^{-27}$ kg.)

> [!check]- Answer & Why  
> a) Electrons were gained, so the charge is negative: $Q=-ne=-(2.5\times10^{10})(1.602\times10^{-19})\approx-4.0\times10^{-9}$ C, or about $-4.0$ nC. The wool lost the same number of electrons, so the total is unchanged.
>
> b) $E=kQ/r^2=(8.99\times10^{9})(4.0\times10^{-9})/(0.30)^2\approx4.0\times10^{2}$ N/C. The source is negative, so the field points **toward** the sphere.
>
> c) Gauss's law: $\Phi=Q_{\text{enc}}/\varepsilon_0=-4.0\times10^{-9}/8.85\times10^{-12}\approx-4.5\times10^{2}$ N·m²/C. The minus sign means net flux *inward*. At $0.60$ m the flux is **the same**, because $E$ drops to $1/4$ (about $1.0\times10^{2}$ N/C) while the area grows by $4$. Check at $0.30$ m: $E\cdot4\pi r^2=400\times1.13\approx452$. ✓
>
> d) A proton is positive, so the push is in the direction of $\vec E$, toward the sphere. $F=eE=(1.602\times10^{-19})(400)\approx6.4\times10^{-17}$ N, and $a=F/m\approx3.8\times10^{10}$ m/s². The field sets the *push*. It does not say how fast the proton is already moving.

> [!question] Problem 2: A Dipole's Middle Point  
> A $+2.0$ nC charge sits at $x=0$ and a $-2.0$ nC charge sits at $x=0.10$ m.
>
> a) Find the electric field at the midpoint, $x=0.05$ m.  
> b) What force acts on an electron placed there?  
> c) What is the net flux through a large closed surface that surrounds both charges?  
> d) A classmate says: "The net flux is zero, so the field in the middle must be zero." Respond.

> [!check]- Answer & Why  
> a) Each charge is $0.05$ m away, so each gives $E=kq/r^2=(8.99\times10^{9})(2.0\times10^{-9})/(0.05)^2\approx7.2\times10^{3}$ N/C. The $+$ charge's field points away from it, to the right (+x). The $-$ charge's field points toward it, also to the right (+x). Between opposite charges the arrows agree, so they **add**: $E_{\text{net}}\approx1.4\times10^{4}$ N/C toward $+x$.
>
> b) $F=qE$, with $q=-e$. The size is $(1.602\times10^{-19})(1.44\times10^{4})\approx2.3\times10^{-15}$ N. A negative charge is pushed opposite to $\vec E$, so the force points toward $-x$, toward the positive charge.
>
> c) $Q_{\text{enc}}=+2.0+(-2.0)=0$, so $\Phi_{\text{net}}=0$.
>
> d) The classmate is wrong. Net flux zero means as much field *exits* the surface as *enters* it. It says nothing about the field at one point inside. Gauss's law gives net flux, not $E$ at each point.

> [!question] Problem 3: Grounding, Then a Force  
> A neutral metal ball on an insulating stand has a positively charged rod brought near it. While the rod is still there, the ball is touched to ground, the ground connection is removed, and then the rod is taken away. The ball now carries $-3.0$ nC. It is placed $0.20$ m from a small fixed sphere carrying $+6.0$ nC.
>
> a) Explain why the ball ended up negative, and how many electrons came from the Earth.  
> b) Find the force between the ball and the sphere at $0.20$ m.  
> c) Which one feels the larger force?  
> d) What is the force at $0.10$ m?

> [!check]- Answer & Why  
> a) The rod's positive charge pulled the ball's mobile electrons toward it, leaving the far side positive. Grounding let electrons come up from the Earth to cancel that positive far side. After the wire was cut, the extra electrons could not leave. They stay once the rod is removed, so the ball is negative, **opposite** to the rod. Electrons gained: $n=Q/e=3.0\times10^{-9}/1.602\times10^{-19}\approx1.9\times10^{10}$ electrons.
>
> b) $F=k|q_1||q_2|/r^2=(8.99\times10^{9})(3.0\times10^{-9})(6.0\times10^{-9})/(0.20)^2\approx4.0\times10^{-6}$ N. Opposite signs, so the force is **attractive**.
>
> c) Neither. The two forces are equal and opposite (about $4.0\times10^{-6}$ N each). The formula has the product $q_1q_2$, so swapping the labels changes nothing.
>
> d) Halving the distance multiplies the force by $2^2=4$, so $F\approx1.6\times10^{-5}$ N.

> [!question] Problem 4: A Long Wire vs a Short Rod  
> A very long straight wire carries $2.0$ nC of charge on every meter of its length ($\lambda=2.0\times10^{-9}$ C/m).
>
> a) Use a coaxial cylinder to find the field $0.50$ m from the wire.  
> b) What is the field at $1.0$ m?  
> c) For a cylinder of radius $0.50$ m and length $0.20$ m around the wire, what is the net flux?  
> d) A different rod is only $0.10$ m long but carries the same $\lambda$. Estimate its field at $0.50$ m, measured out from its middle. Why can't you reuse part (a)?

> [!check]- Answer & Why  
> a) Direction first: by symmetry the field points straight out from the wire. Only the curved side of the cylinder counts, with area $2\pi rL$. Gauss's law gives $E(2\pi rL)=\lambda L/\varepsilon_0$, so $E=\lambda/(2\pi\varepsilon_0r)=2k\lambda/r$. Here $E=2(8.99\times10^{9})(2.0\times10^{-9})/0.50\approx72$ N/C, pointing away from the wire (it is positive).
>
> b) A line's field falls as $1/r$, so doubling the distance **halves** it: about $36$ N/C.
>
> c) $Q_{\text{enc}}=\lambda L=(2.0\times10^{-9})(0.20)=4.0\times10^{-10}$ C. So $\Phi=Q_{\text{enc}}/\varepsilon_0\approx45$ N·m²/C. Check: $72\times(2\pi\cdot0.50\cdot0.20)\approx45$. ✓ The end caps add zero because the field runs along them, not through them.
>
> d) The rod holds only $Q=\lambda\times0.10=2.0\times10^{-10}$ C. The point is $5$ times farther away than the rod is long, so the rod looks like a point charge: $E\approx kQ/r^2=(8.99\times10^{9})(2.0\times10^{-10})/(0.50)^2\approx7.2$ N/C. That is about ten times smaller than part (a). The cylinder shortcut needs a wire that is very long compared with the distance. A short rod falls back to the point-charge result (the "check far away" step of slice-and-integrate).

### Novel Transfer Challenge

> [!question] The Charge at a Cube's Corner  
> A tiny sphere carrying $+2.0$ nC sits exactly at **one corner** of an empty cube. You want the electric flux through the cube's **faces**.
>
> a) What is the net flux through the whole cube? (Hint: imagine eight identical cubes meeting at that corner, forming one bigger cube with the charge at its center.)  
> b) What is the flux through each of the three faces that touch the charge?  
> c) What is the flux through each of the three faces that do *not* touch the charge?  
> d) A student finds the flux through one far face and says: "Flux $=EA$, so $E=\Phi/A$ is the field on that face." What is wrong with that?

> [!check]- Answer & Why  
> a) Build the big cube from eight small ones, so the charge sits at its center. Gauss's law gives total flux $Q/\varepsilon_0=2.0\times10^{-9}/8.85\times10^{-12}\approx226$ N·m²/C. By symmetry the eight cubes share it equally. Each small cube gets $226/8\approx28$ N·m²/C. (Think of the bigger cube's surface in place of the Gaussian surface: only the charge's position inside matters, not the shape.)
>
> b) The field from a point charge runs *away from the charge*. On a face that contains the charge, the field lies *in the plane of the face*, so it skims along the surface and never crosses it. The angle between $\vec E$ and the normal is $90^\circ$, so $\cos\theta=0$ and the flux is **zero**.
>
> c) All of the cube's flux must leave through the other three faces, and symmetry makes them equal: $28.2/3\approx9.4$ N·m²/C each.
>
> d) $\Phi=EA\cos\theta$ with constant $E$ only holds when the field has the same size *and* angle across the whole face. Here the field is stronger near the charge's side of the face and weaker far away, and it tilts across the face. The shortcut $E=Q_{\text{enc}}/(\varepsilon_0\times\text{area})$ only works on a surface where symmetry makes $E$ uniform and perpendicular, such as a sphere around the charge. A cube face is not that surface. Gauss's law was still fine for the *flux*. It just cannot give you the field at a point here.
