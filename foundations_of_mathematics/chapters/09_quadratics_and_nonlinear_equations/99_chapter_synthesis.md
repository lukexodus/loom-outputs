## Chapter 9 Synthesis: Quadratics and Nonlinear Equations

This chapter is one story told four times. A squared quantity hides the unknown. You undo the square, and you must keep track of what the undoing can lose or invent. The sections below connect the units so you can choose the right tool and avoid the usual traps.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Square-root property: (stuff)^2 = number gives stuff = plus or minus root"]
  B["Completing the square: add (b/2)^2 to BOTH sides to build a perfect square"]
  C["Quadratic formula: completing the square done once with letters a, b, c"]
  D["Discriminant D = b^2 - 4ac: counts real solutions"]
  E["Line meets parabola: substitute, get a quadratic, D counts crossing points"]
  F["Radical equations: isolate root, square, solve, CHECK in original"]
  G["Squaring is one-way: A = B becomes A^2 = B^2 and may add false roots"]
  H["Hidden quadratics: let u = chunk, solve for u, translate back"]
  I["Sign analysis: zero on one side, factor, critical points, test each piece"]
  J["Factoring: the fast shortcut when it works"]

  A -->|"only works if a square already exists, so build one"| B
  B -->|"repeat the same steps with letters"| C
  C -->|"the part under the root decides the outcome"| D
  D -->|"D > 0, D = 0, D < 0 means 2, 1, 0 intersections"| E
  F -->|"squaring creates a quadratic to solve"| J
  F -->|"hard to factor"| C
  F --- G
  G -->|"reject candidates that fail the original"| F
  H -->|"u-equation is a quadratic"| J
  H -->|"hard to factor"| C
  H -->|"negative u for a root or even power is rejected"| G
  J -->|"factors give the critical points"| I
  D -->|"D < 0 means no zeros, so no sign change"| I
  G -.->|"same caution: do not multiply by an expression of unknown sign"| I
