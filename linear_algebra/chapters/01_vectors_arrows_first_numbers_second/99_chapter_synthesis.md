## Chapter 1 Synthesis: Vectors: Arrows First, Numbers Second

This sheet ties the whole chapter together. The units you studied one at a time are really one toolkit, and the practice set below mixes them on purpose so you have to decide which tool a question needs.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Vector = a movement (arrow)<br/>components = tip minus tail"]
    B["Add, scale, subtract<br/>tip-to-tail, c times each component"]
    C["Algebra rules<br/>commute, distribute<br/>proved one position at a time"]
    D["Length<br/>square, add, square root<br/>(Pythagoras)"]
    E["Unit vector<br/>divide by length<br/>direction kept, size = 1"]
    F["Dot product as a shadow<br/>signed shadow length times length of v"]
    G["Component formula<br/>u1 v1 + u2 v2"]
    H["Answers without drawing<br/>perpendicular test, angle,<br/>projection, how much along"]
    I["Sketch check<br/>independent audit of every answer"]

    A -->|"movements can be combined"| B
    B -->|"number rules carry over per position"| C
    A -->|"components give the legs of a right triangle"| D
    D -->|"scaling by 1/length"| E
    B -->|"shadows stretch and add like arrows"| F
    D -->|"length of v scales the shadow"| F
    F -->|"symmetry + linearity + i, j table"| G
    C -->|"justifies the algebra in the grid"| G
    E -->|"direction of v for shadows"| H
    G -->|"run backward"| H
    H -->|"always compare against"| I
    I -.->|"catches wrong order, unnormalized direction"| A
