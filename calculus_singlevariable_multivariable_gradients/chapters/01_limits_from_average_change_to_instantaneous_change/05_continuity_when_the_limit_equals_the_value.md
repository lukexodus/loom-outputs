## Continuity: when the limit equals the value

### Advance Organizer

**Where this fits.** In units 1 to 4 you learned to ask what value a quantity settles toward (a *limit*) and to compute it with the limit laws. This unit asks a sharper question: **does the settling value match what the function actually does at that point?**

**The problem it solves.** The next unit takes limits of average rates over shorter and shorter intervals, and those limits are only trustworthy for functions that behave predictably. Continuity names that behavior and gives a checklist for it. It also gives a repair for the simplest kind of failure.

**Refresher (limit laws, one sentence).** Limits of sums, products, and quotients (with a nonzero denominator) equal the sums, products, and quotients of the limits, and a two-sided limit exists only when the left and right sides agree.

**This unit introduces three ideas:**

1. The three-condition test for continuity at a point.
2. The three kinds of break: removable, jump, and infinite.
3. Why sums, products, quotients, and compositions of continuous functions stay continuous.

> [!question] Entry Prediction  
> Let $f(x)=\dfrac{x^2-9}{x-3}$ for every $x\neq 3$, and set $f(3)=5$. Before reading on, predict two things. (a) As $x$ gets close to $3$, what number do the outputs settle toward? (b) Could you draw this graph without lifting your pencil?
>
> > [!check]- Answer & Why  
> > (a) For $x\neq3$ we can factor and cancel: $\frac{x^2-9}{x-3}=\frac{(x-3)(x+3)}{x-3}=x+3$. The outputs settle toward $6$.  
> > (b) No. Every point with $x\ne3$ sits on the line $y=x+3$, so the graph heads toward height $6$ at $x=3$. But the rule says $f(3)=5$, so the graph has a lone dot at height $5$. The limit (what the function *approaches*) and the value (what it *does*) disagree, and that disagreement is exactly what continuity measures.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the pencil test

A graph is **continuous** (unbroken) at a point if you can pass through that point without lifting your pencil. "Lift your pencil" is too vague to compute with, so we turn it into three questions about a point $x=a$.

#### Representational: a table of the example above

Here is $f(x)=\frac{x^2-9}{x-3}$ for $x\neq3$, with $f(3)=5$.

| $x$ | 2.9 | 2.99 | 2.999 | **3** | 3.001 | 3.01 | 3.1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $f(x)$ | 5.9 | 5.99 | 5.999 | **5** | 6.001 | 6.01 | 6.1 |

Both sides settle toward $6$, but at $x=3$ the table says $5$. The pencil must jump down to $5$ and back up.

#### Abstract: the three-condition test

> **Continuity at a point.** A function $f$ is continuous at $x=a$ when all three hold:
>
> 1. **$f(a)$ exists** (the rule gives an output at $a$).
> 2. **$\lim_{x\to a} f(x)$ exists** as a single finite number (left and right agree).
> 3. **They are equal:** $\lim_{x\to a} f(x)=f(a)$.

In words, *the value the function approaches is the value it takes.* Condition 3 can be read as "the limit may be found by direct substitution." That is exactly the situation you used in unit 2 when an expression was "well-behaved at the point."

```mermaid
flowchart TD
  A["Point a, with domain on both sides"] --> C1{"1. Is f(a) defined?"}
  C1 -- no --> D["Gap at a: examine the limit"]
  C1 -- yes --> C2{"2. Does the limit exist as a finite number?"}
  C2 -- no --> E["Jump (sides disagree) or Infinite (sides unbounded)"]
  C2 -- yes --> C3{"3. Does limit = f(a)?"}
  C3 -- no --> F["Removable: redefine f(a) = limit"]
  C3 -- yes --> G["Continuous at a"]
  D --> H{"Finite limit exists?"}
  H -- yes --> F
  H -- no --> E
```

