## The closeness game: the epsilon-delta definition of a limit

### Advance Organizer

In the speedometer problem, average rates over shorter and shorter time intervals **settled toward** one number. You then computed such numbers, called **limits**, using substitution, cancelling and conjugates.

One question is still open: what exactly does "settles toward" mean? A table showing 6.1, 6.01, 6.001 *suggests* 6, but it checks only a few inputs. This unit gives a test that covers all nearby inputs at once.

| Step in the course | What you get |
| --- | --- |
| Speedometer problem | Average rates appear to settle |
| Limit algebra | A way to **find** the settling value |
| **This unit** | A way to **prove** that value is correct |
| Later chapters | Instantaneous rates, then rates with several inputs (gradients), used in physics and machine learning |

> [!question] Entry Prediction  
> A machine has a dial. Setting the dial to $x$ produces a rod of length $f(x) = 2x + 1$ millimeters. Setting $x = 3$ gives 7 mm. A customer accepts any length **less than 0.1 mm** away from 7.
>
> 1. Which dial accuracy guarantees an acceptable rod? (A) within 0.1 of 3, (B) within 0.05 of 3, (C) within 0.2 of 3.
> 2. Could one fixed dial accuracy satisfy *every* tolerance a customer might ever demand?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **(B).** The formula doubles the dial, so it also doubles the dial's error. An input error under 0.05 gives an output error under 0.1. Choice (A) fails at $x = 3.08$, which gives 7.16. Choice (C) fails at $x = 3.15$, which gives 7.30.
> 2. **No.** A stricter tolerance forces a more accurate dial. However accurate your fixed setting is, a customer can ask for something stricter.

### Intuition to Formalism (Concreteness Fading)

#### Two new letters and one refresher

- $\varepsilon$ (Greek "epsilon"): the **output tolerance**, meaning how far the output is allowed to be from the target. It is a positive number.
- $\delta$ (Greek lowercase "delta"): the **input closeness**, meaning how near the input must be to guarantee that tolerance. It is also positive. (It is not the capital $\Delta$ of $\Delta y / \Delta x$, which means "change in".)
- Refresher: $\lvert x - 3\rvert$ is the distance between $x$ and 3, so $\lvert x-3\rvert < 0.05$ means $2.95 < x < 3.05$.

#### Concrete: play three rounds

The customer names a tolerance. You answer with a dial accuracy.

| Round | Customer's $\varepsilon$ | Your $\delta$ | A test input inside your window | Output | Output error |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 0.5 | 3.4 | 7.8 | 0.8 < 1 ✓ |
| 2 | 0.1 | 0.05 | 2.96 | 6.92 | 0.08 < 0.1 ✓ |
| 3 | 0.01 | 0.005 | 3.004 | 7.008 | 0.008 < 0.01 ✓ |

Each answer is half the tolerance. The reason is one line of algebra:

$$
\lvert (2x+1) - 7\rvert = \lvert 2x - 6\rvert = 2\,\lvert x - 3\rvert
$$

**Output error is exactly twice input error.** (We used $\lvert 2u\rvert = 2\lvert u\rvert$: doubling a number doubles its distance from zero.)

#### Picture: two bands

The horizontal band is what the customer accepts. The vertical band is what you allow the dial to do. You win the round if every part of the graph inside the vertical band also lies inside the horizontal band.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 310" width="100%" role="img" aria-label="Epsilon band and delta band for y = 2x + 1 (svg_diagram)">  
<title>Epsilon band and delta band for y = 2x + 1 (svg_diagram)</title>  
<rect x="60" y="80" width="360" height="120" fill="`#3b82f6`" opacity="0.18" />  
<rect x="150" y="20" width="180" height="240" fill="`#f59e0b`" opacity="0.18" />  
<line x1="60" y1="260" x2="430" y2="260" stroke="currentColor" />  
<line x1="60" y1="260" x2="60" y2="15" stroke="currentColor" />  
<line x1="60" y1="260" x2="235.8" y2="142.8" stroke="currentColor" stroke-width="2.5" />  
<line x1="244.2" y1="137.2" x2="420" y2="20" stroke="currentColor" stroke-width="2.5" />  
<circle cx="240" cy="140" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="60" y1="140" x2="235" y2="140" stroke="currentColor" stroke-dasharray="3 4" />  
<line x1="240" y1="145" x2="240" y2="260" stroke="currentColor" stroke-dasharray="3 4" />  
<g fill="currentColor" font-size="13">  
<text x="52" y="84" text-anchor="end">8</text>  
<text x="52" y="144" text-anchor="end">7</text>  
<text x="52" y="204" text-anchor="end">6</text>  
<text x="150" y="277" text-anchor="middle">2.5</text>  
<text x="240" y="277" text-anchor="middle">3</text>  
<text x="330" y="277" text-anchor="middle">3.5</text>  
<text x="415" y="100" text-anchor="end">output band: 7 ± ε (ε = 1)</text>  
<text x="240" y="298" text-anchor="middle">input window: 3 ± δ (δ = 0.5)</text>  
<text x="252" y="158">x = 3 itself is not tested</text>  
<text x="70" y="30">y = 2x + 1</text>  
</g>  
</svg>