```

**How to read the map:** everything starts with the arrow-and-numbers idea in the top box. Length and the dot product are two different measurements built on top of it. The component formula is what turns the dot product from a picture into a fast calculation. Finally, the sketch loops back to check everything.

### Side-by-Side Discrimination Table

| Confusable pair | Use **A** when… | Use **B** when… | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Vector** vs **point** | A: the question is about a *movement* ("how far and which way did I go?") | B: the question is about a *location* ("where am I?") | Treating a vector as a place. The two share numbers only when the tail is the origin, so a shifted arrow looks like a "different" vector when it is the same one. |
| **$\mathbf{u}-\mathbf{v}$** vs **$\mathbf{v}-\mathbf{u}$** | A: you want the arrow from the tip of $\mathbf{v}$ to the tip of $\mathbf{u}$ | B: you want the arrow from the tip of $\mathbf{u}$ to the tip of $\mathbf{v}$ (the opposite arrow) | Subtracting in the wrong order flips the direction. Check: difference $+$ the subtracted vector must give the other one. |
| **Scaling by $c$** vs **length of $c\mathbf{u}$** | A: you want the new *arrow*, with every component multiplied by $c$ (a negative $c$ reverses it) | B: you want the new *length*, which is $\lvert c\rvert$ times the old length | Letting a negative sign leak into length. Length is never negative. |
| **Length** vs **unit vector** | A: the question asks "how long?" and the answer is one non-negative number | B: the question asks "which way, size 1?" and the answer is an arrow | Stopping at the length when an arrow was asked for, or forgetting that the zero vector cannot be normalized. |
| **Sum of lengths** vs **length of the sum** | A: you want the total distance walked (add the lengths) | B: you want the straight-line distance from start to finish (add the vectors, then take the length) | Assuming they are equal. They match only when the arrows point the same way. Otherwise the sum is the shortcut. |
| **Dot product** vs **projection** | A: you want a single *number* that reports agreement between two directions | B: you want an *arrow* lying along $\mathbf{v}$ that is the shadow of $\mathbf{u}$ | Writing an arrow as the answer to a dot product, or a number as the answer to a projection. |
| **Dot with $\mathbf{v}$** vs **dot with the unit vector of $\mathbf{v}$** | A: you want the shadow length *scaled by* $\lvert\mathbf{v}\rvert$ | B: you want the plain signed shadow length ("how much along") | Dotting with an un-normalized direction gives an answer that is too big by a factor of $\lvert\mathbf{v}\rvert$. |
| **Angle form** vs **component formula** | A: you know the lengths and the angle ($\lvert\mathbf{u}\rvert\lvert\mathbf{v}\rvert\cos\theta$) | B: you know the components ($u_1v_1+u_2v_2$) | Using the short formula on arrows that are not measured along perpendicular unit axes, or trying to compute the angle form without knowing $\theta$. |

### Interleaved Practice Set

Each problem below mixes ideas from different units, so before computing, ask yourself: *which question word am I looking at, and which tool does it call for?* Sketch first, then compute.

> [!question]  
> **Problem 1: The hiker's leg.** A hiker walks from point $A(2,5)$ to point $B(5,1)$.  
> (a) Write the movement as a vector.  
> (b) How long is the movement?  
> (c) Give the unit vector pointing the same way, and check that it really has length 1.

> [!check]- Answer & Why  
> (a) Tip minus tail: $(5-2,\;1-5)=(3,-4)$. Right 3, down 4 (down is negative).
>
> (b) Square, add, root: $\sqrt{3^2+(-4)^2}=\sqrt{9+16}=\sqrt{25}=5$.
>
> (c) Divide by the length: $\left(\tfrac{3}{5},\,-\tfrac{4}{5}\right)$. Check: $\tfrac{9}{25}+\tfrac{16}{25}=\tfrac{25}{25}=1$ ✓.
>
> **Why:** "From here to there" means end minus start, "how long" means length, and "same way, size 1" means divide by the length. The unit vector keeps the signs of the components (right and down) because dividing by a positive number never flips direction.

> [!question]  
> **Problem 2: Subtract, then interpret.** Let $\mathbf{u}=(2,1)$ and $\mathbf{v}=(-1,3)$.  
> (a) Compute $\mathbf{u}-\mathbf{v}$ and verify it by adding $\mathbf{v}$ back.  
> (b) Compute $\mathbf{u}\cdot\mathbf{v}$. What does its sign tell you about the angle between the arrows?  
> (c) Is the length of $\mathbf{u}+\mathbf{v}$ equal to $\lvert\mathbf{u}\rvert+\lvert\mathbf{v}\rvert$? Explain without a long calculation.

> [!check]- Answer & Why  
> (a) $\mathbf{u}-\mathbf{v}=(2-(-1),\;1-3)=(3,-2)$. Check: $(3,-2)+(-1,3)=(2,1)=\mathbf{u}$ ✓. A common slip is $2-(-1)=1$, but it is $3$.
>
> (b) $\mathbf{u}\cdot\mathbf{v}=2(-1)+1(3)=-2+3=1$. It is positive, so the arrows lean together and the angle is acute (less than $90^\circ$).
>
> (c) No. $\mathbf{u}+\mathbf{v}=(1,4)$ has length $\sqrt{17}\approx4.12$, while $\lvert\mathbf{u}\rvert+\lvert\mathbf{v}\rvert=\sqrt5+\sqrt{10}\approx2.24+3.16=5.40$. The arrows do not point the same way, so the sum arrow is the shortcut across the detour and is shorter.
>
> **Why:** subtraction has a built-in check (difference plus the subtracted vector), the sign of a dot product reports the angle type, and lengths only add when the arrows are perfectly aligned.

> [!question]  
> **Problem 3: Two students, two claims.** Student A says: "The arrow from $(1,1)$ to $(4,3)$ and the arrow from $(0,0)$ to $(3,2)$ are different vectors, because they start in different places." Student B says: "I tested $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+c\mathbf{v}$ with $\mathbf{u}=(1,2)$, $\mathbf{v}=(3,4)$, $c=2$ and both sides matched, so the rule is proven." Decide whether each student is right, and explain why.

> [!check]- Answer & Why  
> **Student A is wrong.** First arrow: $(4-1,\;3-1)=(2,2)$... let us compute carefully: $(4-1,\;3-1)=(3,2)$. Second arrow: $(3-0,\;2-0)=(3,2)$. The components match, so it is the **same** vector, just drawn in two places. Equality means equal components and nothing else.
>
> **Student B is wrong about the proof, though the rule itself is true.** One passing example cannot prove a rule for all vectors (a single failing example *would* disprove one). The proof is symbolic: in each position, $c(u_i+v_i)=cu_i+cv_i$ by the ordinary number rule, so the vector statement holds for every $\mathbf{u}$, $\mathbf{v}$, and $c$.
>
> **Why:** a vector is a movement, so its starting place does not matter. A derivation proves, and an example only illustrates.

> [!question]  
> **Problem 4: How much along, and is the leftover sideways?** Let $\mathbf{u}=(7,1)$ and $\mathbf{v}=(3,4)$.  
> (a) How much of $\mathbf{u}$ lies *along* $\mathbf{v}$ (the signed shadow length)?  
> (b) Write the projection of $\mathbf{u}$ onto $\mathbf{v}$ as an arrow, then find the leftover arrow $\mathbf{u}-\text{proj}$.  
> (c) Show that the leftover is perpendicular to $\mathbf{v}$, and find the angle between $\mathbf{u}$ and $\mathbf{v}$.

> [!check]- Answer & Why  
> (a) "How much along" means normalize the direction, then dot. $\lvert\mathbf{v}\rvert=\sqrt{9+16}=5$, so the direction is $\left(\tfrac35,\tfrac45\right)$. Then $\mathbf{u}\cdot\left(\tfrac35,\tfrac45\right)=\tfrac{21}{5}+\tfrac{4}{5}=5$. The shadow has signed length $5$ (positive, so the arrows lean together). Dotting with $\mathbf{v}$ directly would give $25$, which is too big by a factor of $\lvert\mathbf{v}\rvert=5$.
>
> (b) Projection $=5\cdot\left(\tfrac35,\tfrac45\right)=(3,4)$. Leftover $=(7,1)-(3,4)=(4,-3)$.
>
> (c) $(4,-3)\cdot(3,4)=12-12=0$ ✓, so the leftover is perpendicular to $\mathbf{v}$. For the angle: $\cos\theta=\dfrac{\mathbf{u}\cdot\mathbf{v}}{\lvert\mathbf{u}\rvert\lvert\mathbf{v}\rvert}=\dfrac{25}{\sqrt{50}\cdot5}=\dfrac{5}{5\sqrt2}=\dfrac{1}{\sqrt2}$, so $\theta=45^\circ$.
>
> **Why:** original arrow $=$ shadow $+$ leftover, and the leftover is perpendicular to the direction. Also, the shadow length $5$ is less than $\lvert\mathbf{u}\rvert=\sqrt{50}\approx7.07$, as a shadow always must be.

### Novel Transfer Challenge

> [!question]  
> **The scout's walk.** A scout leaves a camp located at the point $(2,1)$ on a map grid (units are kilometers; east and north are positive). She walks two legs: first $\mathbf{a}=(3,4)$, then $\mathbf{b}=(4,-3)$.
>
> (a) Where does she end up (give a point)?  
> (b) How far has she *walked* in total, and how far is she in a straight line from camp? Which is smaller, and why?  
> (c) Are her two legs at a right angle to each other?  
> (d) She wants to walk straight back to camp. Give the return movement as a vector and the unit vector of her return direction (round to two decimals).  
> (e) How much of her total trip points due east, and how does that relate to the idea of a shadow?

> [!check]- Answer & Why  
> (a) First find the total movement by adding vectors tip-to-tail: $\mathbf{a}+\mathbf{b}=(3+4,\;4+(-3))=(7,1)$. Then use "tail plus components gives the tip": $(2,1)+(7,1)=(9,2)$. She ends at the **point** $(9,2)$. Notice that $(7,1)$ is the *movement* and $(9,2)$ is the *location*. They differ because the tail is not the origin.
>
> (b) Walked: $\lvert\mathbf{a}\rvert=\sqrt{9+16}=5$ and $\lvert\mathbf{b}\rvert=\sqrt{16+9}=5$, so $5+5=10$ km. Straight line: $\lvert\mathbf{a}+\mathbf{b}\rvert=\sqrt{49+1}=\sqrt{50}\approx7.07$ km. The straight-line distance is smaller because the legs do not point the same way, so the sum arrow is the shortcut across the detour.
>
> (c) $\mathbf{a}\cdot\mathbf{b}=3(4)+4(-3)=12-12=0$, so yes, the legs are perpendicular. This also matches the shortcut in (b): the three arrows form a right triangle with legs $5$ and $5$ and hypotenuse $\sqrt{25+25}=\sqrt{50}$.
>
> (d) Return movement $=-(\mathbf{a}+\mathbf{b})=(-7,-1)$ (the same length, reversed; the camp minus the finish point, $(2,1)-(9,2)=(-7,-1)$, agrees). Its length is $\sqrt{50}$, so the unit vector is $\dfrac{(-7,-1)}{\sqrt{50}}\approx(-0.99,\,-0.14)$. Check: $0.99^2+0.14^2\approx0.98+0.02=1$ ✓.
>
> (e) "How much along" means dot with the normalized direction. Due east is $(1,0)$, which already has length 1, so $(7,1)\cdot(1,0)=7$. About 7 km of her net movement points east, which is the shadow of her trip on the east-west line (and she also gained 1 km north).
>
> **Why:** this problem uses every unit. Components and tip-minus-tail handle the movements, addition gives the net trip, length and the "sum is a shortcut" boundary compare the distances, the dot product tests the right angle, normalizing gives the direction, and the shadow idea gives the eastward share. A quick sketch confirms each answer.
