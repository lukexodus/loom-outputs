## Ratio, Proportion, Percent, and Isolating One Unknown

### Advance Organizer

**Goal.** By the end you can (1) scale a recipe up or down, (2) compute a percent and run it backward, (3) turn counts of different kinds of things in a snapshot into percents, and (4) rearrange a formula such as $\rho = m/V$ or $d = v \cdot t$ to solve for whichever quantity is missing. You will use these skills constantly in chemistry: masses, amounts, and compositions are always compared by ratio and percent.

**Prerequisite refresher (ch00.it02).** A conversion factor is a fraction equal to 1, such as $\frac{1000\ \text{m}}{1\ \text{km}}$, whose units are arranged so the unwanted unit cancels.

**When this procedure applies.**

- *Ratio and proportion:* two quantities that grow together at a steady rate, starting from zero (double one, the other doubles).
- *Percent:* you want to describe a part as a share of a whole.
- *Isolating an unknown:* a formula has one letter you do not know and every other letter is given.

**Three words, defined now.**

- A **ratio** is a comparison of two quantities by division, always carrying units, such as $\frac{3\ \text{eggs}}{18\ \text{pancakes}}$.
- A **proportion** is a statement that two ratios are equal.
- A **percent** means "per hundred": 20% means 20 out of every 100, or $\frac{20}{100}$.

### Entry Prediction

> [!question] Entry Prediction  
> Try these by intuition before reading on.
>
> 1. A recipe uses 3 eggs to make 18 pancakes. A friend wants 42 pancakes and computes $42 \times \frac{18}{3} = 252$ eggs. Without calculating anything new, does 252 eggs seem believable? What went wrong?
> 2. You dissolve 10 g of salt in 40 g of water. What percent of the salt water (the solution) is salt, by mass?

> [!check]- Answer & Why
>
> 1. 252 eggs is absurd: 3 eggs already make 18 pancakes, so 42 pancakes (a bit more than double) should need a bit more than double the eggs, about 7. The friend multiplied by eggs-per-pancake *upside down*. The ratio used, $\frac{18\ \text{pancakes}}{3\ \text{eggs}}$, answers "pancakes per egg," not "eggs per pancake." Multiplying pancakes by pancakes-per-egg leaves the units as $\frac{\text{pancakes}^2}{\text{eggs}}$, which is not eggs. The unit check exposes the flip.
> 2. Many people say 25% (10 ÷ 40), using the water as the whole. But the question asks for the percent *of the solution*, and the solution weighs $10 + 40 = 50$ g. The correct answer is $\frac{10}{50} = 20\%$. The whole is whatever the question names.

---

### Conceptual Why + Worked Example

#### Part A: Ratio and proportion

**Why scaling works.** If every 3 eggs always go with 18 pancakes, then each egg accounts for the same share of pancakes every time. That steady rate is $\frac{18\ \text{pancakes}}{3\ \text{eggs}} = \frac{6\ \text{pancakes}}{1\ \text{egg}}$. A ratio like this is just a conversion factor (ch00.it02) whose "equal to 1" is a statement about this recipe: 3 eggs "are worth" 18 pancakes.

| Eggs | 3 | 1 | 7 | 12 |
| --- | --- | --- | --- | --- |
| Pancakes | 18 | 6 | 42 | 72 |
| Pancakes ÷ eggs | 6 | 6 | 6 | 6 |

The last row never changes. That constant rate is what "proportional" means.

**Worked Example 1: eggs for 42 pancakes.**

1. *Write the given and the target with units.* Given: 42 pancakes. Target: eggs.
2. *Choose the factor that cancels pancakes.* Pancakes must sit in the denominator: $\frac{3\ \text{eggs}}{18\ \text{pancakes}}$. *Why:* the unit on the factor's bottom must match the unit you are cancelling.
3. *Multiply and cancel.*

$$
42\ \cancel{\text{pancakes}} \times \frac{3\ \text{eggs}}{18\ \cancel{\text{pancakes}}} = \frac{126}{18}\ \text{eggs} = 7\ \text{eggs}
$$

4. *Sanity check.* 42 is a bit more than double 18, and 7 is a bit more than double 3. ✓

**Same answer as a proportion.** Set two ratios equal: $\frac{3}{18} = \frac{x}{42}$. Multiply both sides by 42: $x = \frac{3 \times 42}{18} = 7$. Both methods are the same move.

