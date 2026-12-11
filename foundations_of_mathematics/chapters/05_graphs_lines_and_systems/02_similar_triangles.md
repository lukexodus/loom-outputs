## Similar Triangles

### Advance Organizer

**Where this fits.** So far you have used ratio and proportion with plain numbers, and you have solved linear equations by undoing operations from the outside in. This unit gives you a geometric source of proportions: shapes that are exact scaled copies of each other. The problem it solves is finding a length or angle you cannot measure directly from ones you can, such as a tree's height from its shadow. The next unit leans on this idea when we look at lines on graphs.

**Two refreshers (one sentence each).**

- *Ratio and proportion:* a ratio compares two quantities by division, and a proportion says two ratios are equal.
- *Solving linear equations:* to find an unknown, undo the operations around it from the outside in, doing the same thing to both sides.

**Words we need first** (they are not in your toolkit yet):

- **Angle:** the opening between two sides that meet at a corner, measured in **degrees** (°). A full turn is $360^\circ$ and a straight line is half a turn, $180^\circ$.
- **Right angle:** a $90^\circ$ corner, like the corner of a page.
- **Vertex:** a corner point of a shape.
- **Corresponding:** occupying the same position in two shapes. For triangles, corresponding sides sit opposite equal angles.
- **Scale factor:** the single number every length is multiplied by to get the copy. It acts like the percent multipliers you already know.

*Defaults used here:* flat triangles, angles in degrees, lengths with units.

> [!question] Entry Prediction  
> A photo is 6 cm wide and 4 cm tall. An enlarged copy of the same picture, not stretched, is 15 cm wide. Commit to a number: how tall is the copy?

> [!check]- Answer & Why  
> **10 cm.** An enlargement multiplies every length by the same number. The width went from 6 to 15, and $15 \div 6 = 2.5$, so the height is $4 \times 2.5 = 10$ cm. If you answered 13, you added 9 to both (6 + 9 = 15, 4 + 9 = 13). That is the misconception we refute below. A 15 cm by 13 cm picture is taller and skinnier than the original, so it is a stretched copy, not an enlargement.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a shadow measurement)

A 2 m stick stands upright on flat ground and casts a 3 m shadow. At the same moment, a tree casts a 12 m shadow. How tall is the tree? Nobody has to climb it.

Why this might work: the sun's rays reach the stick and the tree at the same tilt, because it is the same moment and the same place. Both objects stand straight up, so each makes a right angle with the ground. Each object, its shadow, and the ray from the shadow's tip to the object's top form a triangle. If these two triangles are the same shape at different sizes, one is a scaled copy of the other.

#### Stage 2: Representational (picture and table)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 200" width="100%" role="img" aria-label="(svg_diagram) Stick triangle and tree triangle drawn to the same scale with equal sun angles">  
 <title>(svg_diagram) Stick triangle and tree triangle with the same sun angle</title>  
 <g fill="none" stroke="currentColor" stroke-width="1.5">  
 <polygon points="20,170 65,170 20,140" />  
 <polygon points="170,170 350,170 170,50" />  
 <path d="M20,160 H30 V170" />  
 <path d="M170,155 H185 V170" />  
 <path d="M51,170 A14,14 0 0 1 53.4,162.2" />  
 <path d="M324,170 A26,26 0 0 1 328.4,155.6" />  
 </g>  
 <g fill="currentColor" font-size="11" font-family="sans-serif">  
 <text x="14" y="158" text-anchor="end">2 m</text>  
 <text x="42" y="186" text-anchor="middle">3 m</text>  
 <text x="20" y="128">stick triangle</text>  
 <text x="162" y="115" text-anchor="end">h = ?</text>  
 <text x="260" y="186" text-anchor="middle">12 m</text>  
 <text x="176" y="40">tree triangle</text>  
 <text x="250" y="40">arc = same sun angle</text>  
 <text x="250" y="56">small square = right angle</text>  
 </g>  
</svg>

