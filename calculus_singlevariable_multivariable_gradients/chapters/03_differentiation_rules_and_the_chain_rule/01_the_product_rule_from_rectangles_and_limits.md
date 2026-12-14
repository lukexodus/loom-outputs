## The product rule from rectangles and limits

### Advance Organizer

**Where this sits:** Chapter 3 (differentiation rules), Unit 23. It is the first rule for functions built by *multiplying* two simpler functions. Each thing being multiplied is called a **factor**.

**What you need:**

- **The derivative as a function:** $f'(x)$ is the limit of $\dfrac{f(x+h)-f(x)}{h}$ as $h\to0$; you also have the power rule for positive whole exponents, plus the constant-multiple and sum rules.
- **When derivatives fail:** a function that is differentiable (has a derivative) at a point is continuous there, but a continuous function can still fail to be differentiable, as $\lvert x\rvert$ does at $0$.

**Problem solved:** $\sqrt{x}\,(x^3+5)$ is a product. Your power rule so far covers only positive whole exponents, so expanding it does not finish the job. You already know how to differentiate each factor, and this unit shows how to combine those two results.

**One symbol to learn first:** $\Delta$ (read "delta") means "change in". When the input moves from $x$ to $x+h$:

$$
\Delta f = f(x+h)-f(x),\qquad\text{so}\qquad f(x+h)=f(x)+\Delta f
$$

> [!question] Entry Prediction  
> A rectangle is $10$ cm wide and $5$ cm tall. Right now its width grows at $2$ cm/s and its height grows at $3$ cm/s. How fast is its **area** growing right now?
>
> - **A.** $2\times3=6$ cm²/s
> - **B.** $2\times5+10\times3=40$ cm²/s
> - **C.** $2\times5+10\times3+2\times3=46$ cm²/s
>
> Choose one and write one sentence saying why.

> [!check]- Answer & Why  
> **B, $40$ cm²/s.**
>
> - The extra width adds a strip along the $5$ cm side: $2\times5=10$.
> - The extra height adds a strip along the $10$ cm side: $10\times3=30$.
> - **A** multiplies the two growth rates and ignores how big the rectangle already is. A large rectangle gains more area than a small one from the same growth in its sides.
> - **C** counts a small corner piece. That piece is real over a full second, but it contributes nothing to the rate *at this instant*. The model below shows why.

### Concrete-to-Abstract Model

#### Grounded case: watch the rectangle grow

Let $t$ be time in seconds, with width $f(t)=10+2t$ and height $g(t)=5+3t$. Start at $t=0$ and wait $h$ seconds.

| $h$ (s) | New width × height | Change in area $\Delta A$ (cm²) | Average rate $\Delta A/h$ (cm²/s) |
| --- | --- | --- | --- |
| $1$ | $12\times8$ | $46$ | $46$ |
| $0.1$ | $10.2\times5.3$ | $4.06$ | $40.6$ |
| $0.01$ | $10.02\times5.03$ | $0.4006$ | $40.06$ |
| $0.001$ | $10.002\times5.003$ | $0.040006$ | $40.006$ |

The average rate settles toward $40$. The leftover above $40$ is exactly $6h$, and it comes from the corner.

#### Structural diagram: the three new pieces

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 300" role="img" style="max-width:440px;width:100%;height:auto">  
 <title>Growing rectangle (svg_diagram)</title>  
 <rect x="80" y="100" width="220" height="140" fill="`#9ca3af`" fill-opacity="0.25" stroke="currentColor" />  
 <rect x="300" y="100" width="70" height="140" fill="`#3b82f6`" fill-opacity="0.3" stroke="currentColor" />  
 <rect x="80" y="50" width="220" height="50" fill="`#10b981`" fill-opacity="0.3" stroke="currentColor" />  
 <rect x="300" y="50" width="70" height="50" fill="`#f59e0b`" fill-opacity="0.5" stroke="currentColor" />  
 <g fill="currentColor" font-size="15" text-anchor="middle" font-family="sans-serif">  
 <text x="190" y="175">f · g (old area)</text>  
 <text x="335" y="175">g · Δf</text>  
 <text x="190" y="80">f · Δg</text>  
 <text x="335" y="80">Δf · Δg</text>  
 <text x="190" y="262">f</text>  
 <text x="335" y="262">Δf</text>  
 <text x="58" y="175">g</text>  
 <text x="58" y="80">Δg</text>  
 <text x="220" y="290">Growing rectangle (svg_diagram)</text>  
 </g>  
</svg>

The new area minus the old area is exactly two strips plus one corner:

$$
\Delta(fg)=g\,\Delta f+f\,\Delta g+\Delta f\,\Delta g
$$

Here $f$ and $g$ without an argument mean $f(x)$ and $g(x)$, the *old* sides.