> **Misconception refuted: "a ratio can be flipped without changing meaning."**  
> Suppose a hypothetical recipe pairs 3 g of substance A with every 1 g of substance B. That is $\frac{3\ \text{g A}}{1\ \text{g B}}$. Flipped, it reads $\frac{1\ \text{g B}}{3\ \text{g A}}$, a *different statement* (1 g of B per 3 g of A). For 12 g of B, the correct amount is $12\ \text{g B} \times \frac{3\ \text{g A}}{1\ \text{g B}} = 36\ \text{g A}$. A flipped factor gives 4 g A, wrong by a factor of 9. Always let the units pick the orientation.

#### Part B: Percent and relative frequency

Percent is a ratio whose bottom is scaled to 100.

```mermaid
flowchart LR
  P["part (with units)"] -->|"÷ whole"| F["fraction, no units"]
  F -->|"× 100"| C["percent"]
  C -->|"÷ 100"| F
  F -->|"× whole"| P
```

Every percent question uses this loop. You enter at a different box depending on what is given. The **whole** is always the quantity the question names ("percent *of the solution*").

**Worked Example 2: percent, then in reverse.**

*Forward:* 10 g salt in a 50 g solution.

1. Part = 10 g (salt). Whole = 50 g (the solution named in the question).
2. Fraction $= \frac{10\ \text{g}}{50\ \text{g}} = 0.20$. *Why no unit:* grams cancel, so it is a pure share.
3. Percent $= 0.20 \times 100 = 20\%$.

*Reverse 1 (find the part):* how much salt is in 300 g of the same 20% solution? $0.20 \times 300\ \text{g} = 60\ \text{g}$.

*Reverse 2 (find the whole):* 60 g of salt is 20% of what solution mass? $\frac{60\ \text{g}}{0.20} = 300\ \text{g}$. *Why divide:* $\text{part} = \text{fraction} \times \text{whole}$, so the whole is the part divided by the fraction (the unknown-isolating move of Part C).

> **Misconception refuted: "any convenient whole can serve as the base."**  
> Using water (40 g) as the base gave 25%, which is a true statement about *salt relative to water* but not an answer to "percent of the solution." Changing the whole changes the number. Find the phrase "percent of ___" and use that quantity.

**Relative frequency** is the same idea applied to counts. A snapshot of 200 beads shows 150 white, 30 grey, and 20 black.

| Type | Count | Part ÷ whole | Percent |
| --- | --- | --- | --- |
| White | 150 | 150/200 | 75% |
| Grey | 30 | 30/200 | 15% |
| Black | 20 | 20/200 | 10% |
| **Total** | **200** |  | **100%** |

The percents must total 100% because the parts together make up the whole. This is a built-in error check. Later in the course, counts of different types of particles in a sample will be described exactly this way.

#### Part C: Isolating one unknown

A formula is a balance scale: whatever you do to one side, you must do to the other. To isolate a letter, undo what is being done to it.

**Density** is how much mass is packed into a volume. Its symbol is $\rho$ (Greek letter "rho"), and $\rho = \frac{m}{V}$ with $m$ = mass and $V$ = volume.

**Worked Example 3.** A metal block has mass 270 g and volume 100 cm³.

1. *Find $\rho$ (already isolated):* $\rho = \frac{270\ \text{g}}{100\ \text{cm}^3} = 2.7\ \text{g/cm}^3$.
2. *Find the mass of 250 cm³ of this metal.* Start with $\rho = \frac{m}{V}$. $m$ is being divided by $V$, so undo it by multiplying both sides by $V$: $\rho V = m$. Then $m = 2.7\ \frac{\text{g}}{\cancel{\text{cm}^3}} \times 250\ \cancel{\text{cm}^3} = 675\ \text{g}$.
3. *Find the volume of 54 g.* From $\rho V = m$, $V$ is being multiplied by $\rho$, so undo it by dividing both sides by $\rho$: $V = \frac{m}{\rho} = \frac{54\ \text{g}}{2.7\ \text{g/cm}^3} = 20\ \text{cm}^3$. Units: $\text{g} \div \frac{\text{g}}{\text{cm}^3} = \text{cm}^3$ ✓.