#### Worked Example 1: running the test (removable)

Use $f(x)=\frac{x^2-9}{x-3}$ for $x\ne3$, with $f(3)=5$, at $a=3$.

1. **Condition 1.** $f(3)=5$ exists. *Why check:* if the rule gave no output, there would be nothing to compare.
2. **Condition 2.** For $x\neq3$, $f(x)=x+3$. The limit ignores the point $x=3$ itself (unit 3: $0<|x-a|<\delta$), so $\lim_{x\to3}f(x)=\lim_{x\to3}(x+3)=6$. *Why this is legitimate:* the limit depends only on nearby $x\ne3$, where the cancelled form is exactly equal.
3. **Condition 3.** Is $6=5$? No. Condition 3 fails.

**Verdict:** discontinuous at $3$.

**Repair.** The limit is $6$, so redefine $f(3)=6$. Now all three conditions hold, and the new function is simply $y=x+3$ with the dot moved onto the line. A break that can be repaired by changing one value is called a **removable discontinuity**.

---

#### Worked Example 2: a jump

Let $f(x)=x+1$ for $x<2$ and $f(x)=x^2$ for $x\ge2$. Test $a=2$.

1. **Condition 1.** $f(2)=2^2=4$. It exists.
2. **Condition 2.** Check the two sides separately (unit 4, one-sided limits).
   - From the left, $x<2$, so use $x+1$: the limit is $3$.
   - From the right, $x>2$, so use $x^2$: the limit is $4$.

   The sides disagree ($3\ne4$), so $\lim_{x\to2}f(x)$ does not exist. Condition 2 fails.

The graph has two pieces at different heights. The pencil must leap by $4-3=1$. This is a **jump discontinuity**. Redefining $f(2)$ cannot fix it. Any single value matches at most one side, and the other side still lands elsewhere.

#### Worked Example 3: an infinite break

Let $f(x)=\dfrac{1}{x-1}$ and look near $a=1$.

| $x$ | 0.9 | 0.99 | 0.999 | 1.001 | 1.01 | 1.1 |
| --- | --- | --- | --- | --- | --- | --- |
| $f(x)$ | −10 | −100 | −1000 | 1000 | 100 | 10 |

The outputs do not settle toward any number. They **grow without bound** (get larger than any number you name), upward on the right and downward on the left. Condition 2 fails because there is no finite limit. This is an **infinite discontinuity**. Writing "$\lim=\infty$" describes this behavior and does not claim that $\infty$ is a number. Conditions 1 and 3 can't rescue it either. No finite value of $f(1)$ equals a limit that doesn't exist.

(svg_diagram) Three ways the test can fail:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 230" role="img" aria-label="(svg_diagram) Three discontinuity types: removable, jump, infinite" style="max-width:100%;height:auto">  
 <g stroke="currentColor" fill="none" stroke-width="2">  
   
 <path d="M30 150 L180 60" />  
 <circle cx="105" cy="105" r="5" fill="none" />  
 <circle cx="105" cy="140" r="4" fill="currentColor" />  
   
 <path d="M220 130 L300 100" />  
 <circle cx="300" cy="100" r="5" />  
 <path d="M300 60 L380 40" />  
 <circle cx="300" cy="60" r="4" fill="currentColor" />  
   
 <path d="M420 120 C470 125 493 150 497 190" />  
 <path d="M503 10 C507 50 530 75 580 80" />  
 <path d="M500 5 L500 195" stroke-dasharray="4 4" stroke-width="1" />  
 </g>  
 <g fill="currentColor" font-size="13" font-family="sans-serif" text-anchor="middle">  
 <text x="105" y="215">Removable: limit ≠ f(a)</text>  
 <text x="300" y="215">Jump: sides disagree</text>  
 <text x="500" y="215">Infinite: unbounded</text>  
 </g>  
</svg>

Open circle = a point the graph approaches but does not include. Filled dot = the actual value $f(a)$.

---