#### Abstract: the rule

The notation $\displaystyle\lim_{x\to a} f(x) = L$ reads "the limit of $f(x)$, as $x$ approaches $a$, is $L$". Here $a$ is the input being approached and $L$ is the proposed output value. It means:

$$
\text{for every } \varepsilon > 0 \text{, there is a } \delta > 0 \text{ such that: if } 0 < \lvert x - a\rvert < \delta, \text{ then } \lvert f(x) - L\rvert < \varepsilon.
$$

| Piece | Plain meaning | In the dial game |
| --- | --- | --- |
| for every $\varepsilon > 0$ | No tolerance is too strict to be challenged | The customer picks freely |
| there is a $\delta > 0$ | You can always reply | You pick a dial accuracy |
| $0 < \lvert x-a\rvert < \delta$ | Any input near $a$, other than $a$ | Any allowed dial setting |
| $\lvert f(x)-L\rvert < \varepsilon$ | The output is within tolerance | The rod is accepted |

The **order** of the moves matters:

```mermaid
flowchart TD
    A["1. Challenger picks any tolerance ε > 0"] --> B["2. You pick δ > 0, which may depend on ε"]
    B --> C["3. Challenger picks any x with 0 < distance from a < δ"]
    C --> D{"Is f(x) within ε of L?"}
    D -->|"Yes, for every such x"| E["You win this ε. You must be able to win every ε"]
    D -->|"No, for some x"| F["This δ failed. Try a smaller one"]
    F --> B
```

You see $\varepsilon$ before choosing $\delta$. You do **not** see $x$ before choosing $\delta$.

### First-Principles Mechanism & Misconceptions

#### Why $0 < \lvert x-a\rvert$ removes the point itself

A distance is never negative, and $\lvert x-a\rvert = 0$ happens only when $x = a$. Demanding $0 < \lvert x-a\rvert$ therefore removes exactly one input: $a$.

The reason is that a limit describes where outputs are **heading**, which is a question about the neighbors of $a$. In the speedometer problem, the average rate at interval length $h = 0$ is $0/0$, which has no value. A definition that tested $h = 0$ could never describe the very case it was built for.

#### Worked Example: a complete proof

**Claim:** $\displaystyle\lim_{x\to 3}(2x+1) = 7$.

A proof has two phases. **Scratch work** runs backward, from what you want to what you need. The **proof** runs forward, from your choice to the guarantee.

**Phase 1: scratch work (find $\delta$)**

| Step | Algebra | Why this step |
| --- | --- | --- |
| 1 | Want $\lvert(2x+1)-7\rvert < \varepsilon$ | Start at the goal |
| 2 | $\lvert 2x-6\rvert < \varepsilon$ | Simplify inside |
| 3 | $2\lvert x-3\rvert < \varepsilon$ | Expose the input distance, the only thing $\delta$ controls |
| 4 | $\lvert x-3\rvert < \varepsilon/2$ | Divide by 2 (positive, so the direction stays) |

So try $\delta = \varepsilon/2$.

**Phase 2: the proof**

| Line | Statement | Why it is allowed |
| --- | --- | --- |
| 1 | Let $\varepsilon > 0$ be any positive number. | A letter covers every tolerance at once |
| 2 | Choose $\delta = \varepsilon/2$. | It is positive, as required |
| 3 | Suppose $0 < \lvert x-3\rvert < \delta$. | Take any input the window permits |
| 4 | Then $\lvert(2x+1)-7\rvert = 2\lvert x-3\rvert$. | Algebra from the scratch work |
| 5 | $2\lvert x-3\rvert < 2\delta = \varepsilon$. | Use line 3, then line 2 |
| 6 | So $\lvert(2x+1)-7\rvert < \varepsilon$. | This is what the definition asks. ∎ |

