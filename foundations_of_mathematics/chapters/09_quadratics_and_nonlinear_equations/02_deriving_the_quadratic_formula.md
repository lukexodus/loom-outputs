## Deriving the Quadratic Formula

### Advance Organizer

**Where this sits.** In Chapter 9 you solved quadratics by factoring, by the square-root property, and by completing the square. Each time you redid the same sequence of moves for a new equation. This unit performs those moves once, with letters in place of numbers, so the result works for every quadratic equation.

**What you already have (one line each):**

- *Completing the square (ch09.it01):* add the square of half the middle coefficient to both sides so the left side becomes a perfect square.
- *Simplifying radicals (ch06.it04):* pull perfect-square factors out of a root, e.g. $\sqrt{8}=2\sqrt{2}$.
- *Rational expressions (ch08.it02):* combine fractions over a common denominator.
- *Substitution (ch05.it05):* replace a variable by an equal expression to get one equation in one unknown.

**New in this unit (three ideas):** the general derivation of the formula, the **discriminant** (the quantity under the root, which tells you how many solutions to expect before you solve), and **line-parabola intersections** (a *parabola* is the U-shaped graph of an equation like $y=x^2$).

**Standing assumption.** Throughout, $a \neq 0$. If $a=0$ the $x^2$ term vanishes and the equation is not quadratic, and the first step below would divide by zero.

> [!question] Entry Prediction  
> Consider $x^2-6x+c=0$, where $c$ is a number you can choose. Before reading on, predict: for which values of $c$ does the equation have two solutions, exactly one, or none? Commit to a rule, even a rough one, such as "$c$ less than ___ gives two."
>
> > [!check]- Answer & Why  
> > Two solutions when $c<9$, one when $c=9$, none when $c>9$. Move the constant and complete the square: $x^2-6x=-c$, then $x^2-6x+9=9-c$, so $(x-3)^2=9-c$. A square is never negative. If $9-c>0$ there are two square roots, giving two solutions. If $9-c=0$ the only root is $0$, so there is one solution. If $9-c<0$ no real number squares to a negative, so there is no solution. The number $9-c$ decides everything, and the discriminant is a version of it.

### Concrete-to-Abstract Model

**Grounded case first.** Take $2x^2+4x-6=0$, so $a=2$, $b=4$, $c=-6$. The table runs this equation beside the general equation $ax^2+bx+c=0$, using identical moves. The last column gives the reason for each line.

| Step | Concrete: $2x^2+4x-6=0$ | General: $ax^2+bx+c=0$ | Reason |
| --- | --- | --- | --- |
| 1 | $x^2+2x-3=0$ | $x^2+\dfrac{b}{a}x+\dfrac{c}{a}=0$ | Divide both sides by $a$ (allowed since $a\neq 0$) so the $x^2$ coefficient is $1$ |
| 2 | $x^2+2x=3$ | $x^2+\dfrac{b}{a}x=-\dfrac{c}{a}$ | Subtract the constant from both sides |
| 3 | $x^2+2x+1=3+1$ | $x^2+\dfrac{b}{a}x+\dfrac{b^2}{4a^2}=-\dfrac{c}{a}+\dfrac{b^2}{4a^2}$ | Add the square of half the middle coefficient to both sides. Half of $\frac{b}{a}$ is $\frac{b}{2a}$, and its square is $\frac{b^2}{4a^2}$ |
| 4 | $(x+1)^2=4$ | $\left(x+\dfrac{b}{2a}\right)^2=\dfrac{b^2-4ac}{4a^2}$ | Left: square of a binomial, read backward. Right: common denominator $4a^2$, since $-\frac{c}{a}=-\frac{4ac}{4a^2}$ |
| 5 | $x+1=\pm 2$ | $x+\dfrac{b}{2a}=\pm\dfrac{\sqrt{b^2-4ac}}{2a}$ | Square-root property (needs the right side $\ge 0$). $\sqrt{4a^2}=2|a|$, and the $\pm$ makes $2|a|$ and $2a$ give the same pair of values |
| 6 | $x=-1\pm 2$ | $x=-\dfrac{b}{2a}\pm\dfrac{\sqrt{b^2-4ac}}{2a}$ | Subtract $\frac{b}{2a}$ from both sides |
| 7 | $x=1$ or $x=-3$ | $x=\dfrac{-b\pm\sqrt{b^2-4ac}}{2a}$ | Both fractions already share the denominator $2a$, so combine over it |

Check the concrete answers by substitution: $2(1)^2+4(1)-6=0$ ✓ and $2(-3)^2+4(-3)-6=18-12-6=0$ ✓. In step 4, the general right side gives $\frac{16-4(2)(-6)}{4(4)}=\frac{64}{16}=4$, matching the concrete $4$.

**Structure of the derivation.** The path is the same every time. Only the sign of the quantity $D=b^2-4ac$ changes what happens at the end.

