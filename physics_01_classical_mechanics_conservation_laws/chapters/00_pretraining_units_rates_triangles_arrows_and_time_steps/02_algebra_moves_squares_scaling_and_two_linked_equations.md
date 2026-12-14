## Algebra Moves: Squares, Scaling, and Two Linked Equations

### Advance Organizer

**Goal.** By the end, you can do three things on a blank page:

1. Undo a square, and decide which sign makes physical sense.
2. Predict what doubling or tripling an input does to an output.
3. Solve two equations that share two unknowns.

**What you already have (from ch00.it01).** A quantity is a number times a unit, such as $3\ \text{m}$, and both sides of an equation must have the same units (the **dimension check**). You can also rearrange a one-unknown equation by doing the same thing to both sides.

**New words**

| Word | Plain meaning | Example |
| --- | --- | --- |
| **Square** of $x$, written $x^2$ | $x$ times itself | $5^2 = 25$ |
| **Square root**, written $\sqrt{\ }$ | The non-negative number whose square is the number inside | $\sqrt{25} = 5$ |
| **Constant**, often $k$ | A number (with units) that stays fixed within one situation | mass of each metre of one rope |
| **Proportional** | $y = kx$: the output is a fixed multiple of the input | 2 kg per metre of rope |
| **System** | Equations that must all be true at the same time | two clues about two masses |
| **Substitution** | Replacing a symbol with something equal to it | if $b = 2s$, write $2s$ where $b$ was |

**When these moves apply**

| What you see | Move |
| --- | --- |
| The unknown is squared, as in $x^2 = 25$ | Square root, then choose the sign |
| "What happens if the input is doubled?" | Scaling rule |
| Two unknowns and two separate facts | Substitution |

> [!question] Entry Prediction  
> Commit to answers before reading on.
>
> 1. A square metal plate with 10 cm sides has a mass of 200 g. A second plate has the same metal and thickness, with 20 cm sides. What is its mass?
> 2. How many different numbers $x$ satisfy $x^2 = 25$?

> [!check]- Answer & Why
>
> 1. **800 g, not 400 g.** Doubling the side doubles the width *and* the height, so four of the small plates fit inside the large one. Mass follows the amount of metal, which follows area.
> 2. **Two: $5$ and $-5$.** A negative times a negative is positive, so $(-5)^2 = 25$ as well.
>
> If you guessed 400 g or "only 5", those are the two habits this unit repairs.

---

### Conceptual Why + Worked Example

#### Move 1: Undo a square

**Concrete.** You have 9 identical square tiles and lay them out as one big square. Each side is 3 tiles long. Squaring goes from side to tile count ($3 \to 9$). The square root goes back ($9 \to 3$).

**On axes.** Plot $y = x^2$:

| $x$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $y$ | $9$ | $4$ | $1$ | $0$ | $1$ | $4$ | $9$ |

The height $y = 9$ appears **twice**, at $x = -3$ and at $x = 3$. Squaring erases the sign, so algebra alone cannot recover it.

**General rule.** If $x^2 = c$ and $c$ is positive, then $x = +\sqrt{c}$ or $x = -\sqrt{c}$, written $x = \pm\sqrt{c}$. You then use the situation to decide which to keep.

**Worked Example A.** A square floor panel has area $2.25\ \text{m}^2$. How long is one side, $s$?

| Step | Work | Why |
| --- | --- | --- |
| 1. Write the fact | $s^2 = 2.25\ \text{m}^2$ | Area of a square is side × side. |
| 2. Take the root of both sides | $s = \pm 1.5\ \text{m}$ | Both signs square to 2.25. |
| 3. Choose the sign | $s = 1.5\ \text{m}$ | A side length cannot be negative. |
| 4. Check | $(1.5\ \text{m})^2 = 2.25\ \text{m}^2$ | Number and unit both match. |

Notice that the root acts on the unit too: $\sqrt{\text{m}^2} = \text{m}$. If you expect a length and get $\text{m}^2$, you forgot to take the root.

#### A trap: roots do not split over addition

It is tempting to write $\sqrt{a^2 + b^2} = a + b$. Test it with $a = 3$ and $b = 4$:

$$
\sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5, \qquad \text{but} \qquad 3 + 4 = 7
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 260" width="100%" style="max-width:480px" role="img">  
<title>A 7 by 7 square is larger than a 3 by 3 block plus a 4 by 4 block (svg_diagram)</title>  
<rect x="0" y="0" width="360" height="260" fill="`#ffffff`" />  
<text x="30" y="18" font-size="12" fill="`#111111`">Why 7 is too long a side (svg_diagram)</text>  
<rect x="30" y="30" width="196" height="196" fill="`#eeeeee`" stroke="`#111111`" />  
<rect x="30" y="30" width="84" height="84" fill="`#9ecae1`" />  
<rect x="114" y="114" width="112" height="112" fill="`#fdae6b`" />  
<path d="M58 30V226 M86 30V226 M114 30V226 M142 30V226 M170 30V226 M198 30V226 M30 58H226 M30 86H226 M30 114H226 M30 142H226 M30 170H226 M30 198H226" stroke="`#777777`" stroke-width="1" fill="none" />  
<rect x="30" y="30" width="196" height="196" fill="none" stroke="`#111111`" stroke-width="2" />  
<g font-size="13" font-weight="bold" fill="`#111111`" text-anchor="middle">  
<text x="72" y="77">9 tiles</text>  
<text x="170" y="175">16 tiles</text>  
<text x="170" y="77">12 empty</text>  
<text x="72" y="175">12 empty</text>  
<text x="128" y="247">side = 3 + 4 = 7</text>  
</g>  
<g font-size="12" fill="`#111111`">  
<text x="240" y="90">7 × 7 = 49</text>  
<text x="240" y="115">9 + 16 = 25</text>  
<text x="240" y="140">24 short</text>  
</g>  
</svg>

A side of 7 needs 49 tiles, and you only have 25. Those 25 tiles fill a $5 \times 5$ square exactly. So **add first, then take the root**.

#### Move 2: Scaling

**Concrete.** Keep the tile the same size and make the side longer.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 170" width="100%" style="max-width:480px" role="img">  
<title>Squares with side 1, 2 and 3 contain 1, 4 and 9 tiles (svg_diagram)</title>  
<rect x="0" y="0" width="360" height="170" fill="`#ffffff`" />  
<text x="12" y="18" font-size="12" fill="`#111111`">Longer side, many more tiles (svg_diagram)</text>  
<g fill="`#9ecae1`" stroke="`#111111`" stroke-width="1.5">  
<rect x="30" y="90" width="30" height="30" />  
<rect x="110" y="60" width="60" height="60" />  
<rect x="220" y="30" width="90" height="90" />  
<path d="M140 60V120 M110 90H170 M250 30V120 M280 30V120 M220 60H310 M220 90H310" fill="none" />  
</g>  
<g font-size="12" fill="`#111111`" text-anchor="middle">  
<text x="45" y="140">side 1: 1 tile</text>  
<text x="140" y="140">side 2: 4 tiles</text>  
<text x="265" y="140">side 3: 9 tiles</text>  
</g>  
</svg>

**In numbers**, with $k = 3$:

| $x$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- |
| $y = 3x$ | $3$ | $6$ | $9$ | $12$ |
| $y = 3x^2$ | $3$ | $12$ | $27$ | $48$ |

Going from $x = 2$ to $x = 4$, the first row doubles ($6 \to 12$) while the second becomes four times as large ($12 \to 48$).

**Why.** Multiply the input by any factor $f$:

- Proportional: $k(fx) = f \times (kx)$, so the output is multiplied by $f$.
- Square law: $k(fx)^2 = k \cdot fx \cdot fx = f^2 \times (kx^2)$, so the output is multiplied by $f^2$.

The factor appears once for each time $x$ appears in the multiplication. The constant $k$ does not affect the multiplier.

**Worked Example B.** A dense ball is dropped. When air resistance is small enough to ignore, near Earth's surface the height fallen $h$ after time $t$ is

$$
h = kt^2, \qquad k = 4.9\ \text{m/s}^2
$$