**Same pattern, different formula:** $d = v \cdot t$ (distance = speed × time). Time: divide both sides by $v$, so $t = \frac{d}{v}$. Speed: divide both sides by $t$, so $v = \frac{d}{t}$. For $v = 15\ \text{m/s}$ and $t = 40\ \text{s}$, $d = 15\ \frac{\text{m}}{\cancel{\text{s}}} \times 40\ \cancel{\text{s}} = 600\ \text{m}$.

Notice that density, like the egg ratio, is a conversion factor: "2.7 g per 1 cm³."

---

### Faded Example

**Faded 1: ratio (the last steps are yours).** A hypothetical recipe always uses 8 g of A with every 2 g of B. How much B goes with 36 g of A?

1. Given: 36 g A. Target: g B.
2. The factor must cancel g A, so g A goes on the bottom: $\frac{2\ \text{g B}}{8\ \text{g A}}$.
3. Set up: $36\ \cancel{\text{g A}} \times \frac{2\ \text{g B}}{8\ \cancel{\text{g A}}}$
4. Multiply and divide: **(you do this)**
5. Sanity check: **(you do this)**

> [!question] Faded 1: finish steps 4 and 5.

> [!check]- Answer & Why  
> Step 4: $\frac{36 \times 2}{8} = \frac{72}{8} = 9\ \text{g B}$. Step 5: 36 g of A is $4.5$ times the 8 g in the recipe, and 9 g of B is $4.5$ times the 2 g in the recipe. Both sides were scaled by the same factor, which is what proportional scaling requires. If you got 144 g B, you used the flipped factor $\frac{8\ \text{g A}}{2\ \text{g B}}$, and the units would not have cancelled.

**Faded 2: percent, whole unknown (you do more).** A solution is 5% sugar by mass and contains 15 g of sugar. What is the mass of the whole solution?

1. Part $=$ ? Whole $=$ ? (identify which is given and which is wanted)
2. Convert 5% to a fraction: **(you do this)**
3. Rearrange $\text{part} = \text{fraction} \times \text{whole}$ for the whole: **(you do this)**
4. Compute and check: **(you do this)**

> [!question] Faded 2: complete steps 1–4.

> [!check]- Answer & Why
>
> 1. Part $=$ 15 g (sugar, given); whole $=$ solution mass (wanted). 2. $5\% = \frac{5}{100} = 0.05$. 3. The whole is multiplied by the fraction, so divide both sides by it: $\text{whole} = \frac{\text{part}}{\text{fraction}}$. 4. $\frac{15\ \text{g}}{0.05} = 300\ \text{g}$. Check: 5% of 300 g is $0.05 \times 300 = 15$ g ✓. A common slip is multiplying ($15 \times 0.05 = 0.75$ g), which gives a "whole" smaller than its own part, an obvious impossibility.

---

### Boundary Conditions & Failure Modes

**1. Proportional scaling needs a relationship that is linear *through zero*.** Both of these break the "double one, double the other" rule:

| Situation | Why it fails | Result |
| --- | --- | --- |
| Taxi fare: flat 50 fee + 10 per km | Zero distance still costs 50 | 5 km costs 100, but 10 km costs 150, not 200 |
| Area of a square (or circle) versus its side/radius | Area grows with the *square* of the length | A square with side 3 cm has area 9 cm²; side 6 cm gives 36 cm², not 18 cm² |

**Test before scaling:** (a) does zero of one quantity go with zero of the other? (b) does the ratio stay the same at two different sizes? If either answer is "no," do not scale by simple proportion.

**2. Percents from different wholes cannot be added or compared directly.** 20% of 300 g and 20% of 50 g are different masses.

**3. A percent over 100% is possible** only when the part is bigger than the named whole. If you computed 140% and the part was supposed to be *inside* the whole, recheck which quantity is the whole.

**4. One formula, one unknown.** Isolation works when every other letter has a value. If two letters are unknown, you cannot get a single number from one formula; look for another piece of information.

**5. Rearranging does not change units.** If the units on your answer do not match the quantity you wanted, the rearrangement or the factor orientation is wrong.

---

### Exit Check (Unassisted Problem & Transfer)

**Unassisted problem.** Do all four parts by hand, with units.

> [!question] Unassisted Problem  
> a. A hypothetical recipe always pairs 7 g of A with 4 g of B. How much B goes with 21 g of A? How much A goes with 20 g of B?  
> b. 18 g of sugar is dissolved in 72 g of water. What percent of the solution is sugar?  
> c. A 250 g solution is 4% salt by mass. How many grams of salt does it hold, and how many grams of water?  
> d. Iron has density $7.8\ \text{g/cm}^3$. What is the mass of $20\ \text{cm}^3$ of iron? What volume does 39 g occupy?

