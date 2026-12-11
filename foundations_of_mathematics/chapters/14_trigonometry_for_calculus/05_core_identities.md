## Core Identities

### Advance Organizer

**Where you are.** Chapter 14 built the six-step toolkit for reading trigonometric values: radian measure, unit-circle coordinates, reference angles, and quadrant signs. This unit asks a new question: *which relationships between those values are always true, and how do we prove them?*

**Brief prerequisite refreshers (one sentence each):**

- *Special and reference angles (ch14.it03):* every angle's sine and cosine equal those of its acute reference angle, with the sign set by the quadrant.
- *Arithmetic with rational expressions (ch08.it02):* add fractions over a common denominator, and cancel only *factors*, never *terms*.
- *Your first direct proofs (ch02.it04):* start from what is known and move forward one justified line at a time until you reach the goal.

**New vocabulary, defined before use:**

- An **identity** is an equation that is true for *every* input where both sides are defined. A conditional equation, by contrast, is true only for some inputs.
- **Secant, cosecant, cotangent** ($\sec, \csc, \cot$) are names for the reciprocals of cosine, sine, and tangent.
- **$\sin^2\theta$** is shorthand for $(\sin\theta)^2$, the square of the *output*.

**The problem this unit solves.** Calculus constantly needs to rewrite trig expressions into a different but equal form, for example turning $\sin^2\theta$ into something without a square. Every such rewrite rests on a small set of identities. You will *derive* them from the unit circle instead of memorizing them, and then learn the one safe way to prove new identities.

**Spiral links.** The Pythagorean identity is the circle equation $x^2+y^2=1$ from ch10.it02. The angle-sum formula comes from the distance formula, also from ch10.it02. Identity proofs follow the hypothesis-to-conclusion chain from ch02.it04.

---

> [!question] Entry Prediction  
> A classmate claims that $\sin(\alpha+\beta) = \sin\alpha + \sin\beta$ for all angles, "because sine should distribute like multiplication." Before you calculate anything, predict whether this is true. Then test it with $\alpha = \beta = \tfrac{\pi}{2}$.

> [!check]- Answer & Why  
> It is false. With $\alpha=\beta=\tfrac{\pi}{2}$, the left side is $\sin\pi = 0$, while the right side is $1+1=2$. One counterexample is enough to destroy a "for all" claim.
>
> The deeper reason is that $\sin$ is a *function*, not a number being multiplied. The distributive property describes multiplication over addition. Function notation $\sin(\alpha+\beta)$ means "evaluate sine at the input $\alpha+\beta$," and nothing promises that this splits into two separate evaluations. The real formula, derived below, mixes sines *and* cosines.

---

### Concrete-to-Abstract Model

#### Stage 1: Concrete (a single point)

Take the point $P = \left(\tfrac{3}{5}, \tfrac{4}{5}\right)$, which is a 3-4-5 right triangle shrunk so the hypotenuse is 1. Check that it lies on the unit circle:

$$
\left(\tfrac{3}{5}\right)^2 + \left(\tfrac{4}{5}\right)^2 = \tfrac{9}{25}+\tfrac{16}{25} = 1. \checkmark
$$

If $\theta$ is the angle to $P$, then by the definition of unit-circle coordinates, $\cos\theta = \tfrac35$ and $\sin\theta = \tfrac45$. So for *this* angle, $\cos^2\theta+\sin^2\theta = 1$.

