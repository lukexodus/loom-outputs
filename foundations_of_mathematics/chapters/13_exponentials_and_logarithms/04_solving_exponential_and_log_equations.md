## Solving Exponential and Log Equations

### Advance Organizer

**Goal.** Solve equations where the unknown sits in an *exponent* (such as $3^x = 8$) or inside a *logarithm* (such as $\log(x) + \log(x-3) = 1$). You also learn to decide which answers are allowed.

**Two quick refreshers.**

- *From the log laws (ch13.it03):* $\log(b^x) = x\log b$, $\log(MN) = \log M + \log N$, and a log asks "what exponent?"
- *From linear equations (ch03.it02):* you solve by undoing operations from the outside in, doing the same thing to both sides.

**Words used here.** In $b^x$, $b$ is the **base** and $x$ is the **exponent**. In $\log_b(A)$, the quantity $A$ is the **argument**. A bare $\log$ means base 10, as on a calculator. Everything below works the same in any base.

**Three new tools:**

1. **Matching bases:** write both sides as powers of one base, then compare exponents.
2. **Taking logs of both sides:** apply a log to both sides so the exponent can be brought down.
3. **Domain check:** before trusting an answer, confirm every log argument in the *original* equation is positive.

**Use this when** the unknown is trapped in an exponent or in a log argument, where ordinary linear steps cannot reach it.

> [!question] Entry Prediction  
> (a) Without a calculator, $2^x = 8$ has the answer $x = 3$. Between which two whole numbers is the answer to $2^x = 7$?
>
> (b) A student solves $\log(x) + \log(x-3) = 1$ and gets two candidates, $x = 5$ and $x = -2$. Before reading on, what do you think happens if you substitute $x = -2$ into the *original* equation?

> [!check]- Answer & Why  
> (a) Between 2 and 3. Since $2^2 = 4$ and $2^3 = 8$, and powers of 2 grow steadily, 7 sits between them. No whole number works, so we need a tool that can return a non-whole exponent. That tool is the log, the inverse of the exponential.
>
> (b) You would need $\log(-2)$ and $\log(-5)$, and neither exists. A log's argument must be positive, so $x = -2$ cannot be a solution. This is the same pattern as extraneous solutions in rational and radical equations: a step can create candidates the original equation never allowed.

### Conceptual Why + Worked Example

**From concrete to picture.** Here is a table of $2^x$.

| $x$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| $2^x$ | 1 | 2 | 4 | 8 | 16 |

Each output appears exactly once, so the exponential is **one-to-one**. Because of that, two powers of the same base can be equal only if their exponents are equal:

$$
b^m = b^n \iff m = n \quad (b>0,\ b\neq 1).
$$

This is the reason **matching bases** works, and it runs in both directions, so no solutions are lost or invented.

When bases cannot be matched (like $2^x = 7$), we apply a log to both sides. This is "do the same thing to both sides," and it is reversible as long as both sides are positive. A power is always positive, so that holds. Then the power law $\log(b^x) = x\log b$ drops the exponent down to ground level, where linear steps work.

The flow below shows how the tools fit together.

```mermaid
flowchart TD
  A["Exponential equation: unknown in an exponent"] --> B["Isolate the power on one side"]
  B --> C{"Can both sides be written with the same base?"}
  C -- "yes" --> D["Match bases: set the exponents equal"]
  C -- "no" --> E["Take log of both sides; bring the exponent down"]
  D --> F["Solve the resulting linear or quadratic equation"]
  E --> F
  G["Log equation: unknown inside a log"] --> H["Write the domain: every argument must be positive"]
  H --> I["Combine into one log; rewrite as an exponential"]
  I --> F
  F --> J["Domain check, then substitute back into the original"]
```

#### Worked Example 1: Matching bases

Solve $4^{x+1} = 8^{2x-3}$.

1. **Rewrite both sides with base 2**, since $4 = 2^2$ and $8 = 2^3$. *Reason: we can only compare exponents once the bases are identical.*

   $$
   (2^2)^{x+1} = (2^3)^{2x-3}
   $$
2. **Apply power of a power.** *Reason: $(b^m)^n = b^{mn}$.*

   $$
   2^{2x+2} = 2^{6x-9}
   $$
3. **Set the exponents equal.** *Reason: one-to-one, so equal powers of 2 force equal exponents.*

   $$
   2x + 2 = 6x - 9
   $$