This is an experimental result that we use here as given. Find the height fallen in $1\ \text{s}$ and in $2\ \text{s}$, then find the time needed to fall $19.6\ \text{m}$.

| Step | Work | Why |
| --- | --- | --- |
| 1. At 1 s | $h = 4.9 \times 1^2 = 4.9\ \text{m}$ | Direct use of the rule. Units: $\text{m/s}^2 \times \text{s}^2 = \text{m}$. |
| 2. At 2 s | $h = 2^2 \times 4.9 = 19.6\ \text{m}$ | Time doubled, so height is multiplied by 4. |
| 3. Reverse: set up | $19.6\ \text{m} = (4.9\ \text{m/s}^2)\,t^2$ | Now $t$ is the unknown. |
| 4. Isolate the square | $t^2 = 4\ \text{s}^2$ | Divide both sides by $k$. |
| 5. Take the root | $t = \pm 2\ \text{s}$ | Two numbers square to 4. |
| 6. Choose | $t = 2\ \text{s}$ | We asked about time *after* release, and $-2\ \text{s}$ is before it. |

#### Move 3: Substitution

**Concrete.** A big crate and a small crate together have a mass of $17\ \text{kg}$. The big crate's mass is $2\ \text{kg}$ more than twice the small one's.

**Picture.** Let $S$ be the small mass and $B$ the big mass.

| Object | What it is made of |
| --- | --- |
| Small crate | $S$ |
| Big crate | $S + S + 2\ \text{kg}$ |
| Both together | $S + S + S + 2\ \text{kg} = 17\ \text{kg}$ |

So three small crates' worth is $15\ \text{kg}$, giving $S = 5\ \text{kg}$ and $B = 12\ \text{kg}$.

**In symbols**, the facts are $B = 2S + 2$ and $B + S = 17$ (all masses in kg). You did substitution in the picture: you replaced "big crate" with what it equals. This is allowed because **equal things can be swapped without changing the truth of an equation**. The payoff is that one unknown disappears.

```mermaid
flowchart TD
    A["Two equations, two unknowns"] --> B["In one equation, get one unknown by itself"]
    B --> C["Substitute it, in brackets, into the OTHER equation"]
    C --> D["Solve the one-unknown equation"]
    D --> E["Put that value back to find the second unknown"]
    E --> F{"Do both original equations hold?"}
    F -->|Yes| G["State answers with units"]
    F -->|No| H["Find the slip and redo from that step"]
```

**Worked Example C.** Three identical bolts and two identical brackets have a mass of $190\ \text{g}$. One bolt and one bracket have a mass of $80\ \text{g}$. Find each mass.

Let $a$ be the bolt mass and $b$ the bracket mass, both in grams.

| Step | Work | Why |
| --- | --- | --- |
| 1. Translate | $3a + 2b = 190$ and $a + b = 80$ | One equation per fact. |
| 2. Isolate | $a = 80 - b$ | The second equation is the easier one. |
| 3. Substitute | $3(80 - b) + 2b = 190$ | Brackets: all of $a$ is tripled. |
| 4. Expand | $240 - 3b + 2b = 190$ | 3 multiplies both terms. |
| 5. Solve | $240 - b = 190$, so $b = 50$ | Only one unknown remains. |
| 6. Back-substitute | $a = 80 - 50 = 30$ | Recovers the other unknown. |
| 7. Check | $3(30) + 2(50) = 190$ | The first equation holds. |

**Answer:** each bolt is $30\ \text{g}$ and each bracket is $50\ \text{g}$.

---

### Faded Example

Fill every blank on paper before opening a key. Support decreases from A to C.

> [!question] Faded A: all three moves together  
> A rectangular sheet is 4 times as long as it is wide. Its area is $36\ \text{m}^2$. Find its width $w$ and length $L$.
>
> 1. Length fact: $L = 4w$
> 2. Area fact: $L \times w = 36\ \text{m}^2$
> 3. Substitute: $(\_\_\_) \times w = 36\ \text{m}^2$
> 4. Isolate the square: $w^2 = \_\_\_$
> 5. Candidates: $w = \_\_\_$
> 6. Keep $w = \_\_\_$ because $\_\_\_$
> 7. Back-substitute: $L = \_\_\_$

