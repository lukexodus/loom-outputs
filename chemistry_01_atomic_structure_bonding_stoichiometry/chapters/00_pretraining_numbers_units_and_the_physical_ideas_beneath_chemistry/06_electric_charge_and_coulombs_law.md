## Electric Charge and Coulomb's Law

### Advance Organizer

**Where this fits:** This is Chapter 0, the physical ideas beneath chemistry. Later chapters explain why atoms bond, what shapes the results take, and why some substances boil more easily than others. Those explanations lean heavily on one rule: **charged things push and pull on each other, and the strength depends on how much charge there is and how far apart it is.**

**The problem it solves:** Given two charges, you will be able to say which way each is pushed and how the push changes when you alter the charges or the distance.

**Refresher (ch00.it03):** A ratio compares "new ÷ old", so if a quantity is multiplied by a factor, you can find the new value without rebuilding it from scratch.

**Two words first:**

- A **force** is a push or a pull. It is measured in **newtons (N)**, and holding a 100 g object takes about 1 N.
- **Electric charge** is a property of matter that lets objects push or pull on each other without touching.

> [!question] Entry Prediction  
> Two small charged balls push each other apart with a force of **36 units**. You move them so their centres are **twice** as far apart. What is the force now: 72, 36, 18, or 9 units? Write your choice and one reason before reading on.

> [!check]- Answer & Why  
> **9 units.** Doubling the distance does not halve the force. It divides the force by $2 \times 2 = 4$. If you chose 18, you assumed "twice as far, half as strong", which is a very natural guess. The picture of spreading spray below shows where the second factor of 2 comes from.

---

### Intuition to Formalism

#### Concrete: a sticky-tape experiment

This works best in dry or air-conditioned air, because humid air lets charge leak away.

1. Stick two strips of clear tape (about 15 cm, with one end folded as a handle) side by side on a smooth table. Peel both off quickly and bring them near each other.
2. Now stick one strip on the table and a second strip on top of it. Peel the pair off together, then pull the two strips apart and bring them near each other.

> [!question] Predict before you try it  
> In which case do the strips push apart, and in which do they pull together?

> [!check]- Answer & Why  
> **Case 1: they push apart.** Both strips were treated the same way, so they end up with the same kind of charge.  
> **Case 2: they pull together.** The two strips were separated *from each other*, so one took negative charge from the other. One is now negative and the other positive.

#### Representational: two kinds of charge

