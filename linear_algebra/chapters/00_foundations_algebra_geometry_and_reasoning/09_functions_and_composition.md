## Functions and Composition

### Advance Organizer

You have been using *placeholders* (variables like $x$) and *rules* (like "multiply by 2, then add 3"). Later in this course, a matrix will act as a rule that takes in a vector and gives back another vector, and you will often apply one such rule right after another. Before that, you need to be certain about one thing: **when two rules are applied in a row, which one acts first, and does the order matter?**

Quick refresher from the Variables, Powers, and Distribution unit: a variable stands in for a number, a power like $x^2$ means "$x$ times $x$," and distribution lets you write $2(x+3)$ as $2x + 6$.

This unit introduces three ideas:

1. **Function:** a rule that turns an input into an output.
2. **Composition:** feeding the output of one function in as the input of another.
3. **Order of composition:** which function touches the input first, and why swapping them can change the answer.

> [!question] Entry Prediction  
> Two machines sit on a table. Machine D **doubles** whatever you give it. Machine A **adds 3** to whatever you give it. You drop the number 5 into D, then drop D's result into A. A friend does it the other way: 5 into A first, then A's result into D. Do you expect both of you to end with the same number? Commit to a guess (same or different) before opening the answer.
>
> > [!check]- Answer & Why  
> > **Different.** You get $5 \to 10 \to 13$. Your friend gets $5 \to 8 \to 16$. Doubling after adding 3 doubles the 3 as well, but adding 3 after doubling leaves the 3 alone. The order changed what the second machine received, so the final answer changed.

### Intuition to Formalism (Concreteness Fading)

**Step 1: Concrete.** A function is a machine with one input slot and one output slot. Put in one number, get out exactly one number. Put in the same number again, and you get the same output again.

**Step 2: Representational.** Here is the earlier experiment as a trace, with each machine given a letter name:

| Stage | Order "D then A" | Order "A then D" |
| --- | --- | --- |
| Start | 5 | 5 |
| First machine | double: 10 | add 3: 8 |
| Second machine | add 3: **13** | double: **16** |

```mermaid
flowchart LR
  S1["input 5"] --> D1["double"] --> M1["10"] --> A1["add 3"] --> E1["13"]
  S2["input 5"] --> A2["add 3"] --> M2["8"] --> D2["double"] --> E2["16"]
```

**Step 3: Abstract.** Mathematicians name functions with letters and write the rule using a placeholder:

$$
f(x) = 2x \qquad g(x) = x + 3
$$

Read $f(x)$ aloud as "**f of x**." It does **not** mean $f$ times $x$. It means "run the rule named $f$ on the input $x$." To evaluate $f(5)$, replace the placeholder with 5 everywhere: $f(5) = 2 \cdot 5 = 10$.

**Composition** means using one function's output as the next function's input. We write it by nesting:

$$
f(g(x))
$$

Read it as "f of (g of x)." The rule is: **evaluate the innermost parentheses first.** The function nearest the input touches the input first.

So $f(g(5))$ means: compute $g(5) = 8$, then compute $f(8) = 16$. That matches your friend's run above.

### First-Principles Mechanism & Misconceptions

**Why the inside goes first.** A function cannot run until it has an input. In $f(g(5))$, the machine $f$ is waiting for a number, and the only way to produce that number is to finish evaluating $g(5)$. The nesting is a dependency: $f$'s input *is* the result of $g$.

```mermaid
flowchart LR
  X["x"] -->|"input to g"| G["g runs first"]
  G -->|"g(x) becomes the input of f"| F["f runs second"]
  F --> R["f(g(x))"]
```

**Boundary condition.** The output of the inner function must be something the outer function accepts. Let $h(x) = \dfrac{12}{x}$ and $g(x) = x - 4$. Then $g(4) = 0$, and $h(0) = \dfrac{12}{0}$ has no value. The machine $h$ refuses a 0 input. So $h(g(4))$ is undefined, even though $g(4)$ and $h(\text{other numbers})$ are fine on their own.

**Misconception: predict, refute, repair.**