> [!check]- Answer & Why  
> 3. $(4w) \times w$, because $4w$ equals $L$.  
> 4. $4w^2 = 36\ \text{m}^2$, so $w^2 = 9\ \text{m}^2$.  
> 5. $w = \pm 3\ \text{m}$.  
> 6. $w = 3\ \text{m}$, because a width cannot be negative.  
> 7. $L = 4 \times 3 = 12\ \text{m}$.
>
> Check: $12\ \text{m} \times 3\ \text{m} = 36\ \text{m}^2$. Substitution works even when the result contains a square.

> [!question] Faded B: a linear system  
> Two parcels of type A and one of type B have a mass of $23\ \text{kg}$. One A parcel is $1\ \text{kg}$ heavier than one B parcel.
>
> 1. Equations (in kg): $2A + B = 23$ and $\_\_\_$
> 2. Isolate: $A = \_\_\_$
> 3. Substitute and solve for $B$: $\_\_\_$
> 4. Find $A$ and check: $\_\_\_$

> [!check]- Answer & Why
>
> 1. $A - B = 1$. A is the heavier one, so A minus B is positive.
> 2. $A = B + 1$.
> 3. $2(B + 1) + B = 23$, so $3B + 2 = 23$ and $B = 7$. The brackets ensure the extra 1 kg is counted for both A parcels.
> 4. $A = 8$. Check: $2(8) + 7 = 23$. So A is $8\ \text{kg}$ and B is $7\ \text{kg}$.

> [!question] Faded C: scaling without finding $k$  
> A square plate with $0.50\ \text{m}$ sides has a mass of $3.0\ \text{kg}$. Find the mass of a plate of the same material and thickness with $1.5\ \text{m}$ sides. Name the input factor, the output factor, and the answer.

> [!check]- Answer & Why  
> Input factor: $1.5 \div 0.50 = 3$. Output factor: $3^2 = 9$, because width and height are both tripled. Mass: $9 \times 3.0 = 27\ \text{kg}$.
>
> You did not need $k$ because it is the same for both plates.

---

### Boundary Conditions & Failure Modes

#### Choosing the sign

The square root gives **candidates**. The situation picks among them.

| Situation | $x^2 = 16$ gives | Keep |
| --- | --- | --- |
| $x$ is a side length in m | $\pm 4$ | $+4$ only |
| $x$ is a coordinate known to be left of zero on an axis | $\pm 4$ | $-4$ only |
| $x$ is any coordinate where the curve $y = x^2$ has height 16 | $\pm 4$ | both |

"Always discard the negative" is therefore wrong. Also, if you reach $x^2 = -16$, no ordinary (real) number works. Recheck your equations, or conclude that the described situation cannot happen.

#### When the scaling rule breaks

- **A fixed extra amount.** A chain with a hook has total mass $M = 2\ \text{kg} + (3\ \text{kg/m})L$, where $L$ is the chain length. At $L = 1\ \text{m}$, $M = 5\ \text{kg}$. At $L = 2\ \text{m}$, $M = 8\ \text{kg}$, not 10 kg. The hook does not double, so $M$ is not proportional to $L$.
- **A "constant" that changes.** If the larger plate is also thicker, $k$ has changed and the factor $f^2$ alone is not enough.
- **Running a square law backwards.** To double the output of $y = kx^2$, multiply $x$ by $\sqrt{2} \approx 1.41$, not by 2.

#### When substitution stalls

| Symptom | Meaning | Fix |
| --- | --- | --- |
| You get $0 = 0$ after substituting into the *same* equation you rearranged | You reused one fact | Substitute into the other equation |
| You get $0 = 0$ using the other equation | Both equations state the same fact, so many pairs work | Find another independent fact |
| You get something false, such as $0 = 5$ | The facts contradict each other | Check the translation and the data |

For example, $x + y = 4$ and $2x + 2y = 8$ are one fact written twice. The equations $x + y = 4$ and $x + y = 9$ cannot both be true.

---

### Exit Check (Unassisted Problem & Transfer)

