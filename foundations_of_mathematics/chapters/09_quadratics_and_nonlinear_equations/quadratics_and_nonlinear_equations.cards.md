---
deck: Learning::foundations_of_mathematics
tags: [weave, ch09]
status: draft
---

Q: [Ch9 / Completing the Square] Why does adding $\left(\tfrac b2\right)^2$ to $x^2+bx$ produce a perfect square?
A: Because $\left(x+\tfrac b2\right)^2 = x^2 + bx + \left(\tfrac b2\right)^2$, and the cross term $2\cdot x\cdot\tfrac b2$ equals $bx$.
Extra: Picture it as an $x\times x$ square plus two strips of width $\tfrac b2$, with a missing corner of area $\left(\tfrac b2\right)^2$.

---

Q: [Ch9 / Completing the Square] You must rewrite $2x^2+12x+5$ as $a(x-h)^2+k$. Why is completing the square the right tool rather than factoring?
A: Factoring only finds zeros. Vertex form needs the expression itself rewritten, and completing the square does that while preserving its value for every $x$.
Extra: Result: $2(x+3)^2-13$. Use factoring when you only need roots and the quadratic factors easily.

---

Q: [Ch9 / Completing the Square] In $x^2+6x=7$ you add $9$ on the left to complete the square. What must you do on the right, and why?
A: Add $9$ there too, giving $(x+3)^2=16$.
Extra: Adding to one side only changes the solution set. Both sides must receive the same change.

---

Q: [Ch9 / Completing the Square] Rewriting $2x^2+12x+5$, you add $9$ inside the parentheses. What must you subtract outside, and why?
A: Subtract $2\cdot 9=18$, giving $2(x+3)^2-13$.
Extra: The $9$ sits inside a factor of $a=2$, so its actual contribution to the expression is $a\cdot 9$.

---

Q: [Ch9 / Completing the Square] For $y=2(x+3)^2-13$, what is $h$, and what is the common misreading?
A: $h=-3$. The common misreading is $h=3$.
Extra: Vertex form is $a(x-h)^2+k$, so $(x+3)^2=(x-(-3))^2$.

---

Q: [Ch9 / Completing the Square] You solve $(x-4)^2=9$ and write $x=7$. What did you forget, and why does it matter?
A: The $\pm$. Taking the square root gives $x-4=\pm3$, so $x=7$ or $x=1$.
Extra: Both $3$ and $-3$ square to $9$, so dropping one loses a genuine solution.

---

Q: [Ch9 / Deriving the Quadratic Formula] Why does the derivation divide $ax^2+bx+c=0$ by $a$ before completing the square?
A: It makes the leading coefficient $1$, so "half the middle coefficient" is $\tfrac{b}{2a}$ and the $\left(\tfrac{\text{middle}}{2}\right)^2$ rule applies.
Extra: This is why $a\neq0$ is required. If $a=0$ the equation is linear and the division is undefined.

---

Q: [Ch9 / Deriving the Quadratic Formula] After $x+\tfrac{b}{2a}=\pm\tfrac{\sqrt{D}}{2a}$, why do both $-b$ and $\sqrt D$ end up over the same $2a$?
A: They are two fractions with the same denominator, $-\tfrac{b}{2a}\pm\tfrac{\sqrt D}{2a}$, so they merge into one.
Extra: The $\pm$ absorbs the sign issue from $\sqrt{4a^2}=2|a|$, so the denominator can be written $2a$ either way.

---

Q: [Ch9 / Deriving the Quadratic Formula] Why does $D<0$ mean there is no real solution?
A: The equation becomes $\left(x+\tfrac{b}{2a}\right)^2=\tfrac{D}{4a^2}$, a real square equal to a negative number, which is impossible.
Extra: $D=0$ gives one solution and $D>0$ gives two. A negative $D$ is a legitimate "no real solution," not an error.

---

Q: [Ch9 / Deriving the Quadratic Formula] For which $k$ does the line $y=2x+k$ touch the parabola $y=x^2$ at exactly one point?
A: $k=-1$.
Extra: Substitute to get $x^2-2x-k=0$, with $D=4+4k$. One intersection means $D=0$.

---