> [!check]- Answer & Why  
> a. $21\ \cancel{\text{g A}} \times \frac{4\ \text{g B}}{7\ \cancel{\text{g A}}} = 12\ \text{g B}$. $20\ \cancel{\text{g B}} \times \frac{7\ \text{g A}}{4\ \cancel{\text{g B}}} = 35\ \text{g A}$. The orientation of the factor flips between the two questions because the unit to cancel flips; the *recipe* does not change.  
> b. Whole = solution = $18 + 72 = 90$ g. $\frac{18}{90} = 0.20$, so 20%. Using 72 g (water only) would give 25%, answering a different question.  
> c. Salt $= 0.04 \times 250\ \text{g} = 10\ \text{g}$. Water $= 250 - 10 = 240\ \text{g}$. The percent applies to the 250 g solution, not to the water.  
> d. $m = \rho V = 7.8\ \frac{\text{g}}{\cancel{\text{cm}^3}} \times 20\ \cancel{\text{cm}^3} = 156\ \text{g}$. $V = \frac{m}{\rho} = \frac{39\ \text{g}}{7.8\ \text{g/cm}^3} = 5\ \text{cm}^3$. Units confirm both: g and cm³.

**Novel transfer.** This one combines skills and includes a trap.

> [!question] Transfer Problem  
> Sound travels at $340\ \text{m/s}$ in air. A shout echoes back from a cliff 2.04 km away. The sound must travel out and back.  
> a. How long until the echo returns?  
> b. A student says, "A tile with side 3 cm has area 9 cm². So a tile with side 12 cm has area $4 \times 9 = 36$ cm² (four times the side, four times the area)." Is simple proportional scaling valid here? Find the correct area.

> [!check]- Answer & Why  
> a. Round-trip distance $= 2 \times 2.04\ \text{km} = 4.08\ \text{km}$. Convert: $4.08\ \cancel{\text{km}} \times \frac{1000\ \text{m}}{1\ \cancel{\text{km}}} = 4080\ \text{m}$ (unit-factor method). Isolate $t$ in $d = v \cdot t$: $t = \frac{d}{v} = \frac{4080\ \text{m}}{340\ \text{m/s}} = 12\ \text{s}$. Using only 2.04 km (forgetting the return trip) gives 6 s, an easy trap.  
> b. No. Area is not linear in side length. Area $= \text{side}^2$, so $12^2 = 144\ \text{cm}^2$. Scaling the side by 4 scales the area by $4^2 = 16$, and $16 \times 9 = 144$ ✓. The student's proportion fails the "ratio stays constant" test: $\frac{9}{3} = 3$ but $\frac{144}{12} = 12$.

---

### Retention Anchors

| Trigger you notice | What to do |
| --- | --- |
| "X per Y" or "X for every Y" | Write it as a fraction with units; orient it so the unit you want to remove cancels |
| "percent of ___" | The ___ is the whole. Fraction $=$ part ÷ whole; percent $=$ fraction × 100 |
| "what is it 20% of?" | Whole $=$ part ÷ fraction |
| Counts in a snapshot | Divide each count by the **total count**; percents must sum to 100% |
| One letter unknown in a formula | Undo what is done to it, doing the same to both sides; check the units of the result |
| Planning to scale up or down | Confirm both quantities start at zero together and the ratio is constant |

**Invariants.**

- A ratio's units are part of its meaning, so a flipped ratio is a different statement.
- The percents of all parts of one whole add to 100%.
- A correct rearrangement leaves units consistent on both sides.

**Common error traps.**

1. Flipping the ratio (check that the unit to cancel is on the bottom).
2. Using the wrong whole (re-read the "percent of ___" phrase).
3. Multiplying when you should divide in reverse-percent problems (the answer should be larger than the part).
4. Scaling a squared relationship (such as area) as if it were linear.
5. Forgetting the return leg or an unstated doubling; re-read what the problem actually says is traveling.

**Spiral forward.** Next unit (ch00.it04) examines how precisely numbers like these are known and how many digits an answer deserves. Throughout this course, ratios of masses, percent compositions, and rearranged formulas will be the main way you turn a chemical formula into a predicted quantity.