4. **Solve the linear equation.** *Reason: collect the unknown on one side.*

   $$
   11 = 4x \implies x = \tfrac{11}{4}
   $$
5. **Verify.** $4^{3.75} = 2^{7.5}$ and $8^{2.5} = 2^{7.5}$. ✓

#### Worked Example 2: Taking logs of both sides

Solve $5\cdot 3^x = 40$.

1. **Isolate the power first.** *Reason: undo operations from the outside in. The multiplication by 5 is the outermost operation.*

   $$
   3^x = 8
   $$
2. **Match bases?** 8 is not a power of 3, so no. Take $\log$ of both sides. *Reason: both sides are positive, so this is a legal, reversible move.*

   $$
   \log(3^x) = \log 8
   $$
3. **Bring the exponent down.** *Reason: power law.*

   $$
   x\log 3 = \log 8
   $$
4. **Divide by $\log 3$.** *Reason: $\log 3 \approx 0.477 \neq 0$, so the division is legal.*

   $$
   x = \frac{\log 8}{\log 3} \approx \frac{0.9031}{0.4771} \approx 1.893
   $$
5. **Reasonableness.** It lies between 1 and 2, and indeed $3^1 = 3 < 8 < 9 = 3^2$. ✓

#### Worked Example 3: A log equation and the domain check

Solve $\log(x) + \log(x-3) = 1$.

1. **Write the domain first.** *Reason: the original equation needs $x > 0$ and $x - 3 > 0$, which together mean $x > 3$.*
2. **Combine.** *Reason: product law, $\log M + \log N = \log(MN)$.*

   $$
   \log\big(x(x-3)\big) = 1
   $$
3. **Rewrite as an exponential.** *Reason: a log is an exponent, so $\log A = 1$ means $A = 10^1$.*

   $$
   x(x-3) = 10
   $$
4. **Make it a quadratic and factor.** *Reason: zero product property.*

   $$
   x^2 - 3x - 10 = 0 \implies (x-5)(x+2) = 0
   $$
5. **Domain check.** $x = 5$ satisfies $x>3$. Keep it. $x = -2$ does not. Reject it.
6. **Verify.** $\log 5 + \log 2 = \log 10 = 1$. ✓

**Why $-2$ appeared at all.** Step 2 merged two logs into one. The single log $\log(x(x-3))$ is defined for $x=-2$, since $(-2)(-5) = 10 > 0$. The merged equation is therefore *wider* than the original, as with squaring or clearing denominators. This is why the domain is written *before* any merging.

### Faded Example

Solve $\log_2(x) + \log_2(x-2) = 3$. Fill in each blank.

> [!question]
>
> 1. **Domain:** $x > 0$ and $x - 2 > 0$, so $x > \_\_\_$.
> 2. **Combine:** $\log_2\big(x(x-2)\big) = 3$.
> 3. **Rewrite as an exponential:** $x(x-2) = 2^3 = \_\_\_$.
> 4. **Quadratic:** $x^2 - 2x - \_\_\_ = 0$, which factors as $(x - \_\_\_)(x + \_\_\_) = 0$.
> 5. **Domain check:** which candidate survives, and why is the other rejected?
> 6. **Verify** the survivor in the original equation.

> [!check]- Answer & Why
>
> 1. $x > 2$, because both arguments must be positive and the stricter condition wins.
> 2. (given)
> 3. $2^3 = 8$, because $\log_2 A = 3$ means $A = 2^3$.
> 4. $x^2 - 2x - 8 = 0$, which factors as $(x-4)(x+2) = 0$, giving $x = 4$ or $x = -2$.
> 5. $x = 4$ satisfies $x>2$. $x = -2$ fails, since it makes $\log_2(-2)$ appear in the original.
> 6. $\log_2 4 + \log_2 2 = 2 + 1 = 3$. ✓
>
> The domain from step 1 is what makes step 5 a quick comparison instead of a search for what went wrong.

### Boundary Conditions & Failure Modes

**1. The "log of a sum" trap.** A tempting move is to write

$$
\log(2^x + 1) \overset{?}{=} x\log 2.
$$

This is false. The power law applies only when the *entire argument* is a single power, as in $\log(2^x)$. Here the argument is a *sum*, and logs do not split sums. This is the same family of mistake as cancelling terms instead of factors.

*Counterexample (a single case is enough):* at $x = 1$, the left side is $\log 3 \approx 0.477$ and the right side is $\log 2 \approx 0.301$.