#### Stage 2: Representational (any point)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 280 260" role="img" aria-label="Unit circle right triangle (svg_diagram)">  
<title>Unit circle right triangle (svg_diagram)</title>  
<line x1="20" y1="140" x2="260" y2="140" stroke="currentColor" stroke-width="1" />  
<line x1="140" y1="20" x2="140" y2="250" stroke="currentColor" stroke-width="1" />  
<circle cx="140" cy="140" r="100" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="140" y1="140" x2="216.6" y2="75.7" stroke="currentColor" stroke-width="2" />  
<line x1="140" y1="140" x2="216.6" y2="140" stroke="currentColor" stroke-width="2" stroke-dasharray="5,3" />  
<line x1="216.6" y1="75.7" x2="216.6" y2="140" stroke="currentColor" stroke-width="2" stroke-dasharray="5,3" />  
<circle cx="216.6" cy="75.7" r="4" fill="currentColor" />  
<text x="222" y="68" font-size="12" fill="currentColor">P = (cos θ, sin θ)</text>  
<text x="168" y="100" font-size="12" fill="currentColor">1</text>  
<text x="160" y="156" font-size="12" fill="currentColor">cos θ</text>  
<text x="222" y="114" font-size="12" fill="currentColor">sin θ</text>  
<text x="156" y="134" font-size="12" fill="currentColor">θ</text>  
</svg>

For any angle $\theta$, the point on the unit circle is $(\cos\theta, \sin\theta)$ by definition. Every point on the unit circle satisfies the circle equation $x^2+y^2=1$, because its distance from the origin is 1. Substituting $x=\cos\theta$ and $y=\sin\theta$ gives the identity. This works in every quadrant, because squaring erases the negative signs. The triangle picture is only a reminder of the idea; the circle equation is the proof.

#### Stage 3: Abstract (the invariant)

$$
\boxed{\sin^2\theta + \cos^2\theta = 1} \qquad \text{(Pythagorean identity, all } \theta\text{)}
$$

**Quotient and reciprocal identities** are definitions, not theorems:

| Identity | Defined when |
| --- | --- |
| $\tan\theta = \dfrac{\sin\theta}{\cos\theta}$, $\;\cot\theta = \dfrac{\cos\theta}{\sin\theta}$ | denominator $\neq 0$ |
| $\sec\theta = \dfrac{1}{\cos\theta}$, $\;\csc\theta = \dfrac{1}{\sin\theta}$ | denominator $\neq 0$ |

If you divide the Pythagorean identity by $\cos^2\theta$ (allowed only when $\cos\theta\neq0$), you get $\tan^2\theta + 1 = \sec^2\theta$. If you divide it by $\sin^2\theta$ instead (allowed only when $\sin\theta\neq0$), you get $1+\cot^2\theta = \csc^2\theta$. The nonzero conditions come from the rule about hidden division by zero.

#### Deriving the angle-difference formula from distance

Place two points on the unit circle: $P=(\cos\alpha,\sin\alpha)$ and $Q=(\cos\beta,\sin\beta)$. Apply the distance formula and the Pythagorean identity:

$$
PQ^2 = (\cos\alpha-\cos\beta)^2+(\sin\alpha-\sin\beta)^2 = 2 - 2(\cos\alpha\cos\beta+\sin\alpha\sin\beta).
$$

Now rotate both points by $-\beta$. $Q$ lands on $(1,0)$, and $P$ lands on $(\cos(\alpha-\beta), \sin(\alpha-\beta))$. The chord length does not change. Both triangles $OPQ$ have two sides of length 1 enclosing the same angle $\alpha-\beta$, so they are similar with ratio 1 and have equal third sides. Computing the distance again:

$$
PQ^2 = (\cos(\alpha-\beta)-1)^2 + \sin^2(\alpha-\beta) = 2 - 2\cos(\alpha-\beta).
$$

Setting the two expressions equal gives:

$$
\boxed{\cos(\alpha-\beta)=\cos\alpha\cos\beta+\sin\alpha\sin\beta}
$$

Everything else follows from this one result:

```mermaid
graph TD
  A["Circle equation x² + y² = 1"] --> B["Pythagorean identity"]
  B --> C["tan² + 1 = sec², 1 + cot² = csc²"]
  D["Distance formula + rotation keeps chord length"] --> E["cos(α − β)"]
  B --> E
  E -->|"replace β by −β; cos(−β)=cos β, sin(−β)=−sin β"| F["cos(α + β) = cos α cos β − sin α sin β"]
  E -->|"α = π/2"| G["cos(π/2 − θ) = sin θ"]
  G --> H["sin(α + β) = sin α cos β + cos α sin β"]
  F -->|"β = α"| I["cos 2θ = cos²θ − sin²θ"]
  H -->|"β = α"| J["sin 2θ = 2 sin θ cos θ"]
  I --> K["cos 2θ = 2cos²θ − 1 = 1 − 2sin²θ"]
  B --> K
```

Here is how each arrow works:

- **Sum from difference.** The facts $\cos(-\beta)=\cos\beta$ and $\sin(-\beta)=-\sin\beta$ come from reflecting a point across the $x$-axis.
- **Cofunction.** Setting $\alpha=\tfrac{\pi}{2}$ gives $\cos(\tfrac{\pi}{2}-\theta) = 0\cdot\cos\theta + 1\cdot\sin\theta = \sin\theta$. Replacing $\theta$ by $\tfrac{\pi}{2}-\theta$ also gives $\sin(\tfrac{\pi}{2}-\theta)=\cos\theta$.
- **Sine of a sum.** $\sin(\alpha+\beta)=\cos\big((\tfrac{\pi}{2}-\alpha)-\beta\big)$. Expanding this with the difference formula and applying the cofunction facts gives $\sin\alpha\cos\beta+\cos\alpha\sin\beta$.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: Exact value

Find $\cos\tfrac{5\pi}{12}$ exactly. The plan is to split $\tfrac{5\pi}{12}$ into two special angles: $\tfrac{\pi}{4}+\tfrac{\pi}{6}$.

| Line | Reason |
| --- | --- |
| $\cos\tfrac{5\pi}{12} = \cos\left(\tfrac{\pi}{4}+\tfrac{\pi}{6}\right)$ | $\tfrac{3\pi}{12}+\tfrac{2\pi}{12}=\tfrac{5\pi}{12}$ |
| $= \cos\tfrac{\pi}{4}\cos\tfrac{\pi}{6} - \sin\tfrac{\pi}{4}\sin\tfrac{\pi}{6}$ | cosine angle-sum formula |
| $= \tfrac{\sqrt2}{2}\cdot\tfrac{\sqrt3}{2} - \tfrac{\sqrt2}{2}\cdot\tfrac12$ | 45-45-90 and 30-60-90 values |
| $= \dfrac{\sqrt6-\sqrt2}{4}$ | product of roots, common denominator |

*Reasonableness check:* $\tfrac{5\pi}{12}$ is $75^\circ$, an angle close to $90^\circ$, so its cosine should be small and positive. The result is $\approx \tfrac{2.449-1.414}{4}\approx 0.259$. ✓

#### Worked Example 2: Proving an identity by transforming one side

Prove $\tan\theta+\cot\theta = \sec\theta\csc\theta$, for every $\theta$ with $\sin\theta\neq0$ and $\cos\theta\neq0$.

**Strategy:** Start from the more complicated side (here the left) and rewrite it until it *becomes* the right side. Never touch both sides at once.

| Line | Reason |
| --- | --- |
| $\tan\theta+\cot\theta = \dfrac{\sin\theta}{\cos\theta}+\dfrac{\cos\theta}{\sin\theta}$ | quotient identities |
| $= \dfrac{\sin^2\theta+\cos^2\theta}{\sin\theta\cos\theta}$ | common denominator $\sin\theta\cos\theta$ |
| $= \dfrac{1}{\sin\theta\cos\theta}$ | Pythagorean identity |
| $= \dfrac{1}{\cos\theta}\cdot\dfrac{1}{\sin\theta} = \sec\theta\csc\theta$ | a fraction of a fraction, then reciprocal identities |

This is one equality chain from the left side to the right side, so the proof is complete. Because equality is chainable, every "$=$" links back to the first expression.

#### Faded Example