(The mark ∎ means "proof finished".) Any smaller $\delta$, such as $\varepsilon/10$, also works, because a narrower window contains only inputs that were already safe.

#### Faded Example: you fill the gaps

> [!question] Complete the proof that $\displaystyle\lim_{x\to 2}(5x-4) = 6$  
> **Scratch:** $\lvert(5x-4) - \square\rvert = \lvert 5x - \square\rvert = \square\,\lvert x-2\rvert$
>
> **Proof:** Let $\varepsilon > 0$. Choose $\delta = \square$. Suppose $0 < \lvert x-2\rvert < \delta$. Then $\lvert(5x-4)-6\rvert = \square < \square = \varepsilon$. ∎

> [!check]- Answer & Why  
> **Scratch:** $\lvert(5x-4)-6\rvert = \lvert 5x-10\rvert = 5\lvert x-2\rvert$.
>
> **Proof:** choose $\delta = \varepsilon/5$. Then $\lvert(5x-4)-6\rvert = 5\lvert x-2\rvert < 5\delta = \varepsilon$.
>
> **Why divide by 5:** the line has slope 5, so it magnifies input error five times. The window must be five times tighter than the tolerance.

#### The pattern behind every straight line

Take $f(x) = mx + b$ with $m \neq 0$, and propose $L = ma + b$:

1. $\lvert (mx+b) - (ma+b)\rvert$
2. $= \lvert mx - ma\rvert$, because the two copies of $b$ cancel.
3. $= \lvert m(x-a)\rvert$, by factoring.
4. $= \lvert m\rvert\,\lvert x-a\rvert$, because multiplying by $m$ scales distance from zero by $\lvert m\rvert$, and a negative sign only flips the side.
5. Choose $\delta = \varepsilon/\lvert m\rvert$. Then the error is less than $\lvert m\rvert\,\delta = \varepsilon$. ∎

If $m = 0$, the output is always $b$, the error is always 0, and any positive $\delta$ works.

#### Misconception 1: "$\delta$ is one small number that works for every $\varepsilon$"

> [!question] Predict  
> For $f(x) = 2x+1$ near 3, someone fixes $\delta = 0.001$ and says it is so small that it handles every tolerance. Is there an $\varepsilon$ that defeats it?

> [!check]- Answer & Why  
> **Refute:** take $\varepsilon = 0.001$ and $x = 3.0009$. The input is inside the window, since its distance from 3 is 0.0009. The output is 7.0018, so the error 0.0018 exceeds the tolerance.
>
> **Repair:** $\delta$ is a **reply** to $\varepsilon$. Give a rule, here $\delta = \varepsilon/2$, that produces a suitable reply for any challenge.
>
> **Boundary:** a constant function is an exception. One $\delta$ serves every $\varepsilon$ there, because its output error is always 0.

#### Misconception 2: "The definition tells you what the limit is"

> [!question] Predict  
> Someone claims $\displaystyle\lim_{x\to3}(2x+1) = 7.01$. The claim survives $\varepsilon = 1$ and $\varepsilon = 0.1$. Is it therefore true?

> [!check]- Answer & Why  
> **Refute:** take $\varepsilon = 0.005$. Whatever $\delta > 0$ is offered, choose $x = 3 - \delta/2$. It lies in the window. Its output is $7 - \delta$, whose distance from 7.01 is $0.01 + \delta$. That exceeds 0.005. No $\delta$ works, so the claim is false.
>
> **Repair:** passing some rounds proves nothing; a true claim must pass **all** of them. Also notice that you had to be **given** 7.01 before you could test it. The definition is a checker for a proposed $L$. You find the candidate by other means, such as the limit algebra you already know.

#### Where this method needs more work

Try the same steps on $f(x) = x^2$ near 3, proposing $L = 9$:

$$
\lvert x^2 - 9\rvert = \lvert x+3\rvert\,\lvert x-3\rvert
$$

The multiplier $\lvert x+3\rvert$ is **not constant**. Writing $\delta = \varepsilon/\lvert x+3\rvert$ is illegal, because $\delta$ must be chosen before $x$. A nonlinear proof first restricts the window so that the multiplier has a fixed ceiling. That extra bounding step is outside this unit: the definition still applies, but the simple recipe $\delta = \varepsilon/\lvert m\rvert$ does not.

The definition also assumes that $f$ has outputs at the inputs near $a$ on both sides. The value at $a$ itself may be anything, or missing.

