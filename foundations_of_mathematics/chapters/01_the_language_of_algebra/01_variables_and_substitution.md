## Variables and Substitution

### Advance Organizer

Everything you have done so far used specific numbers: $7 + 5$, $(-3)^2$, $\frac{2}{3} \cdot \frac{9}{4}$. Algebra needs to describe a *pattern that works for many numbers at once*, such as "double a number and add one" or "the cost of any number of tickets."

This unit gives you the tool for that. A **variable** is a letter that stands in for a number we have not pinned down. **Substitution** is replacing the letter with a chosen value so you can work out a single number. Later units rely on this: rearranging, solving, and the functions of calculus all assume you can put a number, or a whole expression, into a letter and predict the result.

**Quick refresher (from Powers, Grouping, and Order of Operations):** parentheses are done first, then powers, then multiplication and division, then addition and subtraction. Parentheses make whatever is inside act as one quantity.

Two pieces of vocabulary:

- **Evaluate** means "work out the single number an expression gives."
- Writing a number right next to a letter, like $3n$, means multiplication: $3n$ is $3 \cdot n$. (Two digits side by side like $35$ mean thirty-five, not $3 \cdot 5$, so a number next to a number is never multiplication.)

---

> [!question] Entry Prediction  
> A rule machine takes any input number, **multiplies it by 3**, then **adds 2**.
>
> 1. What does it output for the input $5$? For $10$?
> 2. Without knowing the input, how could you *write down* the output?
>
> Commit to your answers before reading on.
>
> > [!check]- Answer & Why
> >
> > 1. For $5$: $3 \cdot 5 = 15$, then $15 + 2 = 17$. For $10$: $30 + 2 = 32$.
> > 2. Pick a letter, say $n$, for the unknown input. The output is $3n + 2$.
> >
> > The *same instructions* produced both results, and only the input changed. The letter $n$ records the instructions while leaving the input open.

---

### Intuition to Formalism (Concreteness Fading)

**Concrete: the machine.** Picture the rule machine as a slot with a hole in it:

$$
3 \cdot (\;\square\;) + 2
$$

You drop a number into the hole and the machine finishes the arithmetic. A letter is just a name for the hole.

**Representational: a table.** Each row feeds a different input into the same machine.

| Input $n$ | Replace the hole | Arithmetic | Output |
| --- | --- | --- | --- |
| $5$ | $3(5) + 2$ | $15 + 2$ | $17$ |
| $10$ | $3(10) + 2$ | $30 + 2$ | $32$ |
| $-4$ | $3(-4) + 2$ | $-12 + 2$ | $-10$ |
| $0$ | $3(0) + 2$ | $0 + 2$ | $2$ |

The middle column is always the original with **parentheses around the inserted value**.

```mermaid
flowchart TD
    A["Expression with a letter: 3n + 2"] --> B["Choose a value for the letter: 5"]
    B --> C["Replace EVERY copy of the letter with the value in parentheses: 3(5) + 2"]
    C --> D["Apply order of operations: parentheses, powers, multiplication, addition"]
    D --> E["One number: 17"]
```

**Abstract: the rule.**

> **Substitution rule.** To substitute a value for a letter, replace *every* copy of that letter with the value written inside parentheses. Then evaluate using the order of operations.

The value can be a signed number, a fraction, or a whole expression. The parentheses are what let you treat the inserted value as one unit, which is the job grouping symbols already did for you.

#### Worked Example 1: a positive number

Evaluate $3n + 2$ for $n = 5$.

1. Replace $n$ with $(5)$: $\;3(5) + 2$. *Why:* the parentheses mean "$5$ is one quantity being multiplied by $3$."
2. Multiplication comes before addition: $\;15 + 2$.
3. Add: $\;17$.

#### Worked Example 2: a negative number

Evaluate $4 - 2m$ for $m = -3$.

1. Replace $m$ with $(-3)$: $\;4 - 2(-3)$. *Why:* without parentheses we would have written $4 - 2-3$, which is a different calculation.
2. Multiplication first: $2(-3) = -6$, so $\;4 - (-6)$.
3. Subtracting is adding the opposite: $\;4 + 6 = 10$.

#### Worked Example 3: a whole expression goes in

Substitute $x = (t + 1)$ into $x^2 + 2x$.

1. Replace *both* copies of $x$: $\;(t+1)^2 + 2(t+1)$.
2. The parentheses matter. Writing $t + 1^2$ would square only the $1$, because powers come before addition.
3. We stop here. The goal is to place the expression correctly, not to simplify it.