|  | Height (upright side) | Shadow (ground side) |
| --- | --- | --- |
| Stick | 2 m | 3 m |
| Tree | $h$ m | 12 m |

**Why the third angles match: the angle sum.** The three angles of any triangle add to $180^\circ$. You can check this with paper: tear off the three corners of a paper triangle and place them with their points together, side by side. Their outer edges form a straight line, which is a half turn, $180^\circ$.

Both of our triangles have a $90^\circ$ right angle and the same sun angle. Whatever is left to reach $180^\circ$ must be the same in both, so the third angles are equal too. All three angles match, so the triangles have the same shape.

#### Stage 3: Abstract (the invariant rule)

Name the sides of one triangle $a, b, c$ and the corresponding sides of the other $d, e, f$, with $d$ matching $a$, $e$ matching $b$, and $f$ matching $c$. Two triangles are **similar** (same shape, any size) exactly when this holds:

$$
\frac{d}{a} = \frac{e}{b} = \frac{f}{c} = k
$$

The number $k$ is the scale factor. Equal corresponding angles and equal ratios of corresponding sides are two descriptions of one fact. Rearranging the same equalities also gives $\frac{d}{e} = \frac{a}{b}$: the ratio of two sides inside one triangle is unchanged by scaling.

**Finish the tree.** Pair height with height and shadow with shadow:

$$
\frac{h}{2} = \frac{12}{3}
$$

Undo the division by 2 by multiplying both sides by 2: $h = 2 \cdot \frac{12}{3} = 2 \cdot 4 = 8$. The tree is **8 m** tall. Verify by substitution: $\frac{8}{2} = 4$ and $\frac{12}{3} = 4$, so both sides agree.

---

### Worked Example A (every step explained)

*Triangle ABC has sides 4, 6, 8. Triangle DEF is similar to it, and its shortest side is 10. Find the other two sides.*

1. **Pair the sides by position.** The shortest side of DEF matches the shortest side of ABC (10 ↔ 4), the middle matches the middle, and the longest matches the longest. *Why:* corresponding sides sit opposite equal angles, and the shortest side is always opposite the smallest angle.
2. **Find the scale factor.** $k = \frac{10}{4} = 2.5$. *Why:* every side of DEF is $k$ times its partner, so one known pair gives $k$.
3. **Apply $k$ to the others.** $6 \times 2.5 = 15$ and $8 \times 2.5 = 20$. *Why:* the same multiplier applies to every side.
4. **Check.** $\frac{15}{6} = 2.5$ and $\frac{20}{8} = 2.5$. The three ratios agree, so the answer is consistent.

> [!question] Faded Example 1 (you complete steps 2 to 4)  
> Triangle ABC has sides 5, 7, 9. Triangle DEF is similar to it, and its longest side is 27. Step 1 is done: longest ↔ longest, so 27 ↔ 9. Find $k$, then the other two sides, then check.

> [!check]- Answer & Why  
> $k = \frac{27}{9} = 3$. The other sides are $5 \times 3 = 15$ and $7 \times 3 = 21$. Check: $\frac{15}{5} = 3$ and $\frac{21}{7} = 3$. Using the longest pair for $k$ works just as well as using the shortest, because every pair gives the same ratio.

### Worked Example B (angles only)

*Triangle 1 has angles $40^\circ$ and $75^\circ$. Triangle 2 has angles $75^\circ$ and $65^\circ$. Are they similar?*

1. Find the third angle of Triangle 1: $180 - 40 - 75 = 65$, so its angles are $40^\circ, 75^\circ, 65^\circ$. *Why:* the angle sum is $180^\circ$.
2. Find the third angle of Triangle 2: $180 - 75 - 65 = 40$, so its angles are $75^\circ, 65^\circ, 40^\circ$. *Why:* the same rule.
3. Compare the lists. Both contain $40^\circ, 65^\circ, 75^\circ$. The order in which angles were listed does not matter, so the triangles are **similar**.