```

**How to read it:** the left column builds the solving tools (A to D). The middle shows where those tools get used (E, F, H). The right shows the new question, "where is it positive or negative?", which reuses factoring and the discriminant (I).

### Side-by-Side Discrimination Table

**Choosing a method for a quadratic equation**

| Method | Use it when | Core move | Typical failure mode |
| --- | --- | --- | --- |
| Square-root property | The equation is already (something)$^2$ = number | Take $\pm\sqrt{\ }$ of both sides, then solve | Forgetting the $\pm$ and losing a solution |
| Factoring | The quadratic factors easily | Make one side $0$, factor, set each factor to $0$ | Factoring when one side is not $0$ |
| Completing the square | It is hard to factor, or you need the form $a(x-h)^2+k$ | Add $\left(\tfrac b2\right)^2$ to **both** sides (after the $x^2$ coefficient inside is $1$) | Adding to one side only, squaring $b$ without halving, forgetting to multiply the subtracted number by $a$, reading $(x+3)^2$ as $h=3$ |
| Quadratic formula | Always works; best for messy numbers | Substitute $a$, $b$, $c$ into $x=\dfrac{-b\pm\sqrt{b^2-4ac}}{2a}$ | Dropping parentheses around a negative $b$ or $c$, or putting only $\sqrt{D}$ over $2a$ |

**Confusable pairs across units**

| Pair | How they differ | Failure mode |
| --- | --- | --- |
| Solving an **equation** vs. solving an **inequality** | An equation asks "which numbers?", and you can move terms freely. An inequality asks "which stretches of the number line?", and you need zero on one side, then a sign chart. | Treating $x^2>4$ as "$x>\pm2$". The answer is $x<-2$ or $x>2$. |
| **Reversible** steps vs. **one-way** steps | Adding, subtracting, and factoring keep the solution set. Squaring both sides can add solutions: $A^2=B^2$ allows $A=-B$ too. | Reporting every candidate from a radical equation without checking the **original**. |
| "$D<0$, no real solution" vs. "candidate fails the check" | $D<0$ means the quadratic itself has no real solution. A failed check means the quadratic had a solution that doesn't fit the original radical equation. | Calling a rejected candidate "an error in my algebra". It is a false root created by squaring. |
| Solving for $u$ vs. solving for $x$ | $u$ is a stand-in for a chunk such as $x^2$ or $\sqrt{x}$. The $u$-values are only a middle step. | Stopping at the $u$-values, or keeping a negative $u$ when $u=\sqrt{x}$ or $u=x^2$. |
| Multiplying away a denominator vs. combining into one fraction | Multiplying by $x-2$ is risky because its sign is unknown. Combining into one fraction keeps the inequality direction safe. | Multiplying by a variable expression and keeping the inequality direction. |

### Interleaved Practice Set

> [!question]  
> **Problem 1.** Solve $\sqrt{x+6}=x$. Name the step that could produce a false root, and say how you can tell *before* checking that some candidates may fail.

> [!check]- Answer & Why  
> **Answer:** $x=3$ only.
>
> Squaring both sides gives $x+6=x^2$, so $x^2-x-6=0$. This factors as $(x-3)(x+2)=0$, giving candidates $x=3$ and $x=-2$.
>
> Check in the **original**: $x=3$ gives $\sqrt{9}=3$ ✓. $x=-2$ gives $\sqrt{4}=2$, but the right side is $-2$ ✗.
>
> **Why:** squaring is the one-way step, because $A^2=B^2$ also allows $A=-B$. You could have predicted trouble: a principal square root is never negative, so any solution must make the right side $x\ge 0$. That rules out $x=-2$ immediately.

> [!question]  
> **Problem 2.** The line $y=4x+k$ and the parabola $y=x^2$ are drawn on the same graph. For which values of $k$ do they meet in two points, exactly one point, or no points? For the one-point case, find the point.

> [!check]- Answer & Why  
> **Answer:** two points when $k>-4$, one point when $k=-4$, no points when $k<-4$. At $k=-4$ the meeting point is $(2,4)$.
>
> Set the $y$-values equal: $x^2=4x+k$, so $x^2-4x-k=0$. Here $a=1$, $b=-4$, $c=-k$, so $D=(-4)^2-4(1)(-k)=16+4k$.
>
> - $D>0$ when $k>-4$ gives two points.
> - $D=0$ when $k=-4$ gives one point.
> - $D<0$ when $k<-4$ gives none.
>
> For $k=-4$: $x^2-4x+4=0$, which is $(x-2)^2=0$, so $x=2$. Then $y=4(2)-4=4$ ✓ and $2^2=4$ ✓.
>
> **Why:** a line meets a parabola where substitution gives a quadratic, and that quadratic's discriminant counts the intersection points.

> [!question]  
> **Problem 3.** (a) Solve $x^4-3x^2-4=0$. (b) Then solve $x^4-3x^2-4>0$.

> [!check]- Answer & Why  
> **(a)** $x=2$ or $x=-2$.
>
> The chunk $x^2$ appears as both $(x^2)^2$ and $x^2$, so let $u=x^2$. Then $u^2-3u-4=0$, so $(u-4)(u+1)=0$ and $u=4$ or $u=-1$. Translate back: $x^2=4$ gives $x=\pm2$. But $x^2=-1$ has no real solution, so the negative $u$-value is rejected.
>
> **(b)** $x<-2$ or $x>2$.
>
> Factor fully: $(x^2-4)(x^2+1)=(x-2)(x+2)(x^2+1)$. The factor $x^2+1$ is always positive, so it never changes the sign. Only $(x-2)(x+2)$ matters. The critical points are $-2$ and $2$, with zero on one side already. Test $x=-3$: $(-5)(-1)(10)>0$ ✓. Test $x=0$: $(-2)(2)(1)<0$ ✗. Test $x=3$: $(1)(5)(10)>0$ ✓. Both critical points are excluded because the inequality is strict.
>
> **Why:** the hidden-quadratic step and the sign chart both depend on factoring. The sign chart also relies on the fact that a factor changes sign only at its own zero.

> [!question]  
> **Problem 4.** (a) Rewrite $2x^2+12x+5$ in the form $a(x-h)^2+k$. (b) Use your result to solve $2x^2+12x+5=0$. (c) Confirm with the discriminant that two real solutions were expected.

> [!check]- Answer & Why  
> **(a)** $2(x+3)^2-13$, so $a=2$, $h=-3$, $k=-13$.
>
> Factor $2$ from the $x$-terms: $2(x^2+6x)+5$. Half of $6$ is $3$, and $3^2=9$, so write $2(x^2+6x+9-9)+5=2(x+3)^2-18+5$. The $-9$ is multiplied by the $2$ outside, which gives $-18$. The result is $2(x+3)^2-13$.
>
> **(b)** Set $2(x+3)^2-13=0$, so $(x+3)^2=\tfrac{13}{2}$. Using the square-root property, $x=-3\pm\sqrt{\tfrac{13}{2}}$, which equals $-3\pm\tfrac{\sqrt{26}}{2}$.
>
> **(c)** $D=12^2-4(2)(5)=144-40=104>0$, so two real solutions ✓. The formula gives $x=\dfrac{-12\pm\sqrt{104}}{4}=-3\pm\dfrac{\sqrt{26}}{2}$, matching part (b).
>
> **Why:** completing the square with numbers is the same process the formula runs with letters. The common slip in part (a) is writing $-9$ instead of $-18$ outside the parentheses. Reading $(x+3)^2$ gives $h=-3$, not $3$.

### Novel Transfer Challenge

> [!question]  
> A laser pointer sits at the point $(0,-1)$, just outside and below a bowl-shaped reflector. In a side view, the bowl's outer surface follows the curve $y=x^2+3$. The laser beam travels along the line $y=kx-1$, where $k$ is the slope you choose.
>
> (a) Write the equation whose solutions are the $x$-values where the beam meets the bowl, and find its discriminant in terms of $k$.  
> (b) For which slopes $k$ does the beam hit the bowl in two places, just graze it at one place, or miss it completely?  
> (c) For a grazing beam with positive slope, find the point where it touches the bowl.

> [!check]- Answer & Why  
> **(a)** Set the $y$-values equal: $x^2+3=kx-1$, so $x^2-kx+4=0$. Here $a=1$, $b=-k$, $c=4$, so $D=(-k)^2-4(1)(4)=k^2-16$.
>
> **(b)** Each case depends on the sign of $k^2-16=(k-4)(k+4)$, which is a sign-analysis problem in $k$.
>
> - The critical points are $k=-4$ and $k=4$.
> - Test $k=0$: $(−4)(4)=-16<0$.
> - Test $k=5$: $(1)(9)>0$.
> - Test $k=-5$: $(-9)(-1)>0$.
>
> So $D>0$ when $k<-4$ or $k>4$, which means the beam hits the bowl in two places. $D=0$ when $k=\pm4$, which means it grazes at one point. $D<0$ when $-4<k<4$, which means it misses.
>
> A quick sanity check: with $k=5$, $x^2-5x+4=0$ gives $(x-1)(x-4)=0$, so $x=1$ and $x=4$. Two hits ✓. With $k=0$, the beam is the horizontal line $y=-1$, which is below the bowl everywhere ✓.
>
> **(c)** With $k=4$: $x^2-4x+4=0$, so $(x-2)^2=0$ and $x=2$. Then $y=4(2)-1=7$, and the bowl gives $2^2+3=7$ ✓. The touching point is $(2,7)$.
>
> **Why:** this problem uses three units together. The substitution produces a quadratic, as in the line-and-parabola case. The discriminant counts the intersection points. The condition $D<0$ is itself a nonlinear inequality, in $k$ rather than $x$, solved with a sign chart. The grazing case is a perfect square, so the square-root property finishes it. The classic trap is turning $k^2<16$ into "$k<\pm4$". The sign chart gives the correct interval $-4<k<4$.