*Check:* with $t = 2$ we have $x = 3$, and $x^2 + 2x = 9 + 6 = 15$. Computing $(2+1)^2 + 2(2+1) = 9 + 6 = 15$ agrees.

---

#### Your turn (faded steps)

> [!question] Faded Example A  
> Evaluate $2a^2 - a$ for $a = -3$. Fill the blanks:
>
> 1. Replace: $\;2(\_\_)^2 - (\_\_)$
> 2. Power first: $\;2(\_\_) - (-3)$
> 3. Multiply, then subtract the negative: $\;\_\_ + \_\_ = \_\_$
>
> > [!check]- Answer & Why
> >
> > 1. $2(-3)^2 - (-3)$
> > 2. $(-3)^2 = 9$, so $2(9) - (-3)$
> > 3. $18 + 3 = 21$
> >
> > The power happens before the multiplication by $2$. Because $-3$ is inside parentheses, the whole $-3$ is squared and the result is positive $9$. The last step uses "subtracting is adding the opposite."

> [!question] Faded Example B  
> Evaluate $\dfrac{p+q}{p-q}$ for $p = 1$ and $q = -3$. Do all the steps yourself, remembering that the fraction bar groups the top and the bottom.
>
> > [!check]- Answer & Why  
> > Replace: $\dfrac{(1)+(-3)}{(1)-(-3)}$. Top: $1 + (-3) = -2$. Bottom: $1 - (-3) = 1 + 3 = 4$. So the value is $\dfrac{-2}{4} = -\dfrac{1}{2}$.
> >
> > The fraction bar acts like parentheses around the top and the bottom, so each is finished before dividing. The reduction uses the common factor $2$.

---

### First-Principles Mechanism & Misconceptions

**Why a letter works.** A variable is a *number whose value has not been announced yet*. Every rule you know for numbers (sign rules, order of operations, reducing fractions) applies to the letter because whatever number arrives will obey them. Substitution simply announces the number.

**Boundary condition 1: one letter, one value.** Inside a single evaluation, every copy of the same letter takes the same value. In $x + x$ with $x = 5$ both copies are $5$, giving $10$.

**Boundary condition 2: some replacements break the expression.** In $\dfrac{6}{x}$, the replacement $x = 0$ gives $\dfrac{6}{0}$, which is undefined because division by zero is undefined. A letter can take any number *for which the expression still makes sense*.

#### Expression versus equation

|  | Expression | Equation |
| --- | --- | --- |
| Example | $3n + 2$ | $3n + 2 = 17$ |
| What it is | A phrase that *names a number* once the letters are filled | A claim that two expressions have the same value |
| What you can do | **Evaluate** it | **Check** whether the claim holds for a chosen value |

For $n = 5$: $3(5) + 2 = 17$ holds. For $n = 4$: $3(4) + 2 = 14$, which is not $17$, so the claim fails. An equation can hold for some replacements and fail for others. Finding which replacements work is the job of later units. Here you only need to tell the two kinds of object apart.

#### Misconception 1: "A letter labels an object, so $3a$ means three apples"

> [!question] Predict  
> If $a = 4$, what is $3a$? What would someone who reads "$3a$" as "three of object $a$" write, and how does it differ from the real value?
>
> > [!check]- Answer & Why  
> > The real value is $3 \cdot 4 = 12$. A label reading might produce "$3$ of a four-thing" or even the digits $34$. Neither is the product, because $a$ stands for a *number*, so $3a$ is $3$ times that number.

**Refute.** The letter is not an item in the world; it is a placeholder for a count or measurement. If $a$ is "the number of apples in one bag," then $3a$ is the number of apples in three bags, which is $3 \cdot 4 = 12$ apples when $a = 4$.

**Repair.** Read a letter as "some number," never as "a kind of thing." Juxtaposition means multiplication: $3a = 3 \cdot a$.

#### Misconception 2: "Different letters must stand for different numbers"

> [!question] Predict  
> Let $x = 2$ and $y = 2$. Is that allowed? What is $x + y$?
>
> > [!check]- Answer & Why  
> > It is allowed, and $x + y = (2) + (2) = 4$.

**Refute.** Letters are *names*, not guarantees of difference. Two names may refer to the same number, just as two people can both be thirty years old.

**Repair.** Different letters *may* hold the same number or different numbers. The only forced match is the one in boundary condition 1: the same letter, in one evaluation, gets the same value.

---

### Contrasting Cases

Let $x = -3$ in every row. Notice how parentheses decide the outcome.