> [!question] Faded Example 2 (you complete steps 2 and 3)  
> Triangle 1 has angles $50^\circ$ and $60^\circ$. Triangle 2 has angles $50^\circ$ and $80^\circ$. Step 1 is done: Triangle 1's third angle is $180 - 50 - 60 = 70^\circ$. Are they similar?

> [!check]- Answer & Why  
> Triangle 2's third angle is $180 - 50 - 80 = 50^\circ$, so its angles are $50^\circ, 80^\circ, 50^\circ$. Triangle 1 has $50^\circ, 60^\circ, 70^\circ$. The lists differ, so the triangles are **not similar**. Sharing one angle ($50^\circ$) is not enough. Two *matching* angles are needed, and then the angle sum forces the third.

---

### First-Principles Mechanism & Misconceptions

```mermaid
graph TD
  A["Angle sum: three angles always total 180°"] --> B["Two angles match, so the third matches"]
  B --> C["All three angles match: same shape (similar)"]
  C --> D["Shape is locked: only the size can differ"]
  D --> E["One scale factor k multiplies every side"]
  E --> F["All corresponding side ratios equal k"]
```

**Why the shape is locked.** Draw a base of a chosen length, then draw one angle at each end of it. The two slanted sides meet at exactly one point, so exactly one triangle exists. If the angles are fixed, the only freedom left is the base length. Making the base longer stretches the whole triangle evenly, the way a photocopier enlarges. This is the intuition behind "matching angles mean similar." A full proof comes in a geometry course, so treat this as why the fact is believable, not a complete proof.

**Why scaling preserves ratios.** If every length is multiplied by $k$, then corresponding sides satisfy $\frac{ka}{a} = k$ every time. Inside one triangle, $\frac{ka}{kb} = \frac{k}{k}\cdot\frac{a}{b} = 1 \cdot \frac{a}{b}$, because $\frac{k}{k}$ is an equivalent-fractions multiplication by 1.

**Boundary conditions.**

- The pairing must match position (shortest with shortest). Pairing 3 with 10 in the 3-4-5 and 6-8-10 triangles gives mismatched ratios and a false "not similar" verdict.
- $k$ need not be a whole number, and it can be below 1 (a shrink). $k = 1$ is a same-size copy.
- Turning or flipping a triangle does not change similarity.
- "Matching angles is enough" is a triangle fact. A $2 \times 4$ rectangle and a $3 \times 5$ rectangle both have four right angles, yet they are not similar.

#### Misconception: "Add the same length to each side to get a similar shape"

> [!question] Predict  
> Take the 3-4-5 triangle and add 2 to every side, giving 5-6-7. Do you predict it is a scaled copy? Test it with the ratios of corresponding sides.

> [!check]- Answer & Why (Refute and Repair)  
> **Refute:** $\frac{5}{3} \approx 1.67$, $\frac{6}{4} = 1.5$, and $\frac{7}{5} = 1.4$. The ratios differ, so there is no single $k$. The triangle is not similar.
>
> **Why it fails:** adding 2 changes the short side by $\frac{2}{3} \approx 67\%$ but the long side by only $\frac{2}{5} = 40\%$. Short sides grow proportionally faster, so the shape distorts.
>
> **Repair:** scaling means *multiplying* every side by the same $k$. For example, $3, 4, 5 \times 2 = 6, 8, 10$. Addition shifts lengths by equal amounts, while similarity needs equal *proportional* growth.

---

### Contrasting Cases

| Case | Data | Test | Verdict |
| --- | --- | --- | --- |
| A | 3, 4, 5 and 6, 8, 10 | Ratios 2, 2, 2 | Similar ($k=2$) |
| B | 2, 3, 4 and 3, 4.5, 6 | Ratios 1.5, 1.5, 1.5 | Similar ($k=1.5$, not whole) |
| C | 12, 16, 20 and 3, 4, 5 | Ratios 0.25, 0.25, 0.25 | Similar (shrink, 25%) |
| D | Angles $40^\circ, 75^\circ$ and $75^\circ, 65^\circ$ | Third angles $65^\circ$ and $40^\circ$, same set | Similar |
| **Non-example E** | 3, 4, 5 and 5, 6, 7 | Ratios 1.67, 1.5, 1.4 | **Not similar** (added 2) |
| **Non-example F** | Angles $50^\circ, 60^\circ$ and $50^\circ, 80^\circ$ | Third angles $70^\circ$ and $50^\circ$ | **Not similar** |

