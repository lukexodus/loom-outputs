## The squeeze theorem and the limit sin(θ)/θ → 1

### Advance Organizer

**Where we are.** In this chapter we have been deriving differentiation rules directly from the limit definition. Soon we want the derivative of sine. Its difference quotient (the "rise over run" of a secant line, $\frac{f(a+h)-f(a)}{h}$) will contain two expressions: $\frac{\sin h}{h}$ and $\frac{\cos h - 1}{h}$. Both look like $0/0$ as $h \to 0$.

**Why our old tools fail.** Factor-and-cancel needs an algebraic factor to cancel, and sine has no such factor. We need a new kind of argument: trap the unknown quantity between two known ones.

**Prerequisites (one-sentence refreshers).**

- *Radians (ch00.it09):* an angle $\theta$ in radians is the arc length from $(1,0)$ to the point $(\cos\theta, \sin\theta)$ on the unit circle, and a sector of that angle has area $\theta/2$.
- *Limit laws and one-sided limits (ch01.it04):* limits of sums, products, and quotients combine as expected (quotients need a nonzero denominator limit), and a two-sided limit exists only if the left and right limits agree.

**Problem solved in this unit.** Compute $\lim_{\theta\to 0}\frac{\sin\theta}{\theta}$ and $\lim_{\theta\to 0}\frac{\cos\theta-1}{\theta}$ by hand.

> [!question] Entry Prediction  
> Make a calculator table with your calculator in **radian mode**. For $\theta = 1,\ 0.5,\ 0.1,\ 0.01$, compute $\frac{\sin\theta}{\theta}$. Before reading on, commit to one: as $\theta \to 0$, does $\frac{\sin\theta}{\theta}$ settle toward **0**, toward **1**, or toward **no value at all**? Write down your reason in one sentence.

> [!check]- Answer & Why  
> It settles toward **1**. The numerator $\sin\theta$ does go to 0, but so does the denominator $\theta$, and a ratio of two vanishing quantities depends on *how fast* each vanishes. Here they vanish at nearly the same pace.
>
| $\theta$ (radians) | $\sin\theta$ | $\sin\theta/\theta$ |
| --- | --- | --- |
| 1 | 0.841471 | 0.841471 |
| 0.5 | 0.479426 | 0.958851 |
| 0.1 | 0.0998334 | 0.998334 |
| 0.01 | 0.00999983 | 0.999983 |
>
> A table is evidence, not proof, because it checks only four inputs. The rest of this unit is the proof.

---

### Concrete-to-Abstract Model

**Step 1: the squeeze idea, concretely.** Picture a hallway whose two walls converge to a single doorway at position $a$. A person walking in the hallway has left and right walls on either side, so as the hallway narrows to the doorway, the person must arrive at the doorway too. The person's path is the unknown function $f$, and the walls are the known functions $g$ (lower) and $h$ (upper).

**Squeeze theorem.** Suppose $g(x) \le f(x) \le h(x)$ for all $x$ near $a$ (except possibly at $a$ itself), and $\lim_{x\to a} g(x) = \lim_{x\to a} h(x) = L$. Then $\lim_{x\to a} f(x) = L$.

*Why it is true (challenge-response game).* Whoever challenges you names a tolerance $\varepsilon$. The lower wall has a closeness $\delta_1$ that keeps $g$ within $\varepsilon$ of $L$, and the upper wall has $\delta_2$ doing the same for $h$. Take $\delta = \min(\delta_1, \delta_2)$. For every $x$ within $\delta$ of $a$ (but $x \ne a$):

$$
L - \varepsilon < g(x) \le f(x) \le h(x) < L + \varepsilon,
$$

so $f(x)$ is within $\varepsilon$ of $L$. You win every challenge.

**Step 2: a concrete case for the sine problem.** Take $\theta = 0.5$ radians. A calculator gives $\sin 0.5 \approx 0.4794$ and $\tan 0.5 \approx 0.5463$, where $\tan\theta$ means $\frac{\sin\theta}{\cos\theta}$. So

$$
0.4794 < 0.5 < 0.5463, \quad\text{i.e.}\quad \sin\theta < \theta < \tan\theta.
$$

Is that a coincidence? The picture below says no.