```mermaid
flowchart TD
  A["ax² + bx + c = 0, with a ≠ 0"] --> B["Divide by a: x² + (b/a)x = −c/a"]
  B --> C["Add (b/2a)² to both sides"]
  C --> D["(x + b/2a)² = D / 4a², where D = b² − 4ac"]
  D --> E{"Sign of D"}
  E -->|"D > 0"| F["Two real solutions: x = (−b ± √D) / 2a"]
  E -->|"D = 0"| G["One real solution: x = −b / 2a"]
  E -->|"D < 0"| H["No real solution: a square cannot be negative"]
```

**Invariant.** The number $D=b^2-4ac$, called the **discriminant** (it "discriminates" between the cases), is the only piece that decides how many real solutions exist. Everything else in the formula is just shifting by $-\frac{b}{2a}$ and scaling by $2a$.

### Worked -> Faded Practice + Misconception Repair

**Worked example.** Solve $3x^2+2x-5=0$.

1. **Name the coefficients, signs included:** $a=3$, $b=2$, $c=-5$. *Why:* the formula is written in terms of $a,b,c$, so every sign must be read off the standard form first.
2. **Compute the discriminant with parentheses:** $D=(2)^2-4(3)(-5)=4+60=64$. *Why:* $-4ac$ has two negatives ($-4$ and $c=-5$), so it becomes $+60$. $D>0$, so we expect two solutions.
3. **Substitute:** $x=\dfrac{-2\pm\sqrt{64}}{2(3)}=\dfrac{-2\pm 8}{6}$. *Why:* $\sqrt{64}=8$ exactly, so no radical remains.
4. **Split the $\pm$ into two cases:** $x=\dfrac{-2+8}{6}=1$ or $x=\dfrac{-2-8}{6}=-\dfrac{5}{3}$. *Why:* the $\pm$ is shorthand for two separate equations joined by "or".
5. **Verify:** $3(1)^2+2(1)-5=0$ ✓. $3\left(\tfrac{25}{9}\right)-\tfrac{10}{3}-5=\tfrac{25}{3}-\tfrac{10}{3}-\tfrac{15}{3}=0$ ✓.

**Misconception 1: "only the square-root part is divided by $2a$."** Someone reads the formula as $-b\pm\dfrac{\sqrt{D}}{2a}$. For the worked equation that gives $-2\pm\frac{8}{6}=-2\pm\frac{4}{3}$, so $x=-\frac{2}{3}$ is a candidate. Test it:

$$
3\left(\tfrac{4}{9}\right)+2\left(-\tfrac{2}{3}\right)-5=\tfrac{4}{3}-\tfrac{4}{3}-5=-5\neq 0.
$$

It fails. The reason is in the derivation: step 6 gives $-\frac{b}{2a}$ and $\frac{\sqrt{D}}{2a}$ as two fractions with the *same* denominator, and step 7 merges them under one bar. The fraction bar covers the whole numerator $-b\pm\sqrt{D}$, so *both* parts are divided by $2a$.

**Faded step.** Solve $x^2-6x+7=0$. Setup is done: $a=1$, $b=-6$, $c=7$, and $D=(-6)^2-4(1)(7)=36-28=8$, so two solutions are expected (matching the entry prediction, since $7<9$).

> [!question] Finish the solution  
> Substitute into the formula, simplify $\sqrt{8}$, and reduce the fraction fully. Then check one of your answers in the original equation.
>
> > [!check]- Answer & Why  
> > $x=\dfrac{6\pm\sqrt{8}}{2}=\dfrac{6\pm 2\sqrt{2}}{2}$, because $\sqrt{8}=\sqrt{4}\sqrt{2}=2\sqrt{2}$. Factor the numerator: $\dfrac{2(3\pm\sqrt{2})}{2}=3\pm\sqrt{2}$. You cancel the common *factor* $2$, never just the $2$ in one term. Check $x=3+\sqrt{2}$: $x^2=9+6\sqrt{2}+2=11+6\sqrt{2}$, then $11+6\sqrt{2}-6(3+\sqrt{2})+7=11-18+7+6\sqrt{2}-6\sqrt{2}=0$ ✓.

**Misconception 2: "a negative discriminant means I made an arithmetic mistake."**

> [!question] Diagnose  
> Solve $x^2+2x+5=0$ by completing the square, then decide: is $D=-16$ an error, or an answer?
>
> > [!check]- Answer & Why  
> > $x^2+2x=-5$, so $x^2+2x+1=-4$, so $(x+1)^2=-4$. No real number squared gives $-4$, since a square is $0$ or positive. So the equation has *no real solution*, and $D=4-20=-16$ is correct. The discriminant is not a defect in your work. It reports that the curve $y=x^2+2x+5$ never reaches the line $y=0$. "No solution" is a valid, checkable result.

**Line-parabola intersections.** To find where the line $y=x+c$ meets the parabola $y=x^2$, use simultaneous solution by substitution (ch05): a point on both must satisfy both equations, so replace $y$:

$$
x^2=x+c\quad\Longrightarrow\quad x^2-x-c=0,
$$