> [!question] Predict  
> A learner says: "In $f(g(x))$, the function $f$ acts first, because $f$ is written first." With $f(x) = 2x$ and $g(x) = x + 3$, what number would this learner compute for $f(g(5))$, and what is the correct value?
>
> > [!check]- Answer & Why  
> > The learner would double 5 first (getting 10), then apply $g$ (getting 13). The correct value is **16**.
> >
> > **Refute:** $f$ cannot act first, because $f$'s input slot is filled by $g(5)$, and that number does not exist until $g$ has run. Left-to-right *writing* order is not the same as *time* order.
> >
> > **Repair:** Read composition from the inside out. The function closest to $x$ acts first, and the one on the outside acts last.

### Worked Examples

**Worked Example 1 (numbers).** Let $f(x) = x^2$ and $g(x) = x + 1$. Compute $f(g(3))$ and $g(f(3))$.

*Compute $f(g(3))$:*

1. Innermost first: $g(3) = 3 + 1 = 4$. (Substitute 3 for the placeholder in $g$'s rule.)
2. That 4 is now the input to $f$: $f(4) = 4^2 = 16$.

*Compute $g(f(3))$:*

1. Innermost first: $f(3) = 3^2 = 9$.
2. That 9 is now the input to $g$: $g(9) = 9 + 1 = 10$.

Result: $f(g(3)) = 16$ but $g(f(3)) = 10$. The order changed the answer.

**Worked Example 2 (placeholder).** Let $f(x) = 2x$ and $g(x) = x + 3$. Find a formula for each composition.

*Find $f(g(x))$:*

1. Replace $g(x)$ by its rule: $f(g(x)) = f(x + 3)$.
2. $f$'s rule says "double the input." The input here is the whole expression $x + 3$, so we must double all of it: $2(x + 3)$.
3. Distribute: $2x + 6$.

*Find $g(f(x))$:*

1. Replace $f(x)$ by its rule: $g(f(x)) = g(2x)$.
2. $g$'s rule says "add 3 to the input": $2x + 3$.

Result: $f(g(x)) = 2x + 6$ and $g(f(x)) = 2x + 3$. The two formulas are different. Check by substitution at $x = 5$: $2(5) + 6 = 16$ ✓ and $2(5) + 3 = 13$ ✓, matching the machines.

### Faded Examples

**Faded Example 1 (numbers).** Let $f(x) = 3x$ and $g(x) = x - 2$. Compute $f(g(4))$ and $g(f(4))$.

*Given:* $g(4) = 4 - 2 = 2$, so $f(g(4)) = f(2) = \_\_$.

> [!question] Finish the first composition, then do $g(f(4))$ yourself.
>
> > [!check]- Answer & Why  
> > $f(2) = 3 \cdot 2 = 6$, so $f(g(4)) = 6$.
> >
> > For the other order, the inside is $f(4) = 3 \cdot 4 = 12$. That 12 feeds $g$: $g(12) = 12 - 2 = 10$. So $g(f(4)) = 10$.
> >
> > The outputs differ (6 versus 10) because subtracting 2 *before* tripling shrinks what gets tripled, while subtracting 2 *after* tripling does not.

**Faded Example 2 (placeholder).** Let $f(x) = x^2$ and $g(x) = x - 2$.

*Given:* $f(g(x)) = f(x - 2) = (x - 2)^2 = (x - 2)(x - 2)$.

> [!question] Expand $(x-2)(x-2)$ using distribution and like terms. Then find $g(f(x))$ and say whether the two formulas agree.
>
> > [!check]- Answer & Why  
> > Distribute: $(x-2)(x-2) = x \cdot x - 2x - 2x + 4 = x^2 - 4x + 4$. So $f(g(x)) = x^2 - 4x + 4$.
> >
> > For the other order: $g(f(x)) = g(x^2) = x^2 - 2$.
> >
> > They disagree. Squaring after subtracting squares the 2 along with $x$ (creating the $-4x$ and $+4$ terms), but subtracting after squaring touches only the final number.

### Contrasting Cases

| Case | $f$ | $g$ | $f(g(x))$ | $g(f(x))$ | Same? |
| --- | --- | --- | --- | --- | --- |
| A | $2x$ | $x + 3$ | $2x + 6$ | $2x + 3$ | No |
| B | $x + 3$ | $x + 5$ | $(x+5)+3 = x + 8$ | $(x+3)+5 = x + 8$ | **Yes** |
| C | $x^2$ | $x + 1$ | $(x+1)^2 = x^2 + 2x + 1$ | $x^2 + 1$ | No |
| **Not composition** | $2x$ | $x + 3$ | $f(x) \cdot g(x) = 2x(x+3) = 2x^2 + 6x$ | (nothing is fed forward) | n/a |

**What to notice:**

- **Case B** shows order is not *always* important. Both steps only add a number, and adding numbers in either order gives the same total. So the safe claim is "the order *can* matter," not "it always does."
- **Cases A and C** show the typical situation: one step (doubling, squaring) acts on whatever the other step added, so the order changes what it acts on.
- The **non-example** multiplies the two outputs, both computed from the *same* $x$. Nothing is fed from one function to the other, so it is not composition. The test is: *does one function's output become the other's input?*

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Explain in your own words why, in $f(g(7))$, the function $g$ must run before $f$. Then compute $f(g(7))$ for $f(x) = x - 5$ and $g(x) = 2x$.
>
> > [!check]- Answer & Why  
> > $f$ needs an input, and its input is the *result* of $g(7)$, which does not exist until $g$ finishes. Compute $g(7) = 14$, then $f(14) = 14 - 5 = 9$.
> >
> > Running $f$ first would give $f(7) = 2$ and then $g(2) = 4$, which is the value of $g(f(7))$, a different composition.

> [!question] Discrimination  
> Let $f(x) = x + 1$ and $g(x) = 2x$. Which expression equals $2x + 2$, and which equals $2x + 1$: $f(g(x))$ or $g(f(x))$? Which of the following is *not* a composition: $f(g(x))$, $g(f(x))$, $f(x) \cdot g(x)$?
>
> > [!check]- Answer & Why  
> > $f(g(x)) = f(2x) = 2x + 1$. $g(f(x)) = g(x + 1) = 2(x + 1) = 2x + 2$.
> >
> > The product $f(x) \cdot g(x)$ is not a composition. Both functions get the same input $x$, and neither output is fed into the other.

> [!question] Novel transfer  
> A store sells an item at half price, and then adds a flat $10 shipping fee. Let $h(p) = \dfrac{p}{2}$ (halving) and $s(p) = p + 10$ (adding shipping). For an item with list price $p = 40$, write the total cost using $h$ and $s$ in one nested expression, and compute it. Then compute the total if the order of the two steps were reversed, and say which scenario the shopper would prefer.
>
> > [!check]- Answer & Why  
> > "Half price, *then* shipping" means $h$ acts first, so the expression is $s(h(40))$. Compute $h(40) = 20$, then $s(20) = 30$. The total is **$30**.
> >
> > Reversed order: $h(s(40)) = h(50) = 25$, a total of **$25**. The shopper would prefer this one, because the shipping fee also gets halved.
> >
> > Note that the step described *first* in words is the *innermost* function in the written expression.

> [!question] Spiral link (variables, powers, distribution)  
> Let $f(x) = 3x$ and $g(x) = x^2$. Find formulas for $f(g(x))$ and $g(f(x))$, simplifying each. How do the two results differ?
>
> > [!check]- Answer & Why  
> > $f(g(x)) = f(x^2) = 3x^2$: square first, then triple.
> >
> > $g(f(x)) = g(3x) = (3x)^2 = (3x)(3x) = 9x^2$: triple first, then square.
> >
> > The second is 3 times larger than the first for every $x$ except 0. When the tripling happens *inside* the square, the 3 gets squared too (becoming 9). When it happens *outside*, the 3 stays 3.

### Retention Anchors

**Primitives**

- A function is a rule with one input and one output, and the same input always gives the same output.
- $f(x)$ reads "f of x." It is *not* $f$ times $x$.
- Composition $f(g(x))$ means: run $g$ on $x$, then run $f$ on that result.

**Causal edges**

- The nesting is a dependency. $f$ cannot run until its input exists, and that input is $g(x)$, so the inner function runs first.
- The order matters because the second function acts on whatever the first one produced. Different intermediate values lead to different final values.
- The inner output must be acceptable to the outer function (for example, $\frac{12}{0}$ is refused).

**Refuted misconceptions**

- *"The function written first acts first."* False. Read from the inside out.
- *"Order never matters."* False in general. It matters in Cases A and C, and it does not matter in Case B, where both steps only add.
- *"Two functions applied to the same input is composition."* False. Composition requires one output to become the other's input.