> [!question] Fill the missing step  
> Prove $\dfrac{\sin 2\theta}{1+\cos 2\theta} = \tan\theta$ (where $\cos\theta\neq0$).
>
> 1. $\dfrac{\sin 2\theta}{1+\cos 2\theta} = \dfrac{2\sin\theta\cos\theta}{1+\cos2\theta}$ — double-angle for sine
> 2. Denominator: $1+\cos2\theta = \;$**?** — *which version of $\cos 2\theta$, and why?*
> 3. Cancel the common **factor** $2\cos\theta$, then finish.

> [!check]- Answer & Why  
> Use the version $\cos2\theta = 2\cos^2\theta-1$, because its $-1$ cancels the $+1$:
>
> $$
> 1+\cos2\theta = 1 + 2\cos^2\theta - 1 = 2\cos^2\theta.
> $$
>
> Then
>
> $$
> \frac{2\sin\theta\cos\theta}{2\cos^2\theta} = \frac{2\cos\theta\cdot\sin\theta}{2\cos\theta\cdot\cos\theta} = \frac{\sin\theta}{\cos\theta}=\tan\theta.
> $$
>
> Cancelling is legal because $2\cos\theta$ is a *factor* of both the numerator and the denominator, and it is nonzero by hypothesis. Choosing among the three forms of $\cos2\theta$ is a strategic decision: pick the form that simplifies what is already there.

#### Misconception Repair 1: "$\sin^2\theta$ means $\sin(\sin\theta)$"

The notation $\sin^2\theta$ is a convention that means $(\sin\theta)^2$: compute sine first, then square the output. It does **not** mean applying sine twice. Test with $\theta=\tfrac{\pi}{6}$:

| Expression | Meaning | Value |
| --- | --- | --- |
| $\sin^2\tfrac{\pi}{6}$ | $\left(\tfrac12\right)^2$ | $0.25$ |
| $\sin\!\left(\sin\tfrac{\pi}{6}\right)$ | $\sin(0.5\text{ rad})$ | $\approx 0.479$ |

The values differ, so the readings cannot be the same thing. Applying sine twice would be a *composition* ($\sin\circ\sin$). That is a legitimate function, but it is never what the exponent means here. A rule of thumb: an exponent written on the function name squares the output.

#### Misconception Repair 2: "Assume the identity and work on both sides"

Consider the claim $\sin\theta = \sqrt{1-\cos^2\theta}$ for all $\theta$. A both-sides "proof" squares each side, getting $\sin^2\theta = 1-\cos^2\theta$, which is true. The claim is still **false**: at $\theta=-\tfrac{\pi}{2}$, the left side is $-1$ and the right side is $\sqrt{1}=1$.

**Why the method fails.** Starting from the claim assumes the very thing you are trying to prove. Then an *irreversible* move (squaring, or multiplying by an expression that might be zero) can turn a false statement into a true one. Reaching "$1=1$" shows only that *if* the claim held, something true would follow. True conclusions can come from false starting points.

**The repair.** Transform one side into the other using only true equalities. Alternatively, transform each side *separately* into the same expression, then chain the results: $A = C$ and $B = C$ give $A=B$. Neither approach ever assumes $A=B$.

---

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> In your own words, explain why the angle-difference formula $\cos(\alpha-\beta)$ depends only on the *difference* $\alpha-\beta$, and identify the geometric fact the derivation relies on.

> [!check]- Answer & Why  
> The chord between two points on the unit circle depends only on the angle *between* the radii, not on where the pair sits on the circle. Rotating both points by the same amount keeps the triangle $OPQ$ the same shape and size, since it has two sides of length 1 and the same included angle. Computing that one chord length in two positions (the original one and the rotated one with $Q$ at $(1,0)$) gives two expressions for the same number. Setting them equal produces the formula. The key fact is that rotation preserves distance, and the algebra simplifies because of the Pythagorean identity.