**Step 3: the structural diagram.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 240" role="img" aria-label="Triangle-sector-triangle picture on the unit circle (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Triangle OAP inside sector OAP inside triangle OAQ on the unit circle (svg_diagram)</title>  
<path d="M 50 200 L 210 200 A 160 160 0 0 0 50 40" fill="none" stroke="currentColor" stroke-opacity="0.3" stroke-dasharray="4 4" />  
<path d="M 50 200 L 210 200 L 210 65.8 Z" fill="currentColor" fill-opacity="0.12" stroke="currentColor" />  
<path d="M 50 200 L 210 200 A 160 160 0 0 0 172.6 97.2 Z" fill="currentColor" fill-opacity="0.25" stroke="currentColor" />  
<path d="M 50 200 L 210 200 L 172.6 97.2 Z" fill="currentColor" fill-opacity="0.35" stroke="currentColor" />  
<line x1="172.6" y1="97.2" x2="172.6" y2="200" stroke="currentColor" stroke-dasharray="3 3" />  
<path d="M 80 200 A 30 30 0 0 0 73 180.7" fill="none" stroke="currentColor" />  
<text x="86" y="192">θ</text>  
<text x="38" y="216">O</text>  
<text x="204" y="216">A (1, 0)</text>  
<text x="216" y="62">Q (1, tan θ)</text>  
<text x="128" y="86">P (cos θ, sin θ)</text>  
<text x="176" y="156">sin θ</text>  
<text x="218" y="136">tan θ</text>  
<text x="20" y="236">darkest ⊂ medium ⊂ lightest: ½ sin θ &lt; θ/2 &lt; ½ tan θ</text>  
</svg>

**What the picture encodes.** Three regions are nested like Russian dolls, all sharing the corner $O$ and the side $OA$ of length 1.

| Region | Base | Height | Area |
| --- | --- | --- | --- |
| Triangle $OAP$ (darkest) | $OA = 1$ | $\sin\theta$ (y-coordinate of $P$) | $\tfrac12\sin\theta$ |
| Sector $OAP$ (medium) |  |  | $\tfrac{\theta}{2}$ (established fact) |
| Triangle $OAQ$ (lightest) | $OA = 1$ | $AQ = \tan\theta$ | $\tfrac12\tan\theta$ |

*Why $AQ = \tan\theta$:* line $OP$ has slope (rise over run) $\frac{\sin\theta}{\cos\theta}$. At $x = 1$, its height is slope $\times\, 1 = \tan\theta$, and $Q$ lies on this line.

**The invariant.** For $0 < \theta < \frac{\pi}{2}$, a smaller region sits inside a larger one, so its area is smaller:

$$
\tfrac12\sin\theta < \tfrac{\theta}{2} < \tfrac12\tan\theta.
$$

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: $\lim_{\theta\to0}\frac{\sin\theta}{\theta} = 1$

**Step 1: clear the halves.** Multiply the area inequality by 2: $\sin\theta < \theta < \tan\theta$. *Rationale:* we want to compare lengths, and the factor $\tfrac12$ is common to all three.

**Step 2: isolate the ratio.** Write $\tan\theta = \frac{\sin\theta}{\cos\theta}$ and divide every part by $\sin\theta$. For $0<\theta<\frac{\pi}{2}$, $\sin\theta > 0$, so the inequality directions are preserved:

$$
1 < \frac{\theta}{\sin\theta} < \frac{1}{\cos\theta}.
$$

**Step 3: flip to the ratio we want.** All three parts are positive, and taking reciprocals of positive numbers reverses the inequalities:

$$
\cos\theta < \frac{\sin\theta}{\theta} < 1.
$$

*Rationale:* the unknown ratio is now sandwiched between two *known* functions.

**Step 4: show the lower wall goes to 1.** From Step 1's $\sin\theta<\theta$, we have $0<\sin\theta<\theta$. Both walls $0$ and $\theta$ go to 0 as $\theta\to0^+$, so by the squeeze theorem $\sin\theta \to 0$. Then, with $\cos\theta>0$ for these angles, the Pythagorean identity gives $\cos\theta = \sqrt{1-\sin^2\theta} \to \sqrt{1-0} = 1$.

**Step 5: squeeze.** The lower wall $\cos\theta \to 1$ and the upper wall is the constant 1. So $\lim_{\theta\to0^+}\frac{\sin\theta}{\theta} = 1$.

**Step 6: extend to the left.** Reflecting across the x-axis flips the y-coordinate, so $\sin(-\theta) = -\sin\theta$. Then

$$
\frac{\sin(-\theta)}{-\theta} = \frac{-\sin\theta}{-\theta} = \frac{\sin\theta}{\theta}.
$$

A function with $f(-\theta)=f(\theta)$ is called **even** (its graph is a mirror image across the vertical axis). So the left-hand limit equals the right-hand limit, and the two-sided limit exists and equals 1.

#### Faded example: $\lim_{\theta\to0}\frac{\cos\theta-1}{\theta}$

This is the second limit the sine derivative needs. Direct substitution gives $0/0$, but this time a *conjugate* (Spiral link to ch01.it02) works. The first step is given. You supply the rest.

**Step 1 (given).** Multiply top and bottom by $\cos\theta + 1$ (the conjugate partner of $\cos\theta - 1$):

$$
\frac{\cos\theta-1}{\theta}\cdot\frac{\cos\theta+1}{\cos\theta+1} = \frac{\cos^2\theta - 1}{\theta(\cos\theta+1)}.
$$

> [!question] Faded Step  
> Finish the calculation.  
> (a) Use the Pythagorean identity to rewrite $\cos^2\theta - 1$.  
> (b) Split the result into a product of $\frac{\sin\theta}{\theta}$ and one other factor.  
> (c) Take the limit of each factor and state which limit laws you used.

> [!check]- Answer & Why  
> (a) $\sin^2\theta + \cos^2\theta = 1$ gives $\cos^2\theta - 1 = -\sin^2\theta$.
>
> (b) $\dfrac{-\sin^2\theta}{\theta(\cos\theta+1)} = -\dfrac{\sin\theta}{\theta}\cdot\dfrac{\sin\theta}{\cos\theta+1}$.
>
> (c) $\dfrac{\sin\theta}{\theta}\to 1$ (the result above). For the second factor, $\sin\theta \to 0$ and $\cos\theta + 1 \to 2$, a **nonzero** denominator limit, so the quotient law applies and gives $0/2 = 0$. By the product law:
>
> $$
> -(1)\cdot(0) = 0.
> $$
>
> **Why the conjugate helped:** it manufactured a $\sin^2\theta$, one copy of which pairs with $\theta$ to form the known limit, while the other copy is left over and drives the whole product to 0. The $0/0$ is resolved because we kept one *known* $0/0$ and exposed an honest factor that goes to $0$.

#### Misconception repair

**Misconception 1: "$\frac{\sin\theta}{\theta}\to 0$ because the numerator $\to 0$."**  
This treats the top as if it were shrinking alone. When *both* top and bottom shrink, the limit depends on their relative pace:

| Expression | Limit as $\theta\to 0$ |
| --- | --- |
| $\theta^2/\theta$ | 0 (top shrinks faster) |
| $\theta/\theta$ | 1 (same pace) |
| $\theta/\theta^2$ | grows without bound (bottom shrinks faster) |

The squeeze $\cos\theta < \frac{\sin\theta}{\theta} < 1$ shows that $\sin\theta$ and $\theta$ shrink at the same pace.

**Misconception 2: "The limit is still 1 if $\theta$ is measured in degrees."**  
It is not. Let $u = \frac{\pi\theta}{180}$ be the radian version of an angle of $\theta$ degrees. Then

$$
\frac{\sin(\theta^\circ)}{\theta} = \frac{\pi}{180}\cdot\frac{\sin u}{u} \to \frac{\pi}{180} \approx 0.01745.
$$

For example, $\sin(1^\circ)\approx 0.017452$, which is already close to $0.01745$. The geometric reason is that the sector area $\frac{\theta}{2}$ and the identification of $\theta$ with arc length hold only in radians. Degrees break the middle term of the inequality.

---

### Bridge: Same Squeeze, Two Variables (Preview)

Later, a function of two variables $f(x,y)$ will be called differentiable at a point if its error from the best flat (linear) approximation shrinks faster than the *distance* $\sqrt{x^2+y^2}$ from that point. Proving such a claim almost always means bounding the error by something that visibly $\to 0$. The tool is the one you just used. Example: show $\dfrac{x^2y}{x^2+y^2}\to 0$ as $(x,y)\to(0,0)$.

Since $x^2 \le x^2+y^2$, the fraction $\frac{x^2}{x^2+y^2}\le 1$, so

$$
0 \le \left|\frac{x^2y}{x^2+y^2}\right| \le |y| \le \sqrt{x^2+y^2} \to 0.
$$

The squeeze theorem finishes the job. The geometric picture is the same, a hallway whose walls converge, only now "near" means a small disk around the point. We will define gradients and use this idea in later units. Nothing in this preview is needed for the exit check.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words, explain (i) why the inequality $\sin\theta<\theta<\tan\theta$ comes from comparing areas, (ii) which of its three parts breaks when $\theta$ is in degrees, and (iii) why proving the limit for $\theta>0$ is enough.

> [!check]- Answer & Why  
> (i) Triangle $OAP$ sits inside the sector, which sits inside triangle $OAQ$. Nested regions have ordered areas: $\tfrac12\sin\theta<\tfrac\theta2<\tfrac12\tan\theta$, and doubling gives the lengths-style inequality.  
> (ii) The middle term. The sector's area is $\frac{\theta}{2}$ only when $\theta$ is the arc length on the unit circle, that is, in radians. With degrees the middle term would be a different number and the sandwich would no longer pinch toward 1.  
> (iii) $\frac{\sin\theta}{\theta}$ is even: replacing $\theta$ by $-\theta$ changes both numerator and denominator by a sign, leaving the ratio unchanged. So the left-hand limit mirrors the right-hand one, and the two-sided limit exists.

> [!question] Exit Check 2: Transfer  
> Evaluate by hand, justifying each step:  
> (a) $\displaystyle\lim_{\theta\to0}\frac{\tan\theta}{\theta}$  
> (b) $\displaystyle\lim_{x\to0}\frac{\sin(5x)}{2x}$  
> (c) $\displaystyle\lim_{\theta\to0}\frac{1-\cos\theta}{\theta^2}$ (hint: conjugate first, then look for $\left(\frac{\sin\theta}{\theta}\right)^2$)

> [!check]- Answer & Why  
> (a) $\frac{\tan\theta}{\theta} = \frac{\sin\theta}{\theta}\cdot\frac{1}{\cos\theta} \to 1\cdot 1 = 1$. *Why:* the product law applies because both factors have limits, and $\cos\theta\to1\ne0$.
>
> (b) Rewrite $\frac{\sin 5x}{2x} = \frac{5}{2}\cdot\frac{\sin(5x)}{5x}$. As $x\to0$, the quantity $5x\to0$ without being 0, so $\frac{\sin(5x)}{5x}\to1$ by the unit's limit. The answer is $\frac52$. *Why:* the denominator must match the angle inside the sine, and the leftover constant factor $\frac52$ pulls out of the limit.
>
> (c) Multiply by $\frac{1+\cos\theta}{1+\cos\theta}$: $\frac{1-\cos^2\theta}{\theta^2(1+\cos\theta)} = \left(\frac{\sin\theta}{\theta}\right)^2\cdot\frac{1}{1+\cos\theta}\to 1^2\cdot\frac12 = \frac12$. *Why:* the numerator $1-\cos^2\theta=\sin^2\theta$ supplies *two* copies of $\sin\theta$, matching the two copies of $\theta$ in $\theta^2$. In the faded example only one copy was needed, so the answer was 0 instead.

---

### Retention Anchors

**Core primitives**

- **Squeeze theorem:** if $g\le f\le h$ near $a$ and $g,h\to L$, then $f\to L$.
- **Area nesting** (for $0<\theta<\frac\pi2$): $\frac12\sin\theta<\frac\theta2<\frac12\tan\theta$.
- **Two trig limits:** $\lim_{\theta\to0}\frac{\sin\theta}{\theta}=1$ and $\lim_{\theta\to0}\frac{\cos\theta-1}{\theta}=0$.

**Causal edges**

```mermaid
flowchart TD
  A[Nested regions: triangle OAP inside sector inside triangle OAQ] --> B[Area ordering: sin θ < θ < tan θ]
  B --> C[Divide by sin θ and take reciprocals: cos θ < sin θ / θ < 1]
  D[0 < sin θ < θ squeezes sin θ to 0, so cos θ tends to 1] --> E
  C --> E[Squeeze theorem: sin θ / θ tends to 1 from the right]
  E --> F[Evenness of sin θ / θ extends the limit to the left]
  F --> G[Conjugate and Pythagorean identity]
  G --> H[cos θ minus 1 over θ tends to 0]
```

**Boundary conditions**

- The area comparison requires $0<\theta<\frac\pi2$; the left side follows by symmetry (evenness).
- Everything holds **only in radians**. In degrees, $\frac{\sin\theta}{\theta}\to\frac{\pi}{180}$.
- The squeeze theorem needs *both* walls to have the *same* limit. One wall alone, or walls with different limits, tells you nothing.
- "$0/0$" is a signal to investigate. Here the answer was 1 for one ratio and 0 for another, from the same kind of numerator.

**Next up (ch03.it06):** these two limits, combined with the angle-addition identities, will yield the derivatives of sine and cosine.