### First-Principles Mechanism & Misconceptions

#### Why the three conditions are the right test

Each condition blocks one way a graph can break.

- Condition 1 blocks a missing point.
- Condition 2 blocks two sides that disagree or run off to infinity.
- Condition 3 blocks a lone dot sitting off the curve.

If all three hold, the function's nearby outputs are close to $f(a)$, and that is the pencil test written in numbers.

#### Continuity is the closeness game with the exclusion removed

In unit 3 you played the challenge-response game: for every tolerance $\varepsilon$ there is a closeness $\delta$ such that $0<|x-a|<\delta$ implies $|f(x)-L|<\varepsilon$. Continuity is the same game with $L=f(a)$ and no "$0<$":

$$
|x-a|<\delta \;\Longrightarrow\; |f(x)-f(a)|<\varepsilon .
$$

The exclusion is no longer needed. At $x=a$ the error is $|f(a)-f(a)|=0<\varepsilon$, so the point itself passes automatically.

**Worked example (ε-δ).** Show $f(x)=2x+1$ is continuous at $a=3$, where $f(3)=7$.

1. *Error to control:* $|f(x)-7|=|2x+1-7|=|2x-6|=2|x-3|$.
2. *Make it less than $\varepsilon$:* $2|x-3|<\varepsilon \iff |x-3|<\varepsilon/2$.
3. *Choose* $\delta=\varepsilon/2$.
4. *Sanity check:* challenge $\varepsilon=0.1$ gives $\delta=0.05$. Take $x=3.04$: $f=7.08$, error $0.08<0.1$. ✓

#### Why sums, products, quotients, and compositions keep continuity

**Starting blocks.** A constant function and $f(x)=x$ are continuous everywhere. (For $f(x)=x$, take $\delta=\varepsilon$.) Also accepted here without proof is that powers, roots, exponentials, logarithms, sine, and cosine are continuous at every point of their domains.

**Sums, products, quotients.** Suppose $f$ and $g$ are continuous at $a$. That means $\lim f=f(a)$ and $\lim g=g(a)$. The limit laws from unit 4 then give

$$
\lim_{x\to a}(f+g)=f(a)+g(a)=(f+g)(a),
$$

and the same pattern holds for $f\cdot g$ and, **if $g(a)\neq0$**, for $f/g$. Each result is "limit = value," which is condition 3.

*Error-budget view of the sum.* To keep $f+g$ within $\varepsilon$, give each piece a budget of $\varepsilon/2$. Choose $\delta_f$ and $\delta_g$ for those budgets and let $\delta=\min(\delta_f,\delta_g)$. The triangle inequality (unit 4) then gives total error $<\varepsilon/2+\varepsilon/2=\varepsilon$.

**Consequence.** Every polynomial is continuous everywhere, built by adding and multiplying $x$ and constants. Every rational function (polynomial divided by polynomial) is continuous wherever its denominator is nonzero.

#### Compositions: a chain of tolerances

If $g$ is continuous at $a$ and $f$ is continuous at $g(a)$, then $f\circ g$ is continuous at $a$. A tolerance passes backward through the pipeline.

**Concrete chain.** Let $g(x)=2x$ and $f(u)=5u$, at $a=1$, so $g(1)=2$ and $f(2)=10$.