with $a=1$, $b=-1$, $c_{\text{coef}}=-c$, so $D=1+4c$. The discriminant counts the intersection points.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 280" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:11px">  
<title>(svg_diagram) Lines y = x + c against the parabola y = x²: two, one, or no intersection points</title>  
<line x1="40" y1="250" x2="330" y2="250" stroke="currentColor" stroke-width="1" opacity="0.4" />  
<line x1="180" y1="20" x2="180" y2="270" stroke="currentColor" stroke-width="1" opacity="0.4" />  
<path d="M55,62.5 Q180,437.5 305,62.5" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="10" y="40" fill="currentColor">y = x²</text>  
<line x1="55" y1="265" x2="305" y2="115" stroke="currentColor" stroke-width="1.5" />  
<circle cx="130" cy="220" r="3.5" fill="currentColor" />  
<circle cx="280" cy="130" r="3.5" fill="currentColor" />  
<text x="310" y="118" fill="currentColor">D&gt;0</text>  
<line x1="150" y1="275.5" x2="305" y2="182.5" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 3" />  
<circle cx="205" cy="242.5" r="3.5" fill="currentColor" />  
<text x="310" y="185" fill="currentColor">D=0</text>  
<line x1="180" y1="280" x2="305" y2="205" stroke="currentColor" stroke-width="1.5" stroke-dasharray="2 3" />  
<text x="310" y="208" fill="currentColor">D&lt;0</text>  
</svg>

Solid line: $c=2$, $D=9>0$, two points, at $x=-1$ and $x=2$ (substitute: $x^2-x-2=(x-2)(x+1)$). Dashed line: $c=-\tfrac14$, $D=0$, one touching point at $x=-\frac{b}{2a}=\tfrac12$. Dotted line: $c=-1$, $D=-3<0$, no intersection. This is the same count-of-solutions idea as intersecting, parallel, and coincident lines in ch05.it06, now with a curve.

### Exit Check (Production & Transfer)

> [!question] Part 1: Causal explanation  
> In your own words, explain why $D=0$ produces exactly one solution, using the form $\left(x+\frac{b}{2a}\right)^2=\frac{D}{4a^2}$. Then say what the "$\pm$" does in that case.
>
> > [!check]- Answer & Why  
> > If $D=0$ the right side is $\frac{0}{4a^2}=0$, so $\left(x+\frac{b}{2a}\right)^2=0$. The only number whose square is $0$ is $0$ itself, so $x+\frac{b}{2a}=0$ and $x=-\frac{b}{2a}$. The "$\pm$" still appears in the formula, but $\pm 0$ gives the same value twice, so the two cases collapse into one. This is also why the dashed line in the diagram touches the parabola at a single point.

> [!question] Part 2: Novel application  
> The line $y=2x+k$ and the parabola $y=x^2-4x+5$ are drawn together. (a) Use substitution to get one equation in $x$, and compute its discriminant in terms of $k$. (b) How many intersection points are there when $k=-6$? (c) Find the value of $k$ that gives exactly one intersection point, and find that point.
>
> > [!check]- Answer & Why  
> > (a) Set $x^2-4x+5=2x+k$, so $x^2-6x+(5-k)=0$ with $a=1$, $b=-6$. Then $D=36-4(5-k)=16+4k$. (b) For $k=-6$, $D=16-24=-8<0$, so there are no intersection points. A negative $D$ is a valid count of zero. (c) One point needs $D=0$: $16+4k=0$, so $k=-4$. The solution is $x=-\frac{b}{2a}=3$, and $y=2(3)-4=2$. Check in the parabola: $9-12+5=2$ ✓. The point is $(3,2)$.

### Retention Anchors

**Core primitives**

- The equation $ax^2+bx+c=0$ with $a\neq 0$ is rewritten as $\left(x+\frac{b}{2a}\right)^2=\frac{b^2-4ac}{4a^2}$ by completing the square once with letters.
- Quadratic formula: $x=\dfrac{-b\pm\sqrt{b^2-4ac}}{2a}$.
- Discriminant: $D=b^2-4ac$.

**Causal edges**

- Dividing by $a$ makes the leading coefficient $1$, which makes "half the middle coefficient" meaningful in step 3.
- $\left(x+\frac{b}{2a}\right)^2$ can't be negative, so $D<0$ means no real solution. $D=0$ gives one, and $D>0$ gives two.
- Both $-b$ and $\sqrt{D}$ sit over $2a$ because they were two fractions with the same denominator before merging.
- A line meets a parabola where substitution gives a quadratic, and that quadratic's $D$ counts the intersection points.

**Boundary conditions**

- $a\neq 0$ is required; otherwise the derivation's first division is undefined and the equation isn't quadratic.
- The square-root step needs the right side $\ge 0$, so a negative $D$ is a legitimate "no real solution".
- Parentheses around negative $b$ and $c$ when computing $D$: $b^2$ is always nonnegative, while $-4ac$ takes its sign from $a$ and $c$.