Close your notes and start with a blank page.

> [!question] Unassisted 1: two unknowns  
> Three identical red blocks and one blue block have a mass of $22\ \text{kg}$. One red block and two blue blocks have a mass of $19\ \text{kg}$. Find the mass of each colour.

> [!check]- Answer & Why  
> Equations (kg): $3r + b = 22$ and $r + 2b = 19$.
>
> From the first, $b = 22 - 3r$. Substitute into the second: $r + 2(22 - 3r) = 19$, so $44 - 5r = 19$, giving $r = 5$. Then $b = 22 - 15 = 7$.
>
> **Red is 5 kg and blue is 7 kg.** Check the second equation: $5 + 14 = 19$. Isolating $b$ was convenient because it had no number in front of it.

> [!question] Unassisted 2: square law  
> A stone falls $44.1\ \text{m}$ from rest. Use $h = kt^2$ with $k = 4.9\ \text{m/s}^2$ and ignore air resistance.  
> (a) How long does the fall take?  
> (b) Without using $k$ again, how far had it fallen after half that time?

> [!check]- Answer & Why  
> (a) $t^2 = 44.1 \div 4.9 = 9\ \text{s}^2$, so $t = \pm 3\ \text{s}$. Keep $3\ \text{s}$, since the landing happens after release.
>
> (b) The time factor is $\tfrac{1}{2}$, so the height factor is $\left(\tfrac{1}{2}\right)^2 = \tfrac{1}{4}$. The height is $44.1 \div 4 \approx 11.0\ \text{m}$. Half the time covers only a quarter of the height.

> [!question] Transfer 1: a new combination  
> A square hatch and a square solar panel have a combined area of $40\ \text{m}^2$. The panel's side is 3 times the hatch's side.  
> (a) Find both side lengths.  
> (b) A student writes "hatch side + panel side $= \sqrt{40}\ \text{m}$". Explain the error.

> [!check]- Answer & Why  
> (a) Let the hatch side be $s$, so the panel side is $3s$. Then $s^2 + (3s)^2 = 40$. Since $(3s)^2 = 9s^2$, this is $10s^2 = 40$, so $s^2 = 4$. Keep $s = 2\ \text{m}$. The panel side is $6\ \text{m}$. Check: $4 + 36 = 40\ \text{m}^2$.
>
> (b) The student has turned the root of a sum of squares into a sum of sides. Areas add here, but side lengths do not combine into the side of the total area. The student's version gives $4s = \sqrt{40}$ and $s \approx 1.58\ \text{m}$, for a total area of only about $25\ \text{m}^2$.

> [!question] Transfer 2: which sign?  
> On x–y axes, find every point on the curve $y = 2x^2$ that has height $y = 18$.

> [!check]- Answer & Why  
> $2x^2 = 18$, so $x^2 = 9$ and $x = \pm 3$. **Both** points count: $(-3, 18)$ and $(3, 18)$. Nothing in the question excludes negative coordinates, unlike a length.

**Pass standard:** all four correct unaided, with a reason for every sign choice. If you miss one, redo the matching Faded Example and retry tomorrow on a blank page.

---

### Retention Anchors

**Decision triggers**

- Unknown is squared → isolate the square → write $\pm$ → ask what the situation allows.
- "Input multiplied by $f$" → for $kx$ use $f$; for $kx^2$ use $f^2$.
- Two unknowns → find two independent facts → isolate one → substitute into the **other**.

**Invariants**

- Doing the same valid operation to both sides must respect every possible sign.
- In one scaling comparison, $k$ must stay the same.
- A solution must satisfy **both** original equations.
- Units must match, just as in ch00.it01: $\sqrt{\text{m}^2} = \text{m}$.

**Error traps**

| Trap | Quick counter-test |
| --- | --- |
| "Double the input, double the output" | Double a square's side and count 4 copies. |
| $\sqrt{a^2 + b^2} = a + b$ | 3 and 4 give 5, not 7. |
| $x^2 = 25$ means only $x = 5$ | $(-5)^2$ is also 25. |
| Dropping brackets in substitution | $3(80 - b)$ is $240 - 3b$. |