| Expression | Substituted form | Evaluate | Value |
| --- | --- | --- | --- |
| $x^2$ | $(-3)^2$ | $(-3)(-3)$ | $9$ |
| $-x^2$ | $-\big((-3)^2\big)$ | $-(9)$ | $-9$ |
| $(-x)^2$ | $\big(-(-3)\big)^2$ | $(3)^2$ | $9$ |
| $5 - x$ | $5 - (-3)$ | $5 + 3$ | $8$ |
| **Non-example:** $x^2$ | $-3^2$ ✗ | $-(3^2)$ | $-9$ ✗ |

**What varies:** where the minus sign sits and whether parentheses surround the inserted value.

**What stays invariant:** the substituted form always puts the value inside its own parentheses, and the order of operations does the rest.

**Why the non-example fails.** Dropping the parentheses changed the problem from "square the number $-3$" to "take the opposite of $3^2$," giving $-9$ instead of $9$. A substitution must not change the structure of the expression, so always write the parentheses first. You can remove them afterward when it is safe.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, state the two moves of substitution, and explain why the inserted value goes inside parentheses.
>
> > [!check]- Answer & Why  
> > Move 1: replace *every* copy of the letter with the chosen value, written inside parentheses. Move 2: evaluate using the order of operations. The parentheses make the value behave as one quantity, so a power or a multiplication acts on the whole value (including its sign) and not just on part of it.

> [!question] 2. Discrimination  
> Label each as an **expression** or an **equation**: (a) $4k - 1$ (b) $4k - 1 = 11$ (c) $7 + 2 \cdot 3$ (d) $2 + 3 = 6$
>
> > [!check]- Answer & Why  
> > (a) expression, (b) equation, (c) expression, (d) equation.
> >
> > An equation is anything with two expressions joined by an equals sign, even when no letters appear and even when the claim fails (since $2 + 3 = 5$, not $6$). An expression like (c) names a number ($13$) and has no equals sign. Having a letter does not decide the label. The equals sign does.

> [!question] 3. Novel transfer  
> (a) Evaluate $\dfrac{a - b}{b^2}$ for $a = -4$ and $b = -2$.  
> (b) Substitute $x = (t - 1)$ into $3x^2 - x$. Do not simplify.
>
> > [!check]- Answer & Why  
> > (a) Replace: $\dfrac{(-4) - (-2)}{(-2)^2}$. Top: $-4 + 2 = -2$. Bottom: $(-2)^2 = 4$. Value: $\dfrac{-2}{4} = -\dfrac{1}{2}$.  
> > (b) $3(t-1)^2 - (t-1)$. Both copies of $x$ are replaced, and the parentheses around $(t-1)$ keep it one unit, so the square covers all of it and the subtraction removes all of it.

> [!question] 4. Spiral link (Powers, Grouping, and Order of Operations)  
> Let $x = 4$. Evaluate $2 + 3x^2$ and $(2 + 3x)^2$. Why do the answers differ even though they use the same symbols?
>
> > [!check]- Answer & Why  
> > $2 + 3(4)^2 = 2 + 3(16) = 2 + 48 = 50$. And $(2 + 3(4))^2 = (2 + 12)^2 = 14^2 = 196$.
> >
> > The only difference is the grouping. In the first, the power touches only $x$ and the addition comes last. In the second, the parentheses force the addition to finish first, and then the whole result is squared. Substituting a letter never changes the order-of-operations structure. It just fills the hole.

---

### Retention Anchors

**Primitives**

- **Variable:** a letter standing for a number not yet announced.
- **Substitution:** replace every copy of the letter with the value in parentheses, then evaluate.
- **Expression:** a phrase that names a number once letters are filled. **Equation:** two expressions joined by $=$, a claim that may hold or fail.
- Number next to letter means multiplication: $3a = 3 \cdot a$.

**Causal edges**

- A letter obeys number rules → the same sign rules and order of operations apply after substitution.
- Parentheses around the inserted value → the value acts as one quantity → signs and powers apply to all of it.
- Same letter, one evaluation → same value everywhere → $x + x$ with $x = 5$ is $10$.
- A replacement that makes a denominator zero → the expression is undefined.

**Refuted misconceptions**

- ✗ "A letter labels an object ($3a$ is three apples)." ✓ A letter is a number, and $3a$ is $3 \cdot a$.
- ✗ "Different letters must be different numbers." ✓ They *may* match. Only copies of the *same* letter are forced to agree.

*Next:* the following unit studies how to read the structure inside an expression, building on the idea that an expression can be broken into pieces.