#### Derivation 1: the rectangle, taken to the limit

**Step 1. Divide by $h$**, because a rate is change in output per change in input.

$$
\frac{\Delta(fg)}{h}=g\,\frac{\Delta f}{h}+f\,\frac{\Delta g}{h}+\frac{\Delta f}{h}\,\Delta g
$$

In the corner term, there is only **one** $h$ to divide by. It is used up turning $\Delta f$ into a rate, which leaves $\Delta g$ on its own.

**Step 2. Ask what each part settles toward** as $h\to0$.

- $\dfrac{\Delta f}{h}\to f'(x)$ and $\dfrac{\Delta g}{h}\to g'(x)$, by the definition of the derivative.
- $\Delta g\to 0$, because $g$ is differentiable and therefore continuous.
- $f$ and $g$ (the old sides) do not depend on $h$, so they stay put.

**Step 3. Add the limits** (sum and product limit laws).

$$
(fg)'=g\,f'+f\,g'+f'\cdot 0=f'g+fg'
$$

This is the **product rule**: rate of the first factor times the second, plus the first factor times the rate of the second.

```mermaid
flowchart TD
    A["Change in product"] --> B["Strip: g times Δf"]
    A --> C["Strip: f times Δg"]
    A --> D["Corner: Δf times Δg"]
    B -->|"divide by h, then h to 0"| E["f' g"]
    C -->|"divide by h, then h to 0"| F["f g'"]
    D -->|"divide by h, then h to 0"| G["f' times 0 = 0"]
    E --> H["Product rule: f'g + fg'"]
    F --> H
    G --> H
```

#### Derivation 2: add and subtract the same term

The picture assumed positive sides that grow. This algebraic route needs no picture, so it also covers negative and shrinking factors.

**Step 1. Write the difference quotient** for the product.

$$
\frac{f(x+h)\,g(x+h)-f(x)\,g(x)}{h}
$$

Both factors change at once, which is hard to read. The plan is to change **one at a time**.

**Step 2. Insert a halfway rectangle**, $f(x+h)\,g(x)$: new width, old height. Subtracting it and adding it back changes nothing in total.

$$
\frac{f(x+h)\,g(x+h)\;-\;f(x+h)\,g(x)\;+\;f(x+h)\,g(x)\;-\;f(x)\,g(x)}{h}
$$

**Step 3. Factor each pair** by its common factor.

$$
f(x+h)\cdot\frac{g(x+h)-g(x)}{h}\;+\;g(x)\cdot\frac{f(x+h)-f(x)}{h}
$$

**Step 4. Take the limit** of each part.

| Part | Settles toward | Reason |
| --- | --- | --- |
| $f(x+h)$ | $f(x)$ | $f$ is differentiable, so continuous |
| $\dfrac{g(x+h)-g(x)}{h}$ | $g'(x)$ | definition of derivative |
| $g(x)$ | $g(x)$ | does not involve $h$ |
| $\dfrac{f(x+h)-f(x)}{h}$ | $f'(x)$ | definition of derivative |

$$
(fg)'(x)=f(x)\,g'(x)+g(x)\,f'(x)
$$

**Where did the corner go?** The first part, $f(x+h)\,\Delta g$, is the top strip *including* the corner. Letting $f(x+h)\to f(x)$ is the moment the corner drops out.

#### Invariant, and a link to local linearity

**Invariant:** change one factor while holding the other, then change the other, and add the two effects.

Local linearity says that for small $h$, $f(x+h)\approx f+f'h$, with an error that shrinks faster than $h$. Multiplying the two approximations gives:

$$
(f+f'h)(g+g'h)=fg+(f'g+fg')\,h+f'g'h^2
$$

The number multiplying $h$ is the slope of the best linear approximation, and it is the product rule. The $h^2$ term shrinks faster than $h$, so it does not belong to the slope. (This is a consistency check; the two derivations above are the proofs.)

#### Bridge for Physics 02 and Machine Learning (preview)

*Nothing in the exit check depends on this part.*

**Two inputs at once.** Treat area as $A=fg$, with two separate inputs. For small changes:

$$
\Delta A\approx (g,\;f)\cdot(\Delta f,\;\Delta g)
$$

This is a dot product. The list $(g, f)$ records how sensitive the area is to each input. A later chapter names such a list the **gradient**.

**Dot products of changing vectors.** Suppose $\mathbf u(t)$ and $\mathbf w(t)$ are vectors whose entries change with time, and differentiate a vector entry by entry. Since $\mathbf u\cdot\mathbf w$ is a sum of products, the sum rule and product rule give:

$$
(\mathbf u\cdot\mathbf w)'=\mathbf u'\cdot\mathbf w+\mathbf u\cdot\mathbf w'
$$