We call the two kinds **positive (+)** and **negative (−)**. Matter contains tiny negative particles called **electrons** and tiny positive particles called **protons**. Rubbing or peeling usually moves some electrons from one surface to another. The object that gains them becomes negative, and the object that loses them becomes positive.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 220" role="img" aria-label="Force directions between charges (svg_diagram)" style="max-width:520px;width:100%">  
<title>Force directions between charges (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<circle cx="200" cy="40" r="18" /><circle cx="320" cy="40" r="18" />  
<path d="M178 40 H130 M130 40 l10 -6 M130 40 l10 6 M342 40 H390 M390 40 l-10 -6 M390 40 l-10 6" />  
<circle cx="200" cy="100" r="18" /><circle cx="320" cy="100" r="18" />  
<path d="M178 100 H130 M130 100 l10 -6 M130 100 l10 6 M342 100 H390 M390 100 l-10 -6 M390 100 l-10 6" />  
<circle cx="200" cy="160" r="18" /><circle cx="320" cy="160" r="18" />  
<path d="M222 160 H252 M252 160 l-10 -6 M252 160 l-10 6 M298 160 H268 M268 160 l10 -6 M268 160 l10 6" />  
</g>  
<g fill="currentColor" font-size="18" text-anchor="middle">  
<text x="200" y="46">+</text><text x="320" y="46">+</text>  
<text x="200" y="106">−</text><text x="320" y="106">−</text>  
<text x="200" y="166">+</text><text x="320" y="166">−</text>  
</g>  
<g fill="currentColor" font-size="14">  
<text x="10" y="45">repel</text><text x="10" y="105">repel</text><text x="10" y="165">attract</text>  
<text x="10" y="208" font-size="12">Arrows show the force on each charge (svg_diagram)</text>  
</g>  
</svg>

**Abstract rule:** *Like charges repel. Unlike charges attract.* This is an observed fact about nature, and we take it as a starting point.

#### Net charge: signed addition

The **net charge** of an object is the sum of all its charges, keeping the signs. The signs work like ordinary positive and negative numbers because equal amounts of + and −, sitting in the same place, have no noticeable effect on a distant charge.

**Worked example.** An object holds 5 units of positive charge and 8 units of negative charge.

| Step | Working | Why |
| --- | --- | --- |
| Attach signs | $+5$ and $-8$ | The sign records the kind of charge |
| Add | $(+5) + (-8) = -3$ | Matched + and − pairs offset each other |
| Interpret | Net charge is $-3$ units | The object acts, from far away, like 3 units of negative charge |

A **neutral** object has net charge zero. For example, $(+10) + (-10) = 0$. It still contains 20 units of charge.

The natural unit of charge is $e = 1.60 \times 10^{-19}$ C, where C means **coulomb**, the SI unit of charge. A proton carries $+e$ and an electron carries $-e$.

> [!question] Faded example  
> A neutral strip of tape loses 4 electrons to a table. Fill the blanks: $q_{net} = 0 - 4 \times (\_\_\,e) = \_\_\,e$.

> [!check]- Answer & Why  
> $q_{net} = 0 - 4 \times (-1\,e) = +4\,e$. Removing negative charge leaves a surplus of positive charge, so subtracting a negative raises the total.

#### How strong is the force?

Think of a spray-paint nozzle. The same puff of paint travels outward and covers a larger area the farther it goes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 220" role="img" aria-label="Spreading over 1, 4 and 9 tiles (svg_diagram)" style="max-width:400px;width:100%">  
<title>Spreading over 1, 4 and 9 tiles (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<path d="M20 110 L320 65 M20 110 L320 155" stroke-dasharray="4 4" />  
<rect x="105" y="95" width="30" height="30" />  
<rect x="190" y="80" width="60" height="60" /><path d="M220 80 V140 M190 110 H250" />  
<rect x="275" y="65" width="90" height="90" /><path d="M305 65 V155 M335 65 V155 M275 95 H365 M275 125 H365" />  
</g>  
<circle cx="20" cy="110" r="5" fill="currentColor" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="120" y="178">r: 1 tile</text><text x="220" y="178">2r: 4 tiles</text><text x="320" y="178">3r: 9 tiles</text>  
<text x="200" y="210">Schematic of spreading (svg_diagram)</text>  
</g>  
</svg>

At twice the distance, the patch is twice as wide **and** twice as tall, so each tile gets $\frac14$ as much. Electric force weakens in the same pattern. The paint is only a picture of the geometry, since charges do not spray anything. The pattern itself is established by measurement.

| Separation | $r$ | $2r$ | $3r$ | $4r$ |
| --- | --- | --- | --- | --- |
| Force | $F$ | $F/4$ | $F/9$ | $F/16$ |

**Coulomb's law** puts charge and distance together:

$$
F = k\,\frac{|q_1\, q_2|}{r^2}
$$

- $F$ is the size of the force on **each** charge.
- $q_1$ and $q_2$ are the two net charges. The bars $|\ |$ mean "drop the sign". The signs decide direction separately.
- $r$ is the distance between their centres.
- $k = 8.99 \times 10^{9}$ N·m²/C² is a measured constant.

#### Worked example: a number by hand

Charges of $+1.0\ \mu$C and $-1.0\ \mu$C are 0.10 m apart.

1. **Direction:** the signs are unlike, so they attract.
2. **Convert:** $1.0\ \mu\text{C} = 1.0 \times 10^{-6}$ C.
3. **Substitute:**

   $$
   F = \left(8.99 \times 10^{9}\ \tfrac{\text{N·m}^2}{\text{C}^2}\right)\frac{(1.0 \times 10^{-6}\ \text{C})(1.0 \times 10^{-6}\ \text{C})}{(0.10\ \text{m})^2}
   $$
4. **Compute:** the units C² and m² cancel, leaving $F = 0.899$ N, which rounds to **0.90 N**.

#### Scaling without recalculating

Multiply $q_1$ by $a$, $q_2$ by $b$, and the distance by $c$:

$$
F_{new} = k\,\frac{(a\,q_1)(b\,q_2)}{(c\,r)^2} = \frac{a\,b}{c^2}\left(k\,\frac{q_1 q_2}{r^2}\right) = \frac{ab}{c^2}\,F_{old}
$$

Here $q_1$, $q_2$, $a$ and $b$ stand for sizes, with signs dropped.

**Worked example.** A 36-unit repulsion has one charge doubled and the separation tripled. Then $a = 2$, $b = 1$, $c = 3$. The factor is $\frac{2 \times 1}{3^2} = \frac29$, so $F = 36 \times \frac29 = 8$ units. It is still repulsion, because no sign changed.

> [!question] Faded example  
> Two charges attract with 20 units of force. One charge is tripled in size, the other has its sign flipped (same size), and the separation is doubled. Fill in: $a = \_$, $b = \_$, $c = \_$, new force $= \_$, direction $= \_$.

> [!check]- Answer & Why  
> $a = 3$, $b = 1$, $c = 2$. The factor is $\frac{3}{4}$, so the force is **15 units**. The direction changes to **repulsion**: the charges started unlike, and flipping one makes them like. The flip affects direction only, not size.

---

### First-Principles Mechanism & Misconceptions

**Why a product, $q_1 q_2$?** Picture each unit of charge in one object acting on each unit in the other. With 2 units facing 3 units, there are $2 \times 3 = 6$ pairings.

**Why do both feel the same size of force?** Both are described by the same pairings and the same distance. A +10 charge and a +1 charge push each other equally hard.

#### Misconception 1: "The force grows as charges move apart"

- **Predict:** A stretched rubber band pulls harder the more you stretch it. Will two opposite tape strips do the same?
- **Refute:** Bring the strips closer and they bend toward each other more. Move them apart and the bending fades.
- **Repair:** Electric force is not a rubber band. It falls off as $1/r^2$.

#### Misconception 2: "A neutral object has no charge, so it cannot be attracted"

> [!question] Predict  
> You rub a balloon so it becomes negative, then hold it near a tiny neutral scrap of paper. What happens?

> [!check]- Answer & Why  
> **The scrap is pulled to the balloon.** The diagram below gives the cause.

```mermaid
flowchart TD
    A["Negative balloon comes near neutral paper"] --> B["Electrons in the paper shift slightly away from the balloon"]
    B --> C["Near side of paper leans positive"]
    B --> D["Far side of paper leans negative"]
    C --> E["Pull on near positive charge: closer, so stronger"]
    D --> F["Push on far negative charge: farther, so weaker"]
    E --> G["Pull beats push: paper moves to balloon"]
    F --> G
```

**Repair:** Neutral means equal amounts of + and −, and their **arrangement** can be uneven. The net charge stays zero throughout.

A simplified model shows the size of the effect. Put $+1$ unit of paper charge 1.0 cm from the balloon and $-1$ unit 1.2 cm away. Compared with the force at 1.0 cm, the pull is $1.00$ and the push is $1/1.2^2 = 0.69$. The pull wins.

#### Boundary conditions

| Situation | Does the simple law apply? |
| --- | --- |
| Small, still charges in vacuum or air | **Yes**, this is its home ground |
| Evenly charged spheres that do not disturb each other's charge | Yes, with $r$ measured centre to centre |
| Large, close, irregular objects | Not with a single $r$ |
| Charges in water | The direction rule holds, but the force is roughly 80 times weaker |
| Fast-moving charges | Extra effects appear (magnetism) |
| Inside atoms | Only as an approximate guide |

**A preview of the atom case** (you do not need to master it yet). An **atom** is a tiny building block of matter, with a small positive centre called the **nucleus** and electrons around it. Inner electrons partly hide the nucleus from outer ones, which is called **shielding**.

For a nucleus of $+3e$ with two inner electrons, signed addition suggests an outer electron "feels" about $(+3) + (-2) = +1$, in units of $e$. This is called the **effective charge**. The better value is about $+1.3$, because electrons are spread-out clouds and the outer one spends some time inside the inner ones. So there is no single exact $r$ or perfect shielding. Coulomb's law tells you the trend, and later units add the quantum rules.

---

### Contrasting Cases

Start with two positive charges and change one thing at a time.

| Case | Change | Size factor | Direction |
| --- | --- | --- | --- |
| A | Double one charge | $\times 2$ | repel |
| B | Double both charges | $\times 4$ | repel |
| C | Double the distance | $\times \frac14$ | repel |
| D | Double both charges **and** the distance | $\times 1$ | repel |
| E | Flip one sign | $\times 1$ | **attract** |

**Non-example:** Two magnets also attract "opposites" (north and south poles). A magnetic pole is **not** an electric charge, so you cannot label north as $+$ and put it into Coulomb's law.

> [!question] Contrast  
> Why does Case D leave the force unchanged, while doubling just one charge and the distance would not?

> [!check]- Answer & Why  
> In D the factor is $\frac{2 \times 2}{2^2} = 1$. With only one charge doubled it is $\frac{2 \times 1}{2^2} = \frac12$. Distance is squared, so it takes two doublings of charge to offset one doubling of distance.

---

### Exit Check (Unassisted Production)

Close the notes. Write and sketch by hand.

> [!question] 1. Mechanism recall  
> State the direction rule and Coulomb's law. Then explain in 2 or 3 sentences why a neutral scrap can be attracted to a charged rod.

> [!check]- Answer & Why  
> Like charges repel and unlike charges attract. $F = k|q_1q_2|/r^2$. The rod shifts the charge inside the scrap so that the unlike kind is nearer and the like kind is farther. The nearer pull is stronger than the farther push, even though the net charge is zero.

> [!question] 2. Discrimination  
> Give the direction for each pair and rank the forces from largest to smallest. Charges and distances are in relative units.  
> A: $+2, +2$ at $r = 2$  
> B: $+1, -6$ at $r = 3$  
> C: $-3, -1$ at $r = 1$

> [!check]- Answer & Why  
> A repels with relative size $4/4 = 1$. B attracts with $6/9 = 0.67$. C repels with $3/1 = 3$. The ranking is **C > A > B**. B has the largest product of charges but is not the strongest, because its distance is squared.

> [!question] 3. Novel transfer (with sketches)  
> Two identical small metal balls carry $+6$ and $-2$ units. Metal lets charge move freely. You touch them together, so they share the net charge equally, and then return them to their original separation. Sketch the force arrows before and after. By what factor does the force size change?

> [!check]- Answer & Why  
> **Before:** unlike charges, so the arrows point toward each other. The product is $6 \times 2 = 12$.  
> **After:** the net charge is $(+6) + (-2) = +4$, so each ball has $+2$. The arrows now point apart. The product is $2 \times 2 = 4$.  
> The distance is the same, so the force is **$\frac13$ as large** and has changed from attraction to repulsion. Each arrow in a given sketch has the same length, since both balls feel the same size of force.

> [!question] 4. Spiral link: percent and ratio (ch00.it03)  
> (a) The separation between two charges increases by 50%. What percent of the original force remains?  
> (b) The force must drop to $\frac{1}{25}$ of its original value by changing only the distance. By what factor must the distance change?

> [!check]- Answer & Why  
> (a) $c = 1.5$, so the fraction is $1/1.5^2 = 1/2.25 = 0.444$, or about **44%** remaining. It is not 50%, because the distance factor is squared.  
> (b) Solve $1/c^2 = 1/25$. This gives $c = 5$, so the separation must be **5 times** as large.

**Gate:** You are ready to move on if you can get the directions, the ×2 case and the ÷9 case (triple the distance) correct with a sketch and no notes. If not, redo the two faded examples and then question 3.

---

### Retention Anchors

**Primitives**

- There are two kinds of charge, + and −.
- Net charge is the signed sum.
- $F = k|q_1q_2|/r^2$.

**Causal edges**

- Same signs → repel. Opposite signs → attract.
- One charge ×2 → force ×2.
- Distance ×2 → force ÷4. Distance ×3 → force ÷9.
- Nearby charge → uneven arrangement in a neutral object → net attraction.

**Refuted misconceptions**

- ✗ "Farther apart means stronger." ✓ The force falls as $1/r^2$.
- ✗ "Neutral means no charge." ✓ It means equal + and −, which can be unevenly arranged.

**Boundary:** The law is exact for still point charges in vacuum. Inside atoms, treat it as an effective-charge guide.