Q: [Ch9 / Deriving the Quadratic Formula] Compute $D$ for $2x^2-3x-5=0$. Which sign slip is the trap?
A: $D=(-3)^2-4(2)(-5)=9+40=49$.
Extra: $b^2$ is never negative, and $-4ac$ takes its sign from $a$ and $c$. Parenthesize negative values.

---

Q: [Ch9 / Radical Equations] Why can squaring both sides create false roots, when $A=B\Rightarrow A^2=B^2$ is valid?
A: The step is one-way. $A^2=B^2$ holds if $A=B$ or $A=-B$, so the squared equation also keeps the solutions of $A=-B$.
Extra: Check candidates in the original equation, not the squared one.

---

Q: [Ch9 / Radical Equations] Solve $\sqrt{x+6}=x$.
A: $x=3$.
Extra: Squaring gives $x^2-x-6=0$, so $x=3$ or $-2$. $x=-2$ fails because $\sqrt4=2\neq-2$, and a principal root forces $x\ge0$.

---

Q: [Ch9 / Radical Equations] Expand $(1+\sqrt{x})^2$ correctly. Why does this matter when squaring an equation?
A: $1+2\sqrt{x}+x$, not $1+x$.
Extra: The cross term keeps a radical alive, so you must isolate that radical and square again.

---

Q: [Ch9 / Hidden Quadratics] Solve $x-\sqrt{x}-2=0$. Which $u$-value gets rejected, and why?
A: $x=4$. With $u=\sqrt x$, we get $u^2-u-2=0$, so $u=2$ or $-1$. Reject $u=-1$.
Extra: A principal square root is never negative. Translate back with $x=u^2$ and check.

---

Q: [Ch9 / Radical Equations] Why does $\sqrt[3]{x+1}=2$ need no extraneous-root check in the way $\sqrt{x+1}=2$ can?
A: Cubing is reversible for real numbers, since $A^3=B^3\iff A=B$. Squaring is not reversible.
Extra: Odd powers have no partner equation like $A=-B$, so every solution of the cubed equation is genuine.

---

Q: [Ch9 / Radical Equations] Besides squaring, which kind of algebra step can introduce false roots in rational equations?
A: Multiplying both sides by an expression that can equal zero.
Extra: Both are one-way steps, so name the step whenever you reject a candidate.

---

Q: [Ch9 / Sign Analysis] Why not solve $\frac{x+1}{x-2}>3$ by multiplying both sides by $x-2$?
A: The sign of $x-2$ is unknown, so you don't know whether the inequality flips.
Extra: Instead subtract $3$, combine into one fraction, and use a sign chart.

---

Q: [Ch9 / Sign Analysis] Solve $\frac{x+1}{x-2}>3$.
A: $(2,\tfrac72)$.
Extra: Combining gives $\frac{-2x+7}{x-2}>0$ with critical points $2$ and $\tfrac72$. The quotient is positive only when numerator and denominator share a sign.

---

Q: [Ch9 / Sign Analysis] Why is "$x^2>4$ means $x>\pm2$" wrong, and what is the correct solution set?
A: Correct solution: $x<-2$ or $x>2$.
Extra: Factor $(x-2)(x+2)>0$ and use a chart. "$>\pm2$" is ambiguous. For example, $x=-3$ satisfies $x^2>4$ but not $x>-2$.

---

Q: [Ch9 / Sign Analysis] Why is testing one number per piece enough to find the sign of a factored expression on that whole piece?
A: Each factor can change sign only at its own zero, so between consecutive critical points the sign of the whole expression is constant.
Extra: This is why every zero of the numerator and denominator must be listed first.

---

Q: [Ch9 / Sign Analysis] Solve $\frac{(x-1)(x+3)}{x-2}\le0$. Which endpoints get brackets?
A: $(-\infty,-3]\cup[1,2)$.
Extra: Numerator zeros $-3$ and $1$ are included because equality is allowed. The denominator zero $2$ is always excluded.

---

Q: [Ch9 / Sign Analysis] Solve $(x-1)^2(x+2)\le0$. Why is $x=1$ part of the answer?
A: $(-\infty,-2]\cup\{1\}$.
Extra: The squared factor is never negative, so the sign comes from $x+2$ alone. But $x=1$ makes the expression exactly $0$, an isolated solution. Signs don't alternate across a repeated factor.