1. Output tolerance: want $|5u-10|<0.1$.
2. That needs $|u-2|<0.02$ (the outer function's $\delta$).
3. Since $u=2x$, we need $|2x-2|<0.02$, which means $|x-1|<0.01$.

So $\delta=0.01$ works for the composed pipeline. The outer function's closeness requirement becomes the inner function's tolerance.

**Example.** $S(x)=\sqrt{x^2+1}$ is continuous everywhere. The inner $x^2+1$ is a polynomial, hence continuous, and it is always at least $1$, which is inside the square root's domain. The outer root is continuous there.

---

#### Misconception 1: "If the limit exists at $a$, the function is continuous at $a$"

> [!question] Predict  
> Without computing, use Worked Example 1. The limit at $x=3$ exists (it is $6$). Is $f$ continuous at $3$? Commit to yes or no before opening the key.
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute.** No. The limit exists ($6$), but $f(3)=5\ne6$, so condition 3 fails. The limit is only condition 2. It says nothing about what the rule does at $a$, since the limit deliberately ignores the point itself.  
> > **Repair.** Continuity requires all three conditions together. A limit that exists is necessary but not sufficient. The fix, when only condition 3 fails, is to redefine $f(a)$ as the limit.

#### Misconception 2: "$1/x$ is a discontinuous function"

> [!question] Predict  
> $f(x)=1/x$ has a break at $x=0$. Is $1/x$ continuous at $x=2$? At $x=-5$? Decide, then check.
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute.** At any $a\ne0$, $f(a)=1/a$ exists. By the quotient law, $\lim_{x\to a}\frac1x=\frac{1}{a}$ because the denominator's limit $a$ is nonzero. All three conditions hold, so $1/x$ is continuous at $2$, at $-5$, and at every input it accepts.  
> > **Repair.** Continuity is a property tested at inputs. The point $x=0$ is not an input of $1/x$, so no input fails the test. The graph does have a gap there, and since the outputs blow up, an infinite break. A precise statement is "$1/x$ is continuous at every point of its domain, and its graph has an infinite break at the gap $x=0$." Calling the whole function "discontinuous" confuses a gap in the domain with misbehavior at an input.

#### Boundary conditions

- **Continuity is local.** Take $f(x)=x$ for $x<100$ and $f(x)=x+5$ for $x\ge100$. It jumps at $100$ but is continuous at $x=0$, because the test uses only inputs within some $\delta$ of $a$. Behavior far away is irrelevant.
- **Three types are the common cases, not all cases.** A function can also oscillate wildly near a point. We don't need those yet.
- **Quotient law needs $g(a)\ne0$.** If the denominator's limit is $0$, the law does not apply. Simplify first, as in unit 2.

---

#### Bridge: continuity with two inputs (preview for gradients and machine learning)

*This is a preview and is not tested in this unit.* Later in the course, functions will take several inputs, such as $f(x,y)$, a rule giving one output from two numbers (like area $=x\cdot y$). "The point $(x,y)$ approaches $(a,b)$" means the distance $\sqrt{(x-a)^2+(y-b)^2}$ (Pythagorean theorem) shrinks to $0$. In one variable you can approach from two directions. In the plane there are infinitely many paths.

The same laws hold. Sums, products, and compositions of continuous functions are continuous, so $x^2+y^2$, $xy$, and any polynomial in $x$ and $y$ are continuous everywhere.

**Why path matters.** Let $g(x,y)=\dfrac{xy}{x^2+y^2}$ for $(x,y)\ne(0,0)$ and $g(0,0)=0$.

1. Along the $x$-axis ($y=0$, $x\ne0$): $g=\frac{0}{x^2}=0$.
2. Along the line $y=x$ ($x\ne0$): $g=\frac{x^2}{2x^2}=\frac12$.

Two paths give two answers ($0\ne\tfrac12$), so the limit at the origin does not exist, which is the analogue of a jump. **Why it matters:** physics models (position, energy) and machine-learning loss functions are assembled from continuous pieces, and the composition rule above is what guarantees the assembled function is continuous. The gradients and Jacobians in later chapters measure change in every direction at once, and that only makes sense where outputs respond steadily to inputs.

---

### Contrasting Cases

| Function at $a$ | $f(a)$ | Limit | Condition failed | Type | Repair? |
| --- | --- | --- | --- | --- | --- |
| $\frac{x^2-9}{x-3}$, $f(3)=5$ | 5 | 6 | 3 (not equal) | Removable | Yes: set $f(3)=6$ |
| $\frac{x^2-9}{x-3}$, $f(3)$ undefined | none | 6 | 1 (no value) | Removable (gap) | Yes: define $f(3)=6$ |
| $x+1\ (x<2)$, $x^2\ (x\ge2)$ at $2$ | 4 | left 3, right 4 | 2 (sides differ) | Jump | No |
| $\frac1{x-1}$ at $1$ | none | unbounded | 1 and 2 | Infinite | No |
| $x^2+1$ at $2$ | 5 | 5 | None | **Continuous** | n/a |
| $\frac1x$ at $a=2$ (non-example of "broken") | $\frac12$ | $\frac12$ | None | **Continuous** | n/a |

**Reading the table.** The first two rows have the same limit but differ in condition 1, and both are repaired the same way. The jump and infinite rows fail condition 2, so no choice of $f(a)$ can help. The last row is the non-example: the formula $1/x$ looks "broken," but at inputs it accepts, it passes.

#### Faded Example A (fill in the missing steps)

$f(x)=\dfrac{x^2-16}{x-4}$ for $x\ne4$, and $f(4)=7$. Test continuity at $a=4$.

> [!question] Complete the three steps
>
> 1. $f(4)=\,$?
> 2. Factor the numerator, cancel, and find $\lim_{x\to4}f(x)=\,$?
> 3. Compare, name the type, and give the repair.
>
> > [!check]- Answer & Why
> >
> > 1. $f(4)=7$ (exists).
> > 2. $\frac{x^2-16}{x-4}=\frac{(x-4)(x+4)}{x-4}=x+4$ for $x\ne4$, so the limit is $8$. The limit ignores $x=4$ itself, so cancelling is legitimate.
> > 3. $8\ne7$, so condition 3 fails: a removable discontinuity. Repair: redefine $f(4)=8$.

#### Faded Example B (classify on your own)

$f(x)=x^2$ for $x\le1$ and $f(x)=3-x$ for $x>1$. Classify the point $a=1$.

> [!question] Classify  
> Find $f(1)$, both one-sided limits, and the type.
>
> > [!check]- Answer & Why  
> > $f(1)=1^2=1$. From the left (use $x^2$): limit $1$. From the right (use $3-x$): limit $3-1=2$. The sides disagree ($1\ne2$), so the limit does not exist, and the graph has a **jump** of size $1$. No redefinition of $f(1)$ fixes it, because one value cannot match both sides.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State the three conditions for continuity at $x=a$, and say which condition(s) fail for a removable, a jump, and an infinite discontinuity.
>
> > [!check]- Answer & Why  
> > The conditions are: (1) $f(a)$ exists; (2) $\lim_{x\to a}f(x)$ exists as a finite number; (3) the limit equals $f(a)$. A **removable** break has a finite limit but fails condition 3 (or condition 1 when $f(a)$ is undefined). A **jump** fails condition 2 because the one-sided limits are finite but different. An **infinite** break fails condition 2 because the outputs grow without bound. This is why only a removable break can be repaired: it is the only type where a finite limit exists to be used as the value.

> [!question] 2. Discrimination  
> Classify each at the stated point (continuous, removable, jump, or infinite):  
> (a) $\dfrac{x^2-x-6}{x-3}$ at $x=3$ (undefined there);  
> (b) $\dfrac{|x-2|}{x-2}$ at $x=2$ (undefined there; recall $|x-2|=x-2$ for $x>2$ and $-(x-2)$ for $x<2$);  
> (c) $\dfrac{1}{(x+2)^2}$ at $x=-2$;  
> (d) $\dfrac1x$ at $x=7$.
>
> > [!check]- Answer & Why  
> > (a) Factor: $\frac{(x-3)(x+2)}{x-3}=x+2$, limit $5$, finite. **Removable.** Define the value as $5$.  
> > (b) For $x>2$ the quotient is $1$; for $x<2$ it is $-1$. The sides disagree: **jump.**  
> > (c) The denominator is a square, so it is positive on both sides and the outputs grow without bound upward on both sides: **infinite.**  
> > (d) $7$ is in the domain and $\lim_{x\to7}\frac1x=\frac17=f(7)$: **continuous.**

> [!question] 3. Novel transfer  
> (a) Find $k$ so that $f(x)=\dfrac{x^2+x-2}{x-1}$ for $x\ne1$, $f(1)=k$, is continuous at $x=1$.  
> (b) Find $c$ so that $f(x)=cx+1$ for $x<2$ and $f(x)=x^2-1$ for $x\ge2$ is continuous at $x=2$.  
> (c) Where is $F(x)=\dfrac{1}{x^2-4x+3}$ continuous?
>
> > [!check]- Answer & Why  
> > (a) $x^2+x-2=(x+2)(x-1)$, so for $x\ne1$ the quotient is $x+2$, limit $3$. Condition 3 requires $k=3$.  
> > (b) Right side: $f(2)=2^2-1=3$, and the right limit is $3$. The left limit is $2c+1$. Continuity needs $2c+1=3$, so $c=1$.  
> > (c) $F$ is a rational function, continuous wherever the denominator is nonzero. $x^2-4x+3=(x-1)(x-3)$, so $F$ is continuous at every $x$ except $1$ and $3$. At both, the numerator is $1\ne0$ while the denominator tends to $0$, so these are infinite breaks. Every other input passes.

> [!question] 4. Boundary check  
> A student says: "$f$ is continuous at $x=0$, so $f$ has no breaks anywhere near its graph." Give a counterexample and explain what continuity at a point does and doesn't tell you.
>
> > [!check]- Answer & Why  
> > Take $f(x)=x$ for $x<100$ and $f(x)=x+5$ for $x\ge100$. It is continuous at $0$ but jumps by $5$ at $100$. Continuity at $a$ only involves inputs within some $\delta$ of $a$, so it says nothing about behavior far away. Continuity must be checked point by point, or for whole families by the composition rules.

> [!question] 5. Spiral link (the closeness game)  
> Show $f(x)=3x-1$ is continuous at $a=2$ by finding $\delta$ in terms of $\varepsilon$. Then explain why the continuity version of the game does not need "$0<$" in "$0<|x-a|<\delta$".
>
> > [!check]- Answer & Why  
> > $f(2)=5$ and $|f(x)-5|=|3x-6|=3|x-2|$. This is less than $\varepsilon$ when $|x-2|<\varepsilon/3$, so $\delta=\varepsilon/3$. The "$0<$" existed so a limit could ignore the value at the point. In the continuity game the target is $f(a)$ itself, and at $x=a$ the error is $|f(a)-f(a)|=0<\varepsilon$, so including the point causes no trouble.

---

### Retention Anchors

**Primitives**

- Continuous at $a$ means $f(a)$ exists, $\lim_{x\to a}f(x)$ exists, and the two are equal. In words, the value approached is the value taken.
- Three breaks: removable (finite limit, wrong or missing value), jump (finite one-sided limits that disagree), infinite (outputs unbounded).
- Sums, products, quotients (with nonzero denominator), and compositions of continuous functions are continuous where defined.

**Causal edges**

- The limit ignores $x=a$ itself, so a limit can exist while the value is wrong. This is why condition 3 is separate.
- Each condition blocks one failure: missing point, disagreeing or unbounded sides, lone misplaced dot.
- Composition works by passing tolerance backward: outer $\delta$ becomes inner tolerance.
- Only a removable break is repairable, because only it has a finite limit to use as the value.
- Next unit: limits of secant slopes (average rates over shrinking intervals) rely on outputs settling smoothly, which is the guarantee continuity provides.

**Refuted misconceptions**

- "Limit exists ⇒ continuous": false. Counterexample $f(3)=5$ vs. limit $6$.
- "$1/x$ is a discontinuous function": false. It is continuous at every point of its domain, and its infinite break sits at $x=0$, which is not an input.
- Boundary: continuity at a point is local and says nothing about behavior far away.