### Contrasting Cases

All four cases look at inputs near 3.

| Case | Function | Limit at 3 | A valid reply to $\varepsilon$ | What it teaches |
| --- | --- | --- | --- | --- |
| Line | $f(x) = 2x+1$ | 7 | $\delta = \varepsilon/2$ | The reply shrinks with $\varepsilon$ |
| Moved point | $2x+1$ if $x \ne 3$, but value 100 at $x=3$ | 7 | $\delta = \varepsilon/2$ | The value at 3 is ignored |
| Constant | $f(x) = 4$ | 4 | $\delta = 1$ | Error is always 0 |
| **Step (non-example)** | 1 if $x<3$; 3 if $x \ge 3$ | **None** | No reply at $\varepsilon = 1$ | Nearby outputs disagree |

#### Why the step function has no limit

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" width="100%" role="img" aria-label="Step function and an output band that cannot hold both levels (svg_diagram)">  
<title>Step function and an output band that cannot hold both levels (svg_diagram)</title>  
<rect x="60" y="80" width="360" height="80" fill="`#3b82f6`" opacity="0.18" />  
<rect x="195" y="20" width="90" height="200" fill="`#f59e0b`" opacity="0.18" />  
<line x1="60" y1="220" x2="430" y2="220" stroke="currentColor" />  
<line x1="60" y1="220" x2="60" y2="15" stroke="currentColor" />  
<line x1="60" y1="170" x2="235" y2="170" stroke="currentColor" stroke-width="2.5" />  
<circle cx="240" cy="170" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="240" y1="70" x2="420" y2="70" stroke="currentColor" stroke-width="2.5" />  
<circle cx="240" cy="70" r="5" fill="currentColor" />  
<g fill="currentColor" font-size="13">  
<text x="52" y="74" text-anchor="end">3</text>  
<text x="52" y="124" text-anchor="end">2</text>  
<text x="52" y="174" text-anchor="end">1</text>  
<text x="240" y="237" text-anchor="middle">3</text>  
<text x="240" y="257" text-anchor="middle">every window around 3 reaches both levels</text>  
<text x="415" y="124" text-anchor="end">band 2 ± 0.8 misses both</text>  
</g>  
</svg>

The picture shows one guess for $L$. The argument below rules out **every** guess. It is a **proof by contradiction**: assume a limit exists, then reach something impossible.

| Step | Statement | Why |
| --- | --- | --- |
| 1 | Suppose some number $L$ is the limit. | The assumption to be destroyed |
| 2 | Take $\varepsilon = 1$. There must be a suitable $\delta > 0$. | The definition promises a reply |
| 3 | Pick $x_1 = 3-\delta/2$ and $x_2 = 3+\delta/2$. | Both lie in the window, on opposite sides |
| 4 | Outputs are 1 and 3, so $\lvert 1-L\rvert < 1$ and $\lvert 3-L\rvert < 1$. | The promise covers both inputs |
| 5 | $2 = \lvert(3-L)+(L-1)\rvert \le \lvert 3-L\rvert + \lvert L-1\rvert$ | Triangle inequality |
| 6 | The right side is less than $1+1 = 2$, giving $2 < 2$. | Impossible |

So no $L$ exists. A larger tolerance such as $\varepsilon = 5$ *can* be met (with $L = 2$), but **one unbeatable $\varepsilon$ is enough** to sink a proposed limit.

### Exit Check (Unassisted Production)

Close the sections above. Write your answers before opening any key.

> [!question] 1. Mechanism recall  
> Write the definition of $\displaystyle\lim_{x\to a}f(x) = L$ from memory. Then explain (i) why $\varepsilon$ is chosen before $\delta$, (ii) why $\delta$ cannot depend on $x$, and (iii) what "$0 <$" does.

> [!check]- Answer & Why  
> For every $\varepsilon > 0$ there is a $\delta > 0$ such that $0<\lvert x-a\rvert<\delta$ implies $\lvert f(x)-L\rvert<\varepsilon$.
>
> (i) The required closeness depends on how strict the tolerance is. (ii) One window must protect **all** the inputs inside it, so it has to exist before any particular input is picked. (iii) It excludes $x=a$, because a limit concerns nearby behavior, and the formula may have no value at $a$.