> [!question] 2. Novel application  
> Prove $\cos^4\theta - \sin^4\theta = \cos 2\theta$ for all $\theta$. *Hint: look at the left side's last operation and its structure before reaching for trig.*

> [!check]- Answer & Why  
> The last operation on the left side is subtraction of two squares, $(\cos^2\theta)^2-(\sin^2\theta)^2$, so this is a difference of squares:
>
> $$
> \cos^4\theta-\sin^4\theta = (\cos^2\theta-\sin^2\theta)(\cos^2\theta+\sin^2\theta)
> $$
>
>
>
> $$
> = (\cos^2\theta-\sin^2\theta)\cdot 1 = \cos2\theta.
> $$
>
> The reasons for each step are: difference of squares, then the Pythagorean identity, then the double-angle formula for cosine. The transfer lesson is that algebraic factoring patterns from Chapter 7 work unchanged when the "variables" are $\cos^2\theta$ and $\sin^2\theta$.

> [!question] 3. Diagnose  
> Suppose $\sin\theta=\tfrac35$ with $\theta$ in Quadrant II. A student computes $\cos\theta = \tfrac45$, using $\cos\theta=\sqrt{1-\sin^2\theta}$, and then finds $\sin2\theta = \tfrac{24}{25}$. Find the error and the correct value.

> [!check]- Answer & Why  
> The Pythagorean identity determines only $\cos^2\theta = \tfrac{16}{25}$, which leaves two candidates: $\cos\theta=\pm\tfrac45$. The quadrant decides the sign. In Quadrant II, $x$-coordinates are negative, so $\cos\theta=-\tfrac45$. Then
>
> $$
> \sin2\theta = 2\cdot\tfrac35\cdot\left(-\tfrac45\right) = -\tfrac{24}{25}.
> $$
>
> This is a reasonableness check: if $\theta$ lies between $\tfrac{\pi}{2}$ and $\pi$, then $2\theta$ lies between $\pi$ and $2\pi$, where sine is negative. ✓

---

### Retention Anchors

**Core primitives**

| Identity | Source |
| --- | --- |
| $\sin^2\theta+\cos^2\theta=1$ | circle equation $x^2+y^2=1$ |
| $\tan=\tfrac{\sin}{\cos}$, $\sec=\tfrac1{\cos}$, $\csc=\tfrac1{\sin}$, $\cot=\tfrac{\cos}{\sin}$ | definitions |
| $\cos(\alpha\mp\beta)=\cos\alpha\cos\beta\pm\sin\alpha\sin\beta$ | chord length is invariant under rotation |
| $\sin(\alpha\pm\beta)=\sin\alpha\cos\beta\pm\cos\alpha\sin\beta$ | cofunction applied to the cosine formula |
| $\sin2\theta=2\sin\theta\cos\theta$; $\cos2\theta=\cos^2\theta-\sin^2\theta=2\cos^2\theta-1=1-2\sin^2\theta$ | set $\beta=\alpha$ |

**Causal edges**

- Circle → Pythagorean identity → its divided forms, and it simplifies every chord computation.
- One derivation (the cosine difference formula) → cofunction → sine sum → both double-angle formulas.
- The three forms of $\cos2\theta$ are interchangeable. Choose the one that cancels whatever is already present.

**Boundary conditions**

- An identity holds only where both sides are defined. State nonzero conditions such as $\cos\theta\neq0$ before dividing or cancelling.
- $\sin^2\theta=(\sin\theta)^2$, never $\sin(\sin\theta)$.
- A square root recovers only $|\sin\theta|$ or $|\cos\theta|$. The sign comes from the quadrant.
- Prove identities by transforming one side, or both sides *separately* to a common form. Never start by assuming the equation.
- Trig functions do not distribute: $\sin(\alpha+\beta)\neq\sin\alpha+\sin\beta$.

**Next unit (ch14.it06):** You will run these identities in reverse to *solve* trig equations, and you will meet a notation, $\sin^{-1}$, where the exponent convention from this unit does not carry over.