*Correct approach:* isolate the power first. For $2^x + 1 = 9$, subtract 1 to get $2^x = 8$, then $x = 3$.

**2. A power can never equal a non-positive number.** $2^x = -4$ and $5^x = 0$ have **no solution**. Taking a log would require $\log(-4)$ or $\log 0$, so the equation is a contradiction.

**3. Hidden division by zero.** When you divide by $\log b$, you need $\log b \neq 0$. Bases are always positive and not equal to 1, so this is safe. But $1^x = 5$ is not a legitimate exponential equation, since $1^x$ is always 1.

**4. Hidden quadratics (spiral link to radical and hidden-quadratic equations).** In $4^x - 3\cdot 2^x - 4 = 0$, notice $4^x = (2^x)^2$. Let $u = 2^x$:

$$
u^2 - 3u - 4 = 0 \implies (u-4)(u+1) = 0.
$$

Now $2^x = 4$ gives $x = 2$. But $2^x = -1$ is impossible by failure mode 2. This is another extraneous candidate, rejected for the same reason as before.

**5. Rounding too early.** Keep the exact form, such as $\dfrac{\log 8}{\log 3}$, until the last step.

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Unassisted problem.** Solve $\log(x+1) + \log(x-2) = 1$. Write the domain first, state a reason for each step, and verify.

> [!check]- Answer & Why
>
> 1. **Domain:** $x + 1 > 0$ and $x - 2 > 0$, so $x > 2$.
> 2. **Combine:** $\log\big((x+1)(x-2)\big) = 1$.
> 3. **Exponential form:** $(x+1)(x-2) = 10$, so $x^2 - x - 2 = 10$, so $x^2 - x - 12 = 0$.
> 4. **Factor:** $(x-4)(x+3) = 0$, so $x = 4$ or $x = -3$.
> 5. **Domain check:** $x = 4 > 2$ is kept. $x = -3$ is rejected, since it makes $\log(-2)$ and $\log(-5)$ appear.
> 6. **Verify:** $\log 5 + \log 2 = \log 10 = 1$. ✓
>
> The answer is $x = 4$. The rejected value comes from the quadratic step, which allows more inputs than the original equation did.

> [!question]  
> **Transfer (novel case).** Solve $3^x = 2^{x+1}$. Here the unknown is in the exponent on *both* sides, and the bases cannot be matched. Give an exact answer and a decimal approximation.

> [!check]- Answer & Why
>
> 1. Both sides are positive, so take $\log$ of both sides: $x\log 3 = (x+1)\log 2$.
> 2. Distribute: $x\log 3 = x\log 2 + \log 2$.
> 3. Collect the unknown on one side: $x\log 3 - x\log 2 = \log 2$.
> 4. Factor out the repeated target: $x(\log 3 - \log 2) = \log 2$.
> 5. Divide, noting $\log 3 - \log 2 = \log 1.5 \neq 0$: $x = \dfrac{\log 2}{\log 3 - \log 2} \approx \dfrac{0.3010}{0.1761} \approx 1.71$.
> 6. **Verify:** $3^{1.71} \approx 6.5$ and $2^{2.71} \approx 6.5$. ✓
>
> After the logs are taken, this is just a linear equation with the "numbers" $\log 2$ and $\log 3$. The earlier skills of collecting the unknown and factoring out a repeated target carry over directly.

### Retention Anchors

**Decision triggers**

| You see... | Do this |
| --- | --- |
| Unknown in an exponent, and both sides are powers of one base | **Match bases**, set exponents equal |
| Unknown in an exponent, bases cannot match | **Isolate the power**, then **take logs of both sides** |
| Unknown on both sides in exponents | Take logs, distribute, collect, **factor out the unknown** |
| Unknown inside a log argument | **Write the domain first**, combine, rewrite as an exponential |
| Equation looks like $u^2 + bu + c = 0$ in disguise | Substitute $u = b^x$, solve, then reject any $u \le 0$ |

**Invariants (always true)**

- A power $b^x$ with $b > 0$ is always positive.
- A log's argument must be positive, and this is checked in the **original** equation.
- Taking logs of both sides is reversible only when both sides are positive.
- Equal powers of the same base have equal exponents.

**Common error traps**

- $\log(2^x + 1) \neq x\log 2$. Isolate the power before taking logs.
- Merging logs can *add* invalid answers, so check the domain before merging and again after solving.
- Do not round partway through. Keep exact logs until the end.