> [!question] 2. Discrimination  
> Decide each case and justify it.
>
> - (a) $p(x) = x+2$ for $x \ne 5$, and $p(5) = 0$. What is the limit at 5?
> - (b) $q(x) = -2$ for $x<0$, and $q(x) = 2$ for $x \ge 0$. Is there a limit at 0?
> - (c) For the same $q$, is there a limit at 1?
> - (d) To prove $\displaystyle\lim_{x\to2}(4x-3)=5$, a student chooses $\delta = \varepsilon/2$. Does that choice work?

> [!check]- Answer & Why
>
> - (a) **7**, with $\delta = \varepsilon$: for $x\ne5$, $\lvert(x+2)-7\rvert = \lvert x-5\rvert$. The value $p(5)=0$ is never tested.
> - (b) **No.** Take $\varepsilon=2$. Every window holds outputs $-2$ and $2$, which are 4 apart. Both within 2 of $L$ would give $4 \le \lvert 2-L\rvert+\lvert L+2\rvert < 4$, which is impossible.
> - (c) **Yes, 2.** With $\delta = 1$, the inputs satisfy $0<x<2$, where every output is 2. A step elsewhere in the graph does not matter.
> - (d) **No.** Take $\varepsilon = 1$ and $x = 2.4$. The distance 0.4 is inside $\delta = 0.5$, but the output 6.6 misses 5 by 1.6. The slope is 4, so $\delta = \varepsilon/4$ works.

> [!question] 3. Novel transfer  
> A tank holds $V(t) = 50 - 4t$ liters after $t$ minutes. Prove that $\displaystyle\lim_{t\to5}V(t) = 30$. Then say how accurately you must time the 5-minute mark to guarantee a volume less than 0.2 liters from 30.

> [!check]- Answer & Why  
> **Scratch:** $\lvert(50-4t)-30\rvert = \lvert 20-4t\rvert = \lvert -4(t-5)\rvert = 4\lvert t-5\rvert$.
>
> **Proof:** Let $\varepsilon>0$ and choose $\delta=\varepsilon/4$. If $0<\lvert t-5\rvert<\delta$, then $\lvert V(t)-30\rvert = 4\lvert t-5\rvert < 4\delta = \varepsilon$. ∎
>
> **Timing:** $\delta = 0.2/4 = 0.05$ minutes, which is 3 seconds.
>
> **Why the negative slope causes no trouble:** it sets the direction of the change, while the size of the error depends only on $\lvert -4\rvert = 4$.

> [!question] 4. Spiral link: the speedometer  
> Position is $s(t) = t^2$. The average rate between times 3 and $3+h$ is $\dfrac{(3+h)^2 - 9}{h}$. Prove that its limit as $h\to0$ is 6. Where does your proof need $h \ne 0$?

> [!check]- Answer & Why  
> **Simplify:** for $h\ne0$,
>
> $$
> \frac{(3+h)^2-9}{h} = \frac{9+6h+h^2-9}{h} = \frac{h(6+h)}{h} = 6+h.
> $$
>
> **Proof:** Let $\varepsilon>0$ and choose $\delta=\varepsilon$. If $0<\lvert h-0\rvert<\delta$, then
>
> $$
> \left\lvert\frac{(3+h)^2-9}{h}-6\right\rvert = \lvert h\rvert < \delta = \varepsilon. \;∎
> $$
>
> **Where $h\ne0$ matters:** cancelling $h$ is legal only then, and the "$0<$" in the definition supplies exactly that. The table of shrinking intervals suggested 6; this proof establishes it for every tolerance. Although the position formula involves a square, the average rate simplifies to a straight-line expression in $h$, so the linear method works.

### Retention Anchors

**Primitives**

- $\varepsilon$: allowed output error. $\delta$: input closeness that guarantees it.
- $0<\lvert x-a\rvert<\delta$: near $a$, but not $a$.

**Causal edges**

- Stricter $\varepsilon$ → usually a smaller $\delta$.
- Line of slope $m \ne 0$ → input error is scaled by $\lvert m\rvert$ → choose $\delta = \varepsilon/\lvert m\rvert$.
- Outputs that stay far apart in every window → some $\varepsilon$ cannot be met → no limit.
- Non-constant multiplier → bound it first, then choose $\delta$.

**Refuted misconceptions**

- ~~One tiny $\delta$ serves every $\varepsilon$.~~ $\delta$ is a reply to $\varepsilon$ (constant functions are a special case).
- ~~The definition finds the limit.~~ It tests a proposed one.
- ~~Passing a few tolerances is enough.~~ A limit must pass all of them.

**One-line recall:** *Any tolerance, some window, every nearby input except the point itself.*