- **Physics:** for constant mass $m$ and velocity $\mathbf v$, the energy of motion $\tfrac12 m\,\mathbf v\cdot\mathbf v$ changes at the rate $m\,\mathbf v\cdot\mathbf v'$.
- **Machine learning:** a score $\mathbf w\cdot\mathbf x$ with a fixed input $\mathbf x$ and changing weights $\mathbf w$ changes at the rate $\mathbf w'\cdot\mathbf x$.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: $x^2\cdot x^3$, checked against the power rule

| Step | Action | Why |
| --- | --- | --- |
| 1 | $f=x^2,\; g=x^3$ | Name the two factors so nothing gets mixed up. |
| 2 | $f'=2x,\; g'=3x^2$ | Power rule on each factor separately. |
| 3 | $f'g=2x\cdot x^3=2x^4$ | Effect of the first factor changing, second held. |
| 4 | $fg'=x^2\cdot 3x^2=3x^4$ | Effect of the second factor changing, first held. |
| 5 | $2x^4+3x^4=5x^4$ | Add the two effects. |
| 6 | $x^2\cdot x^3=x^5$, and $(x^5)'=5x^4$ | An independent route gives the same result. ✓ |

**Numeric trace at $x=2$**, where $f=4$, $g=8$, and the rule predicts $f'g+fg'=32+48=80$:

| $h$ | $g\,\Delta f/h$ | $f\,\Delta g/h$ | Corner $\Delta f\,\Delta g/h$ | Total |
| --- | --- | --- | --- | --- |
| $0.1$ | $32.8$ | $50.44$ | $5.1701$ | $88.4101$ |
| $0.01$ | $32.08$ | $48.2404$ | $0.4836$ | $80.8040$ |
| $0.001$ | $32.008$ | $48.0240$ | $0.0480$ | $80.0800$ |

The first two columns settle toward $32$ and $48$. The corner column shrinks toward $0$.

#### Faded step 1

> [!question] Fill the blanks  
> Differentiate $P(x)=(x^2+1)(3x-4)$.
>
> 1. $f=x^2+1$, $g=3x-4$
> 2. $f'=\;$ ____, $g'=\;$ ____
> 3. $P'=\;$ ____ $\cdot\,(3x-4)\;+\;(x^2+1)\,\cdot$ ____
> 4. Simplified: ____
> 5. Check by expanding $P$ first, then differentiating term by term.

> [!check]- Answer & Why
>
> - $f'=2x$ and $g'=3$. The constants $1$ and $-4$ do not change, so they add nothing to the rates.
> - $P'=2x(3x-4)+(x^2+1)\cdot3=9x^2-8x+3$. Each term contains one rate and the *other* original factor.
> - Check: $P=3x^3-4x^2+3x-4$, so $P'=9x^2-8x+3$. ✓

#### Faded step 2

> [!question] Fewer hints  
> Differentiate $Q(x)=x\sqrt{x}$ for $x>0$. Recall that you derived $(\sqrt{x})'=\dfrac{1}{2\sqrt{x}}$ from the limit. Choose the factors, apply the rule, simplify, and say why $x>0$ is required here.

> [!check]- Answer & Why  
> With $f=x$ and $g=\sqrt{x}$:
>
> $$
> Q'=1\cdot\sqrt{x}+x\cdot\frac{1}{2\sqrt{x}}=\sqrt{x}+\frac{\sqrt{x}}{2}=\frac32\sqrt{x}
> $$
>
> The simplification uses $x/\sqrt{x}=\sqrt{x}$. The condition $x>0$ is needed because $\sqrt{x}$ has no two-sided derivative at $0$, so the rule's requirement is not met there.

#### Misconception repair 1: "$(fg)'=f'g'$"

It is tempting because the sum rule really does work piece by piece. Products do not.

- **Counterexample:** $x\cdot x=x^2$ has derivative $2x$. The false rule gives $1\cdot1=1$.
- **Multiply by one:** $f\cdot 1$ is just $f$. The false rule gives $f'\cdot 0=0$, which would say that no function ever changes.
- **Units:** with sides in cm and time in s, $f'g'$ is in cm²/s². An area rate must be in cm²/s. Each correct term, "rate × size", has the right units.

Agreement at one point proves nothing. For $x^2$ and $x^3$, the false $6x^3$ matches the true $5x^4$ at $x=0$ and $x=1.2$, and fails at other inputs.

#### Misconception repair 2: "the corner $\Delta f\,\Delta g$ survives"

The corner is a real area for every $h\neq0$. It is a product of **two** small changes, while the rate divides by **one** $h$:

$$
\frac{\Delta f\,\Delta g}{h}=\underbrace{\frac{\Delta f}{h}}_{\to\,f'}\cdot\underbrace{\Delta g}_{\to\,0}\;\to\;0
$$

It does **not** become $f'g'$. That would require dividing by $h^2$, which is not what a rate does.

#### Boundary conditions

| Situation | What you may conclude |
| --- | --- |
| $f$ and $g$ both differentiable at $x$ | $fg$ is differentiable there and $(fg)'=f'g+fg'$ |
| At least one factor not differentiable at $x$ | The rule says **nothing**. Go back to the difference quotient. |

"Says nothing" does not mean the product fails. Take $x\cdot\lvert x\rvert$ at $0$: the factor $\lvert x\rvert$ has a corner, yet the quotient is $\dfrac{h\lvert h\rvert}{h}=\lvert h\rvert\to0$. The product has derivative $0$ there.

### Exit Check (Production & Transfer)

Work on blank paper without looking above. Open each answer only after writing yours.

> [!question] 1. Derive and explain  
> Derive the product rule by adding and subtracting $f(x+h)\,g(x)$. Then, in two or three sentences, use the rectangle to explain why the corner does not appear in the final formula. Name the property of $g$ that you relied on.

> [!check]- Answer & Why
>
> $$
> \frac{f(x+h)g(x+h)-f(x)g(x)}{h}=f(x+h)\frac{g(x+h)-g(x)}{h}+g(x)\frac{f(x+h)-f(x)}{h}
> $$
>
> As $h\to0$ this becomes $f(x)g'(x)+g(x)f'(x)$.
>
> The corner has area $\Delta f\,\Delta g$. Dividing by $h$ gives $(\Delta f/h)\,\Delta g$, which tends to $f'(x)\cdot0=0$. The step $\Delta g\to0$ is **continuity** of $g$, which follows from differentiability. In the algebra, the matching step is $f(x+h)\to f(x)$, which is continuity of $f$.

> [!question] 2. New setting  
> A stall sells an item for ₱50, and the price is rising by ₱2 per week. It sells $400$ items per week, and that number is falling by $10$ items per week each week. Weekly revenue is price × quantity. How fast is revenue changing right now? Treat both as differentiable, give units, and interpret each term.

> [!check]- Answer & Why
>
> $$
> R'=p'q+pq'=(2)(400)+(50)(-10)=800-500=+300
> $$
>
> The units are pesos of weekly revenue, per week.
>
> - $+800$ comes from charging more on the items currently being sold.
> - $-500$ comes from selling fewer items at the current price.
>
> A falling factor has a negative rate, and the same rule handles it. Computing $p'q'=-20$ would even give the wrong sign.

> [!question] 3. Extend the rule  
> Find a formula for $(fgk)'$ where all three functions are differentiable. Use only the two-factor rule. Then test your formula on $x\cdot x^2\cdot x^3$.

> [!check]- Answer & Why  
> Group two factors into one, $(fg)\cdot k$, and apply the rule twice:
>
> $$
> (fgk)'=(fg)'k+(fg)k'=f'gk+fg'k+fgk'
> $$
>
> Each term changes exactly one factor and holds the others, which is the same invariant.
>
> Test: $1\cdot x^2\cdot x^3+x\cdot 2x\cdot x^3+x\cdot x^2\cdot 3x^2=x^5+2x^5+3x^5=6x^5$. This matches $(x^6)'$. ✓

> [!question] 4. Boundary judgment  
> At $x=0$, decide whether each product is differentiable, and whether the product rule can settle it.
>
> - $M(x)=(x+3)\,\lvert x\rvert$
> - $N(x)=x\cdot x^{1/3}$

> [!check]- Answer & Why  
> The rule settles neither one, because $\lvert x\rvert$ (corner) and $x^{1/3}$ (vertical tangent) are not differentiable at $0$. Use the difference quotient.
>
> - $M$: the quotient is $(h+3)\lvert h\rvert/h$. It tends to $+3$ from the right and $-3$ from the left, so $M$ is **not** differentiable at $0$.
> - $N$: the quotient is $h\cdot h^{1/3}/h=h^{1/3}\to0$, so $N'(0)=0$.
>
> The same kind of failure in a factor can lead to either outcome, so you have to check.

### Retention Anchors

**Core primitives**

- $(fg)'=f'g+fg'$
- Rectangle form: $\Delta(fg)=g\,\Delta f+f\,\Delta g+\Delta f\,\Delta g$
- Algebra move: add and subtract $f(x+h)\,g(x)$ to change one factor at a time.

**Causal edges**

- Two factors change → two first-order strips → two terms in the derivative.
- Differentiable → continuous → $\Delta g\to0$ → the corner's rate vanishes.
- One small change divided by $h$ can give a nonzero rate. A product of two such changes divided by one $h$ goes to $0$.

**Boundary conditions**

- Both factors must be differentiable at the point for the rule to apply.
- If one is not, the product may or may not be differentiable.
- $(fg)'$ is not $f'g'$.

**Next:** the reciprocal and quotient rules.