**What varies among the similar cases:** the size, the scale factor (whole, decimal, or shrinking), and whether lengths or angles are given. **What stays constant:** one single $k$ across all corresponding sides, equivalently the same set of three angles. **What the non-examples share:** a rule that looks plausible (add the same amount, match one angle) but does not give one common multiplier.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> (a) If two angles of one triangle equal two angles of another, why must the third angles be equal? (b) Why do all three corresponding side ratios equal the same number?

> [!check]- Answer & Why  
> (a) Each triangle's angles total $180^\circ$. With two angles equal, the leftover amount, $180$ minus those two, is the same for both. (b) A similar triangle is a copy with every length multiplied by one scale factor $k$, so each corresponding pair satisfies $\frac{ka}{a} = k$.

> [!question] 2. Discrimination  
> Which pair is similar? Show the test.  
> Pair 1: sides 6, 9, 12 and 8, 12, 16.  
> Pair 2: sides 3, 5, 7 and 6, 8, 10.

> [!check]- Answer & Why  
> Pair 1 is similar: $\frac{8}{6} = \frac{12}{9} = \frac{16}{12} = \frac{4}{3}$, one shared $k$. Pair 2 is not: $\frac{6}{3} = 2$, $\frac{8}{5} = 1.6$, and $\frac{10}{7} \approx 1.43$. Pair 2's second triangle is the first with 3 added to every side, which is the addition misconception.

> [!question] 3. Novice transfer  
> A person 1.5 m tall casts a 2 m shadow. At the same moment, a building on flat ground casts a 30 m shadow. How tall is the building? Name the unknown with units, set up the proportion, and verify.

> [!check]- Answer & Why  
> Let $h$ be the building's height in meters. Both objects stand upright and the sun angle is the same, so the triangles are similar: $\frac{h}{1.5} = \frac{30}{2}$. Then $\frac{30}{2} = 15$, so $h = 1.5 \times 15 = 22.5$ m. Verify: $\frac{22.5}{1.5} = 15$ and $\frac{30}{2} = 15$. This is also reasonable: the shadow is 15 times as long, so the building is 15 times as tall.

> [!question] 4. Spiral link (percent as a multiplier)  
> A triangle has sides 20, 30, 40. A copy is shrunk to 40% of the original. What are its sides? Then explain why "subtract 12 from each side" gives 8, 18, 28 but does *not* give a similar triangle.

> [!check]- Answer & Why  
> 40% means a multiplier of $0.4$, which is the scale factor: $20 \times 0.4 = 8$, $30 \times 0.4 = 12$, $40 \times 0.4 = 16$, giving 8, 12, 16. For 8, 18, 28 the ratios to the original sides are $\frac{8}{20} = 0.4$, $\frac{18}{30} = 0.6$, and $\frac{28}{40} = 0.7$. They differ, so there is no common multiplier. Subtracting a fixed amount is not scaling.

---

### Retention Anchors

- **Primitives:** the angle sum of a triangle is $180^\circ$. Triangles are *similar* when all corresponding angles are equal. The scale factor $k$ is the one multiplier that turns each side into its corresponding side.
- **Causal edges:** angle sum → two matching angles force the third → same shape → one scale factor $k$ → equal corresponding side ratios. Equal ratios also mean $\frac{d}{e} = \frac{a}{b}$, so the ratio inside one triangle is unchanged.
- **Method:** pair sides by position, find $k$ from one known pair, apply it to the rest, then check that all ratios agree.
- **Refuted misconception:** adding the same length to each side does *not* make a similar shape. Scaling multiplies, and addition changes short sides proportionally more than long ones.
